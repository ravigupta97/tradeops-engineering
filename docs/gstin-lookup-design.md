# GSTIN Lookup & Auto-fill Design

This document details the design specifications for the 3-layer Indian GSTIN (Goods and Services Tax Identification Number) lookup and validation engine.

---

## 1. Design Overview

To reduce manual data entry errors and speed up invoice creation, TradeOps implements an automated lookup system that retrieves buyer details (Trade Name, Legal Name, Address, and State) from a buyer's 15-character GSTIN.

Because external GSTIN lookups rely on third-party APIs that charge per request, the system is designed with a **three-layer architecture** (validation → local cache → API) to minimize latency, API credit consumption, and external dependencies.

```
       [Admin enters GSTIN]
                │
                ▼
     ┌──────────────────────┐
     │ LAYER 1: Regex &     ├─► FAIL ─► [Show Validation Error]
     │ Format Validation    │
     └──────────┬───────────┘
                │ PASS
                ▼
     ┌──────────────────────┐
     │ LAYER 2: Postgres    ├─► HIT ──► [Auto-fill Form (Source: Cache)]
     │ gstin_cache Check    │
     └──────────┬───────────┘
                │ MISS
                ▼
     ┌──────────────────────┐
     │ LAYER 3: AppyFlow    ├─► SUCCESS ─► [Write to Cache] ─► [Auto-fill Form]
     │ API Request          │
     └──────────┬───────────┘
                │ FAIL (Timeout, 404, 429, 503)
                ▼
     [Fallback: Prompt Manual Data Entry]
```

---

## 2. Layer 1 — Client-Side & API Input Validation

Before any database query or API request is executed, the GSTIN string undergoes strict format validation. If the string fails validation, the system rejects the request immediately, preventing unnecessary database load and avoiding paid API requests.

### 2.1 Format Specifications
A valid Indian GSTIN conforms to the following rules:
- **Length**: Exactly 15 alphanumeric characters.
- **State Code (Chars 1-2)**: Represents the state code of registration (e.g., `01` to `37`). Must map to a valid Indian state or union territory.
- **PAN (Chars 3-12)**: Consists of the business entity's Permanent Account Number (PAN) conforming to the pattern: five letters, four digits, one letter (`[A-Z]{5}[0-9]{4}[A-Z]{1}`).
- **Entity Identifier (Char 13)**: Represents the entity code (usually `1` to `9` or `A` to `Z`).
- **Checksum Placeholder (Char 14)**: Fixed character, must be `Z`.
- **Check Digit (Char 15)**: A single alphanumeric check character.

### 2.2 Validation Regex
The backend validates this format using the following regular expression:
```regex
^[0-9]{2}[A-Z]{5}[0-9]{4}[A-Z]{1}[1-9A-Z]{1}Z[0-9A-Z]{1}$
```
If the format is invalid, the backend immediately returns `HTTP 400 Bad Request` with `{"detail": "Invalid GSTIN format"}`.

---

## 3. Layer 2 — Local Database Cache

For valid GSTINs, the backend checks a local caching table before querying the external API. Since business registration details (name, legal status, address) rarely change, caching results is highly effective.

### 3.1 Schema (`gstin_cache`)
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

### 3.2 Cache Query Logic
The system executes a fast index scan on the primary key:
```sql
SELECT * FROM gstin_cache 
WHERE gstin = $1 AND expires_at > NOW();
```
- **Hit**: Returns cached details instantly. The response payload indicates `"source": "cache"`.
- **Miss/Expired**: The lookup cascades to Layer 3.

---

## 4. Layer 3 — AppyFlow API Lookup

If the GSTIN is not found in the cache or has expired, the server makes an HTTP request to the external provider.

### 4.1 Request Details
- **Endpoint**: `GET https://appyflow.in/api/v1/gstDetails`
- **Query Parameters**:
  - `gstin`: Target 15-character GSTIN.
  - `key`: Secure API key injected from the environment (`GSTIN_API_KEY`).

### 4.2 Handling API Responses
- **HTTP 200 (Success)**: 
  1. The API extracts the buyer's legal/trade name, registered address, registration status, and state details.
  2. The backend upserts these details into the `gstin_cache` table, setting the `expires_at` timestamp to 30 days from the current date.
  3. The API returns the payload with `"source": "api"`.
- **HTTP 404 (Not Found)**: The backend returns `HTTP 404 Not Found` with `{"detail": "GSTIN not found"}`.
- **HTTP 429 (Rate Limit / Quota Exceeded)**: The API indicates that the external lookup credits are depleted. The backend returns `HTTP 429 Too Many Requests`.
- **HTTP 500 / Timeout**: In case of transient external network issues, the backend returns `HTTP 503 Service Unavailable`.

---

## 5. Graceful Degradation & Fallback UX

A core engineering requirement is that **external API failures must never block invoice creation**. If Layer 3 lookup fails (due to quota depletion, network timeouts, or API downtime), the system degrades gracefully:

1. **User Notification**: The frontend displays a non-blocking toast warning indicating: *"GSTIN lookup service unavailable. Please enter details manually."*
2. **Form Unlock**: The input fields for Buyer Name, Billing Address, and State are unlocked for manual text entry.
3. **State Auto-detection Fallback**: The admin manually selects the supply state from a dropdown menu. Based on this selection, the frontend and backend calculate CGST/SGST (intra-state) or IGST (inter-state) taxes.
4. **Data Submission**: The form payload is submitted to `/invoices` and saved without caching, allowing the transaction to proceed without disruption.
