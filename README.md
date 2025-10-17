# ZK-TrustVault Demo

Privacy-first AI-powered DAO treasury execution engine (Hackathon demo).

## Authors & Attribution

**Project:** Vistia  
**Smart Contract Developer:** Thien_Phung  
**Contact:** contacts@vistia.co  
**Website:** [Vistia.co](https://vistia.co)  
**GitHub:** [@Thien_Phung](https://github.com/Thien_Phung)

### Contributors
- Thien_Phung - Smart Contract Development & Architecture
- Vistia Team - Project Management & Strategy

### Acknowledgments
- Built as part of Vistia's zero-knowledge infrastructure development
- Inspired by the need for privacy-preserving DAO treasury management
- Special thanks to the Vistia development team

## License
This project is licensed under the [MIT License](LICENSE) - see the LICENSE file for details.

## Origin & Context
This project was developed by Vistia as a demonstration of zero-knowledge proof applications in DAO treasury management. The concept emerged from the need to balance privacy and transparency in decentralized governance systems, addressing the critical challenge of MEV protection while maintaining verifiable compliance.

## Project Description
### Problem Statement
DAO and protocol treasuries routinely leak alpha before executing strategic moves (rebalances, hedges, liquidity rotations). Public mempools + transparent governance expose intent, enabling MEV bots to front-run or copy strategies, degrading execution quality (slippage, adverse price impact) and eroding member confidence. Simultaneously, stakeholders and regulators (or internal risk committees) demand verifiable compliance: Was the strategy executed exactly as approved? Were risk and allocation constraints respected? Today teams must choose between secrecy (off-chain coordination) or transparency (lost edge) and rely on trust instead of cryptographic assurance.

### Solution
ZK-TrustVault models the entire lifecycle of a treasury strategy as a cryptographically attestable pipeline: propose → simulate → vote → privately execute → publish a zero-knowledge style proof artifact + measurable before/after impact delta. A monitoring AI agent (mocked in this hackathon build) continuously evaluates market conditions and triggers approved strategies using a privacy relay simulation. We contrast a naïve public (front‑runnable) path with a protected private path so governance can quantify value preserved. A mock ZK proof lifecycle (hash, staged relay timeline, compliance checklist) illustrates how real SNARK/MCP integration will drop in.

### Intended Impact
- Reduce MEV leakage & copy-trade exploitation for DAO treasuries.
- Provide cryptographic (or eventual) attestations instead of "trust us" updates.
- Increase governance signal quality via execution style modeling (single / TWAP / POV) and impact metrics.
- Enable accountable privacy: alpha stays private, integrity stays public.
- Establish a modular framework ready to plug real wallets, private orderflow relays, and actual ZK circuits.

## Documentation
### 1. Tech Stack
- UI: React + TypeScript + Vite + Tailwind + design tokens (light/dark theme).
- State: Zustand store (strategies, voting, agent ticks, proofs, treasury, price history, relay stages).
- Simulation Services: Mock agent loop (conditions & execution), mock proof generator, mock treasury rebalance.
- Visualization: Pie chart (treasury allocation), impact delta panels, lifecycle timeline, notifications system.

### 2. Key Concepts & Data Flow
1. Strategy Draft → Wizard captures: conditions (price thresholds, triggers), actions (asset shifts), execution style (single, TWAP slices, POV participation rate).
2. Governance Voting → Simulated multi-voter approval moves strategy to "Approved".
3. AI Monitoring → Periodic tick evaluates conditions; when satisfied, triggers a private execution simulation.
4. Private Execution Simulation → Applies rebalances to treasury; logs both a hypothetical public (front-run, worse price) path and protected path.
5. Proof Lifecycle → Mock ZK artifact (hash) + staged relay timeline + compliance checklist (conditions met, action bounds, execution style adhered).
6. Impact Comparison → Before/after slippage / saved value metrics and narrative explanation.

### 3. What Is Mocked (Hackathon Transparency)
- Wallet integration (placeholder connect pill instead of real signer).
- AI agent (rule-based simulation vs real ML or oracle-driven logic).
- Zero-knowledge proof (cryptographic placeholder hash + animation, no real circuit proving yet).
- Private relay (simulated timeline; real implementation would integrate trusted enclave / encrypted mempool / MCP).

### 4. Setup
```bash
# clone & enter repo (example)
git clone <your-fork-or-repo>.git
cd zk-trustvault

# install dependencies
pnpm install   # or npm install / yarn

# run dev server
pnpm dev

# build production bundle
pnpm build

# (optional) preview build
pnpm preview
```
App defaults to: http://localhost:5173

### 5. Core Screens
- Dashboard: Treasury allocation, recent logs, quick status.
- Strategy Builder: Multi-step guided creation (conditions, actions, execution style, review).
- Voting: Active proposals, votes, approval progression, strategy hash.
- AI Monitor: Live tick simulation & trigger logging.
- Proofs: Mock proof hash, relay timeline stages, compliance checklist.
- Impact / Slippage: Before vs after execution comparison, projected savings.

### 6. Typical Demo Flow
1. Build & submit a new strategy (choose an execution style like TWAP for realism).
2. Cast simulated votes until quorum reached; note displayed strategy hash.
3. Open AI Monitor; wait for (or narrate) condition fulfillment & private execution trigger.
4. Inspect Proofs page: hash, timeline stages, compliance confirmations.
5. View Impact / Slippage comparison to quantify saved value vs public path.
6. Return to Dashboard to observe updated treasury allocation + logs.

### 7. Extensibility Roadmap
- Real wallet (wagmi / ethers) with message + strategy struct signing.
- Actual ZK circuit (constraints: strategy bounds, price window, slippage <= threshold) producing SNARK proof.
- Private orderflow relay (encrypted submission channel / SGX / custom MCP integration).
- Multi-agent strategy arbitration (risk guard + opportunity seeker models).
- Historical performance archive & governance analytics.

### 8. Architectural Layers
| Layer | Responsibility | Future Swap |
|-------|----------------|-------------|
| UI Components | Presentation & interaction | Remains |
| Zustand Store | Deterministic state & events | Add persistence / snapshots |
| Simulation Services | Agent + proof placeholders | Replace with real oracles & prover |
| Mock Treasury / Registry | Contract abstraction | Replace with on-chain adapters |
| Proof Timeline | UX representation of relay | Hook to actual relay statuses |

### 9. Testing Ideas (Not fully implemented yet)
- Deterministic seed for agent ticks for reproducible demos.
- Jest/Vitest: strategy approval state transitions & execution style partition logic.
- Snapshot diff for treasury allocation before/after action.

### 10. Security / Integrity Considerations (Future)
- Strategy schema hashing + signed approvals.
- Replay protection + execution window bounds.
- Proof verification gating state transitions.
- Circuit-level constraints: max notional shift, asset whitelist, slippage cap.

### 11. Limitations (Current Demo)
- No real cryptography; proof = hash placeholder.
- No on-chain calls; all in-memory simulation.
- Slippage / price evolution = heuristic tick model.
- Single-threaded polling agent (no concurrency stress).

### 12. Contributing
PRs welcome: focus on real wallet integration, circuit scaffold, or relay backend. Open an issue to align scope.

---
Below is the original feature matrix and notes preserved for reference.

## Feature Matrix
Implemented:
- Strategy creation wizard & governance voting
- Strategy hashing + mock on-chain registry (hash displayed after approval)
- Mock treasury vault with dynamic rebalancing on execution
- AI Agent monitoring loop (market ticks, private execution simulation)
- Front-running baseline impact simulation + saved % metric
- Mock ZK proof generation, verification & lifecycle animation
- Before/After comparison narrative panel
- Treasury allocation pie chart (live updates post execution)
- Wallet connect placeholder (future wagmi integration point)


## Running
Install deps then start dev server.

```bash
# from zk-trustvault folder
pnpm install # or npm/yarn
pnpm dev
```

Open http://localhost:5173

## Demo Flow
1. Create strategy (pre-filled risk-off ETH sale) and propose.
2. Vote to approve (needs 2 For votes by clicking For twice to simulate 2 members).
3. Open AI Monitor to watch market ticks; when conditions met it executes privately.
4. View Dashboard and ZK Proofs page for proof + saved slippage.


## Architecture Overview
Frontend (React + Zustand) → Mock Contract Layer (registry / vault / verifier) → Agent Simulation → Proof Display.

## Security & Privacy (Demo Simulation)
- Private execution logs flagged [PRIVATE]
- Proof hash stands in for zk-SNARK output

---
# zk-trust-vault-smart-money-ai
