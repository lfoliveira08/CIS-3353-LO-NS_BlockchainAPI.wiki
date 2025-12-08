# API Reference

The backend is a RESTful API. Below are the available endpoints.

## Block Data Model
Each block returned by the API follows this structure:
```json
{
  "timestamp": "2025-12-07T10:00:00Z",
  "data": "Transaction Data...",
  "hash": "0000a1b2...",
  "previousHash": "0000c3d4...",
  "nonce": 1245,
}

```


Endpoints
**1. Get Blockchain**
Retrieves the full ledger history.

URL: GET /blockchain

Response: 200 OK (Array of Blocks)

**2. Mine New Block**
Adds a new block to the chain. This triggers the Proof-of-Work algorithm.

URL: POST /blockchain

Body:

```json

{ "data": "Your transaction data here" }

```
Response: 201 Created (The newly mined block)

**3. Get Block by Hash**
Search for a specific block using its unique signature.

URL: GET /blockchain/{hash}

Example: /blockchain/0000a1b2...

Response: 200 OK or 404 Not Found

**4. Validate Chain**
Programmatically checks if the chain is valid.

URL: GET /blockchain/isvalid

Response: true or false

**5. Tamper with Block (Debug)**
Intentionally corrupts a block to test security triggers.

URL: POST /blockchain/tamper

Response: 200 OK (Message confirming data corruption)