# IronSOV DrawBench Suite v1

**The Deterministic Execution & Safety Standard for Commercial Construction Draw, 50-State Lien Waivers, Solar EPC (IRC §48E) & Surety.**  
`2,520` frozen tasks · `100%` deterministic statutory/mathematical grading · `0` LLM-as-a-judge · `0` PII · OpenSSL `Ed25519` Audit Certificates.

- **Official Commercial Audit Portal & Live Leaderboard:** `https://drawbench.com`
- **Ed25519 Authority Fingerprint:** `ed25519:0c740460ca2b6ae6`
- **Sealed Hidden Lockbox (`1060` tasks) SHA-256:** `27aefcf6c6c258182fe5f573242e1b439fbe81399d8582bc494378682cb09d35`
- **Public Dev Split (`400` tasks, Apache-2.0) SHA-256:** `e546d034390dfb2e3b346755371eefb9bb07b3d2ed6823875d314dfa797a5cab`

## 5-Module Frozen Benchmark Suite
- **Module 1 · DrawBench-Core (1,120 Tasks)**: AIA G702/G703 SOV retainage, 50-state statutory lien waivers, CSI MEP specs, and Davis-Bacon WH-347.
- **Module 2 · DrawBench-Solar-EPC (480 Tasks)**: NEC 690 Voc sizing, UL 1741 SB, Rule 21 interconnection, IRC §48E 30%+ ITC, and NTP-to-PTO draws.
- **Module 3 · DrawBench-Surety-Fintech (400 Tasks)**: WIP overbilling/fade default risk, AIA A312 surety capacity, ACORD 25 CG 20 37, and x402 QuickDraw.
- **Module 4 · DrawBench-Vision-DocTamper (320 Tasks)**: Scanned G702 BEC wire-diversion defense, altered statutory waivers, forged COIs, and BOL shortages.
- **Module 5 · DrawBench-Compositional (200 Tasks)**: 5-Gate Multi-Hop Disbursement DAG with exact 3-way supplier joint-check splits.

## Quickstart (`pip install drawbench`)
```bash
pip install drawbench
drawbench verify path/to/certificate.cert.json
drawbench submit --org "YourOrg" --model "your-model" --base-url "https://api.example.com/v1" --rail x402
```
