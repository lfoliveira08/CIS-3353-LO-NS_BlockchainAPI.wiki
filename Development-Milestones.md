```markdown
# Development History

The project was executed in 4 distinct milestones, moving from basic structure to advanced security testing.

## ✅ Milestone 1: Foundations
* Created the basic C# Class structures (`Block.cs`, `Blockchain.cs`).
* Setup ASP.NET Core API controller.
* **User Story Completed:** Functional End-to-End API.

## ✅ Milestone 2: Visualization
* Developed `index.html` with JavaScript Fetch API.
* Ensured consistent JSON serialization from the backend.
* **User Story Completed:** Visualizing the complete chain.

## ✅ Milestone 3: Mining & Search
* Added `Nonce` property to the Block model.
* Implemented `GetBlockByHash` logic.
* Implemented Proof-of-Work (Difficulty loop).
* **User Story Completed:** Proof of Work & Mining.

## ✅ Milestone 4: Security Validation (Final)
* Implemented `IsChainValid()` logic to re-calculate hashes.
* Created "Tamper" endpoint for attack simulation.
* Updated frontend to show Red/Green status based on integrity.
* **User Story Completed:** Simulate Block Data Tampering.