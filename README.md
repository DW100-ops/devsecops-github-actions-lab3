# DevSecOps CI/CD Pipeline with GitHub Actions

**Author:** DW100-ops  
**Course:** DevSecOps + AI Security Automation (Day 3 – Lab 3)  
**Platform:** GitHub Actions  

---

## Overview

This repository demonstrates an end-to-end, production-grade **DevSecOps CI/CD pipeline** built with GitHub Actions. Every push and Pull Request triggers automated Python matrix unit testing, multi-layer security scanning, Software Bill of Materials (SBOM) generation, cryptographic artifact attestation, and a gated production deployment workflow requiring manual reviewer approval.

---

## Pipeline Architecture

```text
Push / Pull Request
 ├── Python Matrix Unit Tests (3.11 & 3.12) ──► Docker Build + Trivy Scan + SARIF + SBOM + Sigstore Attestation ──┐
 ├── Gitleaks (Full Git History Secret Scan) ────────────────────────────────────────────────────────────────────┤
 ├── Semgrep (SAST Static Code Analysis) ─────────────────────────────────────────────────────────────────────────┼──► Manual Production Approval ──► Deploy
 ├── pip-audit (SCA Dependency Vulnerability Scan) ───────────────────────────────────────────────────────────────┤
 ├── Checkov (Terraform IaC Policy Scan) ─────────────────────────────────────────────────────────────────────────┤
 └── GitHub Encrypted Secrets Handling Verification ──────────────────────────────────────────────────────────────┘
```

---

## Security & Supply-Chain Controls Implemented

| Layer | Tool / Feature | Purpose |
| :--- | :--- | :--- |
| **Secrets Detection** | **Gitleaks** | Scans full Git commit history (`fetch-depth: 0`) for leaked API keys, tokens, and credentials. |
| **SAST** | **Semgrep** | Performs static application security testing (`p/python`) to catch insecure coding patterns. |
| **SCA** | **pip-audit & Dependabot** | Audits `requirements.txt` against CVE databases and automates weekly dependency/action updates. |
| **IaC Security** | **Checkov** | Validates Terraform configurations (`infra/main.tf`) for encryption, versioning, and public access blocks. |
| **Container Security** | **Trivy & Alpine Base** | Builds a non-root `python:3.12-alpine` image, scans for `HIGH`/`CRITICAL` CVEs, and uploads SARIF reports. |
| **Supply Chain Integrity** | **CycloneDX & Sigstore** | Generates `sbom.cdx.json` and cryptographically signs/attests the container artifact (`actions/attest`). |
| **Governance & Access** | **SHA Pinning & Branch Rules** | Pins third-party actions to verified commit SHAs, enforces PR status checks, and gates `production` deployment. |

---

## Repository Structure

```text
devsecops-github-actions-lab3/
├── .github/
│   ├── dependabot.yml                  # Automated weekly dependency & action updates
│   └── workflows/
│       ├── first-workflow.yml          # Introductory CI trigger example
│       ├── events-demo.yml             # Push, PR, manual dispatch, and cron trigger demo
│       └── secure-pipeline.yml         # Complete 9-job DevSecOps security & deployment pipeline
├── infra/
│   └── main.tf                         # AWS S3 Terraform configuration for Checkov IaC scanning
├── tests/
│   └── test_app.py                     # Automated pytest unit tests (/, /health, /version)
├── app.py                              # Hardened Flask REST API
├── Dockerfile                          # Non-root Alpine container definition
├── requirements.txt                    # Pinned Python dependencies
└── README.md                           # Project documentation
```

---

## API Endpoints

- `GET /` — Returns application status metadata (`200 OK`)
- `GET /health` — Container health check endpoint (`{"status": "healthy"}`)
- `GET /version` — Returns current API version (`{"version": "1.0.0"}`)
