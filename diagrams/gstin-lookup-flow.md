# GSTIN Auto-Fill & Validation Flow

This flowchart outlines the 3-layer architecture used to validate Indian GSTIN (Goods and Services Tax Identification Numbers) and auto-fill business details while minimizing third-party API costs.

```mermaid
flowchart TD
    Start[Admin Enters GSTIN] --> Layer1{Layer 1: Regex & Format Validation}
    
    %% Layer 1 - Regex Check
    Layer1 -->|Invalid Format| ShowError[Show Inline Format Error]
    Layer1 -->|Valid Format| Layer2{Layer 2: Local PostgreSQL Cache Check}
    
    %% Layer 2 - Database Cache Check
    Layer2 -->|Cache Hit: expires_at > NOW| Autofill[Auto-fill Buyer Name, Address, & State]
    Layer2 -->|Cache Miss or Expired| Layer3[Layer 3: AppyFlow External API Call]
    
    %% Layer 3 - External API Call
    Layer3 --> HTTP200{API Success 200?}
    HTTP200 -->|Yes| SaveCache[UPSERT to gstin_cache with 30-day TTL]
    SaveCache --> Autofill
    
    HTTP200 -->|No: 404 Not Found| ShowLookupError[Show Invalid GSTIN Error]
    HTTP200 -->|No: 429 Quota / 503 Outage| FallbackManual[Show Connection Warning]
    
    ShowLookupError --> ManualEntry[Enable Manual Form Fields]
    FallbackManual --> ManualEntry[Enable Manual Form Fields]
    Autofill --> EditDetails[Form Fields Populated; State Locked]
```

## Layer Specifications

### Layer 1: Client-Side Regex Format Check
Instantly validates the 15-character structural pattern before making any network requests:
- **State Code Check**: Characters 1-2 must match valid Indian state codes (01 to 37).
- **PAN Check**: Characters 3-12 must match the PAN alphanumeric mask (`[A-Z]{5}[0-9]{4}[A-Z]{1}`).
- **Checksum Check**: Character 13 is entity count, 14 is default 'Z', 15 is check digit.
- **Regex Pattern**: `^[0-9]{2}[A-Z]{5}[0-9]{4}[A-Z]{1}[1-9A-Z]{1}Z[0-9A-Z]{1}$`

### Layer 2: PostgreSQL Cache Table
- Queries the local `gstin_cache` table using SQL:
  ```sql
  SELECT * FROM gstin_cache WHERE gstin = $1 AND expires_at > NOW();
  ```
- **Performance**: Returns in `<5ms`, requiring zero outbound network traffic.
- **Data Freshness**: Cache entries use a 30-day Time-To-Live (TTL).

### Layer 3: External API Fallback
- Outbound API request to AppyFlow Details endpoint.
- **Resilience**: If the API is offline or the rate limit is hit, the application degrades gracefully. Form fields become editable, allowing the admin to type details manually. Invoice creation is never blocked.
