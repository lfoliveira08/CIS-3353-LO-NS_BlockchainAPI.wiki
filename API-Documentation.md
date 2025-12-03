
The SecureChain API runs on http://localhost:5057 by default. Below are the details for interacting with the blockchain.

1. Retrieve Blockchain

Gets the entire ledger history from the Genesis block to the latest block.

Endpoint: /blockchain

Method: GET

Success Response: 200 OK

Example Response:

[
  {
    "index": 0,
    "timestamp": "2023-10-27T10:00:00Z",
    "data": "Genesis Block",
    "nonce": "0",
    "previousHash": "0",
    "hash": "8a7b..."
  },
  {
    "index": 1,
    "timestamp": "2023-10-27T10:05:00Z",
    "data": "First transaction",
    "nonce": "a1b2...",
    "previousHash": "8a7b...",
    "hash": "c4d5..."
  }
]


2. Mine New Block

Adds a new block to the chain. This process automatically generates a Salt, calculates the SHA-256 hash, and links it to the previous block.

Endpoint: /blockchain

Method: POST

Headers: Content-Type: application/json

Request Body:

"Your secret message or transaction data here"


(Note: The body is a simple string, not a JSON object)

Success Response: 201 Created
Returns the newly created block object.

3. Find Block by Hash

Status: Milestone 3 Implementation

Retrieves a specific block using its unique SHA-256 signature.

Endpoint: /blockchain/{hash}

Method: GET

Example:
GET /blockchain/a1b2c3d4e5...

Returns: 200 OK with the specific Block object.

Error: 404 Not Found if the hash does not exist in the chain.