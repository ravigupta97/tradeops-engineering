# Google Sheets Synchronization Mechanism

This document describes the asynchronous synchronization ledger system that mirrors TradeOps sales, purchases, and finalized invoices to Google Sheets.

---

## 1. Architectural Strategy: Database-First

TradeOps utilizes a **database-first** design. PostgreSQL (Neon) is the absolute primary source of truth. Google Sheets is treated strictly as a write-only, secondary sync target.

### 1.1 Key Principles
- **One-Way Write**: The application never reads from Google Sheets. Operations like dashboard stats, ledger search, export queries, and payment tracking are served directly by PostgreSQL.
- **Fail-Safe Processing**: A failure of the Google Sheets API (due to credential issues, quota limits, or network disruption) never blocks the user from saving records or generating PDFs.
- **Append-Only Ledger**: To maintain high reliability and performance, sheets are structured as append-only ledgers. 

---

## 2. Asynchronous Execution with `BackgroundTasks`

Google Sheets API v4 calls involve network requests that typically take 200–800ms to complete. Blocking the client's HTTP request on an external API call degrades application response times.

TradeOps solves this by leveraging FastAPI's `BackgroundTasks` to perform synchronization out-of-band:

```
  Admin Client                       FastAPI Backend                      PostgreSQL Database      Google Sheets API
       │                                    │                                      │                       │
       ├───────── POST /sales ─────────────►│                                      │                       │
       │                                    ├────── Write transactional record ───►│                       │
       │                                    │      (Primary Write)                 │                       │
       │                                    ◄────── Return HTTP 201 Created ───────┤                       │
       ◄───────── Response Rendered ────────┤                                      │                       │
                                            │                                                              │
                                            │ === Begin Background Execution Task ===                      │
                                            ├──────────────── Get Entry Details ───────────────────────────┤
                                            ├──────────────────────────────── Send HTTP Request ──────────►│
                                            │                                                              │ (Sync Row)
                                            │◄─────────────────────────────── HTTP 200 OK ─────────────────┤
                                            ├────── Log Sync Status 'success' ────►│                       │
                                            ▼                                      ▼                       ▼
```

### 2.2 Endpoint Pattern
```python
@router.post("/sales", status_code=201)
async def create_sale(
    payload: SaleCreateSchema,
    background_tasks: BackgroundTasks,
    db: AsyncSession = Depends(get_db)
):
    # 1. Primary write to the relational database
    sale = await db_service.insert_sale(db, payload)
    await db.commit()
    
    # 2. Schedule the async synchronization task
    background_tasks.add_task(
        sheets_sync_service.sync_entry,
        entry_type="sale",
        entry_id=sale.id
    )
    
    # 3. Return response immediately to client
    return sale
```

---

## 3. Sync Logging & Retries

All synchronization attempts are logged to the `sync_log` table. This provides visibility into sync failures and facilitates manual or automated recovery script executions.

### 3.1 Schema (`sync_log`)
```sql
CREATE TABLE sync_log (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entry_type   VARCHAR(20) NOT NULL, -- 'sale' | 'purchase' | 'invoice'
    entry_id     UUID NOT NULL,        -- FK to sales.id, purchases.id, or invoices.id
    status       VARCHAR(20) NOT NULL, -- 'success' | 'failed' | 'pending'
    error_msg    TEXT,                 -- Stored traceback/error string if failed
    attempts     INTEGER DEFAULT 1,    -- Counter tracking retry attempts
    synced_at    TIMESTAMPTZ DEFAULT NOW()
);
```

### 3.2 Sync Worker Error Handling
When the background worker executes:
1. It queries the target transaction from the database.
2. It attempts to authenticate and append the row to the specified Google Sheet.
3. If successful, it writes a `success` log entry.
4. If it encounters a Google API error (e.g., `429 Too Many Requests` or network timeouts), the worker logs the error, flags the status as `failed`, increments the `attempts` count, and exits gracefully. The client user never sees this error in the UI.

---

## 4. Google Sheets Ledger Schema

To preserve the append-only nature of the synchronization, internal billing states (like payment status and amount paid) are **not** synchronized to Google Sheets. This prevents data drift, as Google Sheets is not built to receive real-time, random update queries from payment events.

### 4.1 Sync Scope Mapping

| Worksheet | Fields Synced | Excluded Fields |
|---|---|---|
| **Sales** | Date, Bill No., Party Name, GSTIN, Items Summary (concat), Taxable Amount, CGST, SGST, IGST, Total Amount. | `payment_status`, `amount_paid`, `balance_due` |
| **Purchases** | Date, Bill No., Party Name, GSTIN, Items Summary (concat), Taxable Amount, CGST, SGST, IGST, Total Amount. | `payment_status`, `amount_paid`, `balance_due` |
| **Invoices** | Invoice No., Invoice Date, Buyer Name, Buyer GSTIN, Items Summary, Taxable Subtotal, CGST, SGST, IGST, Grand Total. | `payment_status`, `amount_paid`, `balance_due`, `po_number`, `vehicle_number` |
