## 1. User Interaction Flow
The SecureChain API separates the **Mining Logic** (Creation) from the **Validation Logic** (Security). This sequence diagram details the lifecycle of a block from creation to corruption.

```mermaid
sequenceDiagram
    autonumber
    actor User as User (Luis)
    participant UI as Web Interface
    participant API as SecureChain API
    participant Ledger as In-Memory Ledger

    note over User, Ledger: PHASE 1: MINING
    User->>UI: Input Data & Mine
    UI->>API: POST /blockchain
    activate API
    API->>API: PoW (Hash + Salt)
    API->>Ledger: Add Block
    API-->>UI: Success
    deactivate API

    note over User, Ledger: PHASE 2: TAMPER
    User->>UI: Click "Tamper"
    UI->>API: POST /blockchain/tamper
    activate API
    API->>Ledger: Corrupt Data
    API-->>UI: 200 OK
    deactivate API

    note over User, Ledger: PHASE 3: VALIDATE
    User->>UI: Click "Validate"
    UI->>API: GET /isvalid
    activate API
    API->>API: Re-hash Chain
    API-->>UI: { isValid: false }
    deactivate API
    UI-->>User: RED ALERT
```