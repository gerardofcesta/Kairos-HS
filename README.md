# Kairos Financial HS — Quantitative Wealth & Personal ERP Architecture

[![Live WebApp](https://img.shields.io/badge/Live%20Platform-kairos.khuman.app-10b981)](https://kairos.khuman.app)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-K--HS%20%2F%2F%20Human%20System-0ea5e9)](https://github.com/gerardofrancescocesta-bot/K-Human-System)
[![Origin](https://img.shields.io/badge/Origin-Kairos%20v1%20Alpha%20Archive-64748b)](https://github.com/gerardofrancescocesta-bot/Kairos-Financial-OS)
[![Security](https://img.shields.io/badge/Vault-AES--256--GCM%20%2B%20Argon2id-16a34a)](docs/CRYPTOGRAPHIC_VAULT_AND_GDPR.md)

**Kairos Financial HS** is a multi-tenant quantitative personal ERP and capital-allocation workstation within the **[K-HS // Human System](https://khuman.app)** ecosystem. Originating years ago from the [KAIROS v1 Alpha prototype](https://github.com/gerardofrancescocesta-bot/Kairos-Financial-OS), it unifies **cashflow accounting, Italian fiscal/tax reserve modeling, multi-factor portfolio diagnostics, and lifecycle asset simulations** inside a hardened FastAPI + React 18 architecture.

> **Public Showcase Scope:** **Kairos Financial HS** is currently accessible in **open public beta** at [**`https://kairos.khuman.app`**](https://kairos.khuman.app) ahead of commercial licensing. Application source code is proprietary; this repository provides **in-depth engineering documentation of its quantitative models, deterministic ingestion pipelines, and cryptographic security controls**.

---

## High-Level System Architecture

```mermaid
flowchart LR
    subgraph CLIENT["Adaptive Zero-Sourcemap Surfaces"]
        DESK["Desktop Analytical Workstation (>=1024px)\nFull Quant Lab, Multi-Column Ledgers & Simulators"]
        MOB["Mobile Companion (<768px)\n4-Tab Synthesis, Patrimony Cards & Quick Entry"]
    end

    subgraph CORE["Kairos Domain & Quantitative Core (FastAPI)"]
        AUTH["Multi-User Auth & GDPR Gate\nArgon2id · Anti-CSRF · Invite Engine · Art. 17/20"]
        INGEST["Universal Bank Importer\nMulti-Encoding CSV/XLSX · SHA-256 tx_hash Dedup"]
        TAX["Fiscal & Liquidity Engine\nReal Net Spendable (Net of F24/INPS) · Vampire Subscriptions"]
        QUANT["Quantitative & Lifecycle Lab\nSML/APT · FIRE 2.0 · TAN/TAEG Mortgage · Auto TCO 2.0"]
    end

    subgraph VAULT["Storage & Cryptographic Layer"]
        DB[("SQLite WAL + Alembic Migrations")]
        ENC["Dual-Slot AES-256-GCM Vault\n(OS Keyring + 24-Word Argon2id Recovery)"]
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
  $$\text{Spendable}_{\text{net}}(t) = \text{LiquidCash}(t) - \sum_{k \in \text{F24/INPS}} \text{AccruedTax}_k(t) - \text{CommittedBuffer}(t)$$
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
  $$\text{tx\_hash} = \operatorname{SHA-256}\!\big(\text{AccountID} \,\|\, \text{ISO\_Date} \,\|\, \text{SignedCents} \,\|\, \text{NormalizedPayee} \,\|\, \text{OrdinalSeq}\big)$$
  guaranteeing **100% idempotent re-imports** with zero duplicate ledger entries and deterministic local auto-categorization rules.

---

## Security, Privacy & Verification Metrics

- **Automated Verification Suite:** `174/174` backend unit, quantitative accuracy, and security tests passing; `100%` strict `IT/EN` i18n completeness; `0` High/Critical SAST/SCA findings.
- **Cryptographic Architecture:** `Argon2id` credential hashing, Dual-Slot `AES-256-GCM` local vault encryption with 24-word mnemonic recovery, `Ed25519` offline license verification, and zero-cloud `X25519` mobile snapshot synchronization.
- **GDPR Compliance by Design:** Native self-service **Art. 20 JSON/Archive Export** and **Art. 17 Cryptographic Account Erasure**.

---

## Technical Deep-Dives

* [`docs/QUANTITATIVE_ENGINES.md`](docs/QUANTITATIVE_ENGINES.md) — Mathematical formulations for SML/APT, Auto TCO 2.0 opportunity cost, TAN/TAEG, and FIRE 2.0
* [`docs/CRYPTOGRAPHIC_VAULT_AND_GDPR.md`](docs/CRYPTOGRAPHIC_VAULT_AND_GDPR.md) — Dual-Slot `AES-256-GCM` key hierarchy, `Argon2id` parameters, fuzzing defenses, and GDPR lifecycle
* **Live Platform:** [**`https://kairos.khuman.app`**](https://kairos.khuman.app) · **Ecosystem:** [**`https://khuman.app`**](https://khuman.app)
