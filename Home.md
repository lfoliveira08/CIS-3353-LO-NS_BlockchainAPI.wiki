<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []">Welcome to the SecureChain API Wiki</h1><p><strong>SecureChain API</strong> is a lightweight Blockchain implementation designed for educational purposes, specifically for <strong>CIS-3353</strong>. It demonstrates the fundamental principles of Immutable Ledger Technology with a strong emphasis on cybersecurity defenses.</p><h2>🛡️ Project Philosophy</h2><p>Unlike standard blockchain tutorials that focus solely on the "chain" aspect, SecureChain prioritizes <strong>Data Integrity</strong> and <strong>Defense in Depth</strong>.</p><h3>Key Security Features</h3><ul><li><p><strong>Cryptographic Salting:</strong> We implement unique, random salts for every block to prevent rainbow table attacks.</p></li><li><p><strong>SHA-256 Hashing:</strong> Utilizing industry-standard hashing to ensure the "Avalanche Effect"—where even a single bit change alters the entire hash.</p></li><li><p><strong>Non-Repudiation:</strong> Every record is cryptographically linked to the previous one, ensuring history cannot be rewritten.</p></li></ul><h2>🚀 Quick Start</h2><p>Get the blockchain running locally in 3 steps:</p><ol><li><p><strong>Clone the Repo</strong></p><pre><code>git clone [https://github.com/lfoliveira08/CIS-3353-LO-NS.git](https://github.com/lfoliveira08/CIS-3353-LO-NS.git)
cd CIS-3353-LO-NS
</code></pre></li><li><p><strong>Restore &amp; Run</strong></p><pre><code>dotnet restore
dotnet run
</code></pre></li><li><p><strong>Verify</strong>
Open your browser to <code>http://localhost:5057/blockchain</code> to see the genesis block.</p></li></ol><h2>📚 Documentation Sections</h2><ul><li><p><strong>[[API Documentation]]</strong>: Detailed breakdown of available endpoints and how to consume them.</p></li><li><p><a href="https://github.com/lfoliveira08/CIS-3353-LO-NS" title="null"><strong>GitHub Repository</strong></a>: View the source code.</p></li></ul><h2>🧩 Architecture Overview</h2><p>The core of SecureChain is the <code>Block</code> model.</p>
Property | Description
-- | --
Index | The position of the block in the chain.
Timestamp | UTC time of creation.
Data | The payload (e.g., transactions or messages).
Nonce | A random value used for future Proof-of-Work implementation.
Salt | Security Feature: A unique random string added to the hash input.
Hash | The digital signature of the current block.
PreviousHash | The link to the preceding block.

<p><em>Maintained by Nicholas &amp; Luis de Oliveira.</em></p><!--EndFragment-->
</body>
</html>Welcome to the SecureChain API Wiki

SecureChain API is a lightweight Blockchain implementation designed for educational purposes, specifically for CIS-3353. It demonstrates the fundamental principles of Immutable Ledger Technology with a strong emphasis on cybersecurity defenses.

🛡️ Project Philosophy

Unlike standard blockchain tutorials that focus solely on the "chain" aspect, SecureChain prioritizes Data Integrity and Defense in Depth.

Key Security Features

Cryptographic Salting: We implement unique, random salts for every block to prevent rainbow table attacks.

SHA-256 Hashing: Utilizing industry-standard hashing to ensure the "Avalanche Effect"—where even a single bit change alters the entire hash.

Non-Repudiation: Every record is cryptographically linked to the previous one, ensuring history cannot be rewritten.

🚀 Quick Start

Get the blockchain running locally in 3 steps:

Clone the Repo

git clone [https://github.com/lfoliveira08/CIS-3353-LO-NS.git](https://github.com/lfoliveira08/CIS-3353-LO-NS.git)
cd CIS-3353-LO-NS


Restore & Run

dotnet restore
dotnet run


Verify
Open your browser to http://localhost:5057/blockchain to see the genesis block.

📚 Documentation Sections

[[API Documentation]]: Detailed breakdown of available endpoints and how to consume them.

[GitHub Repository](https://github.com/lfoliveira08/CIS-3353-LO-NS): View the source code.

🧩 Architecture Overview

The core of SecureChain is the Block model.

Property

Description

Index

The position of the block in the chain.

Timestamp

UTC time of creation.

Data

The payload (e.g., transactions or messages).

Nonce

A random value used for future Proof-of-Work implementation.

Salt

Security Feature: A unique random string added to the hash input.

Hash

The digital signature of the current block.

PreviousHash

The link to the preceding block.

Maintained by Nicholas & Luis de Oliveira.