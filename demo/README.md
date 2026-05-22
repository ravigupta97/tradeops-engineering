# Demo Mock Datasets

This directory contains representative mock datasets mapping to the core schemas of the TradeOps platform. These files are provided to show the structure of network payloads and database inputs without exposing live business records.

---

## 1. Directory Structure

```
demo/
├── README.md                           # This guide
└── sample-data/
    ├── sample-invoice-draft.json       # Representative payload for invoice creation
    └── sample-payment-record.json      # Representative payload for payment recording
```

---

## 2. Dataset Descriptions

### 2.1 Invoice Draft Payload (`sample-invoice-draft.json`)
- **API Endpoint**: `POST /invoice`
- **Database Mapping**: Corresponds to a new record in the `invoices` table.
- **Key Characteristics**:
  - Contains optional fields (`po_number`, `vehicle_number`) to show conditional rendering structures.
  - Features an `items` array highlighting HSN codes, quantity structures, rates, and individual GST rate percentages.
  - Illustrates the tax split between CGST and SGST for intra-state supply, matching the place of supply logic.

### 2.2 Payment Receipt Payload (`sample-payment-record.json`)
- **API Endpoint**: `POST /payments`
- **Database Mapping**: Corresponds to a new record in the `payments` table and triggers recalculations in the `invoices` or `purchases` tables.
- **Key Characteristics**:
  - Demonstrates a partial payment transaction mapped to a target invoice UUID (`entry_id`).
  - Specifying an amount less than the balance due triggers the server-side transition of `payment_status` to `PARTIAL`.
  - Includes payment mode and UTR transaction reference details.

---

## 3. Schema Validation & Testing

These JSON files can be validated against the Pydantic schemas defined in the backend API code. You can use standard validator engines (like JSON Schema Validator) to check structural integrity:

1. **Verify Numeric Precision**: Ensure all currency-related fields (e.g., `rate`, `amount`, `grand_total`) are represented to exactly 2 decimal places to match the database's `NUMERIC(12,2)` precision.
2. **Verify UUID Formats**: Confirm that primary and foreign keys (e.g., `id`, `entry_id`) conform to standard UUIDv4 regex validation rules.
3. **Verify Date Formats**: Date parameters must follow the strict `YYYY-MM-DD` ISO-8601 standard.
