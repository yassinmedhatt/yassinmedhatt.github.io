# Yassin Elwehishi

**Offensive Security & Cloud/AppSec Researcher**  
Saarbrücken, Germany · [Email](mailto:your.email@example.com) · [LinkedIn](https://linkedin.com/in/yourhandle) · [CV (PDF)](./docs/Yassin_Elwehishi_CV.pdf)

I find and fix security flaws across web applications, cloud infrastructure, and CI/CD pipelines. Currently researching browser telemetry and W3C Reporting API security at CISPA Helmholtz Center for Information Security while completing my B.Sc. in Computer Science (IT Security).

---

### Selected Security Findings & Case Studies

> *Client and target identifiers are redacted in accordance with responsible disclosure and confidentiality standards.*

#### 01. Broken Access Control in Multi-Tenant Corporate Application
* **Scope:** Web Application / API Authorization
* **Impact:** Authenticated low-privilege users could access and modify resources belonging to other tenants via predictable object identifiers.
* **Root Cause & Fix:** Missing server-side ownership checks on API endpoints; resolved by enforcing tenant-scoped authorization middleware at the data-access layer.
* **Artifact:** [View Sanitized Write-Up](./writeups/case-01-access-control.md)

#### 02. Authentication & Perimeter Misconfiguration on Public Infrastructure
* **Scope:** External Attack Surface & Web Infrastructure
* **Impact:** Exposed administrative interfaces and weak session handling created an entry path for unauthorized access.
* **Root Cause & Fix:** Default service exposure and overly permissive access policies; mitigated via network-level restrictions, hardened session flags, and strict access controls.
* **Artifact:** [View Sanitized Write-Up](./writeups/case-02-perimeter-hardening.md)

#### 03. Sample Web & API Security Assessment Report
* **Scope:** Full-Scope Lab Engagement (Reconnaissance, Vulnerability Analysis, Remediation)
* **Deliverable:** Executive risk summary, CVSS-scored technical findings, reproduction steps, and concrete developer patches.
* **Artifact:** [Download Sample Report (PDF)](./docs/Sample_Security_Assessment_Report.pdf)

---

### Experience & Research

* **Bachelor's Thesis Researcher — CISPA Helmholtz Center for Information Security** *(2026)*  
  Investigating the security and privacy implications of the W3C Reporting API and modern browser telemetry mechanisms.

* **Cloud Security & Software Engineering Intern — IBM** *(2026)*  
  Worked on Kubernetes security, containerized workloads, CI/CD pipelines (Azure DevOps), and automated vulnerability scanning with Trivy.  
  [View Experience Letter (PDF)](./docs/IBM_Experience_Letter_Redacted.pdf)

* **Cybersecurity Intern — CyShield** *(2026)*  
  Conducted vulnerability assessments, network security analysis, and security operations tasks across enterprise environments.  
  [View Experience Letter (PDF)](./docs/CyShield_Experience_Letter_Redacted.pdf)

---

### Fixed-Scope Freelance Services

Available for targeted, fixed-price security reviews for startups, SaaS teams, and independent developers:

| Service | What You Get | Turnaround |
| :--- | :--- | :--- |
| **Web & API Security Review** | Manual testing for auth flaws, IDORs, injection, and misconfigurations + prioritized remediation report | 3–5 days |
| **Cloud & CI/CD Hardening Pass** | Review of Dockerfiles, Kubernetes manifests, and pipeline configs for leaked secrets and vulnerable images | 2–4 days |
| **Pre-Launch Security Check** | Attack-surface recon, TLS/DNS/email auth hygiene (SPF/DKIM/DMARC), and critical exposure check | 2 days |

*For scope inquiries or a sample deliverable, reach out via [email](mailto:your.email@example.com).*

---

### Technical Stack

* **Offensive & Analysis:** Burp Suite, Nmap, Nuclei, Wireshark, Metasploit, LinPEAS, Hashcat, ffuf/httpx
* **Cloud & DevSecOps:** Docker, Kubernetes, Trivy, Azure DevOps, Linux, Git
* **Languages:** Python, C, C++, JavaScript/TypeScript, SQL, Bash
