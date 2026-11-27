# StackVEX

**Lightweight, open-source SBOM, CVE correlation, and automated OpenVEX verification engine** for self-hosted Docker / Docker Swarm stacks and small-to-medium enterprises (SMEs) preparing for **EU Cyber Resilience Act (CRA)** and **NIS2** compliance.

> **Project Status:** Specification & Pre-alpha — proposed for the NLnet CodeSupply Fund.

---

## Why StackVEX?

Small software teams and self-hosted SMEs operating polyglot stacks (Java/Maven, Node/npm, Flutter/Dart, NGINX, Alpine/Debian base images) struggle with two major gaps:
1. **Heavy enterprise platforms** (such as full-scale SBOM servers) require dedicated databases and high operational overhead unsuitable for 1–10 person teams.
2. **Standalone image scanners** report hundreds of raw CVEs without verifying whether a live service is actually exposed or whether a runtime/configuration mitigation (e.g., NGINX directive hardening, JVM diagnostic flags, or network isolation) is already active.

**StackVEX** bridges this gap by combining polyglot **CycloneDX / SPDX SBOM** aggregation with automated **OSV/NVD CVE correlation** and **verified OpenVEX** generation in a single lightweight CLI and self-hosted daemon.

---

## High-Level Architecture

```text
+-----------------------------------------------------------------------+
|  Inputs: Source Repos (Maven/npm/pub) + Dockerfiles + Live Swarm API  |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|               StackVEX Core Engine (CLI / Single Container)           |
|  1. PURL Normalization & Unified SBOM (CycloneDX 1.6 / SPDX 2.3+)     |
|  2. Live Container vs. Image Drift Detection                          |
|  3. OSV.dev / NVD / KEV Vulnerability Correlation                     |
|  4. Runtime & Config Mitigation Verifier (JVM flags, NGINX, ENV)      |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|  Outputs:                                                             |
|  - Signed/Timestamped OpenVEX Statements (not_affected / fixed)       |
|  - SPDX License Compliance Report                                     |
|  - EU CRA Technical Documentation Bundle + CI/CD & Webhook Alerts     |
+-----------------------------------------------------------------------+
```

---

## Open Standards Supported

- **SBOM:** CycloneDX 1.6, SPDX 2.3 / 3.0
- **Component Identification:** Package URL (`PURL`)
- **Vulnerability Exchange:** `OpenVEX`
- **Vulnerability Data Feeds:** `OSV.dev`, NVD, CISA KEV
- **Zero Proprietary Lock-in:** Runs fully offline / self-hosted with local SQLite/JSON storage

---

## Planned Repository Structure

```text
stackvex/
├── spec/            # PURL normalization rules & OpenVEX mitigation policy YAML schema
├── cli/             # Polyglot SBOM aggregator, drift detector & OpenVEX generator
├── daemon/          # Lightweight single-container scheduled scanner & webhook alerter
├── ci-templates/    # Ready-to-use GitLab CI and GitHub Actions workflows
└── examples/        # Sample Docker Compose / Swarm stack & CRA export bundle
```

---

## Roadmap

1. **Milestone 1:** Data model, PURL normalization specification, and OpenVEX runtime-mitigation YAML policy schema
2. **Milestone 2:** Polyglot SBOM aggregator and live Docker Compose / Swarm stack scanner CLI
3. **Milestone 3:** OSV/NVD CVE correlation engine, runtime mitigation verifier, and automated OpenVEX + SPDX license reporting
4. **Milestone 4:** Lightweight self-hosted daemon, GitLab CI / GitHub Actions templates, and alerting webhooks
5. **Milestone 5:** EU CRA compliance export bundle, independent security/SBOM review, and `v1.0.0` release

---

## License

Licensed under the [Apache License 2.0](LICENSE).
