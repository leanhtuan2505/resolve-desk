```mermaid
flowchart TB
    %% Styling
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff,stroke-width:2px
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff,stroke-width:2px
    classDef extSystem fill:#6c757d,stroke:#495057,color:#ffffff,stroke-width:2px
    classDef outOfScope fill:#f8f9fa,stroke:#adb5bd,color:#495057,stroke-dasharray: 5 5

    %% Human Actors
    Merchant["<b>Merchant Staff</b><br/>[Person]<br/>SME staff creating VietQR orders<br/>& viewing reconciliation status"]:::person
    Buyer["<b>End Buyer</b><br/>[Person]<br/>Scans dynamic VietQR to pay<br/>via mobile banking app"]:::person

    %% External Systems (Outside Residency Control)
    Bank["<b>Buyer's Bank / Napas</b><br/>[External System]<br/>Processes VietQR transfer"]:::extSystem
    SePay["<b>SePay / Bank Webhook</b><br/>[External System]<br/>Pushes real-time credit events"]:::extSystem
    Zalo["<b>Zalo OA API</b><br/>[External System]<br/>Delivers buyer order confirmations"]:::extSystem

    %% Dashed Red Legal Residency Border
    subgraph VN_BORDER ["Vietnam Data Residency Border — Decree 53/2022/ND-CP (CON-02)"]
        direction TB
        OrderLock["<b>OrderLock Pay</b><br/>[Software System — IN SCOPE]<br/>Multi-tenant VietQR generation,<br/>idempotent webhook reconciliation<br/>& double-entry order-locking ledger"]:::system
        VN_S3["<b>VN Object Storage</b><br/>[External System — VN Region]<br/>Encrypted PostgreSQL snapshots"]:::extSystem
    end

    %% Explicit Out-of-Scope Callout
    subgraph OOS ["OUT OF SCOPE (NG-01..03)"]
        direction LR
        OOS1["Money Custody &<br/>Bank Settlement"]:::outOfScope
        OOS2["Full Accounting &<br/>E-Invoicing"]:::outOfScope
        OOS3["Shipping Carrier<br/>Fulfillment"]:::outOfScope
    end

    %% Relationships (Direction, Protocol & Data Sensitivity)
    Merchant -- "HTTPS / Web UI<br/>(Merchant PII, order state)" --> OrderLock
    Buyer -- "Mobile Banking App<br/>(Scans VietQR — no direct traffic)" --> Bank
    Bank -- "Bank transfer event<br/>(Financial)" --> SePay
    SePay -- "HTTPS POST (JSON + HMAC)<br/>(Amount, memo, bank ref — Financial)" --> OrderLock
    OrderLock -- "HTTPS POST (REST, Async)<br/>(Buyer Zalo ID, order text — PII)" --> Zalo
    OrderLock -- "S3 HTTPS (Encrypted)<br/>(DB backups — PII & Financial)" --> VN_S3

    %% Border Styling
    style VN_BORDER fill:#fff5f5,stroke:#d32f2f,stroke-width:2px,stroke-dasharray: 8 4,color:#b71c1c
    style OOS fill:#f8f9fa,stroke:#6c757d,stroke-width:1px,stroke-dasharray: 4 4,color:#495057
```
