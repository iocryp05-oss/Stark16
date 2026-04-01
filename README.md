Stark16: Privacy-Preserving Impact Payroll
Built for the PL_Genesis Hackathon
Privacy-First Payroll + Decentralized Impact Tracking on Starknet.
📌 Overview
Stark16 is a decentralized payroll and grant distribution platform that allows organizations to compensate contributors while maintaining 100% financial privacy. By leveraging Groth16 ZK-proofs and Starknet, Stark16 breaks the on-chain link between employer deposits and employee withdrawals.
Furthermore, Stark16 integrates Hypercerts to turn every paycheck into a verifiable impact milestone and uses Storcha/Filecoin to ensure payroll metadata is decentralized, sovereign, and permanent.
⚡ The Problem
Salary Exposure: On public ledgers, payroll is public. Competitors can see your burn rate, and employees can see each other's earnings, leading to social friction.
Centralized Metadata: Employee lists and work logs are usually stored on centralized servers (AWS/GCP), making them vulnerable to hacks and data leaks.
Invisible Impact: Standard transfers don't capture the value created. Contributors have no way to prove their impact to future DAOs without revealing their bank statements.
🛠 The Stark16 Solution
1. The Shielded Pool (Privacy)
Stark16 utilizes a Groth16-based mixer logic. Employers deposit a lump sum into a Starknet smart contract. Employees withdraw their specific allocation by providing a ZK-proof that they are a leaf in the encrypted Merkle tree, without revealing which leaf they are.
2. Impact Certificates (Hypercerts)
Upon successful withdrawal, the protocol automatically mints a Hypercert to the contributor's wallet. This certificate represents the specific "work-impact" performed during that pay period. It allows developers to build a public "Impact Portfolio" while the actual dollar amount remains hidden.
3. Decentralized Storage (Storcha & Filecoin)
Storcha: Used for "Hot Storage." Encrypted payroll manifests and Merkle tree structures are stored here for fast retrieval during proof generation.
Filecoin: Used for "Cold Storage." Every payroll cycle is backed up to Filecoin to ensure a permanent, censorship-resistant audit trail for the company.
🏗 Tech Stack
Blockchain: Starknet (Cairo)
ZK-Proofs: Groth16 (for succinctness and high anonymity sets)
Storage: Storcha (S3-compatible IPFS) & Filecoin
Impact Tracking: Hypercerts (ERC-1155 based impact claims)
Frontend: Next.js + Argent/Braavos Wallet Kit
🔄 Workflow
Employer Setup: Admin uploads an encrypted CSV of contributors and amounts.
Data Persistence: The file is encrypted via Lit Protocol and stored on Storcha.
On-Chain Root: Only the Merkle Root is pushed to the Stark16 Contract on Starknet.
Proof Generation: The employee logs in, retrieves their encrypted "leaf" from Storcha, and generates a Groth16 proof locally in the browser.
Private Withdrawal: The contract verifies the proof, releases the funds, and mints a Hypercert to the employee.
🚀 Getting Started
Prerequisites
Node.js v18+
Starknet Foundry (Snfoundry)
Circom (for Groth16 circuit compilation)
📈 Roadmap
Phase 1: Groth16 circuit integration on Starknet. (Current)
Phase 2: Automated Hypercert minting based on Github Commit history.
Phase 3: "Streaming Privacy" — integration with Sablier-style streams for real-time private payroll.
📄 License
This project is licensed under the MIT License.
Why this wins the PL_Genesis Hackathon:
Modularity: It combines Filecoin/Storcha for data with Starknet for execution.
Innovation: It uses Hypercerts for more than just "charity"—it uses them for professional reputation.
Sovereignty: It ensures neither the government nor the platform provider can see who is being paid what.
