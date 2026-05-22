# Payment Tracking Design

This document details the software design, database fields, and state validation engine governing invoices and purchases payment tracking in TradeOps.

---

## 1. Design Philosophy

Payment tracking covers both sides of the business:
- **Receivables** (Money owed to the business via Sales Invoices)
- **Payables** (Money owed by the business to suppliers via Purchases)

A major risk in invoice tracking is state drift, where the recorded status (e.g., "Paid") does not match the actual arithmetic balance. To eliminate this category of data entry errors, TradeOps implements a **strict server-calculated payment model**:
1. **No Manual Status Overrides**: Admins cannot set statuses like `PARTIAL` or `PAID` directly. The system calculates these values mathematically from payment records.
2. **PostgreSQL Generated Columns**: Outstanding balances are derived automatically by the database engine at the SQL level, preventing calculations from drifting out of sync.
3. **Internal-Only Scope**: Payment details are operational data. To protect business confidentiality, payment-related statuses and amounts never appear on the customer-facing GST invoice PDF.

---

## 2. Status Transition Logic

An invoice or purchase transaction can exist in one of four states:
- **`PENDING`**: No payments have been recorded.
- **`PARTIAL`**: Payments have been made, but the accumulated total is less than the transaction total.
- **`PAID`**: Payments meet or exceed the transaction total.
- **`CANCELLED`**: The transaction is marked void by admin action.

```mermaid
stateDiagram-v2
    [*] --> PENDING : Transaction Created (amount_paid = 0)
    PENDING --> PARTIAL : Record Payment (0 < amount_paid < grand_total)
    PENDING --> PAID : Record Payment (amount_paid >= grand_total)
    PENDING --> CANCELLED : Admin Cancel Action
    PARTIAL --> PARTIAL : Record Payment (amount_paid < grand_total)
    PARTIAL --> PAID : Record Payment (amount_paid >= grand_total)
    PARTIAL --> CANCELLED : Admin Cancel Action
    PAID --> [*]
    CANCELLED --> [*] : Locked (No further payments allowed)
```

---

## 3. Database Fields and Generated Columns

The `invoices`, `sales`, and `purchases` tables utilize identical columns to track balances. 

### 3.1 PostgreSQL Generated Column Definition
To guarantee that the outstanding balance matches the invoice amount and payment records, the `balance_due` column is defined as:
```sql
balance_due NUMERIC(12,2) 
    GENERATED ALWAYS AS (grand_total - amount_paid) STORED
```
*Note: In the `sales` and `purchases` tables, `total_amount` is used in place of `grand_total`.*

Because this column is defined as `GENERATED ALWAYS`, PostgreSQL calculates the value during insert and update statements. Any client-side attempt to write directly to `balance_due` is rejected by the database.

---

## 4. Payment Recording Lifecycle (API Logic)

When an administrator submits a payment receipt to the `POST /payments` endpoint, the system executes the following steps:

```
           [POST /payments Payload]
                      │
                      ▼
        [1. Retrieve Target Transaction]
                      │
                      ▼
     [2. Validate: payment_status != 'CANCELLED'] ──► YES (Error) ─► [HTTP 400]
                      │ NO
                      ▼
     [3. Validate: amount <= balance_due] ──────────► YES (Error) ─► [HTTP 400]
                      │ NO
                      ▼
        [4. Write to payments table]
                      │
                      ▼
    [5. Update Transaction: amount_paid += amount]
                      │
                      ▼
     [6. Recalculate and Update payment_status]
                      │
                      ▼
        [7. Commit Database Transaction]
```

### 4.1 Implementation Logic
The backend service processes payments using this transactional logic:

```python
def calculate_payment_status(grand_total: Decimal, amount_paid: Decimal) -> str:
    if amount_paid == 0:
        return 'PENDING'
    elif amount_paid >= grand_total:
        return 'PAID'
    else:
        return 'PARTIAL'

async def record_payment(
    entry_type: str, # 'invoice' or 'purchase'
    entry_id: UUID,
    payment_data: PaymentCreateSchema,
    db: AsyncSession,
    current_user: AdminUser
):
    # 1. Retrieve the target invoice or purchase
    entry = await db.get(model_map[entry_type], entry_id)
    if not entry:
        raise HTTPException(404, "Transaction not found")

    # 2. Block payments on cancelled entries
    if entry.payment_status == 'CANCELLED':
        raise HTTPException(400, "Cannot record payment on a cancelled transaction")

    # 3. Prevent payments that exceed the remaining balance
    remaining_balance = entry.grand_total - entry.amount_paid
    if payment_data.amount > remaining_balance:
        raise HTTPException(400, f"Payment amount exceeds remaining balance of {remaining_balance}")

    # 4. Insert the payment ledger record
    payment = Payment(
        entry_type=entry_type,
        entry_id=entry_id,
        amount=payment_data.amount,
        payment_date=payment_data.payment_date,
        payment_mode=payment_data.payment_mode,
        reference_number=payment_data.reference_number,
        notes=payment_data.notes,
        recorded_by=current_user.id
    )
    db.add(payment)

    # 5. Increment amount_paid (which triggers PostgreSQL to recalculate balance_due)
    entry.amount_paid += payment_data.amount

    # 6. Recalculate the payment status
    entry.payment_status = calculate_payment_status(entry.grand_total, entry.amount_paid)

    await db.commit()
    return payment
```

### 4.2 Voiding Transactions (`CANCELLED`)
To void a transaction:
1. The admin calls `PUT /invoice/{id}/cancel-payment`.
2. The server sets `payment_status = 'CANCELLED'`.
3. The remaining balance displays as `--` in the UI to indicate the invoice is inactive.
4. Future calls to `record_payment` for this ID are blocked.
