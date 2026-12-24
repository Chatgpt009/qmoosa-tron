# TRON — QMoosa PQC Project Collection (`qmoosa-tron`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **TRON** (`tron`)
- **Ecosystem / VM:** TVM/EVM L1 · `TVM`
- **Primary Wallets:** TronLink
- **PQC Migration Note:** ECDSA secp256k1 migration tracked in inventory
- **Total Unique Projects in this Repo:** **2,500** (scientist: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-tron/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **TRON**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 33 | `GAU` | Gauss Prime | `scientist` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 73 | `ARY` | Aryabhata Prime | `scientist` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 113 | `VON` | Von-Neumann Prime | `scientist` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 153 | `CHA` | Chandrasekhar Prime | `scientist` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 193 | `TURI` | Turing Alpha | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 233 | `HEIS` | Heisenberg Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 273 | `BNQE` | Darwin Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 313 | `IRFC` | Bernoulli Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 353 | `PUUA` | Noether Beta | `scientist` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 393 | `WYIY` | Tesla Beta | `scientist` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 433 | `EBXW` | Hypatia Beta | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 473 | `LFMU` | Hilbert Beta | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 513 | `SJBS` | Franklin Beta | `scientist` | `B36/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 553 | `ZMQQ` | Maxwell Gamma | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 593 | `GQFO` | Al-Khwarizmi Gamma | `scientist` | `B36/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
