# High-Level Architecture (C4 Container Model)

This diagram shows the system container boundary and the network-level partitioning of the TradeOps platform.

The public website and contact API are exposed to the public internet. The admin dashboard, database, and background sync workflows are fully isolated within a private network mesh managed by Tailscale VPN.

```mermaid
flowchart TD
    subgraph Public Internet
        Browser1[Public Visitor Browser]
        VercelPublic[Vercel Container: Public Website]
        RailwayPublic[Railway Service A: Public API]
    end

    subgraph Tailscale VPN Mesh [100.64.0.0/10 Private Network]
        Browser2[Admin Device Enrolled Node]
        VercelPrivate[Vercel Container: Admin Dashboard]
        RailwayPrivate[Railway Service B: Admin API + Tailscale Sidecar]
    end

    subgraph Third-Party Integrations
        Resend[Resend Email API]
        GoogleSheets[Google Sheets API v4]
        AppyFlow[AppyFlow GSTIN API]
    end

    subgraph Data Layer
        NeonDB[(Neon Serverless PostgreSQL)]
    end

    %% Public Network Flows
    Browser1 -->|HTTPS| VercelPublic
    VercelPublic -->|REST POST /api/contact| RailwayPublic
    RailwayPublic -->|SMTP / SMTP Relay| Resend
    RailwayPublic -->|asyncpg SQL| NeonDB

    %% Private VPN Flows
    Browser2 -->|HTTPS over VPN| VercelPrivate
    VercelPrivate -->|Authenticated REST API| RailwayPrivate
    RailwayPrivate -->|asyncpg SQL| NeonDB
    RailwayPrivate -->|HTTPS Background Sync| GoogleSheets
    RailwayPrivate -->|HTTPS Lookup API| AppyFlow

    %% Direct Node-to-Node Security Link
    RailwayPrivate -.->|Enrolled Tailscale Node| Browser2

    %% Styles
    classDef public fill:#f9f,stroke:#333,stroke-width:2px;
    classDef private fill:#bbf,stroke:#333,stroke-width:2px;
    classDef data fill:#dfd,stroke:#333,stroke-width:2px;
    classDef ext fill:#ddd,stroke:#333,stroke-width:2px;

    class Browser1,VercelPublic,RailwayPublic public;
    class Browser2,VercelPrivate,RailwayPrivate private;
    class NeonDB data;
    class Resend,GoogleSheets,AppyFlow ext;
```

## Architectural Highlights
- **APP_MODE Selection**: A single codebase serves both `Railway Service A` and `Railway Service B`. The `APP_MODE` environment variable dictates which FastAPI routers get registered at process startup. On the public service (`APP_MODE=public`), all admin routes are physically omitted from the routing table.
- **Port-Level Network Isolation**: The database instance in the Data Layer is configured to drop all incoming traffic except for connections originating within the `100.64.0.0/10` Tailscale private IP range, making it immune to public-internet scanning.
