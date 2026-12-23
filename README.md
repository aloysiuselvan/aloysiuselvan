# Aloysius Florian Elvan

Full-Stack Software Engineer and Application Security Lead based in Jakarta, Indonesia (`UTC+7`, open to global remote and async collaboration).

I build, modernize, and harden production web applications across Laravel, Next.js, TypeScript, and Node.js. Most of my production code lives in private enterprise GitLab and client repositories, where I own feature delivery, API design, database modeling, security remediation, and server reliability from staging through production. Architecture walkthroughs and sanitized code samples are available during technical interviews.

---

## Shipped in Production

| System | Stack | Engineering Scope |
| :--- | :--- | :--- |
| **[bimaskatolik.kemenag.go.id](https://bimaskatolik.kemenag.go.id)** | Laravel 13, PHP 8.5, Livewire, Filament, Tailwind CSS, MySQL | Upgraded from Laravel 11.57 to Laravel 13.45 and PHP 8.5 with zero regressions, 58 dependency advisories closed, and 474 automated tests passing. Shipped a 6-role Data Management Platform consolidating 145 dataset types, an 884-entry searchable glossary, and HTMLPurifier XSS sanitization across 16 forms. |
| **[bimaskatolik-ppid.kemenag.go.id](https://bimaskatolik-ppid.kemenag.go.id)** | Laravel 12, PHP 8.3, Tailwind CSS, MySQL | Full rebuild of the public information disclosure portal with ticket tracking, strict RBAC, Google Authenticator MFA (TOTP RFC 6238), private non-public document storage, and immutable audit logging. |
| **[nomadicvoice.id](https://nomadicvoice.id)** *(client repo, private)* | Next.js, TypeScript, Tailwind CSS | Responsive public web platform delivered with full SDLC documentation (architecture, test plan, UAT, SLA) and pre-launch security review. |

---

## Automation and Engineering Projects *(Private Repositories)*

- **AI Daily Reporting Pipeline (`Otomasi_SKP`):** Production internal tool built with Next.js, TypeScript, Gemini API, Supabase (PostgreSQL), Telegram Bot API, and Google Apps Script. Captures unstructured daily engineering notes via Telegram, classifies entries against KPI targets, and generates monthly PDF and Google Docs reports automatically.
- **Multi-Account Zoom Scheduling Platform (`zoom_automation`):** Internal approval and booking system built with Node.js, Express, SQLite, Docker, n8n, and Zoom API. Supports Requester, Verifier, and Admin roles, recurring schedules, and automated multi-account load balancing to avoid meeting collisions.
- **Offline-First Group Travel PWA (`MY-Venture`):** Progressive Web App built with Next.js, TypeScript, and Tailwind CSS featuring interactive itineraries, Open-Meteo weather forecasts, collaborative checklists, and an AES-256 encrypted RBAC document vault.

---

## Security and Infrastructure Ownership

- Closed 100% of external penetration-test findings (6 Critical and High OWASP issues including Unauthenticated API exposure, IDOR, LFI, Arbitrary File Upload, Broken Access Control, and Stored XSS) plus 11 findings across 3 internal code-audit rounds.
- Executed 4 zero-data-loss production migrations to the National Data Center (PDN), upgraded bare-metal Proxmox VE (v8 to v9.2), restored Grafana telemetry, and handled live incident response and Nginx HTTP/2 patching (`CVE-2026-123007`).
- Designed REST/JSON Interoperability API Blueprints (Sanctum, OAuth 2.0, JWT) aligned with data-privacy compliance.

---

## Core Technical Stack

- **Frontend:** TypeScript, JavaScript (ES6+), React, Next.js, Tailwind CSS, Livewire, Alpine.js, Vite
- **Backend and APIs:** PHP (8.3 to 8.5), Laravel (11/12/13), Filament, Node.js, Express.js, Python, REST APIs, OAuth 2.0, JWT, TOTP MFA
- **Databases:** PostgreSQL (Supabase), MySQL / MariaDB, SQLite, relational schema design (ERD)
- **Infrastructure and Security:** Docker, Linux, Nginx, Proxmox VE, GitLab CI/CD, Grafana, PHPUnit, OWASP remediation, Palo Alto Cortex XDR

---

## Contact

- **LinkedIn:** [linkedin.com/in/afelvan](https://www.linkedin.com/in/afelvan)
- **Email:** aloysiuselvan98@gmail.com
- **Location:** Jakarta, Indonesia (`UTC+7`)
