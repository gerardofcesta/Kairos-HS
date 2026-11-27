# Cryptographic Vault, Parser Hardening & GDPR Architecture — Kairos Financial HS

## 1. Dual-Slot `AES-256-GCM` Vault Key Hierarchy

To protect sensitive wealth records in standalone/vault deployments without risking permanent data loss if an OS user profile fails, Kairos implements a **Dual-Slot Key Wrapping** architecture inspired by LUKS:

```mermaid
flowchart TB
    DEK["256-bit Master Data Encryption Key (DEK)\n(CSPRNG generated, never stored in plaintext)"]

    subgraph SLOT1["Slot A — Seamless Daily Unlock"]
        OSK["OS Native Keyring / Credential Store"]
        WRAP1["AES-256-GCM Wrapped DEK (Slot A)"]
    end

    subgraph SLOT2["Slot B — Emergency Offline Recovery"]
        MNEM["24-Word Recovery Key (User Printed / Offline)"]
        KDF["Argon2id KDF (Memory-Hard, Unique Salt)"]
        WRAP2["AES-256-GCM Wrapped DEK (Slot B)"]
    end

    DB[("Encrypted Financial Vault (.kairos.enc / SQLite)")]

    OSK --> WRAP1 --> DEK
    MNEM --> KDF --> WRAP2 --> DEK
    DEK -->|"Authenticated Encryption (96-bit Nonce + 128-bit Tag)"| DB
```

* Either **Slot A** (daily OS unlock) or **Slot B** (24-word recovery phrase processed through memory-hard `Argon2id`) can independently unwrap the 256-bit `DEK`, enabling verified zero-server disaster recovery.

---

## 2. Adversarial Input Fuzzing & Parser Containment

Financial importers routinely process untrusted external files (`CSV`, `XLSX`, `FatturaPA XML`). Kairos hardens ingestion against common parser exploits:

- **XML (`FatturaPA`) Anti-XXE & Billion-Laughs:** External DTD resolution, network entity fetching, and recursive entity expansion are unconditionally disabled (`defusedxml` / strict parser bounds).
- **Spreadsheet Formula Injection Neutralization:** Cells starting with `=`, `+`, `-`, `@`, `\t`, or `\r` are neutralized on export/display so malicious bank descriptions cannot trigger CSV/Excel macro execution.
- **Strict Resource & Row Caps:** Enforces maximum archive decompression ratios (anti-zip-bomb on `.xlsx`) and bounded streaming chunk readers.

---

## 3. Native GDPR Art. 17 & Art. 20 Lifecycle

- **Right to Data Portability (`GET /api/auth/export-gdpr`):** Generates a structured, machine-readable archive containing solely the authenticated user's records across ledgers, assets, liabilities, tax schedules, and mastery progress.
- **Right to Erasure (`DELETE /api/auth/account`):** Requires active credential confirmation, cascades deletion across all relational user tables inside an atomic transaction, revokes active session tokens immediately, and records only a non-PII anonymized audit event.
