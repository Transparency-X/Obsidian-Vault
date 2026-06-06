# SonicShield — GitHub Repository Structure
## transparency-x/sonicshield

---

## Repository Root

```
sonicshield/
├── README.md                          # Main project README (already generated)
├── LICENSE.md                         # CC BY-SA 4.0 + CC BY-NC-ND 4.0 dual license
├── CHANGELOG.md                       # Version history
├── CONTRIBUTING.md                    # Contribution guidelines
├── CODE_OF_CONDUCT.md                 # Community standards
├── SECURITY.md                        # Reporting security vulnerabilities
├── .gitignore                         # Standard ignore patterns
├── .github/                           # GitHub-specific configuration
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── content_update.md
│   │   ├── feature_request.md
│   │   ├── legal_correction.md
│   │   └── survivor_story.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── workflows/
│   │   ├── markdown-lint.yml
│   │   ├── link-check.yml
│   │   └── release.yml
│   └── FUNDING.yml
├── docs/                              # Documentation
│   ├── index.md
│   ├── methodology.md
│   ├── evidence-grading.md
│   ├── icle-risk-scoring.md
│   ├── legal-frameworks.md
│   ├── healthcare-pathways.md
│   ├── tech-abuse-protocols.md
│   └── glossary.md
├── toolkit/                           # Core toolkit content
│   ├── v1.0/
│   │   ├── 01-emergency-safety.md
│   │   ├── 02-threat-model.md
│   │   ├── 03-tech-abuse-response.md
│   │   ├── 04-garda-engagement.md
│   │   ├── 05-legal-action.md
│   │   ├── 06-healthcare.md
│   │   ├── 07-housing-security.md
│   │   ├── 08-employment-welfare.md
│   │   ├── 09-lgbtq-supports.md
│   │   ├── 10-short-long-term-plans.md
│   │   └── 11-contact-sheet.md
│   └── latest/                        # Symlink to current version
├── assets/                            # Static assets
│   ├── images/
│   │   ├── logo/
│   │   │   ├── sonicshield-logo.svg
│   │   │   ├── sonicshield-logo.png
│   │   │   └── sonicshield-logo-mono.svg
│   │   ├── diagrams/
│   │   │   ├── 8-phase-tech-lockdown.png
│   │   │   ├── icle-risk-matrix.png
│   │   │   ├── garda-escalation-flowchart.png
│   │   │   └── legal-pathways-map.png
│   │   └── icons/
│   │       ├── emergency.svg
│   │       ├── legal.svg
│   │       ├── health.svg
│   │       ├── housing.svg
│   │       ├── employment.svg
│   │       ├── tech.svg
│   │       └── community.svg
│   ├── printables/
│   │   ├── wallet-card-a4.pdf
│   │   ├── wallet-card-us-letter.pdf
│   │   ├── exit-bag-checklist.pdf
│   │   ├── evidence-log-template.pdf
│   │   └── quick-reference-sheet.pdf
│   └── audio/                         # Audio assets (future)
│       └── [placeholder]
├── data/                              # Data files (anonymised)
│   ├── service-directory/
│   │   ├── national-services.json
│   │   ├── regional-services.json
│   │   └── lgbtq-services.json
│   ├── legal-database/
│   │   ├── irish-statutes.json
│   │   ├── eu-instruments.json
│   │   └── case-law.json
│   └── research/
│       └── [placeholder for v3.0 cohort data]
├── src/                               # Source code (v2.0 PWA)
│   ├── index.html
│   ├── manifest.json
│   ├── sw.js                          # Service worker
│   ├── css/
│   │   ├── main.css
│   │   ├── print.css
│   │   └── accessibility.css
│   ├── js/
│   │   ├── app.js
│   │   ├── evidence-logger.js
│   │   ├── panic-button.js
│   │   ├── stalkerware-scanner.js
│   │   ├── encryption.js
│   │   └── offline-storage.js
│   └── components/
│       ├── emergency-modal.html
│       ├── evidence-form.html
│       ├── garda-report-generator.html
│       └── contact-directory.html
├── tests/                             # Test suite
│   ├── markdown-tests/
│   ├── link-tests/
│   └── accessibility-tests/
├── translations/                      # Localisation (future)
│   ├── ga/                            # Gaeilge
│   │   └── [placeholder]
│   ├── pl/                            # Polski
│   │   └── [placeholder]
│   ├── ro/                            # Română
│   │   └── [placeholder]
│   └── uk/                            # Ukrainian
│       └── [placeholder]
└── scripts/                           # Build & maintenance scripts
    ├── build-pdf.sh
    ├── build-pwa.sh
    ├── check-links.py
    ├── validate-json.py
    └── release.sh
```

---

## File Descriptions

### Root Files

| File | Purpose |
|:---|:---|
| `README.md` | Project overview, features, roadmap, installation, contributing, license |
| `LICENSE.md` | Full text of CC BY-SA 4.0 and CC BY-NC-ND 4.0 licenses with project-specific exceptions |
| `CHANGELOG.md` | Chronological record of all changes, additions, and corrections per version |
| `CONTRIBUTING.md` | Detailed contribution guidelines: how to fork, branch, commit, PR; review process; content standards; legal citation requirements; language and sensitivity guidelines |
| `CODE_OF_CONDUCT.md` | Community standards: respectful interaction, zero tolerance for discrimination, survivor-centred communication, confidentiality rules, escalation procedures for conduct violations |
| `SECURITY.md` | How to report security vulnerabilities in the PWA or data handling; responsible disclosure process; contact for security issues |
| `.gitignore` | Ignores: `node_modules/`, `.env`, `*.log`, `dist/`, `build/`, OS files (`.DS_Store`, `Thumbs.db`) |

### .github/ Directory

#### Issue Templates

| Template | Trigger | Fields |
|:---|:---|:---|
| `bug_report.md` | Incorrect information, broken links, outdated contacts | Expected vs. actual behaviour, location in toolkit, evidence of correct information |
| `content_update.md` | Service closure, new service, law change, contact update | Section affected, old content, new content, source verification |
| `feature_request.md` | New section, tool, or capability | Use case, proposed solution, alternatives considered, affected user groups |
| `legal_correction.md` | Statutory misinterpretation, incorrect court procedure, outdated case law | Statute/case cited, correction, legal authority for correction, practitioner verification |
| `survivor_story.md` | Anonymised lived experience for toolkit enrichment | Trigger warning, anonymisation confirmation, consent for use, thematic tags, content |

#### Pull Request Template
- Summary of changes
- Related issue(s)
- Type of change (content / legal / tech / accessibility / translation)
- Verification checklist (citations checked, language reviewed, survivor consent obtained if applicable)
- Screenshots (if UI changes)
- Testing performed

#### Workflows

| Workflow | Purpose | Trigger |
|:---|:---|:---|
| `markdown-lint.yml` | Enforce Markdown style consistency (headings, lists, links, alt-text) | Every PR |
| `link-check.yml` | Verify all external URLs are live | Weekly + every PR |
| `release.yml` | Automated release packaging (PDF generation, PWA build, version tagging) | Tag push |

### docs/ Directory

| File | Content |
|:---|:---|
| `index.md` | Documentation homepage, navigation guide, reading order suggestions |
| `methodology.md` | SHR taxonomy application, ICEL-Risk scoring formula, evidence grading criteria, limitations |
| `evidence-grading.md` | Detailed explanation of A/B/C/D evidence grades with examples |
| `icle-risk-scoring.md` | Full ICEL-Risk formula, factor definitions, worked examples, interpretation scale |
| `legal-frameworks.md` | Complete list of referenced Irish and EU statutes with hyperlinks to eISB and EUR-Lex |
| `healthcare-pathways.md` | Diagnostic and treatment pathways for all 10 conditions with HSE referral routes |
| `tech-abuse-protocols.md` | Expanded technical detail on all 8 persistence mechanisms and countermeasures |
| `glossary.md` | Definitions of all technical, legal, and medical terms used in the toolkit |

### toolkit/ Directory

Each version is a self-contained directory. `latest/` is a symlink to the current version for stable URLs.

| File | Content |
|:---|:---|
| `01-emergency-safety.md` | Safe room, exit bag, code word, 999/112 guidance, silent call protocol |
| `02-threat-model.md` | SHR-to-LGBTQ+ mapping, unique vulnerability factors, perpetrator tactics |
| `03-tech-abuse-response.md` | 8-phase lockdown, persistence mechanisms, router/carrier/SS7 responses, stalkerware detection |
| `04-garda-engagement.md` | Unit contacts, exact phrasing, evidence checklist, dismissal escalation |
| `05-legal-action.md` | Safety/Barring Orders, coercive control, civil actions, venues, costs, legal aid |
| `06-healthcare.md` | 10 conditions, diagnostic pathways, treatment options, medico-legal documentation, affirming providers |
| `07-housing-security.md` | Tenant rights, overholding, homelessness assessment, emergency accommodation, LGBTQ+ safety |
| `08-employment-welfare.md` | Social welfare payments, disqualification prevention, employer-as-perpetrator pathways |
| `09-lgbtq-supports.md` | 10 organisations, family rejection, outing-risk management, intersectional support |
| `10-short-long-term-plans.md` | Week 1–4 checklist, 7-domain recovery goals, advocacy pathways |
| `11-contact-sheet.md` | 28 services, printable format, exit bag inclusion guidance |

### assets/ Directory

| Subdirectory | Content |
|:---|:---|
| `images/logo/` | SVG and PNG logos in colour, monochrome, and reverse variants |
| `images/diagrams/` | Flowcharts, matrices, and maps as high-resolution PNG and editable SVG |
| `images/icons/` | Section icons for PWA and print materials |
| `printables/` | PDF templates optimised for A4 and US Letter printing |
| `audio/` | Future: audio guides, medico-legal pronunciation guides, multilingual audio |

### data/ Directory

| Subdirectory | Content |
|:---|:---|
| `service-directory/` | Machine-readable JSON of all support services with fields: name, phone, web, email, address, opening hours, services offered, languages, LGBTQ+ affirming status, accessibility |
| `legal-database/` | Machine-readable JSON of statutes and case law with fields: title, citation, year, section, URL, summary, applicable SHR categories |
| `research/` | Future: anonymised cohort data for epidemiological analysis (v3.0) |

### src/ Directory (v2.0 PWA)

| File | Purpose |
|:---|:---|
| `index.html` | PWA entry point, responsive layout, offline capability |
| `manifest.json` | PWA metadata: name, icons, theme colour, display mode |
| `sw.js` | Service worker: caching strategy, background sync, push notifications |
| `css/main.css` | Primary stylesheet, dark mode support, print styles |
| `css/print.css` | Print-optimised styles for evidence logs and contact sheets |
| `css/accessibility.css` | High contrast mode, large text mode, screen reader optimisations |
| `js/app.js` | Core application logic, routing, state management |
| `js/evidence-logger.js` | SPL recording, photo capture, timestamping, encrypted local storage |
| `js/panic-button.js` | One-tap alert to pre-configured contacts with GPS and message |
| `js/stalkerware-scanner.js` | Device scan for known stalkerware signatures (v2.0) |
| `js/encryption.js` | Client-side encryption for evidence storage (AES-256-GCM via Web Crypto API) |
| `js/offline-storage.js` | IndexedDB management, sync queue, conflict resolution |
| `components/*.html` | Reusable UI components (modals, forms, generators, directories) |

### tests/ Directory

| Subdirectory | Purpose |
|:---|:---|
| `markdown-tests/` | Validate Markdown syntax, heading hierarchy, link integrity |
| `link-tests/` | Verify external URLs, check for 404s, flag redirects |
| `accessibility-tests/` | WCAG 2.1 AA compliance: colour contrast, alt-text, keyboard navigation, screen reader labels |

### translations/ Directory

Each language has its own subdirectory with mirrored structure to `toolkit/latest/`.

| Language | Code | Priority | Rationale |
|:---|:---:|:---:|:---|
| Gaeilge | `ga` | High | Official language; Gaeltacht LGBTQ+ communities |
| Polski | `pl` | Medium | Large Polish migrant community in Ireland |
| Română | `ro` | Medium | Growing Romanian community |
| Ukrainian | `uk` | High | Refugee community post-2022 |
| Português | `pt` | Low | Brazilian and Portuguese communities |
| Español | `es` | Low | Spanish and Latin American communities |
| Français | `fr` | Low | French-speaking African communities |
| Arabic | `ar` | Medium | Middle Eastern and North African communities |
| Mandarin | `zh` | Low | Chinese community |
| Hindi | `hi` | Low | South Asian community |

### scripts/ Directory

| Script | Purpose |
|:---|:---|
| `build-pdf.sh` | Generate printable PDFs from Markdown using Pandoc + LaTeX |
| `build-pwa.sh` | Bundle PWA assets, minify JS/CSS, generate service worker |
| `check-links.py` | Crawl all Markdown files, validate external URLs, report 404s |
| `validate-json.py` | Validate service directory and legal database JSON against schemas |
| `release.sh` | Tag release, generate changelog entry, build all artifacts, create GitHub release |

---

## Branching Strategy

```
main                    # Production-ready, stable releases
├── develop             # Integration branch for next release
│   ├── feature/...     # New features, sections, or capabilities
│   ├── content/...     # Content updates, service directory changes
│   ├── legal/...       # Legal corrections, statute updates
│   ├── fix/...         # Bug fixes, broken links, typos
│   └── translation/... # Translation work
├── hotfix/...          # Urgent fixes to main (security, critical legal error)
└── release/vX.Y        # Release preparation, version bump, final QA
```

---

## Release Process

| Step | Action | Responsible |
|:---|:---|:---|
| 1 | Create `release/vX.Y` branch from `develop` | Project Lead |
| 2 | Update version numbers in all files | Release Manager |
| 3 | Run full test suite (markdown, links, accessibility) | CI/CD |
| 4 | Generate PDFs and PWA build | CI/CD |
| 5 | Draft release notes | Project Lead |
| 6 | Community review period (48 hours) | Core Team + Community |
| 7 | Merge to `main`, tag release | Project Lead |
| 8 | Publish GitHub release with artifacts | Release Manager |
| 9 | Announce on social media, email list, partner organisations | Community Liaison |
| 10 | Merge `main` back to `develop` | Release Manager |

---

## Issue Labels

| Label | Colour | Usage |
|:---|:---:|:---|
| `emergency` | 🔴 Red | Critical safety information incorrect or outdated |
| `legal` | 🟣 Purple | Statute, case law, or procedure error |
| `healthcare` | 🟢 Green | Medical information, provider, or pathway issue |
| `tech` | 🔵 Blue | Tech abuse protocol, stalkerware, or digital security |
| `housing` | 🟤 Brown | Tenancy, homelessness, or accommodation issue |
| `employment` | 🟡 Yellow | Social welfare, workplace, or labour issue |
| `lgbtq` | 🩷 Pink | LGBTQ+ specific content, sensitivity, or accuracy |
| `translation` | 🟠 Orange | Language localisation request or correction |
| `accessibility` | ⚫ Black | Screen reader, colour contrast, or disability access |
| `documentation` | ⚪ White | General docs improvement |
| `good first issue` | 🩵 Cyan | Suitable for new contributors |
| `help wanted` | 🩶 Grey | Core team needs community input |

---

## Data Protection & Privacy

### Anonymisation Standards
- All survivor stories must be **fully anonymised**: no names, locations, dates, or identifying details
- Consent must be **explicit, informed, and revocable**: written confirmation required
- Data retention: **5 years maximum** for research data, then secure deletion
- No cloud storage for sensitive data: all research data stored on encrypted local servers

### PWA Privacy (v2.0)
- **No telemetry** without explicit opt-in
- **No cloud sync** for evidence logs: local encrypted storage only
- **No third-party analytics**: no Google Analytics, no Facebook Pixel
- **Open-source**: all code auditable
- **GDPR compliance**: privacy by design, data minimisation, purpose limitation

---

## Funding & Sustainability

### Revenue Streams (Planned)
| Source | Type | Ethical Guardrails |
|:---|:---|:---|
| HSE / Department of Health grant | Public sector | No editorial control; toolkit remains independent |
| IHREC / equality funding | Public sector | No content restriction on criticism of state bodies |
| Community fundraising | Donations | Transparent budgets; no donor influence on content |
| Corporate sponsorship (tech companies) | Private sector | No surveillance technology companies; no data brokers; sponsor logo only, no content influence |
| Academic research grants | Research | Peer-reviewed; open access publication requirement |

### Prohibited Funding Sources
- Surveillance technology manufacturers (mSpy, FlexiSPY, etc.)
- Data brokers or analytics firms
- Political parties or campaign groups
- Any entity with a conflict of interest in acoustic harm regulation

---

**End of Repository Structure**
