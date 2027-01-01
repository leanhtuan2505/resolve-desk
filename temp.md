```mermaid
flowchart TB
    %% Styling
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff,stroke-width:2px
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff,stroke-width:2px
    classDef extSystem fill:#6c757d,stroke:#495057,color:#ffffff,stroke-width:2px
    classDef outOfScope fill:#f8f9fa,stroke:#adb5bd,color:#495057,stroke-dasharray: 5 5
    classDef boteBox fill:#e8f4fd,stroke:#1168bd,color:#0b4884,stroke-width:1.5px

    %% Human Actors
    Merchant["<b>Merchant Staff</b><br/>[Person — 250 SMEs]<br/>Creates VietQR orders &amp;<br/>checks reconciliation"]:::person
    Buyer["<b>End Buyer</b><br/>[Person]<br/>Scans dynamic VietQR<br/>via mobile banking app"]:::person

    %% External Systems
    Bank["<b>Buyer's Bank / Napas</b><br/>[External System]<br/>Processes VietQR transfer"]:::extSystem
    SePay["<b>SePay / Bank Webhook</b><br/>[External System]<br/>Pushes real-time credit events"]:::extSystem
    Zalo["<b>Zalo OA API</b><br/>[External System]<br/>Sends buyer confirmations"]:::extSystem

    %% Dashed Red Legal Residency Border
    subgraph VN_BORDER ["Vietnam Data Residency Border — Decree 53/2022/ND-CP (CON-02)"]
        direction TB
        OrderLock["<b>OrderLock Pay</b><br/>[Software System — IN SCOPE]<br/>Multi-tenant VietQR generation,<br/>idempotent webhook reconciliation<br/>&amp; double-entry order-locking ledger"]:::system

        BotE["<b>BotE Pre-Sizing Envelope (Stage-01 Gate)</b><br/>• RPS: ~1 Avg | 30 Peak (90 ceiling)<br/>• Concurrency: L = 7.5 (22.5 @ ceiling, p95 250ms)<br/>• 3-Yr Storage: ~330 GB (2.5x overhead)<br/>• Sync Availability: 99.85% (~13 hrs/yr)<br/>• COGS Cap: &le; $500/mo (CON-01)"]:::boteBox

        VN_S3["<b>VN Object Storage</b><br/>[External System — VN Region]<br/>Encrypted PostgreSQL snapshots"]:::extSystem

        OrderLock -.- BotE
    end

    %% Explicit Out-of-Scope Callout
    subgraph OOS ["OUT OF SCOPE (NG-01..03)"]
        direction LR
        OOS1["Money Custody &amp;<br/>Bank Settlement"]:::outOfScope
        OOS2["Full Accounting &amp;<br/>E-Invoicing"]:::outOfScope
        OOS3["Shipping Carrier<br/>Fulfillment"]:::outOfScope
    end

    %% Relationships (Protocol, Traffic & Data Sensitivity)
    Merchant -- "HTTPS / Web UI [Sync]<br/>~1 Avg / 30 Peak RPS | Merchant PII" --> OrderLock
    Buyer -- "Mobile Banking App<br/>(Scans VietQR — no direct traffic)" --> Bank
    Bank -- "Transfer event<br/>(Financial)" --> SePay
    SePay -- "HTTPS POST JSON + HMAC [Async]<br/>20k tx/day | Financial" --> OrderLock
    OrderLock -- "HTTPS POST REST [Async]<br/>20k msgs/day | Buyer PII" --> Zalo
    OrderLock -- "S3 HTTPS [Async]<br/>~330 GB / 3 yrs | PII &amp; Financial" --> VN_S3

    %% Border Styling
    style VN_BORDER fill:#fff5f5,stroke:#d32f2f,stroke-width:2px,stroke-dasharray: 8 4,color:#b71c1c
    style OOS fill:#f8f9fa,stroke:#6c757d,stroke-width:1px,stroke-dasharray: 4 4,color:#495057
```
