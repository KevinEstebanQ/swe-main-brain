---
title: Web Security & DevSecOps
type: topic
tags: [security, devsecops, owasp, web-attacks, nmap, openssl]
sources: [devsecops-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Web Security & DevSecOps

**DevSecOps** — integrating security across the SDLC: design → integration → testing → deployment → delivery. Security is not a phase; it's continuous.

See [[concepts/web-security-attacks]], [[topics/sdlc]], [[entities/kubernetes]] (Secrets).

---

## Attack Surface Overview

| Attack | Description |
|--------|-------------|
| **XSS** | Inject scripts into pages seen by other users |
| **SQL Injection** | Manipulate DB queries via user input |
| **SSRF** | Server makes requests to attacker-controlled internal targets |
| **CORS misconfiguration** | Allow unauthorized cross-origin requests |
| **Broken Access Control** | Access resources outside intended permissions |
| **Credential Stuffing** | Automated login attempts with leaked credentials |

See [[concepts/web-security-attacks]] for detail on XSS, SQLi.

---

## OWASP

Open Web Application Security Project. Publishes the **OWASP Top 10** — consensus list of most critical web app vulnerabilities. Used globally as a baseline security check.

---

## Testing Types

| Type | When | What |
|------|------|------|
| SAST | Static (pre-run) | Source code analysis for vulnerability patterns |
| DAST | Dynamic (running) | Tests app from outside via frontend |
| IAST | During testing | Instrumented — self-tests during test execution |
| RASP | Production | Runtime protection, monitors while running |
| SCA | Any | Scans open-source dependencies for known CVEs |

**Tools:** Snyk (SCA + code), Nmap (network discovery), ZAP (OWASP — web app scanner), Burp Suite (web app scanner), Coverity, CodeSonar (static analysis), OWASP Dependency-Check/Track.

---

## Cryptography Basics

| Term | Meaning |
|------|---------|
| Symmetric encryption | Same key encrypts and decrypts |
| Asymmetric encryption | Public key encrypts, private key decrypts |
| Hash | One-way fixed-size output; used for integrity |
| TLS/SSL | Encrypted transport layer for HTTP → HTTPS |
| JWT | JSON Web Token — signed (and optionally encrypted) auth token |

**Principle of Least Privilege (PoLP):** Users/services get only the minimum permissions needed.

---

## Secret Management

- Never hardcode secrets in source code
- Use environment variables (Factor III of [[concepts/twelve-factor-app]])
- Kubernetes Secrets for containerized workloads (base64 only — not encrypted at rest by default)
- HashiCorp Vault for production secret management
- `pass` (GNU Password Manager) for local secrets

---

## CI/CD Security Integration

- Code scanners in pipeline (Snyk, Coverity)
- Container scanning before push to registry
- Dependency-Check on every build
- Branch protection rules — require reviewed PRs
- Sign commits (GPG)

---

## SSRF — Server-Side Request Forgery

Server makes requests to attacker-controlled internal targets, abusing trust between internal systems. Allows scanning internal ports, accessing restricted resources, remote code execution.

**Types:**
- **Blind** — URL sent, no data returned to attacker
- **Semi-blind** — response contains limited metadata useful for further probing
- **Non-blind** — full data from any URI is returned to attacker

**Prevention:** Sanitize and validate input data; disallow HTTP redirects; whitelist allowed outbound destinations.

---

## Nmap — Network Scanner

Used in penetration testing for network discovery and security auditing.

| Scan Type | Flag | Description |
|-----------|------|-------------|
| TCP Connect | `-sT` | Full TCP connection to each port |
| SYN Stealth | `-sS` | Half-open; sends SYN, analyzes response |
| UDP | `-sU` | Sends UDP packets to identify open services |
| ACK | `-sA` | Determines firewall configurations |
| Version Detection | `-sV` | Identifies service versions on open ports |
| OS Detection | `-O` | Attempts to identify target OS |
| Script Scan | `-sC` | Runs predefined NSE scripts |
| Ping Scan | `-PE` | ICMP Echo Request availability check |
| Traceroute | `--traceroute` | Traces packet path |
| TCP Null | `-sN` | No TCP flags — observes responses |
| TCP FIN | `-sF` | FIN flag only |
| TCP Xmas | `-sX` | Multiple TCP flags set |

---

## SNYK — SCA & SAST Tool

Developer-centric security platform. Scans open-source dependencies and container images for CVEs. Integrates into the dev cycle for early detection. Continuous monitoring alerts on newly discovered vulnerabilities.

---

## OpenSSL — CLI Commands

```bash
# Encrypt a file (AES-256-CBC)
openssl aes-256-cbc -a -pbkdf2 -in secrets.txt -out secrets.txt.enc

# Decrypt
openssl aes-256-cbc -d -a -pbkdf2 -in secrets.txt.enc -out secrets.txt

# Increase decryption cost (more iterations = slower brute force)
openssl aes-256-cbc -a -pbkdf2 -iter 2500 -in secrets.txt -out secrets_2500.txt.enc
```

Flags: `-a` = base64 encoding, `-pbkdf2` = use PBKDF2 key derivation, `-iter N` = KDF iteration count.

---

## `pass` — Local Secret Manager

GNU password manager. Encrypts secrets with GPG.

```bash
sudo apt install -y pass

gpg --full-generate-key                                    # generate GPG key pair
gpg --list-secret-keys --keyid-format LONG | grep sec      # get key ID

pass init <gpg-key-id>         # initialize store

pass insert IBM_CLOUD_API_KEY  # create secret (prompts for value)
pass show IBM_CLOUD_API_KEY    # retrieve (requires GPG passphrase)
```

> [!note] `pass` is suitable for local development secrets. For team/production use, prefer HashiCorp Vault or cloud provider secret managers.

---

> [!gap] No hands-on notes on: implementing JWT auth, OAuth2 flows, TLS certificate management, penetration testing methodology, or security headers (HSTS, CSP, X-Frame-Options). High-priority gaps for backend engineering work.
