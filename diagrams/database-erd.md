# Database Entity-Relationship Diagram (ERD)

This entity-relationship diagram (ERD) shows the relational schema of the TradeOps PostgreSQL database.

```mermaid
erDiagram
    admin_users {
        uuid id PK
        varchar email UK
        varchar hashed_password
        varchar full_name
        varchar google_id
        boolean is_active
        timestamptz created_at
    }

    sales {
        uuid id PK
        date date
        varchar bill_number
        varchar party_name
        varchar party_gstin
        jsonb items
        varchar gst_type
        numeric taxable_amount
        numeric cgst
        numeric sgst
        numeric igst
        numeric total_amount
        text notes
        varchar payment_status
        numeric amount_paid
        numeric balance_due "GENERATED"
        boolean is_deleted
        uuid created_by FK
        timestamptz created_at
        timestamptz updated_at
    }

    purchases {
        uuid id PK
        date date
        varchar bill_number
        varchar party_name
        varchar party_gstin
        jsonb items
        varchar gst_type
        numeric taxable_amount
        numeric cgst
        numeric sgst
        numeric igst
        numeric total_amount
        text notes
        varchar payment_status
        numeric amount_paid
        numeric balance_due "GENERATED"
        boolean is_deleted
        uuid created_by FK
        timestamptz created_at
        timestamptz updated_at
    }

    invoices {
        uuid id PK
        varchar invoice_number UK
        date invoice_date
        varchar place_of_supply
        varchar po_number
        varchar vehicle_number
        jsonb seller_details
        jsonb buyer_details
        jsonb items
        varchar gst_type
        numeric subtotal
        numeric cgst
        numeric sgst
        numeric igst
        numeric round_off
        numeric grand_total
        text amount_in_words
        jsonb bank_details
        varchar status
        varchar payment_status
        numeric amount_paid
        numeric balance_due "GENERATED"
        boolean is_deleted
        uuid created_by FK
        timestamptz created_at
    }

    payments {
        uuid id PK
        varchar entry_type
        uuid entry_id
        numeric amount
        date payment_date
        varchar payment_mode
        varchar reference_number
        text notes
        uuid recorded_by FK
        timestamptz created_at
    }

    gstin_cache {
        varchar gstin PK
        varchar trade_name
        varchar legal_name
        text address
        varchar state
        varchar state_code
        varchar gstin_status
        timestamptz fetched_at
        timestamptz expires_at
    }

    token_blacklist {
        uuid id PK
        varchar token_jti UK
        timestamptz expires_at
        timestamptz created_at
    }

    sync_log {
        uuid id PK
        varchar entry_type
        uuid entry_id
        varchar status
        text error_msg
        integer attempts
        timestamptz synced_at
    }

    admin_users ||--o{ sales : "creates"
    admin_users ||--o{ purchases : "creates"
    admin_users ||--o{ invoices : "creates"
    admin_users ||--o{ payments : "records"
    invoices ||--o{ payments : "has partial"
    purchases ||--o{ payments : "has partial"
```

## Schema Structural Features

1. **Generated Column (`balance_due`)**: Stored generated column in `sales`, `purchases`, and `invoices` automatically calculates outstanding balances:
   ```sql
   balance_due NUMERIC(12,2) GENERATED ALWAYS AS (total_amount - amount_paid) STORED
   ```
2. **JSONB Arrays (`items`)**: Line items are stored within a flexible JSONB schema containing an array of item objects (name, HSN code, quantity, rate, amount, GST rate). This supports structural updates without requiring table migrations.
3. **Cache Validation (`gstin_cache`)**: Contains a primary key on the raw `gstin` string, enabling high-performance unique index scans. Checkups use `expires_at > NOW()` to invalidate stale data.
