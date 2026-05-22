# Asynchronous Google Sheets Sync Sequence

This diagram shows how TradeOps synchronizes sales, purchase, and invoice transactions to a write-only Google Sheets spreadsheet ledger without introducing latency in the user interface.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin Browser
    participant API as FastAPI Backend
    participant DB as Neon PostgreSQL
    participant Google as Google Sheets API v4

    Admin->>API: POST /api/v1/sales { payload }
    Note over API: Validate input schema (Pydantic)
    API->>DB: INSERT INTO sales ...
    DB-->>API: Row Created (ID, UUID)
    
    %% Async Fork
    API-->>Admin: HTTP 201 Created (Instant Response)
    Note right of API: FastAPI spawns BackgroundTask: sync_to_sheets('sale', id)

    activate API
    Note over API: Start Google API connection
    API->>Google: Append row (spreadsheets.values.append)
    
    alt API Call Success
        Google-->>API: HTTP 200 OK
        API->>DB: INSERT INTO sync_log { status: 'success', attempts: 1 }
    else API Call Failure (Transient Error / Quota Limit)
        Google-->>API: HTTP 429 / 503 / Timeout
        API->>DB: INSERT INTO sync_log { status: 'failed', error_msg: '...', attempts: 1 }
    end
    deactivate API
```

## Core Synchronization Policies

1. **Write-Only Interface**: The database is the primary source of truth. The application *never* reads from Google Sheets to calculate statistics, display tables, or run reports. If Google Sheets is completely offline, the core application remains fully functional.
2. **Non-Blocking UI Response**: Spawning tasks in `BackgroundTasks` returns the HTTP response to the client immediately after writing to PostgreSQL. The admin doesn't experience the 200–800ms latency of the Google Sheets API write.
3. **Transaction Logging**: Every sync attempt is recorded in the `sync_log` table, capturing:
   - `entry_type`: 'sale', 'purchase', or 'invoice'
   - `entry_id`: PostgreSQL UUID
   - `status`: 'success' or 'failed'
   - `error_msg`: String description of the exception (if failed)
   - `attempts`: Count of sync executions
