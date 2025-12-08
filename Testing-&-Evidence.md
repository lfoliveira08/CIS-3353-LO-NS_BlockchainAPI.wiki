# Testing & Evidence

This guide explains how to verify the security features of the SecureChain API using the provided frontend.

## Test 1: Mining and Viewing
1.  Open the web interface.
2.  Enter data into the "Data" field and click **Mine Block**.
3.  **Result:** The UI should update with a new block, showing a hash that starts with `0000` (Proof of Work).

## Test 2: Search by Hash
1.  Copy a hash from an existing block.
2.  Paste it into the search bar and click **Search**.
3.  **Result:** The specific block is highlighted in the UI.
    * *Evidence:* ![Search Result](https://github.com/user-attachments/assets/6de2b3c4-0a2b-4ac2-a6b8-7c372c17714b)

## Test 3: Attack Simulation (Tampering)
1.  Click the **Tamper Block 1** button (simulates a hacker changing a record).
2.  The API backend modifies the data of Block #1 without updating the hash.
3.  **Result:** The "Chain Status" indicator turns **RED**. The validation logic detects that the stored hash no longer matches the calculated hash of the new data.
    * *Evidence:* ![Tamper Alert](https://github.com/user-attachments/assets/aa610952-7a09-43a3-97ec-dedbb74d5905)