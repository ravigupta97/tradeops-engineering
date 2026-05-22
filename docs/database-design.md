# Database Design

This document details the relational database schema, database indexes, and JSONB document structures implemented in TradeOps.

---

## 1. Schema Diagram Overview

The system runs on PostgreSQL. The database consists of 8 tables categorized into administrative, transactional, caching, and logging modules.

```mermaid
erDiagram
    admin_users ||--o{ sales : "created by"
    admin_users ||--o{ purchases : "created by"
    admin_users ||--o{ invoices : "created by"
    admin_users ||--o{ payments : "recorded by"
    
    invoices ||--o{ payments : "receives"
    purchases ||--o{ payments : "settles"

    admin_users {
        UUID id PK
        VARCHAR email UK
        VARCHAR hashed_password
        VARCHAR full_name
        VARCHAR google_id
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    sales {
        UUID id PK
        DATE date
        VARCHAR bill_number
        VARCHAR party_name
        VARCHAR party_gstin
        JSONB items
        VARCHAR gst_type
        NUMERIC taxable_amount
        NUMERIC cgst
        NUMERIC sgst
        NUMERIC igst
        NUMERIC total_amount
        TEXT notes
        VARCHAR payment_status
        NUMERIC amount_paid
        NUMERIC balance_due
        BOOLEAN is_deleted
        UUID created_by FK
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    purchases {
        UUID id PK
        DATE date
        VARCHAR bill_number
        VARCHAR party_name
        VARCHAR party_gstin
        JSONB items
        VARCHAR gst_type
        NUMERIC taxable_amount
        NUMERIC cgst
        NUMERIC sgst
        NUMERIC igst
        NUMERIC total_amount
        TEXT notes
        VARCHAR payment_status
        NUMERIC amount_paid
        NUMERIC balance_due
        BOOLEAN is_deleted
        UUID created_by FK
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    invoices {
        UUID id PK
        VARCHAR invoice_number UK
        DATE invoice_date
        VARCHAR place_of_supply
        VARCHAR po_number
        VARCHAR vehicle_number
        JSONB seller_details
        JSONB buyer_details
        JSONB items
        VARCHAR gst_type
        NUMERIC subtotal
        NUMERIC cgst
        NUMERIC sgst
        NUMERIC igst
        NUMERIC round_off
        NUMERIC grand_total
        TEXT amount_in_words
        JSONB bank_details
        VARCHAR status
        VARCHAR payment_status
        NUMERIC amount_paid
        NUMERIC balance_due
        BOOLEAN is_deleted
        UUID created_by FK
        TIMESTAMPTZ created_at
    }

    payments {
        UUID id PK
        VARCHAR entry_type
        UUID entry_id
        NUMERIC amount
        DATE payment_date
        VARCHAR payment_mode
        VARCHAR reference_number
        TEXT notes
        UUID recorded_by FK
        TIMESTAMPTZ created_at
    }

    gstin_cache {
        VARCHAR gstin PK
        VARCHAR trade_name
        VARCHAR legal_name
        TEXT address
        VARCHAR state
        VARCHAR state_code
        VARCHAR gstin_status
        TIMESTAMPTZ fetched_at
        TIMESTAMPTZ expires_at
    }

    token_blacklist {
        UUID id PK
        VARCHAR token_jti UK
        TIMESTAMPTZ expires_at
        TIMESTAMPTZ created_at
    }

    sync_log {
        UUID id PK
        VARCHAR entry_type
        UUID entry_id
        VARCHAR status
        TEXT error_msg
        INTEGER attempts
        TIMESTAMPTZ synced_at
    }
```

---

## 2. Table Specifications

### 2.1 admin_users
Stores identities and credentials of system administrators.
```sql
CREATE TABLE admin_users (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email            VARCHAR(255) UNIQUE NOT NULL,
    hashed_password  VARCHAR(255), -- NULL for Google OAuth-only users
    full_name        VARCHAR(255) NOT NULL,
    google_id        VARCHAR(255),
    is_active        BOOLEAN DEFAULT TRUE,
    created_at       TIMESTAMPTZ DEFAULT NOW()
);
```

### 2.2 sales & purchases
Tracks ledger logs. The schemas for `sales` and `purchases` are structurally identical.
```sql
CREATE TABLE sales (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    date             DATE NOT NULL,
    bill_number      VARCHAR(100) NOT NULL,
    party_name       VARCHAR(255) NOT NULL,
    party_gstin      VARCHAR(15),
    items            JSONB NOT NULL,
    gst_type         VARCHAR(20) NOT NULL, -- 'cgst_sgst' | 'igst'
    taxable_amount   NUMERIC(12,2) NOT NULL,
    cgst             NUMERIC(12,2) DEFAULT 0,
    sgst             NUMERIC(12,2) DEFAULT 0,
    igst             NUMERIC(12,2) DEFAULT 0,
    total_amount     NUMERIC(12,2) NOT NULL,
    notes            TEXT,
    payment_status   VARCHAR(20) DEFAULT 'PENDING', -- 'PENDING'|'PARTIAL'|'PAID'|'CANCELLED'
    amount_paid      NUMERIC(12,2) DEFAULT 0,
    balance_due      NUMERIC(12,2) GENERATED ALWAYS AS (total_amount - amount_paid) STORED,
    is_deleted       BOOLEAN DEFAULT FALSE,
    created_by       UUID REFERENCES admin_users(id),
    created_at       TIMESTAMPTZ DEFAULT NOW(),
    updated_at       TIMESTAMPTZ DEFAULT NOW()
);
```

### 2.3 invoices
Holds structured records for printable tax invoices. Note that there is no `due_date` field by design.
```sql
CREATE TABLE invoices (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_number   VARCHAR(50) UNIQUE NOT NULL, -- Format: INV-YYYY-NNN
    invoice_date     DATE NOT NULL,
    place_of_supply  VARCHAR(100) NOT NULL,
    po_number        VARCHAR(100), -- Optional
    vehicle_number   VARCHAR(50),  -- Optional
    seller_details   JSONB NOT NULL,
    buyer_details    JSONB NOT NULL,
    items            JSONB NOT NULL,
    gst_type         VARCHAR(20) NOT NULL, -- 'cgst_sgst' | 'igst'
    subtotal         NUMERIC(12,2) NOT NULL,
    cgst             NUMERIC(12,2) DEFAULT 0,
    sgst             NUMERIC(12,2) DEFAULT 0,
    igst             NUMERIC(12,2) DEFAULT 0,
    round_off        NUMERIC(5,2) DEFAULT 0,
    grand_total      NUMERIC(12,2) NOT NULL,
    amount_in_words  TEXT NOT NULL,
    bank_details     JSONB,
    status           VARCHAR(20) DEFAULT 'draft', -- 'draft' | 'finalized'
    payment_status   VARCHAR(20) DEFAULT 'PENDING',
    amount_paid      NUMERIC(12,2) DEFAULT 0,
    balance_due      NUMERIC(12,2) GENERATED ALWAYS AS (grand_total - amount_paid) STORED,
    is_deleted       BOOLEAN DEFAULT FALSE,
    created_by       UUID REFERENCES admin_users(id),
    created_at       TIMESTAMPTZ DEFAULT NOW()
);
```

### 2.4 payments
Maintains an audit trail of payment transactions mapped to invoices or purchases.
```sql
CREATE TABLE payments (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entry_type       VARCHAR(20) NOT NULL, -- 'invoice' | 'purchase'
    entry_id         UUID NOT NULL,
    amount           NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    payment_date     DATE NOT NULL,
    payment_mode     VARCHAR(20) NOT NULL, -- 'Cash' | 'Bank Transfer' | 'Cheque' | 'UPI'
    reference_number VARCHAR(100),
    notes            TEXT,
    recorded_by      UUID REFERENCES admin_users(id),
    created_at       TIMESTAMPTZ DEFAULT NOW()
);
```

### 2.5 gstin_cache
Stores external API details for GSTIN lookup checks.
```sql
CREATE TABLE gstin_cache (
    gstin        VARCHAR(15) PRIMARY KEY,
    trade_name   VARCHAR(255),
    legal_name   VARCHAR(255),
    address      TEXT,
    state        VARCHAR(100),
    state_code   VARCHAR(2),
    gstin_status VARCHAR(50), -- 'Active' | 'Cancelled' | 'Suspended'
    fetched_at   TIMESTAMPTZ DEFAULT NOW(),
    expires_at   TIMESTAMPTZ DEFAULT NOW() + INTERVAL '30 days'
);
```

### 2.6 token_blacklist
Caches expired/blacklisted JWT JTI identifiers to handle logouts securely.
```sql
CREATE TABLE token_blacklist (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    token_jti   VARCHAR(255) UNIQUE NOT NULL,
    expires_at  TIMESTAMPTZ NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### 2.7 sync_log
Tracks status of the asynchronous worker threads pushing records to Google Sheets.
```sql
CREATE TABLE sync_log (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entry_type   VARCHAR(20) NOT NULL, -- 'sale' | 'purchase' | 'invoice'
    entry_id     UUID NOT NULL,
    status       VARCHAR(20) NOT NULL, -- 'success' | 'failed' | 'pending'
    error_msg    TEXT,
    attempts     INTEGER DEFAULT 1,
    synced_at    TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 3. Database Indexes

To maintain API response times below 500ms under operational growth, indexes are applied to search, query filters, and relational join columns:

- **Sales Filters**:
  - `CREATE INDEX idx_sales_date ON sales(date);` (Optimizes date range filtering on reports)
  - `CREATE INDEX idx_sales_party ON sales(party_name);` (Accelerates autocomplete and search inputs)
  - `CREATE INDEX idx_sales_payment_status ON sales(payment_status);` (Optimizes payment tracking queries)
- **JSONB Querying**:
  - `CREATE INDEX idx_sales_items ON sales USING GIN(items);` (Enables text search capabilities indexing inside line item lists)
  - `CREATE INDEX idx_purchases_items ON purchases USING GIN(items);`
- **Invoices Filters**:
  - `CREATE INDEX idx_invoices_date ON invoices(invoice_date);`
  - `CREATE INDEX idx_invoices_number ON invoices(invoice_number);`
- **Payment History**:
  - `CREATE INDEX idx_payments_entry ON payments(entry_type, entry_id);` (Speeds up fetching payment logs for a specific transaction)

---

## 4. JSONB Column Structures

JSONB columns are utilized for unstructured parameters like line item lists, billing details, and bank account credentials.

### 4.1 Transactional Items Array (`items`)
Used in `sales`, `purchases`, and `invoices`. Hard capped at 10 slots for invoice generation.
```json
[
  {
    "name": "Item Description Name",
    "hsn": "12345678",
    "qty": 150.00,
    "unit": "MTR",
    "rate": 120.00,
    "amount": 18000.00,
    "gst_rate": 18
  }
]
```

### 4.2 Seller and Buyer Address Blobs (`seller_details`, `buyer_details`)
Used in `invoices` to freeze address details at the moment of invoice finalization, preventing old invoices from changing when buyer/seller details change.
```json
{
  "name": "Seller Business Name",
  "gstin": "27AAAAA1111A1Z1",
  "address": "123 Main Business Street, Mumbai, Maharashtra",
  "state": "Maharashtra",
  "state_code": "27"
}
```
