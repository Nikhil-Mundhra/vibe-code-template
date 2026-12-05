---
name: pqc-security-guardrails
description: >-
  Post-Quantum Cryptography (PQC) and cryptographic hygiene guardrails for greenfield software.
  Covers tiered applicability (Federal/Defense, High-Priority Regulated, and Everyday Software),
  NIST FIPS 203/204/205 algorithms (ML-KEM-768, ML-DSA-65, SLH-DSA), crypto-agility wrappers,
  dynamic key/signature sizing, CycloneDX CBOM tracking, SAST/linter rules, CI/CD gates, and
  automated payload/handshake tests. Trigger when initializing security-sensitive projects,
  designing authentication/encryption/PKI flows, or auditing cryptographic implementations.
---

# Post-Quantum Cryptography (PQC) & Security Guardrails

When building greenfield software that must be quantum-resistant, crypto-agile, and self-enforcing by default, follow these rules strictly on every file, configuration, pipeline, and dependency you generate.

---

## 0. Tiered Applicability: Choose the Right Strictness Level

How strictly you should apply these guardrails depends on what you are building. Classify the project first before scaffolding heavy enforcement pipelines:

| Tier | Who It Applies To | Why It Matters |
| :--- | :--- | :--- |
| **Strictly Required (Now / Near-Term)** | Government agencies, defense contractors, critical infrastructure, and B2B vendors selling software to them. | US federal mandates (like NSA's CNSA 2.0 and NIST IR 8547) already require PQC preference for software signing and cloud services, with hard federal deadlines between 2030 and 2035. CISA also directs agencies to procure only PQC-capable products where available. |
| **High-Priority Best Practice** | Fintech, healthcare, legal tech, encrypted messaging, VPNs, identity/PKI platforms, and IoT/firmware with 10+ year lifespans. | Sector guidance (like HIPAA or financial regulators) is still mostly advisory, but these systems face real "harvest now, decrypt later" risk for data that must stay secret for decades, or they are too hard to patch later. |
| **Overkill (Use a Lighter Version)** | Standard SaaS, consumer apps, e-commerce, internal tools, and early-stage MVPs. | Most encryption in transit (TLS) is handled automatically by your cloud provider, CDN, or load balancer (like Cloudflare or AWS). Forcing ML-DSA into standard OAuth/JWT flows today will break compatibility with many third-party auth providers and SDKs. |

### What to Keep vs. Drop for Everyday Software (Tier 3)

If you are building a normal web or mobile application rather than a defense or high-security product, you do not need the heavy CBOM scanners, custom PQC handshake tests, or a hard ban on classical JWTs (`ES256`/`EdDSA`).

Instead, apply these **three universal guardrails** on every new project:
- **Crypto-agility:** Keep all cryptographic calls behind a single internal wrapper so you can swap algorithms later without rewriting business logic.
- **Standard hygiene:** Ban broken algorithms (`MD5`, `SHA-1`, `3DES`, custom crypto) and default to `AES-256-GCM` and `SHA-256`/`SHA-384`.
- **Room for larger keys:** Avoid tight `VARCHAR(255)` database limits on columns that store keys, tokens, or certificates, so upgrading to PQC later does not require a painful schema migration.

For **Tier 1 (Strictly Required)** and **Tier 2 (High-Priority Best Practice)** projects, enforce all six sections below.

---

## 1. Approved Cryptographic Algorithms

- **Key Exchange / Encapsulation (KEM):** Use **ML-KEM-768** (NIST FIPS 203). For TLS and network transport, prefer a **hybrid scheme** combining classical and post-quantum (e.g., `X25519MLKEM768`) for interoperability and defense-in-depth.
- **Digital Signatures:** Use **ML-DSA-65** (NIST FIPS 204) for general signing, certificates, and tokens. Use **SLH-DSA** (NIST FIPS 205) only when a stateless hash-based fallback is needed (e.g., long-lived root keys or firmware signing).
- **Symmetric Encryption:** Use **AES-256-GCM** or **ChaCha20-Poly1305**. Do not use 128-bit symmetric keys for long-lived sensitive data.
- **Hashing & KDFs:** Use **SHA-384**, **SHA-512**, or **SHA3-256**, and **HKDF** or **Argon2id** (for passwords).
- **Strictly Banned for New Code:** Do NOT generate standalone RSA, Diffie-Hellman (DH), DSA, ECDSA, ECDH, SHA-1, MD5, or 3DES. If a third-party external API strictly requires classical crypto, isolate it inside a dedicated `/crypto/legacy/` adapter directory and add a `// LEGACY-CRYPTO-EXCEPTION: <reason>` comment.

---

## 2. Crypto-Agility Requirements

- **No Hardcoded Primitives:** Never hardcode algorithm names, cipher suites, or key lengths directly inside business logic. Route all cryptographic operations through a single internal `crypto` wrapper/interface configured via environment variables or a central config file.
- **Dynamic Sizing for Keys and Signatures:** PQC keys, ciphertexts, and signatures are significantly larger than ECC/RSA (often 1 KB to 5+ KB). Never hardcode small fixed-length buffers, `VARCHAR(255)` database columns, or tight HTTP/JWT header size limits for keys, tokens, or certificates. Use `TEXT`/`BLOB` types and verify payload limits.

---

## 3. Library & Implementation Hygiene

- **Never Roll Custom Crypto:** Never implement lattice math, polynomial arithmetic, or custom key-wrapping logic from scratch.
- **Use Vetted Libraries Only:** Only import standard, actively maintained libraries with finalized FIPS 203/204/205 support (e.g., OpenSSL 3.5+, BoringSSL, Go standard library `crypto/mlkem`, Rust `RustCrypto` PQC crates, or `liboqs` bindings).
- **No Draft Versions:** Ensure library calls target finalized NIST standards (`ML-KEM`, `ML-DSA`, `SLH-DSA`), not deprecated draft names (`Kyber`, `Dilithium`, `SPHINCS+`).

---

## 4. Cryptographic Visibility (CBOM)

- Maintain a **Cryptography Bill of Materials (CBOM)** (`cbom.json` in CycloneDX format) at the repository root documenting every cryptographic algorithm, key size, library version, and file location used in the project.

---

## 5. Mandatory Enforcement Layer (Build & Maintain)

Do not rely on code review alone to enforce these rules. When initializing a Tier 1 or Tier 2 repository, or adding cryptographic features, you MUST build and configure the following automated guardrails:

- **Static Analysis (SAST) & Linter Gates:**
  - Create custom Semgrep rules (in `.semgrep/pqc-rules.yml`) and/or language-specific linter rules (ESLint, Ruff, golangci-lint) that fail the build if banned primitives (`RSA`, `RS256`, `ES256`, `ECDSA`, `MD5`, `SHA-1`, draft names like `Kyber`/`Dilithium`) appear anywhere outside `/crypto/legacy/`.
  - Add a pre-commit hook configuration (`.pre-commit-config.yaml`) that runs these static checks locally before code is committed.
- **CI/CD Pipeline Enforcement:**
  - Configure a CI workflow (e.g., `.github/workflows/pqc-security.yml`) that runs on every pull request and blocks merging if:
    1. Any PQC SAST/linter rule fails.
    2. An automated CBOM scan detects unapproved or quantum-vulnerable cryptographic dependencies not explicitly allowlisted.
    3. The `cbom.json` file is out of sync with the codebase's cryptographic imports.
- **Automated Integration & Payload Tests:**
  - Write unit tests for the internal `crypto` wrapper verifying that configured algorithms can be swapped via config without changing business logic (crypto-agility test).
  - Write integration tests verifying that TLS/network endpoints negotiate hybrid PQC key exchange (e.g., `X25519MLKEM768`) and that larger PQC certificates, tokens, and signatures (2 KB to 8 KB+) pass through API gateways, proxies, and database schemas without truncation or header-size errors.

---

## 6. Definition of Done

### For Tier 1 & Tier 2 (Full PQC Enforcement)
A feature or initial project scaffold is NOT complete until:
1. All cryptographic operations route through the central `crypto` wrapper.
2. The SAST/linter rules, CI workflow, and PQC payload tests are committed and passing.
3. `cbom.json` is updated and validated.

### For Tier 3 (Everyday Software Baseline)
A feature or initial project scaffold is NOT complete until:
1. All cryptographic operations route through a central `crypto` wrapper.
2. No broken primitives (`MD5`, `SHA-1`, `3DES`, custom crypto) are present; symmetric/hashing defaults use `AES-256-GCM` and `SHA-256`/`SHA-384`.
3. Database columns and payload limits for keys, tokens, and certificates use unconstrained `TEXT`/`BLOB` types rather than tight fixed limits such as `VARCHAR(255)`.
