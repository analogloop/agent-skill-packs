# Security canon: fetch, don't recall

Security guidance moves. Model recall of a Top 10, ASVS chapter, or authentication rule is frequently a revision behind, and categories merge or shift between releases. **Verify the pinned primary source before citing a category or control**—and if offline, mark the external citation **unverified** rather than guessing.

Cite the specific item (for example `A03:2025`, `ASI01`, `CWE-639`), never "OWASP says". For live vulnerability/malware lookups, triage thresholds, and CLI scanners, see `references/databases-and-tools.md`.

---

## OWASP primary lists and verification standards

| Source | Settles | URL |
|---|---|---|
| **OWASP Top 10:2025 (Web)** | Current web risk categories (adds `A03:2025 Software Supply Chain Failures` & `A10:2025 Mishandling of Exceptional Conditions`; merges SSRF into `A01:2025 Broken Access Control`) | https://top10.owasp.org/2025/ |
| **OWASP API Security Top 10 (2023)** | API-specific risks (`API1` BOLA, `API3` BOPLA, `API5` BFLA, `API6` Sensitive Business Flows) | https://api-security.owasp.org/editions/2023/en/0x11-t10/ |
| **OWASP ASVS 5.0** | Outcome-focused web & service verification requirements (17 chapters, L1–L3; includes OAuth/OIDC, JWTs, frontend, PQC) | https://asvs.owasp.org/ |
| **OWASP Top 10 for LLM Applications (2025)** | `LLM01:2025` Prompt Injection through `LLM10:2025` Unbounded Consumption | https://genai.owasp.org/llm-top-10/ |
| **OWASP Top 10 for Agentic Applications (2026)** | `ASI01` Agent Goal Hijack, `ASI02` Tool Misuse, `ASI03` Identity/Privilege Abuse, `ASI04` Agentic Supply Chain (MCP/tools), `ASI05` Unexpected RCE, `ASI06`–`ASI10` | https://genai.owasp.org/top-10-for-agentic-applications-2026/ |
| **OWASP Top 10 CI/CD Security Risks** | Poisoned Pipeline Execution (PPE), Insufficient Flow Control, Dependency Chain Abuse, PBAC | https://owasp.org/projects/top-10-cicd-security-risks |
| **OWASP Non-Human Identities Top 10 (2025)** | Service accounts, API keys, workload tokens, overprivileged & long-lived NHI (`NHI1`–`NHI10`) | https://owasp.org/projects/non-human-identities-top-10 |
| **OWASP Mobile Top 10** | Mobile client risk categories | https://owasp.org/projects/mobile-top-10 |
| **OWASP MASVS / MASTG** | Mobile verification requirements and testing procedures | https://mas.owasp.org/MASVS/ <br> https://mas.owasp.org/MASTG/ |

---

## NIST, CISA, MITRE, SLSA, and primary research

| Source | Settles | URL |
|---|---|---|
| **NIST SP 800-218 (SSDF v1.1)** | Secure software development lifecycle practices | https://csrc.nist.gov/pubs/sp/800/218/final |
| **NIST SP 800-218A** | Secure development practices for Generative AI and dual-use foundation models | https://csrc.nist.gov/pubs/sp/800/218/a/final |
| **NIST SP 800-63B-4** | Digital identity guidelines: authentication, phishing-resistant MFA, session management | https://csrc.nist.gov/pubs/sp/800/63/b/4/final |
| **CISA KEV Catalog** | Confirmed actively exploited vulnerabilities and ransomware linkage | https://www.cisa.gov/known-exploited-vulnerabilities-catalog |
| **CISA SSVC** | Stakeholder-Specific Vulnerability Categorization decision tree (`Track`, `Track*`, `Attend`, `Act`) | https://www.cisa.gov/resources-tools/resources/stakeholder-specific-vulnerability-categorization-ssvc |
| **FIRST EPSS** | 30-day exploitation probability scoring model and API docs | https://www.first.org/epss/ |
| **SLSA v1.2 Specification** | Build and Source track supply-chain integrity and provenance requirements | https://slsa.dev/spec/v1.2/ |
| **MITRE CWE Top 25 & REST API WG** | Exact weakness IDs (`CWE-xxx`) and machine-readable schema | https://cwe.mitre.org/top25/ <br> https://github.com/CWE-CAPEC/REST-API-wg |
| **MITRE ATLAS** | Adversarial Threat Landscape for AI Systems (tactics, techniques, case studies) | https://github.com/mitre-atlas/atlas-data |
| **MITRE ATT&CK STIX Data** | Structured adversary tactics & techniques (Enterprise, Mobile, ICS) | https://github.com/mitre-attack/attack-stix-data |
| **PortSwigger: Smashing the State Machine** | HTTP/2 single-packet race conditions and state-machine attacks (James Kettle) | https://portswigger.net/research/smashing-the-state-machine |

---

## OWASP Cheat Sheet Series (pinned controls)

Index: https://cheatsheetseries.owasp.org/index.html

- **Authentication & Sessions:** [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OAuth 2.0](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html)
- **Authorization:** [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- **Injection & Parsing:** [SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [Query Parameterization](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) · [Input Validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) · [Deserialization](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
- **Web & Transport:** [CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) · [XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Scripting_Prevention_Cheat_Sheet.html) · [Content Security Policy](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) · [SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) · [File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- **Secrets, Crypto, Logging & Errors:** [Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) · [TLS](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html) · [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) · [Error Handling](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

---

## How to use this file

1. **Before naming a category**, verify the current edition above. Category numbers shift between revisions (`A03:2025` is Software Supply Chain, not Injection).
2. **Before recommending a control**, verify the pinned cheat sheet or NIST/ASVS section. Password hashing, OAuth PKCE, CSRF SameSite, and token binding guidance all evolved in recent revisions.
3. **Before calling a dependency vulnerable**, follow `references/databases-and-tools.md` (OSV + `MAL-*`, CISA KEV, FIRST EPSS, and call-path reachability). "This package has had CVEs" is not a finding; "version 4.2.1 pinned in `package-lock.json` hits reachable `CVE-xxxx` on CISA KEV" is.
4. **Prefer the consuming repo's local playbooks** where they exist. This canon is stack-agnostic; a repo's framework or cloud playbook is more specific and wins.
