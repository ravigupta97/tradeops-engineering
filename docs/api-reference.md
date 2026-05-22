# API Reference

This document defines the complete REST API contract for the TradeOps platform backend, including request/response formats, URL routing, and security policies.

---

## 1. Global Specifications

- **Base URL**: Administrative endpoints run on `admin.yourdomain.com/api` (VPN restricted). Public endpoints run on `yourdomain.com/api`.
- **Response Format**: `application/json` (except PDF/Excel exports).
- **Authentication**: Bearer Token Authorization Header (`Authorization: Bearer <access_token>`). Access token expires in 30 minutes. Refresh token is sent as an `httpOnly` cookie with a 7-day expiration.

---

## 2. Authentication Module

### 2.1 Email & Password Login
- **Endpoint**: `POST /auth/login`
- **Authentication**: Public
- **Request Body**:
  ```json
  {
    "email": "user@yourdomain.com",
    "password": "securepassword"
  }
  ```
- **Response**: Sets `refresh_token` cookie and returns:
  ```json
  {
    "access_token": "eyJhbG...",
    "token_type": "bearer",
    "user": {
      "id": "c62fb240-a10c-44e9-9134-d021c322b7a4",
      "email": "user@yourdomain.com",
      "full_name": "System Admin"
    }
  }
  ```

### 2.2 Refresh Token Exchange
- **Endpoint**: `POST /auth/refresh`
- **Authentication**: Public (expects `refresh_token` in cookie)
- **Response**: Returns a new `access_token` and updates the refresh cookie.

### 2.3 Logout
- **Endpoint**: `POST /auth/logout`
- **Authentication**: JWT Required
- **Response**: `200 OK`. Server blacklists the access token's `jti` in `token_blacklist` and clears the refresh cookie.

### 2.4 User Info
- **Endpoint**: `GET /auth/me`
- **Authentication**: JWT Required
- **Response**:
  ```json
  {
    "id": "c62fb240-a10c-44e9-9134-d021c322b7a4",
    "email": "user@yourdomain.com",
    "full_name": "System Admin"
  }
  ```

### 2.5 Google OAuth Login & Callback
- **Endpoint**: `GET /auth/google/login` — Redirects browser to Google's consent screen.
- **Endpoint**: `GET /auth/google/callback` — Handles authorization code, issues JWTs, and redirects to the frontend admin app.

---

## 3. Sales & Purchases Modules

*Note: The Sales and Purchases modules expose identical endpoint structures. Substitute `/sales` with `/purchases` respectively.*

### 3.1 Create Entry
- **Endpoint**: `POST /sales`
- **Authentication**: JWT Required
- **Request Body**:
  ```json
  {
    "date": "2026-05-22",
    "bill_number": "SL-2026-001",
    "party_name": "Acme Supplier",
    "party_gstin": "27AAAAA1111A1Z1",
    "items": [
      {
        "name": "Textile Material A",
        "hsn": "52081190",
        "qty": 100.0,
        "unit": "MTR",
        "rate": 150.0,
        "amount": 15000.0,
        "gst_rate": 5
      }
    ],
    "gst_type": "cgst_sgst",
    "taxable_amount": 15000.00,
    "cgst": 375.00,
    "sgst": 375.00,
    "igst": 0.00,
    "total_amount": 15750.00,
    "notes": "Delivered to warehouse"
  }
  ```
- **Response**: `201 Created` payload matching the database schema (including computed generated columns). Schedules background Google Sheet sync.

### 3.2 List Entries (Filterable & Paginated)
- **Endpoint**: `GET /sales`
- **Authentication**: JWT Required
- **Query Parameters**:
  - `from_date` (optional): `YYYY-MM-DD`
  - `to_date` (optional): `YYYY-MM-DD`
  - `search` (optional): Filter by party name or bill number
  - `page` (default 1): Integer
  - `per_page` (default 20): Integer
- **Response**:
  ```json
  {
    "items": [...],
    "total_count": 42,
    "page": 1,
    "per_page": 20
  }
  ```

### 3.3 Delete Entry (Soft Delete)
- **Endpoint**: `DELETE /sales/{id}`
- **Authentication**: JWT Required
- **Response**: `204 No Content`. Flags `is_deleted = TRUE` in the database.

### 3.4 Export Ledger (Excel)
- **Endpoint**: `GET /sales/export`
- **Authentication**: JWT Required
- **Query Parameters**: Same filters as list query.
- **Response**: Streams a styled `.xlsx` file generated via `openpyxl`.

---

## 4. Invoices Module

### 4.1 Get Next Invoice Number
- **Endpoint**: `GET /invoice/next-number`
- **Authentication**: JWT Required
- **Response**: `{"next_number": "INV-2026-048"}` (calculates next sequential increment).

### 4.2 Save Invoice Draft
- **Endpoint**: `POST /invoice`
- **Authentication**: JWT Required
- **Request Body**:
  ```json
  {
    "invoice_number": "INV-2026-048",
    "invoice_date": "2026-05-22",
    "place_of_supply": "Maharashtra",
    "po_number": "PO-9922A",
    "vehicle_number": "MH-12-AB-1234",
    "buyer_details": {
      "name": "Retailer Corp",
      "gstin": "27BBBBB2222B2Z2",
      "address": "456 Commerce Avenue, Pune"
    },
    "items": [...],
    "gst_type": "cgst_sgst",
    "subtotal": 10000.00,
    "cgst": 250.00,
    "sgst": 250.00,
    "igst": 0.00,
    "round_off": 0.00,
    "grand_total": 10500.00,
    "amount_in_words": "Ten Thousand Five Hundred Rupees Only",
    "cash_sale": false
  }
  ```
- **Response**: `201 Created` with draft details. No background Sheets sync occurs for drafts.

### 4.3 GSTIN Cache-First Lookup
- **Endpoint**: `POST /invoice/gstin-lookup`
- **Authentication**: JWT Required
- **Request Body**: `{"gstin": "27BBBBB2222B2Z2"}`
- **Response**:
  ```json
  {
    "source": "cache",
    "trade_name": "Retailer Corp",
    "legal_name": "Retailer Corp Private Limited",
    "address": "456 Commerce Avenue, Pune",
    "state": "Maharashtra",
    "state_code": "27",
    "gstin_status": "Active"
  }
  ```

### 4.4 Finalize & Generate PDF
- **Endpoint**: `POST /invoice/{id}/generate-pdf`
- **Authentication**: JWT Required
- **Response**: Streams a PDF binary (`application/pdf`). Transitions status to `finalized`, computes initial payment states, and queues background Sheets synchronization.

---

## 5. Payments Module

### 5.1 Record Payment
- **Endpoint**: `POST /payments`
- **Authentication**: JWT Required
- **Request Body**:
  ```json
  {
    "entry_type": "invoice",
    "entry_id": "4a7b72db-fb2a-4df3-8d38-cd52d5b62b1a",
    "amount": 5000.00,
    "payment_date": "2026-05-22",
    "payment_mode": "Bank Transfer",
    "reference_number": "UTR122993040",
    "notes": "First partial instalment"
  }
  ```
- **Response**: `201 Created`. Auto-calculates status, updates the main transaction row, and schedules async Sheets ledger sync.

### 5.2 Cancel Transaction Payments (Void)
- **Endpoint**: `PUT /invoice/{id}/cancel-payment`
- **Authentication**: JWT Required
- **Response**: `200 OK`. Sets transaction `payment_status = 'CANCELLED'`. Blocks all future payment inserts for this transaction ID.

---

## 6. Analytics & Dashboard Module

### 6.1 Dashboard Statistics
- **Endpoint**: `GET /dashboard/stats`
- **Authentication**: JWT Required
- **Response**: Renders four summary metric figures (sales, purchases, balance, active invoices) along with a short array of the 5 most recent records.

### 6.2 Payment Snapshot Widget
- **Endpoint**: `GET /dashboard/payment-snapshot`
- **Authentication**: JWT Required
- **Response**:
  ```json
  {
    "pending_count": 5,
    "pending_amount": 12500.00,
    "partial_count": 2,
    "partial_amount": 4200.00
  }
  ```

### 6.3 GST Liability Split
- **Endpoint**: `GET /analytics/gst-summary`
- **Authentication**: JWT Required
- **Response**: Renders sums of CGST, SGST, and IGST components within a selected date range.

---

## 7. Public Website Enquiries

### 7.1 Contact Form Submission
- **Endpoint**: `POST /api/contact`
- **Authentication**: Public
- **Rate Limit**: Enforced via Redis/in-memory limiter: 5 requests per IP address per hour.
- **Request Body**:
  ```json
  {
    "name": "Anonymous Buyer",
    "email": "buyer@example.com",
    "message": "Enquiry regarding textile bulk orders."
  }
  ```
- **Response**: `200 OK` with `{"status": "message_sent"}`. Relays message to admin mail address via Resend API.
