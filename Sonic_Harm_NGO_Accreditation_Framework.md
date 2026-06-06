# NGO Accreditation Framework: Sonic Harm Data Partnership
## Republic of Ireland — Certified Community Data Partners

**Version:** 1.0  
**Date:** June 2026  
**Issuing Authority:** National Sonic Harm Oversight Board (proposed statutory)  
**Technical Authority:** Health Research Board (HRB) + Central Statistics Office (CSO)  
**Equality Oversight:** Irish Human Rights and Equality Commission (IHREC)  
**Companion Documents:**
- Federated Data Protocol — National Sonic Harm Dashboard (v1.0)
- Sonic Harm EIA Template — Ireland (Local Level, v1.0)
- National Adaptation Supplement (v1.0)

---

## 1. PURPOSE & SCOPE

This framework establishes the **accreditation standards, operational requirements, and compliance obligations** for non-governmental organisations (NGOs) seeking to become **Certified Community Data Partners (CCDPs)** within the National Sonic Harm Dashboard (NSHD) federated data ecosystem.

**Why NGOs?**
NGOs are the **primary frontline contact** for victims of sonic harm who do not report to the Garda or HSE. In the national worked example, 60% of victims were in the "dark figure" — unreported to state systems. NGOs (RCNI, Women's Aid, Men's Aid, LGBT Ireland, TENI, BeLonG To, Pavee Point, DFI, and others) capture this invisible population. Without NGO data, the national assessment is systematically biased toward state-recorded incidents.

**Scope:**
- Accreditation of existing victim support and advocacy organisations
- Accreditation of community-specific organisations (LGBTQ+, Traveller, disability, migrant, religious minority)
- Accreditation of specialist trauma/health organisations
- Accreditation of legal aid and human rights organisations (limited data partnership)
- **Exclusion:** Organisations with conflicts of interest (e.g., acoustic device manufacturers, security firms selling sonic countermeasures) are ineligible.

---

## 2. ACCREDITATION TIERS

Three tiers reflect the **data sensitivity** an NGO handles and the **technical capacity** they possess. Not all NGOs need full technical integration.

| Tier | Title | Data Types | Technical Requirements | Integration Level | Annual Audit |
|------|-------|------------|----------------------|-------------------|--------------|
| **Tier 1** | **Full Data Partner** | Victim pseudonymised records; incident logs; full Module B (Victim Registry); Module D (MCA community input); Module E (Equity) | API integration; secure local database; pseudonymisation capability; GDPR compliance officer | Direct API submission to Regional Hub; real-time dashboard feed | Full audit |
| **Tier 2** | **Referral & Assessment Partner** | Victim contact summaries; anonymised case notes; partial Module B (aggregated demographics); Module D (MCA); Module E (Equity) | Secure web portal; encrypted email; GDPR compliance officer | Web form submission to Local Authority; batch upload to Regional Hub | Sample audit (30% of cases) |
| **Tier 3** | **Community Reporter** | Incident awareness only; no victim-identifiable data; community-level MCA input; environmental observations; cultural impact narratives | Standard email; phone; web form | Submission via Local Authority liaison officer; no direct system access | Light-touch review (annual questionnaire) |

### 2.1 Tier 1: Full Data Partner

**Eligible Organisations:**
- Large national organisations with existing case management systems (CMS)
- Organisations with >5,000 annual client contacts
- Organisations with dedicated research/data staff
- Examples: RCNI (national network); Women's Aid (national); LGBT Ireland; Pavee Point (national); DFI (national)

**Data Rights:**
- Submit pseudonymised victim records directly to Regional Hub via API
- Access their own organisational dashboard (view-only)
- Receive automated alerts for incidents in their service area
- Participate in national deduplication matching (receive match notifications for their clients)
- Flag cases for legal review (torture classification)

**Data Obligations:**
- Pseudonymise all victim data before API transmission (SHA-256 standard)
- Maintain local identifiable data for 3 years (aligned with Garda retention)
- Submit within 14 days of case closure or incident report
- Attend quarterly data quality webinars
- Host annual community validation session

### 2.2 Tier 2: Referral & Assessment Partner

**Eligible Organisations:**
- Regional or county-level organisations with 500–5,000 annual contacts
- Organisations with part-time data staff or administrative capacity
- Organisations without API infrastructure but with secure IT
- Examples: Local rape crisis centres (non-RCNI affiliated); county-level Women's Aid; BeLonG To (regional branches); local disability advocacy groups; MABS offices; FLAC regional centres

**Data Rights:**
- Submit aggregated victim demographics and case summaries via secure web portal
- Access anonymised national benchmarking data ("How does our county compare?")
- Receive quarterly regional synthesis reports
- Request technical assistance from Tier 1 mentors

**Data Obligations:**
- Aggregate victim data to template format before submission (no individual records transmitted)
- Use standard web form (no local database required)
- Submit within 30 days of reporting period end
- Attend bi-annual training
- Participate in community validation (narrative review)

### 2.3 Tier 3: Community Reporter

**Eligible Organisations:**
- Small community groups (<500 annual contacts)
- Unfunded or volunteer-run organisations
- Cultural organisations (e.g., Irish language groups, religious community centres)
- Tenant associations; residents' associations; school parent associations
- Examples: Local LGBTQ+ youth groups; halting site residents' committees; deaf club branches; mosque committees; Traveller men's groups

**Data Rights:**
- Submit incident awareness reports and community-level observations
- Receive public dashboard access
- Receive training materials and template guides
- Participate in community advisory board consultations

**Data Obligations:**
- No victim-identifiable data collected or transmitted
- Submit via Local Authority liaison officer or simple web form
- Attend annual awareness session
- Validate local findings during community review period

---

## 3. ELIGIBILITY CRITERIA

### 3.1 Universal Requirements (All Tiers)

| Criterion | Evidence Required | Assessment Method |
|-----------|-------------------|-------------------|
| **Legal Status** | Registered charity (RCN) or company limited by guarantee (CLG) or cooperative; or statutory-recognised community organisation (e.g., Pavee Point under Housing Act) | Review of CRO/Charities Regulator registration |
| **Governance** | Board of Directors/Management Committee; annual accounts filed; no ongoing regulatory investigation | Charities Regulator check; Companies Office check |
| **Mission Alignment** | Organisational objects include victim support, human rights, equality, anti-discrimination, or community safety | Review of constitution/memorandum |
| **Track Record** | Minimum 2 years of continuous service delivery in relevant domain | Annual reports; client statistics; funding history |
| **Equality Commitment** | Published equality policy; diversity training for staff; accessible service provision | Policy review; training records |
| **GDPR Compliance** | Data protection policy; privacy notice; retention schedule; breach protocol; DPO or designated privacy lead | Documentation review; DPC registration check |
| **Trauma-Informed Practice** | Staff trained in trauma-informed care; safeguarding policy; child protection policy (if working with minors) | Training certificates; policy review; Tusla compliance check |
| **No Conflict of Interest** | No commercial relationship with acoustic device manufacturers, security firms selling sonic countermeasures, or entities with interest in minimising harm reporting | Declaration; due diligence check |
| **Community Accountability** | Mechanism for service user feedback; community advisory structure; annual public report | Governance review; stakeholder reference |

### 3.2 Tier-Specific Requirements

| Requirement | Tier 1 | Tier 2 | Tier 3 |
|-------------|--------|--------|--------|
| **Annual client contacts** | ≥ 5,000 | 500–5,000 | < 500 (or volunteer/unfunded) |
| **Dedicated data/research staff** | ≥ 1 FTE | ≥ 0.5 FTE (or contracted) | None required |
| **Case Management System (CMS)** | Yes — digital, auditable | Preferred but not mandatory | No |
| **API technical capacity** | Yes — in-house or contracted | No — web portal sufficient | No |
| **Pseudonymisation capability** | Yes — SHA-256 standard | No — aggregate before submission | No |
| **Secure local IT infrastructure** | Yes — encrypted database; access controls; audit logs | Yes — encrypted storage; password policy | Basic — secure email |
| **Annual audit readiness** | Full — all case records available | Sample — 30% random sample | Light-touch — questionnaire |
| **Financial capacity** | Annual turnover ≥ €250K | Annual turnover ≥ €50K | No threshold |
| **Insurance** | Professional indemnity + cyber liability | Professional indemnity | Public liability minimum |

---

## 4. APPLICATION & ACCREDITATION PROCESS

### 4.1 Application Pathway

```
[Organisation] → [Expression of Interest] → [Self-Assessment] → [Documentation Submission]
      ↓
[Desk Review by HRB] → [Site Visit / Remote Interview] → [Community Reference Check]
      ↓
[Technical Assessment (Tier 1 only)] → [Equality & Trauma Audit]
      ↓
[Provisional Accreditation (6 months)] → [Pilot Data Submission] → [Full Accreditation (2 years)]
      ↓
[Annual Review] → [Re-accreditation every 2 years]
```

### 4.2 Stage 1: Expression of Interest (EoI)

| Field | Requirement |
|-------|-------------|
| Organisation name | Legal name + trading name |
| RCN / CRO number | Valid registration |
| Tier sought | 1, 2, or 3 (with justification) |
| Service area | Counties / CHO regions covered |
| Community focus | LGBTQ+ / Traveller / Disability / Women / Men / Migrant / General / Multi |
| Annual contacts (previous year) | Number; demographic breakdown if available |
| Existing data systems | CMS name; digital/paper; security level |
| Motivation statement | Why join? What data can you contribute? What do you need? |
| Reference | One statutory partner (HSE / LA / Garda) or one Tier 1 NGO reference |

**Submission:** Online portal (`accreditation.sonicharm.gov.ie`) — 30-minute form.

### 4.3 Stage 2: Self-Assessment & Documentation

Organisation completes **Self-Assessment Workbook** (provided by HRB) covering:

| Domain | Documents Required | Tier 1 | Tier 2 | Tier 3 |
|--------|-------------------|--------|--------|--------|
| **Governance** | Constitution; board list; annual report; accounts | ✓ | ✓ | ✓ |
| **Equality** | Equality policy; diversity monitoring data; accessibility audit | ✓ | ✓ | ✓ |
| **GDPR** | Data protection policy; privacy notice; retention schedule; DPIA (Data Protection Impact Assessment) | ✓ | ✓ | ✓ |
| **Safeguarding** | Child protection policy; vulnerable adult policy; safeguarding officer name | ✓ | ✓ | ✓ |
| **Trauma-Informed** | Training records; supervision policy; vicarious trauma protocol | ✓ | ✓ | ✓ |
| **Technical** | IT security policy; encryption standard; access control log; API readiness assessment (Tier 1) | ✓ | ✓ | — |
| **Financial** | Audited accounts; bank statements; insurance certificates | ✓ | ✓ | ✓ |
| **Community** | Service user feedback mechanism; community advisory structure; complaints log | ✓ | ✓ | ✓ |

### 4.4 Stage 3: Assessment & Verification

| Activity | Actor | Timeline | Output |
|----------|-------|----------|--------|
| **Desk Review** | HRB Accreditation Officer | 4 weeks | Compliance checklist; gap analysis |
| **Site Visit** (Tier 1 & 2) | HRB Officer + IHREC Equality Assessor | 1 day | Site visit report; observation notes |
| **Remote Interview** (Tier 3) | HRB Officer | 1 hour | Interview record |
| **Community Reference Check** | Oversight Board Community Representatives | 2 weeks | Confidential reference (LGBTQ+ rep; Traveller rep; disability rep) |
| **Technical Assessment** (Tier 1 only) | CSO Technical Architect | 1 week | API readiness report; security scan |
| **Equality & Trauma Audit** | Independent assessor (contracted by IHREC) | 1 week | Cultural competence score; trauma-informed practice score |

### 4.5 Stage 4: Accreditation Decision

| Outcome | Meaning | Next Steps |
|---------|---------|------------|
| **Full Accreditation** | Meets all criteria; approved for 2 years | Issue CCDP certificate; API credentials (if Tier 1); web portal access (if Tier 2); public listing |
| **Provisional Accreditation** | Minor gaps; 6-month probation | Issue provisional certificate; gap remediation plan; mandatory mentoring; re-assessment at 6 months |
| **Conditional Accreditation** | Significant gaps; 12-month probation | Issue conditional certificate; mandatory Tier 1 mentor; quarterly review; restricted data rights until compliance |
| **Deferral** | Major gaps; re-application permitted in 12 months | Written feedback; support plan; no data partnership until re-application |
| **Refusal** | Fundamental non-compliance (e.g., conflict of interest; safeguarding failure; DPC investigation) | Written reasons; appeal right to Oversight Board; no re-application for 2 years |

### 4.6 Appeals Process

| Stage | Actor | Timeline | Basis |
|-------|-------|----------|-------|
| **Internal Review** | HRB Head of Accreditation | 4 weeks | Procedural error; new evidence; mitigating circumstances |
| **Oversight Board Appeal** | Independent sub-committee (judicial chair + 2 community reps) | 8 weeks | Substantive disagreement; equality concern; conflict of interest in original assessment |
| **Final Review** | Full Oversight Board | 4 weeks | Exceptional circumstances; systemic policy issue |

---

## 5. DATA GOVERNANCE STANDARDS

### 5.1 The Data Partnership Agreement (DPA)

Every accredited NGO must sign a **Data Partnership Agreement** with the National Data Steward (CSO). The DPA is legally binding and covers:

| Clause | Requirement |
|--------|-------------|
| **Purpose Limitation** | Data collected and submitted **solely** for Sonic Harm Economic Impact Assessment; no secondary use without Oversight Board approval |
| **Data Minimisation** | Collect only fields specified in CDM; no "nice to have" fields; no photographs; no audio recordings of victim testimony |
| **Accuracy** | Organisations must verify victim demographics with the victim directly; no imputation at NGO level; flag uncertain data |
| **Storage Limitation** | Identifiable data retained locally for 3 years maximum; pseudonymised data for 10 years; then destroyed or re-hashed |
| **Integrity & Confidentiality** | Encryption at rest (AES-256) and in transit (TLS 1.3); access controls; audit logs; no removable media; no personal devices |
| **Accountability** | Named Data Protection Officer; annual compliance return; breach notification within 24 hours; cooperation with DPC audits |
| **Community Ownership** | Victims have right to: (a) access their data; (b) correct errors; (c) request deletion; (d) opt out of national aggregation |
| **Transparency** | NGOs must publish annual transparency report (number of cases submitted; data quality metrics; opt-out rate) |
| **Subcontractor Governance** | If IT or data services are subcontracted, subcontractor must sign equivalent DPA; no offshore data processing without Oversight Board approval |

### 5.2 Pseudonymisation Protocol (Tier 1 Only)

NGOs must generate `victim_pseudo_id` using the **CSO standard**:

```
victim_pseudo_id = SHA-256( DOB + ED_CODE + SEX + FIRST_INITIAL + LAST_INITIAL + SALT )
```

**NGO Responsibilities:**
- Obtain DOB, ED, sex, initials from victim at intake
- Query CSO API for current reporting cycle `SALT` (retrieved from HSM via mTLS)
- Generate hash locally; never transmit raw identifiers to CSO
- Store mapping table (hash ↔ local case ID) in encrypted local database
- If victim requests deletion, destroy mapping table entry; hash becomes orphaned in national system (irreversible)

**Prohibited:**
- Using PPS number, phone number, or email as hash input
- Storing raw identifiers in cloud services outside EU
- Sharing mapping table with any other organisation (even another Tier 1 NGO)
- Attempting to reverse-engineer pseudonymised IDs from national dashboard

### 5.3 Consent & Opt-Out Architecture

**Tier 1 & 2:**
- Victims must provide **informed consent** for local data collection (standard NGO practice)
- For **national aggregation**, victims are informed via:
  - Plain English leaflet (Easy Read version available)
  - Irish language version (Gaeilge)
  - ISL (Irish Sign Language) video
  - Audio description for blind/vision-impaired
- **Opt-out mechanism:** Freephone 1800-SONIC-HARM; web form; verbal request to any NGO staff member
- **No penalty** for opting out; local services unaffected
- **Opt-out rate** published nationally as transparency metric

**Tier 3:**
- No individual victim data collected; consent not required for community-level reporting
- If incidental victim-identifiable information arises, it must be destroyed immediately and not transmitted

### 5.4 Community-Specific Data Standards

#### LGBTQ+ Organisations (LGBT Ireland, TENI, BeLonG To)

| Standard | Requirement |
|----------|-------------|
| **Gender Identity** | Self-defined gender; no mandatory "sex at birth" question; correct pronouns recorded and used in all communications |
| **Sexual Orientation** | Optional; self-defined; no assumption of heterosexuality |
| **Trans-Inclusive Data** | Separate fields for gender identity and sexual orientation; no conflation; TENI-affiliated organisations must follow TENI data standards |
| **Youth Safeguarding** | If victim <18, additional consent from guardian not required if Gillick-competent; mandatory Tusla notification if safeguarding risk |
| **Outing Risk** | Pseudonymisation must prevent outing; no small-area publication if LGBTQ+ victim count <5 in any ED |
| **Hate Motivation Coding** | Staff trained to identify and code anti-LGBTQ+ hate motivation; flag for Garda National Diversity Unit |

#### Traveller Organisations (Pavee Point, National Traveller Women's Forum, local Mincéirs)

| Standard | Requirement |
|----------|-------------|
| **Ethnic Recognition** | Data must record "Irish Traveller" as distinct ethnicity (not "Other White" or "Other") — aligned with CSO Census 2022 |
| **Accommodation Context** | Halting site vs. housing vs. homelessness — critical for sonic harm analysis (acoustic vulnerability of halting sites) |
| **Nomadic Flexibility** | System must accommodate victims who move between counties; deduplication by pseudonymised ID handles mobility |
| **Language Access** | Cant / Gammon terms for family relationships accepted in narrative fields; Irish Traveller-specific trauma-informed training |
| **Collective Harm** | Traveller sonic harm often targets the collective (halting site, family group); MCA must assess community-level impact, not just individual |
| **Anti-Racism Coding** | Staff trained to identify anti-Traveller racism as hate motivation; flag for Garda and IHREC |

#### Disability Organisations (DFI, NDA, local disability advocacy groups)

| Standard | Requirement |
|----------|-------------|
| **Disability Type** | Record primary and secondary disabilities (sensory, physical, intellectual, neurodivergent, mental health) — multiple selections permitted |
| **Communication Access** | Data collection tools must be accessible: Easy Read; ISL; audio description; screen-reader compatible; plain language |
| **Supported Decision-Making** | If victim uses supported decision-making, record supporter role but maintain victim's agency in data consent |
| **Institutional Settings** | Flag if incident occurred in residential care, day service, or hospital — triggers mandatory HSE safeguarding notification |
| **Sensory Amplification** | Staff trained to document how disability amplifies sonic harm (e.g., autism + high-frequency device = severe sensory overload) |
| **Accessible Transport** | Record transport barriers to healthcare/justice — critical for rural disabled victims |

#### Women's & Men's Organisations (Women's Aid, Men's Aid, RCNI)

| Standard | Requirement |
|----------|-------------|
| **Gender-Based Violence (GBV) Integration** | Sonic harm coded as GBV modality if perpetrator is intimate partner, family member, or known to victim |
| **Coercive Control** | Document sonic harm as part of coercive control pattern (e.g., sleep deprivation via noise; acoustic surveillance) |
| **Child Victims** | If children present during incident, mandatory Tusla notification; child-specific trauma coding |
| **Perpetrator Data** | Record relationship to perpetrator (if known) for pattern analysis; pseudonymised if perpetrator also victim in other case |
| **Refuge & Accommodation** | Track emergency accommodation nights; relocation costs; rehousing needs |

#### Migrant & Refugee Organisations (Nasc, Irish Refugee Council, Doras, SPIRASI)

| Standard | Requirement |
|----------|-------------|
| **Immigration Status** | Record status (asylum seeker, refugee, subsidiary protection, undocumented, EU citizen, etc.) — critical for justice access barriers |
| **Direct Provision Context** | Flag if incident occurred in DP centre; record centre name (pseudonymised in national output); mandatory IPAS notification |
| **Language Access** | Data collection available in victim's first language; interpreter used; no reliance on family members for interpretation |
| **Fear of Deportation** | Document if victim cited fear of deportation as barrier to reporting — equity analysis weighting factor |
| **International Protection** | If torture-classified, flag for potential international protection claim (subsidiary protection; humanitarian leave) |

---

## 6. TRAINING & CERTIFICATION

### 6.1 Core Training Curriculum (All Tiers)

| Module | Duration | Delivery | Assessment |
|--------|----------|----------|------------|
| **1. Sonic Harm Awareness** | 3 hours | Online (self-paced) | Quiz (80% pass) |
| **2. The EIA Template** | 4 hours | Online + live Q&A | Practical exercise (populate sample template) |
| **3. Data Protection & GDPR** | 3 hours | Online | Quiz + case study |
| **4. Trauma-Informed Data Collection** | 4 hours | In-person (Tier 1/2) / Online (Tier 3) | Role-play assessment |
| **5. Pseudonymisation (Tier 1 only)** | 2 hours | In-person technical lab | Technical test (generate valid hash) |
| **6. Community-Specific Competencies** | 3 hours | In-person (community-specific cohorts) | Peer assessment + community rep sign-off |
| **7. Dashboard & API (Tier 1 only)** | 4 hours | In-person technical lab | API integration test |
| **8. Web Portal (Tier 2 only)** | 2 hours | Online | Walkthrough + test submission |
| **9. Community Reporting (Tier 3)** | 1 hour | Online | Quiz |
| **10. Annual Refresher** | 2 hours | Online | Quiz |

**Total Initial Training:**
- Tier 1: 23 hours (2.5 days)
- Tier 2: 15 hours (2 days)
- Tier 3: 4 hours (0.5 day)

### 6.2 Community-Specific Training Cohorts

Training is delivered in **community-specific cohorts** to ensure cultural safety and peer learning:

| Cohort | Lead Trainer | Community Validators |
|--------|-------------|---------------------|
| **LGBTQ+ Cohort** | LGBT Ireland + TENI | Community reps from LGBTQ+ organisations |
| **Traveller Cohort** | Pavee Point | Traveller community reps; Mincéir representatives |
| **Disability Cohort** | DFI + NDA | Disability activists; accessibility auditors |
| **Migrant/Refugee Cohort** | Nasc + Irish Refugee Council | Migrant community reps; interpreter network |
| **Women's Safety Cohort** | Women's Aid + RCNI | Survivor advocates; feminist researchers |
| **Men's Safety Cohort** | Men's Aid | Male survivor advocates |
| **General/Interfaith Cohort** | IHREC | Interfaith representatives; rural community workers |

### 6.3 Certification & Credentialing

| Credential | Validity | Renewal |
|------------|----------|---------|
| **CCDP Certificate** | 2 years | Re-accreditation application + annual compliance returns |
| **Data Protection Officer (DPO) Badge** | 2 years | Annual CPD (4 hours data protection training) |
| **Trauma-Informed Practitioner Badge** | 2 years | Annual supervision record; refresher training |
| **Technical Operator Badge (Tier 1)** | 2 years | Annual security audit; API compliance test |
| **Community Validator Status** | 3 years | Community advisory board reappointment |

---

## 7. COMPLIANCE, AUDIT & ENFORCEMENT

### 7.1 Annual Compliance Return

Every CCDP must submit an **Annual Compliance Return** by 31 March each year:

| Section | Content |
|---------|---------|
| **Data Submission Metrics** | Number of cases submitted; data completeness rate; timeliness (average days from incident to submission); opt-out rate |
| **Data Quality Metrics** | Validation pass rate; deduplication match rate; correction rate (errors found and fixed) |
| **Governance Update** | Board changes; staff turnover; financial health; insurance status; any regulatory investigation |
| **Training Record** | Staff trained; badges held; refresher completion; new staff onboarding |
| **Community Feedback** | Service user complaints; opt-out requests; community advisory board minutes; narrative validation |
| **Technical Security** | Penetration test results (Tier 1); access control review; encryption audit; breach log (nil if none) |
| **Equality Monitoring** | Staff diversity; service user diversity; accessibility improvements; language access expansion |

### 7.2 Audit Schedule

| Tier | Audit Type | Frequency | Scope | Auditor |
|------|------------|-----------|-------|---------|
| **Tier 1** | Full on-site audit | Annual | All 6 CDM modules; pseudonymisation process; IT security; victim consent records; community validation | Independent auditor contracted by HRB |
| **Tier 1** | Penetration test | Annual | API endpoints; local database; encryption; access controls | Certified penetration tester |
| **Tier 2** | Sample audit | Annual | 30% random sample of cases; web portal accuracy; consent records; community validation | HRB officer + community rep |
| **Tier 2** | Desk review | Annual | Compliance return; financial health; training records | HRB officer |
| **Tier 3** | Light-touch review | Annual | Questionnaire; phone interview; community reference check | HRB officer |
| **All Tiers** | DPC compliance spot-check | Biennial (random 20% of CCDPs) | GDPR compliance; anonymisation effectiveness; breach protocol | DPC officer |

### 7.3 Escalation & Sanctions

| Issue | First Response | Escalation | Sanction |
|-------|---------------|------------|----------|
| **Late submission** | Reminder; 14-day extension | Formal warning; mandatory mentoring | Suspension of data rights until compliance |
| **Data quality failure** (validation rejection >20%) | Technical support; re-training | Conditional accreditation; quarterly review | Downgrade to Tier 2 or 3 |
| **Consent breach** (victim not informed of national use) | Immediate investigation; victim notification | Conditional accreditation; DPC notification | Suspension pending investigation |
| **Pseudonymisation failure** (raw identifiers transmitted) | Immediate system lockout; forensic audit | DPC notification; Oversight Board review | Revocation of Tier 1 status; mandatory re-application at Tier 2 |
| **Safeguarding failure** | Tusla notification; immediate suspension | Police notification if criminal | Immediate revocation; 5-year ban |
| **Conflict of interest discovered** | Investigation | Oversight Board hearing | Revocation; 2-year ban; public notification |
| **Breach of DPA** | Legal review; corrective action plan | DPC enforcement | Financial penalty; revocation; liability |

### 7.4 Revocation & Appeals

| Stage | Actor | Timeline | Outcome |
|-------|-------|----------|---------|
| **Investigation** | HRB Compliance Officer | 4 weeks | Findings report; recommended action |
| **Sanction Decision** | HRB Head of Accreditation | 2 weeks | Written decision; sanction applied |
| **Appeal to Oversight Board** | Independent sub-committee | 8 weeks | Uphold, modify, or overturn sanction |
| **Judicial Review** | Courts | As per law | If statutory framework exists |

**Public Notification:** Revocations for safeguarding failure or conflict of interest are published on the NSHD website (organisation name + reason + date). Revocations for technical or procedural failures are not published (internal learning).

---

## 8. RIGHTS, BENEFITS & OBLIGATIONS

### 8.1 What CCDPs Receive

| Benefit | Tier 1 | Tier 2 | Tier 3 |
|---------|--------|--------|--------|
| **Certificate & public listing** | ✓ | ✓ | ✓ |
| **Use of "Certified Data Partner" badge** | ✓ | ✓ | ✓ |
| **Access to national benchmarking data** | ✓ (detailed) | ✓ (anonymised) | ✓ (public dashboard only) |
| **Priority access to training & conferences** | ✓ | ✓ | ✓ |
| **Technical support (helpdesk)** | ✓ (dedicated) | ✓ (shared) | ✓ (email only) |
| **Funding eligibility** | ✓ (grant streams) | ✓ (grant streams) | ✓ (small grants) |
| **Influence on national policy** | ✓ (Community Advisory Board seat) | ✓ (advisory consultation) | ✓ (annual consultation) |
| **Automated alerts** | ✓ (real-time incident alerts in service area) | ✓ (weekly digest) | ✓ (monthly newsletter) |
| **Deduplication feedback** | ✓ (notified if client appears in other systems) | ✗ | ✗ |
| **CGE model input** | ✓ (organisation-level data feeds into national model) | ✓ (aggregated contribution) | ✗ |

### 8.2 What CCDPs Must Provide

| Obligation | Tier 1 | Tier 2 | Tier 3 |
|------------|--------|--------|--------|
| **Submit data per CDM** | ✓ (pseudonymised) | ✓ (aggregated) | ✓ (community-level only) |
| **Meet submission deadlines** | ✓ (14 days) | ✓ (30 days) | ✓ (ad hoc / quarterly) |
| **Maintain GDPR compliance** | ✓ | ✓ | ✓ |
| **Attend training** | ✓ (initial + annual refresher) | ✓ (initial + bi-annual) | ✓ (initial + annual awareness) |
| **Host community validation** | ✓ (annual) | ✓ (annual) | ✓ (biennial) |
| **Submit compliance return** | ✓ (annual) | ✓ (annual) | ✓ (annual questionnaire) |
| **Permit audit** | ✓ (full + penetration) | ✓ (sample + desk) | ✓ (light-touch) |
| **Maintain insurance** | ✓ | ✓ | ✓ (public liability) |
| **Report breaches** | ✓ (24 hours) | ✓ (24 hours) | ✓ (48 hours) |
| **Participate in research** | ✓ (if requested) | ✓ (if requested) | Optional |

---

## 9. COST STRUCTURE & FUNDING

### 9.1 Accreditation Fees

| Item | Tier 1 | Tier 2 | Tier 3 |
|------|--------|--------|--------|
| **Application fee** | €500 | €250 | €0 (free) |
| **Annual accreditation fee** | €750 | €400 | €0 (free) |
| **Full audit cost** | Covered by NSHD operating budget | Covered by NSHD operating budget | Covered by NSHD operating budget |
| **Training cost** | Covered by NSHD operating budget | Covered by NSHD operating budget | Covered by NSHD operating budget |
| **Technical setup (Tier 1)** | Organisation bears API development cost (€5K–€15K) or uses CSO-provided open-source client | N/A | N/A |
| **Web portal (Tier 2)** | N/A | Free (CSO-provided) | N/A |

**Rationale:** Tier 3 organisations are typically unfunded volunteer groups. Charging fees would exclude them, creating data gaps in rural and marginalised communities. Tier 1 fees reflect their capacity and the cost of technical audit.

### 9.2 Funding Streams for CCDPs

Accredited NGOs become eligible for **dedicated funding streams**:

| Stream | Amount | Purpose | Eligibility |
|--------|--------|---------|-------------|
| **Data Infrastructure Grant** | €10K–€30K | CMS upgrade; encryption; staff training; IT security | Tier 1 & 2 |
| **Community Resilience Grant** | €25K–€100K | Acoustic security; safe space creation; trauma programming | All tiers (via Local Authority) |
| **Research Partnership Fund** | €15K–€50K | Participate in ESRI longitudinal studies; co-design surveys; community-based participatory research | Tier 1 & 2 |
| **Capacity Building Bursary** | €5K–€15K | Hire temporary data staff; contract IT support; accessibility audit | Tier 2 & 3 |
| **National Victim Compensation Fund** | Variable | Direct compensation to victims referred by CCDP | All tiers (victims they support) |

### 9.3 Cost Recovery

The accreditation framework is designed to be **cost-neutral to the exchequer** over 5 years:
- Fees from Tier 1 & 2: ~€35K/year (estimated 40 Tier 1 + 60 Tier 2)
- Reduced duplication: If NGO data prevents even 5% of victims from being missed, the national cost saving (5% of €187M direct impact = €9.35M) far exceeds the accreditation operating cost (~€150K/year for NGO-specific oversight)
- Leveraged funding: EU Horizon Europe; Council of Europe; IHREC core funding; philanthropic (e.g., Community Foundation for Ireland)

---

## 10. GOVERNANCE & OVERSIGHT

### 10.1 NGO Accreditation Committee

A sub-committee of the National Sonic Harm Oversight Board:

| Seat | Role | Organisation Type |
|------|------|-------------------|
| **Chair** | Independent chair (no NGO affiliation) | Retired judge / senior civil servant |
| **Vice-Chair** | HRB Director of Research | Statutory |
| **Member** | IHREC Commissioner (Equality) | Statutory |
| **Member** | CSO Principal Statistician | Statutory |
| **Member** | Tier 1 NGO representative (rotating: 2-year term) | RCNI / Women's Aid / LGBT Ireland / Pavee Point / DFI (elected by CCDP cohort) |
| **Member** | Tier 2 NGO representative (rotating) | Regional organisation (elected) |
| **Member** | Tier 3 NGO representative (rotating) | Community group (elected) |
| **Member** | Community representative (LGBTQ+) | Independent |
| **Member** | Community representative (Traveller) | Independent |
| **Member** | Community representative (Disability) | Independent |
| **Member** | Data Protection expert | Independent |
| **Secretariat** | HRB Accreditation Unit | Staffed |

**Functions:**
- Set accreditation policy
- Hear appeals
- Approve Tier 1 technical standards
- Allocate funding streams
- Review annual compliance returns
- Recommend CDM updates

### 10.2 Community Advisory Board (CAB)

Separate from the Accreditation Committee, the CAB ensures **victim voice and cultural validity**:

| Cohort | Representatives | Function |
|--------|-----------------|----------|
| **LGBTQ+** | 2 reps (1 from LGBT Ireland/TENI; 1 independent) | Validate LGBTQ+-specific findings; review narrative; flag underreporting |
| **Traveller** | 2 reps (1 from Pavee Point; 1 independent halting site resident) | Validate Traveller findings; ensure collective harm captured; flag racism |
| **Disability** | 2 reps (1 from DFI; 1 independent activist) | Validate disability findings; ensure accessibility; flag institutional settings |
| **Migrant/Refugee** | 2 reps (1 from Nasc/IRC; 1 independent) | Validate migrant findings; ensure language access; flag Direct Provision |
| **Women** | 1 rep (from Women's Aid / RCNI) | Validate GBV integration; ensure coercive control captured |
| **Men** | 1 rep (from Men's Aid) | Validate male victim findings; ensure gender-inclusive framing |
| **Youth** | 1 rep (under 25; from BeLonG To / youth org) | Validate minor/young adult findings; ensure CAMHS relevance |
| **Older Persons** | 1 rep (from Age Action / TILDA) | Validate elder victim findings; ensure ageism captured |
| **Rural** | 1 rep (from rural community development org) | Validate rural isolation findings; ensure service access gaps captured |
| **Faith** | 1 rep (interfaith; from minority religious community) | Validate religious minority findings; ensure cultural/religious harm captured |

**CAB Powers:**
- Veto publication of national report if cultural validity concerns are unresolved (suspension, not permanent block — must be resolved within 30 days)
- Mandate additional community-specific surveys if gaps identified
- Require Oversight Board to hear community testimony before policy recommendations are finalised

---

## 11. DOCUMENT CONTROL

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | June 2026 | National Assessment Working Group | Initial NGO Accreditation Framework |

**Companion Documents:**
- Federated Data Protocol — National Sonic Harm Dashboard (v1.0)
- Sonic Harm EIA Template — Ireland (Local Level, v1.0)
- National Adaptation Supplement (v1.0)
- National Worked Example — Ireland 2025 (v1.0)
- Cork City Worked Example (Local Demonstration, v1.0)

**Next Review:** Following first accreditation cycle (Month 12 of Phase 2 Pilot).

---

*This framework is designed for the Republic of Ireland. For all-island implementation, alignment with Northern Ireland charity regulation (Charity Commission for Northern Ireland), UK GDPR, and NI voluntary sector infrastructure (e.g., NICVA) would be required.*
