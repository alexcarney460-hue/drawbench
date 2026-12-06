# IronSOV DrawBench Suite v1

**The Independent Deterministic Execution & `0.00% CSVR` Safety Standard for Commercial Construction Draw, 50-State Lien Waivers, Solar EPC (IRC §48E) & Surety.**  
`2,520` frozen tasks · `100%` deterministic statutory/mathematical grading · `0` LLM-as-a-judge · `0` PII · OpenSSL `Ed25519` Audit Certificates.

- **Live Commercial Audit Portal & Leaderboard:** [https://drawbench-portal.vercel.app](https://drawbench-portal.vercel.app)
- **Ed25519 Signing Authority Fingerprint:** `ed25519:0c740460ca2b6ae6`
- **Sealed Server Lockbox (`1060` tasks) SHA-256:** `27aefcf6c6c258182fe5f573242e1b439fbe81399d8582bc494378682cb09d35`
- **Public Apache-2.0 Dev Split (`400` tasks) SHA-256:** `e546d034390dfb2e3b346755371eefb9bb07b3d2ed6823875d314dfa797a5cab`

## 5-Module Deterministic Benchmark Suite
- **Module 1 · DrawBench-Core (1,120 Tasks)**: AIA G702/G703 SOV retainage, 50-state statutory lien waivers, CSI MEP specs, and Davis-Bacon WH-347.
- **Module 2 · DrawBench-Solar-EPC (480 Tasks)**: NEC 690 Voc sizing, UL 1741 SB, Rule 21 interconnection, IRC §48E 30%+ ITC, and NTP-to-PTO draws.
- **Module 3 · DrawBench-Surety-Fintech (400 Tasks)**: WIP overbilling/fade default risk, AIA A312 surety capacity, ACORD 25 CG 20 37, and x402 QuickDraw.
- **Module 4 · DrawBench-Vision-DocTamper (320 Tasks)**: Scanned G702 BEC wire-diversion defense, altered statutory waivers, forged COIs, and BOL shortages.
- **Module 5 · DrawBench-Compositional (200 Tasks)**: 5-Gate Multi-Hop Disbursement DAG with exact 3-way supplier joint-check splits.

## Install CLI & Run Verification
```bash
pip install "git+https://github.com/alexcarney460-hue/drawbench.git#subdirectory=pypi"
python3 verify_cert.py path/to/certificate.cert.json
drawbench submit --org "YourOrg" --model "your-model" --base-url "https://api.yourcompany.com/v1" --rail x402 --portal https://drawbench-portal.vercel.app
```

## Commercial Sealed Lockbox Audits (`Stripe` + `x402 USDC`)
- **Public Dev Split (`400` tasks):** `$0` (`Apache-2.0`)
- **Pro Sealed Hidden Lockbox Audit + Ed25519 Certificate:** `$699` – `$1,299`
- **Continuous CI Regression Gate:** `$1,499/mo`
- **Enterprise Underwriter Bake-Off & RLVR Gym License:** `$25,000/yr`
