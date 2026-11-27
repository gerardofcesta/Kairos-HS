# Kairos Financial HS — Quantitative Wealth & Personal ERP Architecture

[![Live WebApp](https://img.shields.io/badge/Live%20Platform-kairos.khuman.app-10b981)](https://kairos.khuman.app)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-K--HS%20%2F%2F%20Human%20System-0ea5e9)](https://github.com/gerardofcesta/K-Human-System)
[![Origin](https://img.shields.io/badge/Origin-Kairos%20v1%20Alpha%20Archive-64748b)](https://github.com/gerardofcesta/Kairos-Financial-OS)
[![Security](https://img.shields.io/badge/Vault-AES--256--GCM%20%2B%20Argon2id-16a34a)](docs/CRYPTOGRAPHIC_VAULT_AND_GDPR.md)

**Kairos Financial HS** is a multi-tenant quantitative personal ERP and capital-allocation workstation within the **[K-HS // Human System](https://khuman.app)** ecosystem. Originating years ago from the [KAIROS v1 Alpha prototype](https://github.com/gerardofcesta/Kairos-Financial-OS), it unifies **cashflow accounting, Italian fiscal/tax reserve modeling, multi-factor portfolio diagnostics, and lifecycle asset simulations** inside a hardened FastAPI + React 18 architecture.

> **Public Showcase & Instant Verification Assets (Zero Code Exposure):** **Kairos Financial HS** is an active commercial-track platform accessible in **open public beta** at [**`https://kairos.khuman.app`**](https://kairos.khuman.app). While production source code remains proprietary, recruiters, analysts, and institutional reviewers can evaluate the platform immediately through three open assets:
> 1. **1-Click Live Guest Sandbox (No Signup):** [**`https://kairos.khuman.app/?demo=1`**](https://kairos.khuman.app/?demo=1) — Loads an isolated UCITS ETF + Italian F24/INPS + Mortgage & Auto TCO portfolio in 2 seconds.
> 2. **Methodology Whitepaper (PDF):** [**`docs/papers/Kairos_Methodology_Whitepaper.pdf`**](docs/papers/Kairos_Methodology_Whitepaper.pdf) — Complete mathematical derivations (APT 4-factor decomposition, CAPM/SML, Monte Carlo sequence-of-returns, statutory F24/INPS accrual partitioning, and Newton-Raphson effective TAEG / Auto TCO opportunity cost).
> 3. **Sample Institutional Wealth & Risk Report (PDF):** [**`docs/papers/Kairos_Sample_Institutional_Wealth_Report.pdf`**](docs/papers/Kairos_Sample_Institutional_Wealth_Report.pdf) — Executive Private Wealth & Post-Tax Liquidity Fact Sheet generated on simulated client data.

---

## High-Level System Architecture

```mermaid
flowchart LR
    subgraph CLIENT["Adaptive Zero-Sourcemap Surfaces"]
        DESK["Desktop Workstation (>=1024px) — Quant Lab, Ledgers & Simulators"]
        MOB["Mobile Companion (<768px) — 4-Tab Synthesis, Patrimony & Quick Entry"]
    end

    subgraph CORE["Kairos Domain & Quantitative Core (FastAPI)"]
        AUTH["Multi-User Auth & GDPR Gate — Argon2id · Anti-CSRF · Art. 17/20"]
        INGEST["Universal Bank Importer — CSV/XLSX · SHA-256 Deduplication"]
        TAX["Fiscal & Liquidity Engine — Real Net Spendable (Net of F24/INPS)"]
        QUANT["Quantitative & Lifecycle Lab — SML/APT · FIRE 2.0 · TAN/TAEG · Auto TCO 2.0"]
    end

    subgraph VAULT["Storage & Cryptographic Layer"]
        DB[("SQLite WAL + Alembic Migrations")]
        ENC["Dual-Slot AES-256-GCM Vault — OS Keyring + 24-Word Argon2id Recovery"]
    end

    DESK --> AUTH
    MOB --> AUTH
    AUTH --> INGEST
    AUTH --> TAX
    AUTH --> QUANT
    INGEST --> DB
    TAX --> DB
    QUANT --> DB
    DB --- ENC
```

---

## Core Quantitative & Financial Engineering Subsystems

### 1. Real Net Spendable Liquidity (*Spendibili Reali Netto F24/INPS*)
Traditional personal finance trackers display raw checking-account balances, creating severe tax-cliff illusions for freelancers, sole proprietors (*Regime Forfettario / Ordinario*), and students/workers with mixed income streams.
- **Kairos Fiscal Engine:** Continuously partitions gross inflows into statutory tax and social-security reserves (**F24 / INPS calendar accruals**), committed fixed obligations, and **True Net Spendable Liquidity**:

$$\mathrm{Spendable}_{\mathrm{net}}(t) = \mathrm{LiquidCash}(t) - \sum_{k \in \mathrm{F24/INPS}} \mathrm{AccruedTax}_k(t) - \mathrm{CommittedBuffer}(t)$$

- **Subscription Vampire Detector:** Identifies recurring fixed drains, annualized compounding drag, and `< 100 ms` **"Can I Afford It?"** impulse/major-purchase sustainability checks.

### 2. Multi-Factor Portfolio Diagnostics (`SML`, `APT` & `FIRE 2.0`)
- **Security Market Line (SML) & Arbitrage Pricing Theory (APT):** Evaluates portfolio holdings against risk-free benchmarks and systematic factor sensitivities ($\beta_m$, inflation, duration, equity risk premia) to highlight uncompensated idiosyncratic risk ($\alpha < 0$ relative to factor exposure)—strictly framed under educational **MiFID/CONSOB Safe-Harbor** guardrails.
- **Compound Growth & FIRE 2.0 Stress Lab:** Models real inflation-adjusted withdrawal trajectories, dynamic glidepaths, and sequence-of-returns drawdowns rather than naive constant-return averages.

### 3. Debt-vs-Invest Race, TAN/TAEG Feasibility & Auto TCO 2.0
- **Mortgage & Debt Feasibility:** Computes exact French-amortization schedules, effective **TAEG** (incorporating origination, insurance, and periodic fees beyond nominal **TAN**), debt-service-to-income ratios for employees/households, and optimal extra-payment vs. market-compounding crossover curves.
- **Auto TCO 2.0 Engine:** Full total-cost-of-ownership comparison across **4 acquisition structures**—*Outright Cash Purchase*, *Standard/Maxi-Rata Balloon Financing*, *Financial Leasing*, and *Long-Term Rental (NLT)*—explicitly pricing depreciation curves, RCA vs. Kasko insurance regimes, maintenance, and the **compounded opportunity cost of immobilized upfront capital**!

### 4. Universal Offline Bank Importer (`SHA-256` Idempotent Deduplication)
- Parses heterogeneous Italian and European bank/broker exports (`CSV`, `XLSX`, `FatturaPA XML` hardened against XXE/fuzzing) across `UTF-8`, `UTF-8-BOM`, `CP1252`, and `ISO-8859-15` encodings.
- Computes a canonical transaction fingerprint:

$$h_{\mathrm{tx}} = \mathrm{SHA256}\big(\mathrm{AccountID} \,\|\, \mathrm{ISODate} \,\|\, \mathrm{SignedCents} \,\|\, \mathrm{NormalizedPayee} \,\|\, \mathrm{OrdinalSeq}\big)$$

  guaranteeing **100% idempotent re-imports** with zero duplicate ledger entries and deterministic local auto-categorization rules.

---

## Security, Privacy & Verification Metrics

- **Automated Verification Suite:** `174/174` backend unit, quantitative accuracy, and security tests passing; `100%` strict `IT/EN` i18n completeness; `0` High/Critical SAST/SCA findings.
- **Cryptographic Architecture:** `Argon2id` credential hashing, Dual-Slot `AES-256-GCM` local vault encryption with 24-word mnemonic recovery, `Ed25519` offline license verification, and zero-cloud `X25519` mobile snapshot synchronization.
- **GDPR Compliance by Design:** Native self-service **Art. 20 JSON/Archive Export** and **Art. 17 Cryptographic Account Erasure**.

---

## Institutional Papers & Technical Deep-Dives

* [`docs/papers/Kairos_Methodology_Whitepaper.pdf`](docs/papers/Kairos_Methodology_Whitepaper.pdf) — Quantitative & Fiscal Methodology Whitepaper (APT/SML, Monte Carlo Drawdown, F24/INPS Net Liquidity, Auto TCO 2.0)
* [`docs/papers/Kairos_Sample_Institutional_Wealth_Report.pdf`](docs/papers/Kairos_Sample_Institutional_Wealth_Report.pdf) — Sample Private Wealth & Fiscal Risk Fact Sheet (Simulated Advisory Client)
* [`docs/QUANTITATIVE_ENGINES.md`](docs/QUANTITATIVE_ENGINES.md) — Mathematical formulations for SML/APT, Auto TCO 2.0 opportunity cost, TAN/TAEG, and FIRE 2.0
* [`docs/CRYPTOGRAPHIC_VAULT_AND_GDPR.md`](docs/CRYPTOGRAPHIC_VAULT_AND_GDPR.md) — Dual-Slot `AES-256-GCM` key hierarchy, `Argon2id` parameters, fuzzing defenses, and GDPR lifecycle
* **1-Click Guest Sandbox:** [**`https://kairos.khuman.app/?demo=1`**](https://kairos.khuman.app/?demo=1) · **Dedicated Landing:** [**`https://khuman.app/en/kairos`**](https://khuman.app/en/kairos)
