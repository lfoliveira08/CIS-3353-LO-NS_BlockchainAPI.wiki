# Security & Cryptography Concepts

This project implements a "Defense in Depth" strategy to secure the ledger. Below are the specific mechanisms used.

## 1. SHA-256 Hashing & The Avalanche Effect
We use the **SHA-256** algorithm. This ensures that even a single bit change in the input data results in a completely different hash output (The Avalanche Effect).

* **Implementation:** `System.Security.Cryptography.SHA256`
* **Input:** Timestamp + Data + Nonce + PreviousHash
* **Output:** 64-character hexadecimal string.

## 2. Cryptographic Salting
To defend against **Rainbow Table Attacks** (where attackers pre-compute hashes for common inputs), we generate a unique, random "Salt" for every block.
* **Why it matters:** Even if two blocks contain the exact same data (e.g., "Transaction: $50"), their hashes will be completely different because their salts differ.

## 3. Proof-of-Work (Mining)
We simulate a mining process to prevent spam and ensure that adding a block requires computational effort.
* **Difficulty Target:** The hash must start with a specific sequence (e.g., `000`).
* **The Nonce:** The miner must repeatedly increment a random number (the `Nonce`) until the resulting hash meets the difficulty target.

## 4. Chain Dependencies
Every block stores the `PreviousHash`. This acts as a digital seal. If Block #2 is modified, its hash changes. Consequently, Block #3 (which points to Block #2's old hash) becomes invalid. This cascades down the chain, marking the entire ledger as corrupt.