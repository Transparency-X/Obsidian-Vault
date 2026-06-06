# Federated Data Protocol: Sonic Harm National Dashboard
## Republic of Ireland — 31 Local Authorities → National Synthesis

**Version:** 1.0  
**Date:** June 2026  
**Status:** Operational Protocol (Technical + Governance)  
**Governance:** National Sonic Harm Oversight Board (proposed statutory)  
**Technical Authority:** Central Statistics Office (CSO) + Health Research Board (HRB)  
**Data Protection:** Data Protection Commission (DPC) pre-consultation  
**Companion Documents:** 
- Sonic Harm EIA Template — Ireland (Local Level, v1.0)
- National Adaptation Supplement (v1.0)
- National Worked Example — Ireland 2025 (v1.0)

---

## 1. EXECUTIVE SUMMARY

This protocol establishes the **technical architecture, governance rules, and operational workflows** required for 31 Irish local authorities to conduct Sonic Harm Economic Impact Assessments using the standard local template, and to feed validated, deduplicated, and harmonised data into a single **National Sonic Harm Dashboard** (NSHD).

**Core Principle:** *Standardise inputs, federate collection, validate regionally, synthesise nationally.*

| Layer | Actor | Function | Output |
|-------|-------|----------|--------|
| **Local (L1)** | 31 Local Authorities + HSE CHOs + Garda Divisions + NGO partners | Data collection using standard template; victim identification; incident logging | Validated Local Assessment Package (LDAP) |
| **Regional (L2)** | 8 HSE Community Healthcare Organisation (CHO) regions + Garda regions | Aggregation of LDAPs; cross-border deduplication within region; quality assurance | Regional Synthesis Report (RSR) |
| **National (L3)** | CSO + HRB + IHREC + Oversight Board | National aggregation; statistical harmonisation; CGE modelling; dashboard publication | National Sonic Harm Dashboard + Annual Report |

---

## 2. GOVERNANCE ARCHITECTURE

### 2.1 Three-Tier Governance Model

```
[NATIONAL SONIC HARM OVERSIGHT BOARD]
         ↓ Sets standards, audits, publishes
    [NATIONAL DATA STEWARD — CSO]
         ↓ Maintains Common Data Model, APIs, dashboard
    [REGIONAL DATA HUBS — 8 CHO Regions]
         ↓ Coordinates local authorities, deduplicates, validates
    [LOCAL DATA COLLECTORS — 31 Local Authorities + NGOs]
         ↓ Collects victim data, incident logs, costs, MCA surveys
```

### 2.2 Roles & Responsibilities Matrix

| Role | Organisation | Responsibilities | Mandate |
|------|-------------|------------------|---------|
| **National Data Steward** | CSO (with HRB technical support) | Common Data Model (CDM) maintenance; API gateway; national dashboard; statistical disclosure control; GDPR compliance architecture; data retention policy | Statistics Act 1993; GDPR; Code of Practice for Official Statistics |
| **Regional Data Hub Lead** | HSE CHO Director (8 regions) + Garda Chief Superintendent | Coordinate local authorities within region; run regional deduplication algorithm; validate LDAP completeness; submit RSR to national | Service Level Agreement (SLA) with Oversight Board |
| **Local Data Collector** | Local Authority (Chief Executive or designated officer) | Lead local assessment; convene local multi-agency group (HSE, Garda, NGOs); complete template; submit LDAP to regional hub | Local Government Act 2001 (as amended); Section 38/39 service agreements |
| **Community Data Partner** | Accredited NGOs (RCNI, Women's Aid, Men's Aid, LGBT Ireland, TENI, BeLonG To, Pavee Point, DFI, etc.) | Submit victim contact data (pseudonymised); provide community-level MCA input; validate local findings | Accreditation by Oversight Board; data sharing agreement (DSA) with CSO |
| **Technical Service Provider** | HRB or contracted research institute | Algorithm development (deduplication, imputation); CGE model integration; dashboard UX/UI; helpdesk | Procurement contract; peer-reviewed methodology |
| **Quality Assurance Panel** | Independent academic peer review (ESRI, universities) | Audit 10% of LDAPs annually; validate methodology; assess bias; publish methodology notes | Terms of Reference from Oversight Board |
| **Data Protection Officer** | DPC liaison + CSO DPO | GDPR compliance audits; data breach protocol; anonymisation standards; victim consent architecture | GDPR; Data Protection Act 2018 |

### 2.3 Accreditation & Capacity Grading

Local authorities and NGOs vary in capacity. The protocol uses a **Capacity Grading System** to tailor support:

| Grade | Criteria | Local Authorities (Examples) | Support Package |
|-------|----------|------------------------------|-----------------|
| **A — High Capacity** | Dedicated research unit; existing data sharing agreements; prior RIA experience; >50 staff | Dublin City, Cork City, Galway City, Fingal, Dún Laoghaire | Standard protocol; minimal hand-holding; peer mentor role |
| **B — Moderate Capacity** | Part-time research officer; some data access; limited prior assessment experience | Kerry, Limerick, Tipperary, Waterford, Wicklow, Kildare, Meath | Enhanced training; 2-day on-site setup; monthly check-ins; template pre-population |
| **C — Low Capacity** | No dedicated research staff; limited data access; small rural authority | Longford, Leitrim, Cavan, Monaghan, Offaly, Laois | Full CSO/HRB embedded support; remote data entry service; NGO partnership mandatory; simplified rapid-assessment option available |

**Rule:** All Grade C authorities must partner with at least one accredited NGO and one academic institution (e.g., via TU/IoT regional engagement) to complete their LDAP.

---

## 3. COMMON DATA MODEL (CDM)

### 3.1 Core Principle: "One Field, One Meaning, One Format"

Every local authority must populate the same fields, with the same definitions, in the same formats. No local variants permitted without Oversight Board approval.

### 3.2 CDM Schema — Local Assessment Package (LDAP)

The LDAP is the standardised data payload submitted by each local authority. It comprises **6 data modules** mapping directly to the local template:

#### Module A: Incident Registry (Mandatory)

| Field | Data Type | Format / Validation | Source | Privacy |
|-------|-----------|---------------------|--------|---------|
| `incident_id` | String | `SHA-[LA_CODE]-[YYYY]-[NNNN]` (e.g., `SHA-DCC-2025-0047`) | Local Authority generated | Non-sensitive |
| `date_of_incident` | Date | ISO 8601 (`YYYY-MM-DD`); must be within reporting period | Garda / Victim report | Non-sensitive |
| `time_of_incident` | Time | `HH:MM` (24h); optional | Garda / Victim | Non-sensitive |
| `location_ed` | String | CSO Electoral Division code (3,409 valid codes) | CSO GeoDirectory | Non-sensitive |
| `location_lea` | String | CSO Local Electoral Area code (166 valid codes) | Derived from ED | Non-sensitive |
| `location_county` | String | ISO 3166-2:IE county code (31 valid) | Derived from ED | Non-sensitive |
| `location_urban_rural` | Enum | `URBAN` / `RURAL` / `RURAL_ISOLATED` | CSO settlement hierarchy | Non-sensitive |
| `harm_type` | Enum | `TORTURE` / `ACOUSTIC_VIOLENCE` / `ENVIRONMENTAL` / `CULTURAL` / `STATE_INSTITUTIONAL` / `UNCLASSIFIED` | Legal review panel (for TORTURE) / Local assessor | Non-sensitive |
| `severity_tier` | Integer | `1`, `2`, `3`, `4` (validated against harm_type) | Template rules | Non-sensitive |
| `duration_hours` | Decimal | `0.5` to `8760` (max 1 year); 0.5h increments | Victim / witness / Garda | Non-sensitive |
| `device_type` | Enum | `DIRECTED_HIGH_FREQ` / `VEHICLE_MOUNTED_LOW_FREQ` / `INDUSTRIAL_SOUND_SYSTEM` / `EXPLOSIVE_ACOUSTIC` / `UNKNOWN` / `OTHER` | Forensic / Garda | Non-sensitive |
| `motivation_hate` | Boolean | `TRUE` / `FALSE` / `UNKNOWN` | Garda investigation / victim testimony | Non-sensitive |
| `protected_characteristic` | Array[Enum] | One or more of: `GENDER`, `CIVIL_STATUS`, `FAMILY_STATUS`, `SEXUAL_ORIENTATION`, `RELIGION`, `AGE`, `DISABILITY`, `RACE`, `TRAVELLER`, `NONE` | Victim self-identification / Garda | **Sensitive** — pseudonymised |
| `reporting_status` | Enum | `REPORTED_GARDA` / `REPORTED_HSE` / `REPORTED_NGO` / `MULTIPLE` / `UNREPORTED` | Administrative matching | Non-sensitive |
| `evidence_ref` | String | URL or file reference to secure evidence repository | Local secure storage | Non-sensitive |

#### Module B: Victim Registry (Mandatory; Pseudonymised)

| Field | Data Type | Format / Validation | Privacy Level |
|-------|-----------|---------------------|---------------|
| `victim_pseudo_id` | String | `V-[SHA256_HASH]` — SHA-256 hash of `DOB + ED + SEX + INITIALS` | **Pseudonymised** |
| `incident_id` | String | Foreign key to Module A | Non-sensitive |
| `age_at_incident` | Integer | `0`–`120` | **Sensitive** — aggregated before submission |
| `gender` | Enum | `MALE` / `FEMALE` / `NON_BINARY` / `OTHER` / `PREFER_NOT_SAY` | **Sensitive** — aggregated |
| `lgbtq_identity` | Enum | `YES` / `NO` / `PREFER_NOT_SAY` | **Sensitive** — aggregated |
| `disability_status` | Enum | `YES` / `NO` / `PREFER_NOT_SAY` | **Sensitive** — aggregated |
| `ethnicity` | Enum | `IRISH` / `IRISH_TRAVELLER` / `OTHER_WHITE_EU` / `BLACK` / `ASIAN` / `OTHER` / `PREFER_NOT_SAY` | **Sensitive** — aggregated |
| `ses_quintile` | Enum | `Q1` / `Q2` / `Q3` / `Q4` / `Q5` / `UNKNOWN` | Non-sensitive (Pobal index) |
| `housing_status` | Enum | `OWNER` / `PRIVATE_RENT` / `SOCIAL_HOUSING` / `HAP` / `HOMELESS` / `SHELTER` / `DIRECT_PROVISION` / `OTHER` | **Sensitive** — aggregated |
| `victim_type` | Enum | `DIRECT` / `WITNESS` / `SECONDARY` (family/carer) | Non-sensitive |
| `healthcare_contact` | Boolean | `TRUE` / `FALSE` | Non-sensitive |
| `justice_contact` | Boolean | `TRUE` / `FALSE` | Non-sensitive |
| `ngo_contact` | Boolean | `TRUE` / `FALSE` | Non-sensitive |
| `days_absent_work` | Integer | `0`–`365` | Non-sensitive |
| `days_presenteeism` | Integer | `0`–`365` | Non-sensitive |
| `job_lost` | Boolean | `TRUE` / `FALSE` | Non-sensitive |
| `ptsd_diagnosed` | Boolean | `TRUE` / `FALSE` / `PENDING` | Non-sensitive |
| `permanent_injury` | Boolean | `TRUE` / `FALSE` | Non-sensitive |
| `fatality` | Boolean | `TRUE` / `FALSE` | Non-sensitive |
| `compensation_sought` | Boolean | `TRUE` / `FALSE` | Non-sensitive |

**Aggregation Rule:** Before LDAP submission, victim-level data in Module B is **pre-aggregated** by the local authority into the demographic tables required by the template (e.g., "Age 0–17: 8 victims"). Individual victim records are **NOT** transmitted to the national dashboard. Only pseudonymised summary records are submitted for deduplication purposes.

#### Module C: Financial Costs (Mandatory)

| Field | Data Type | Unit | Validation |
|-------|-----------|------|------------|
| `cost_healthcare_acute` | Decimal | EUR | ≥ 0 |
| `cost_healthcare_mh` | Decimal | EUR | ≥ 0 |
| `cost_healthcare_chronic` | Decimal | EUR | ≥ 0 |
| `cost_justice_garda` | Decimal | EUR | ≥ 0 |
| `cost_justice_forensic` | Decimal | EUR | ≥ 0 |
| `cost_justice_courts` | Decimal | EUR | ≥ 0 |
| `cost_justice_prison` | Decimal | EUR | ≥ 0 |
| `cost_justice_legalaid` | Decimal | EUR | ≥ 0 |
| `cost_victimsupport_ngo` | Decimal | EUR | ≥ 0 |
| `cost_victimsupport_state` | Decimal | EUR | ≥ 0 |
| `cost_productivity_absent` | Decimal | EUR | ≥ 0 |
| `cost_productivity_present` | Decimal | EUR | ≥ 0 |
| `cost_productivity_jobloss` | Decimal | EUR | ≥ 0 |
| `cost_productivity_education` | Decimal | EUR | ≥ 0 |
| `cost_productivity_carer` | Decimal | EUR | ≥ 0 |
| `total_direct_cost` | Decimal | EUR | Auto-calculated; must equal sum of above |
| `cost_methodology` | Enum | `BOTTOM_UP` / `TOP_DOWN_PROXY` / `HYBRID` | |
| `cost_confidence` | Enum | `HIGH` / `MEDIUM` / `LOW` | |
| `cost_data_sources` | Array[String] | e.g., `["HSE_HIPE", "GARDA_PULSE", "COURTS_SERVICE"]` | |

#### Module D: Non-Financial MCA (Mandatory)

| Field | Data Type | Format | Validation |
|-------|-----------|--------|------------|
| `mca_physical_health` | Integer | `0`–`5` | |
| `mca_mental_health` | Integer | `0`–`5` | |
| `mca_community_cohesion` | Integer | `0`–`5` | |
| `mca_cultural_heritage` | Integer | `0`–`5` | |
| `mca_institutional_trust` | Integer | `0`–`5` | |
| `mca_dignity_autonomy` | Integer | `0`–`5` | |
| `mca_intergenerational` | Integer | `0`–`5` | |
| `mca_environmental` | Integer | `0`–`5` | |
| `mca_overall_score` | Decimal | `0.00`–`5.00` | Auto-calculated from weighted criteria |
| `mca_narrative` | Text | Max 2,000 chars | Plain English summary |
| `mca_sample_size` | Integer | ≥ 1 | Number of survey respondents |
| `mca_sampling_method` | Enum | `CENSUS` / `RANDOM` / `STRATIFIED` / `CONVENIENCE` / `SNOWBALL` | |
| `mca_response_rate` | Decimal | `0.00`–`1.00` | |
| `mca_community_validation` | Boolean | `TRUE` / `FALSE` | Community advisory panel reviewed? |

#### Module E: Equity & Distributional (Mandatory)

| Field | Data Type | Format |
|-------|-----------|--------|
| `equity_gender_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_lgbtq_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_disability_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_traveller_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_ethnicity_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_age_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_ses_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_housing_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_rural_disproportionate` | Boolean | `TRUE` / `FALSE` |
| `equity_weighted_score` | Decimal | `0.00`–`5.00` |
| `highest_equity_group` | String | Free text |
| `equity_narrative` | Text | Max 1,500 chars |

#### Module F: Recommendations & Metadata (Mandatory)

| Field | Data Type | Format |
|-------|-----------|--------|
| `rec_restitution` | Text | Max 500 chars |
| `rec_rehabilitation` | Text | Max 500 chars |
| `rec_compensation` | Text | Max 500 chars |
| `rec_satisfaction` | Text | Max 500 chars |
| `rec_non_repetition` | Text | Max 500 chars |
| `la_code` | String | ISO 3166-2:IE LA code |
| `la_grade` | Enum | `A` / `B` / `C` |
| `assessment_lead` | String | Name + email |
| `assessment_date` | Date | ISO 8601 |
| `submission_date` | Date | ISO 8601 |
| `data_completeness` | Decimal | `0.00`–`1.00` (auto-calculated) |
| `qa_passed` | Boolean | `TRUE` / `FALSE` |
| `qa_notes` | Text | Max 1,000 chars |

### 3.3 Data Validation Rules (Automated)

**Hard Rules (LDAP rejected if violated):**
1. `total_direct_cost` must equal sum of all cost fields (±€0.01 tolerance).
2. `severity_tier` must be `1` if `harm_type` = `TORTURE`; `2` if `ACOUSTIC_VIOLENCE`; `3` if `ENVIRONMENTAL`; `2` or `3` if `CULTURAL`.
3. `location_ed` must be a valid CSO 2022 Electoral Division code.
4. `date_of_incident` must fall within the declared reporting period.
5. `mca_overall_score` must equal weighted sum of 8 criteria (weights: 15/20/15/10/10/15/10/5).
6. `victim_pseudo_id` must be a valid SHA-256 hash format (64 hex chars).
7. `incident_id` must be unique nationally (checked against national registry).

**Soft Rules (Warning issued; LDAP accepted with flag):**
1. `cost_confidence` = `LOW` and `cost_methodology` = `TOP_DOWN_PROXY` → flag for regional review.
2. `mca_sample_size` < 30 → flag as "low statistical power".
3. `data_completeness` < 0.85 → flag for follow-up.
4. `equity_weighted_score` > 4.5 but no recommendations flagged as "emergency" → advisory note.
5. No `TORTURE` incidents reported but NGO data suggests severe harm → trigger legal review panel.

---

## 4. TECHNICAL ARCHITECTURE

### 4.1 System Topology

```
┌─────────────────────────────────────────────────────────────────────┐
│                    NATIONAL SONIC HARM DASHBOARD                     │
│              (CSO Secure Environment / GovTech Cloud)               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  Aggregate   │  │    CGE       │  │   Visualise  │             │
│  │   Engine     │  │   Model      │  │   / Report   │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│         ↑                  ↑                  ↑                       │
│    ┌────────┐         ┌────────┐        ┌────────┐                │
│    │  CSO   │         │  ESRI  │        │  IHREC │                │
│    │  API   │         │ CGE-IRL│        │  Portal│                │
│    └────────┘         └────────┘        └────────┘                │
└─────────────────────────────────────────────────────────────────────┘
                              ↑
                    ┌─────────────────┐
                    │  NATIONAL DATA    │
                    │  STEWARD (CSO)    │
                    │  — API Gateway —  │
                    └─────────────────┘
                              ↑
        ┌─────────────────────┼─────────────────────┐
        ↑                     ↑                     ↑
   ┌─────────┐          ┌─────────┐          ┌─────────┐
   │ REGION 1│          │ REGION 2│          │ REGION 8│
   │ Dublin  │          │ Cork    │          │ Donegal │
   │ (3 LAs) │          │ (2 LAs) │          │ (3 LAs) │
   └─────────┘          └─────────┘          └─────────┘
        ↑                     ↑                     ↑
   ┌─────────┐          ┌─────────┐          ┌─────────┐
   │  LA 1   │          │  LA 4   │          │  LA 29  │
   │  LA 2   │          │  LA 5   │          │  LA 30  │
   │  LA 3   │          │  ...    │          │  LA 31  │
   └─────────┘          └─────────┘          └─────────┘
```

### 4.2 API Specification (RESTful JSON)

**Base URL:** `https://api.sonicharm.gov.ie/v1/` (GovTech Cloud / HSE NIMIS secure enclave)

**Authentication:** OAuth 2.0 + mTLS (mutual TLS) certificates issued by CSO.

**Endpoints:**

| Endpoint | Method | Purpose | Actor |
|----------|--------|---------|-------|
| `/ldap/submit` | POST | Submit Local Assessment Package | Local Authority (Grade A/B) |
| `/ldap/bulk` | POST | Batch submit multiple LDAPs (JSON Lines format) | Regional Hub |
| `/ldap/status/{la_code}` | GET | Check validation status of submission | Local Authority |
| `/ldap/retrieve/{la_code}` | GET | Retrieve own submitted LDAP (read-only) | Local Authority |
| `/rsr/submit` | POST | Submit Regional Synthesis Report | Regional Hub Lead |
| `/dedup/query` | POST | Query national deduplication engine (returns match probability) | Regional Hub |
| `/dashboard/aggregate` | GET | Retrieve national aggregated metrics (public) | Public / Media |
| `/dashboard/detailed` | GET | Retrieve detailed national data (authorised) | Oversight Board / IHREC / ESRI |
| `/dashboard/county/{county_code}` | GET | County-level dashboard view | Local Authority / Public |
| `/dashboard/equity` | GET | Equity-weighted national heat map | IHREC / Public |
| `/qa/audit/{la_code}` | GET | Retrieve QA audit trail for local authority | QA Panel / Oversight Board |
| `/metadata/cdm` | GET | Retrieve current Common Data Model schema | All |
| `/metadata/validation` | GET | Retrieve current validation rule set | All |
| `/metadata/codes` | GET | Retrieve reference data (ED codes, LA codes, harm types) | All |

**Rate Limiting:**
- Local Authority: 100 requests/day
- Regional Hub: 1,000 requests/day
- National Dashboard (public): 10 requests/minute
- National Dashboard (authorised): 500 requests/day

### 4.3 Data Flow Workflow

**Step 1: Local Collection (Months 1–3 of reporting cycle)**
- Local Authority convenes multi-agency group.
- Data entered into local template (Excel / web form / API client).
- Module B (Victim Registry) aggregated locally; pseudonymised IDs generated.
- Module A–F completed.
- Local QA check against validation rules (automated tool provided by CSO).

**Step 2: Local Submission (Month 3)**
- Local Authority submits LDAP via API or secure file upload (SFTP).
- CSO API Gateway validates against hard rules.
- If rejected: error report returned within 24 hours; local authority has 14 days to resubmit.
- If accepted: LDAP enters Regional Hub queue.

**Step 3: Regional Deduplication (Months 4–5)**
- Regional Hub (8 CHO regions) receives all LDAPs from constituent LAs.
- **Deduplication Algorithm** runs on pseudonymised victim IDs (`victim_pseudo_id`):
  - Exact hash match = same victim
  - Probabilistic match (Levenshtein on DOB+ED+SEX+INITIALS hash) = potential duplicate
  - Regional Hub manually reviews probabilistic matches (>90% confidence auto-accept; 70–90% manual review; <70% reject).
- Cross-border incidents (victim in County A, incident in County B) resolved by "victim residence" rule.
- Regional Synthesis Report (RSR) generated: aggregated costs, weighted MCA, equity analysis.
- RSR submitted to National Data Steward.

**Step 4: National Harmonisation (Month 6)**
- CSO receives 8 RSRs.
- National-level deduplication (same algorithm, national scale).
- Statistical disclosure control applied: small cell suppression (n<5 rounded to nearest 5); geographic aggregation if needed.
- CGE model shocked with national cost vector.
- National dashboard populated.
- Oversight Board reviews draft.

**Step 5: Publication (Month 7)**
- National Sonic Harm Dashboard launched (public-facing).
- Annual National Assessment Report published (PDF + interactive web).
- Local authorities receive their own dashboard view + national comparison benchmarks.
- Grade C authorities receive enhanced support package for next cycle.

### 4.4 Deduplication Algorithm Specification

**Purpose:** Prevent double-counting of victims who appear in multiple systems (HSE + Garda + NGO) or across county boundaries.

**Input:** Pseudonymised victim records from all 31 LDAPs.

**Step 1: Exact Match**
- Match on `victim_pseudo_id` (SHA-256 hash).
- If exact match: merge records; flag as `DEDUP_EXACT`.

**Step 2: Probabilistic Match**
- For non-exact matches, compare:
  - `age_at_incident` (±1 year tolerance)
  - `gender` (exact)
  - `location_ed` (exact or adjacent ED)
  - `incident_date` (±7 days)
  - `harm_type` (exact or same tier)
- Calculate Jaccard similarity on `protected_characteristic` array.
- Weighted score: `match_score = 0.3*age + 0.2*gender + 0.2*ed + 0.2*date + 0.1*harm`
- Thresholds:
  - `≥ 0.90`: Auto-merge; flag `DEDUP_PROB_HIGH`
  - `0.70–0.89`: Manual review by Regional Hub; flag `DEDUP_PROB_MED`
  - `< 0.70`: Treat as distinct; flag `DEDUP_DISTINCT`

**Step 3: National Reconciliation**
- CSO runs national pass on all regional outputs.
- Resolves inter-regional duplicates (e.g., victim moved from Dublin to Cork).
- Final national victim count = unique pseudonymised IDs + probabilistic merges.

**Audit Trail:** Every deduplication decision logged with `match_id`, `score`, `decision`, `reviewer` (if manual), `timestamp`.

---

## 5. QUALITY ASSURANCE PROTOCOL

### 5.1 QA Tiers

| Tier | Frequency | Actor | Method | Coverage |
|------|-----------|-------|--------|----------|
| **Tier 1: Automated Validation** | Every LDAP submission | CSO API Gateway | Hard/soft rule validation | 100% of submissions |
| **Tier 2: Regional Review** | Every RSR | Regional Hub Lead + independent officer | Completeness check; plausibility check; cross-reference with administrative data | 100% of RSRs |
| **Tier 3: National Audit** | Annual | QA Panel (ESRI + universities) | Random sample of 10% of LDAPs; deep-dive on 3 Grade C authorities; methodology review; bias assessment | 10% of LDAPs; 100% of Grade C |
| **Tier 4: Community Validation** | Annual | Community Advisory Board (LGBTQ+, Traveller, disability, migrant reps) | Review findings for cultural validity; check for underreporting; validate MCA narratives | 100% of national reports |
| **Tier 5: DPC Compliance Audit** | Biennial | Data Protection Commission | GDPR compliance; anonymisation effectiveness; breach protocol test | 100% of system |

### 5.2 Plausibility Checks (Regional Level)

For each LDAP, the Regional Hub must verify:

1. **Cost plausibility:** Is total direct cost within ±30% of the national worked example's per-victim average (€26,300/victim)? If outside range, require written justification.
2. **Victim-to-incident ratio:** Is ratio between 1.0 and 5.0? If >5.0, flag for mass casualty or data error. If <1.0, flag for missing victims.
3. **MCA plausibility:** Does MCA overall score correlate with severity tier distribution? (Tier 1-heavy should score >4.0; Tier 3-heavy should score <3.0).
4. **Equity plausibility:** If LGBTQ+ or Traveller populations are underrepresented vs. community base rates, flag for underreporting / outreach failure.
5. **Temporal plausibility:** Are incidents distributed across the year, or clustered in a single week? Clustering may indicate data dump or single event fragmentation.

### 5.3 Imputation Protocol for Missing Data

**Rule:** Imputation is permitted only at Regional and National levels, never at Local level. Local authorities must report what they know; gaps are filled upstream.

| Missing Data Type | Imputation Method | Level Applied |
|-------------------|-------------------|---------------|
| Missing cost category (e.g., no justice cost data) | Mean imputation from same-grade LAs in same region | Regional |
| Missing MCA criterion | Regression imputation from other 7 criteria + severity tier | Regional |
| Missing county (no LDAP submitted) | Hot-deck imputation from demographically matched county | National |
| Missing victim demographic | Proportional allocation from known victim distribution | Regional |
| Missing time series | Linear interpolation (if 1 year gap) or carry-forward (if <6 months) | National |

**Documentation:** All imputation flagged in dashboard with `imputed = TRUE` and method noted.

---

## 6. DASHBOARD SPECIFICATION

### 6.1 Public-Facing Dashboard (Open Data)

**URL:** `https://sonicharm.gov.ie/dashboard` (hypothetical)

**Widgets:**

1. **National Harm Counter**
   - Rolling 12-month incident count
   - Victim count (confirmed + estimated)
   - Torture incidents flagged in red

2. **Interactive Map**
   - County-level choropleth (victims per 100k)
   - LEA-level zoom (aggregated only; no ED-level public release for privacy)
   - Urban/rural toggle
   - Harm type filter

3. **Trend Lines**
   - Quarterly time series (2025–present)
   - Year-on-year comparison
   - Forecast band (95% CI)

4. **Equity Monitor**
   - Bar chart: Relative Risk by community
   - Heat map: County × Equity Ground
   - "Equity Alert" panel (counties with weighted score >4.5)

5. **Cost Tracker**
   - Direct cost by category (national)
   - Economy-wide impact (CGE output)
   - Per-victim cost by county (benchmarking)

6. **Response Tracker**
   - Recommendations status (legislative / institutional / fiscal)
   - Oversight Board actions
   - Oireachtas question tracker

### 6.2 Authorised Dashboard (Restricted)

**Access:** Oversight Board members; IHREC; ESRI; Department of Justice; HSE National; Garda National Diversity Unit; DPC (auditor access).

**Additional Widgets:**

1. **Raw LDAP Viewer**
   - Search by LA code, date range, harm type
   - Download de-identified LDAPs (CSV/JSON)

2. **Deduplication Engine**
   - View match queue
   - Manual review interface
   - Audit trail browser

3. **QA Panel Interface**
   - Flag LDAPs for audit
   - Upload methodology notes
   - Review community validation feedback

4. **CGE Model Control**
   - Adjust parameters (shock vector, elasticities)
   - Run scenario analysis
   - Export results

5. **Alert System**
   - Automated alerts for:
     - Sudden spike in incidents (>200% week-on-week)
     - New torture incident reported
     - County with no submission 30 days before deadline
     - Data quality failure (validation rejection rate >20%)

### 6.3 Local Authority Dashboard (Private)

Each LA sees:
- Their own LDAP data (editable until submission deadline)
- Comparison to national average and same-grade peers
- QA flags and remediation guidance
- Resource library (training videos, template guides, helpdesk contact)
- Submission tracker (deadline countdown; validation status)

---

## 7. DATA PROTECTION & ETHICS

### 7.1 GDPR Architecture

**Legal Basis:** Article 6(1)(e) — performance of a task carried out in the public interest (official statistics + human rights monitoring). Article 9(2)(g) — substantial public interest (equality of opportunity / treatment).

**Data Minimisation:**
- No names, addresses, phone numbers, or PPS numbers collected at national level.
- Local authorities hold identifiable data only for operational purposes; destroyed after LDAP submission.
- National system stores only pseudonymised IDs and aggregated summaries.

**Pseudonymisation Standard:**
- `victim_pseudo_id = SHA-256( DOB + ED_CODE + SEX + FIRST_INITIAL + LAST_INITIAL + SALT )`
- Salt = 16-byte random string unique to each reporting cycle, stored in CSO Hardware Security Module (HSM).
- Re-identification risk: <0.01% (assessed by CSO statistical disclosure control unit).

**Consent Protocol:**
- Victims consent to **local** data collection (LA / NGO / HSE).
- Consent for **national aggregation** is opt-out (via leaflet + helpline), not opt-in, because:
  - The public interest is substantial (human rights monitoring, service planning, prevention of recurrence).
  - Individual-level data is never published.
  - Opt-in would create severe selection bias (victims least likely to consent are often most vulnerable).
- Victims may request `NATIONAL_EXCLUDE` flag — their data is used for local service delivery but excluded from national aggregation.

**Retention:**
- Identifiable local data: 3 years after incident, then destroyed (aligned with Garda retention for summary offences).
- Pseudonymised national data: 10 years (aligned with ESRI longitudinal studies), then re-hashed with new salt to break linkability.
- Aggregated dashboard data: Permanent (open data).

### 7.2 Ethics Protocol

1. **Trauma-Informed Design:** All data collection tools (web forms, interview protocols) reviewed by clinical psychologists. No mandatory fields that re-traumatise.
2. **Community Ownership:** Community Advisory Board must sign off on local MCA narratives before submission.
3. **No Harmful Aggregation:** Dashboard suppresses small cells that could identify individuals (e.g., "Traveller victims in Leitrim ED" if n=2).
4. **Right to Object:** Victims may object to national inclusion via freephone helpline (1800-SONIC-HARM) or web form. No penalty for objecting.
5. **Breach Protocol:** 72-hour notification to DPC; 48-hour notification to Oversight Board; 7-day notification to affected LAs. Public notification if >100 victims affected.

---

## 8. IMPLEMENTATION ROADMAP

### Phase 1: Infrastructure (Months 1–6)

| Month | Activity | Deliverable | Owner |
|-------|----------|-------------|-------|
| 1 | Oversight Board established; governance charter signed | Terms of Reference; Board convened | Department of Justice |
| 2 | CSO CDM v1.0 published; API specification released; reference data (ED codes, etc.) published | Technical documentation; developer portal | CSO |
| 3 | Local Authority capacity grading completed; Grade C authorities identified | Capacity matrix; support plan | HRB |
| 4 | API Gateway deployed; SFTP fallback established; HSM procured | Production environment; security audit | CSO + GovTech |
| 5 | Training programme launched (Grade A: 1 day; Grade B: 2 days; Grade C: 5 days + embedded support) | 200 trained staff; certification | HRB + IHREC |
| 6 | NGO accreditation process opened; first 20 NGOs accredited | Accreditation framework; DSA templates | Oversight Board |

### Phase 2: Pilot (Months 7–12)

| Month | Activity | Deliverable | Owner |
|-------|----------|-------------|-------|
| 7 | Pilot with 6 volunteer LAs (2 Grade A: Dublin City, Cork City; 2 Grade B: Kerry, Waterford; 2 Grade C: Longford, Cavan) | 6 pilot LDAPs; bug reports; UX feedback | CSO + Pilot LAs |
| 8 | Regional Hub workflow tested (Dublin CHO + Cork CHO) | 2 RSRs; deduplication test results | Regional Hub Leads |
| 9 | Deduplication algorithm calibrated; QA Panel reviews pilot data | Algorithm v1.0; QA report | HRB + QA Panel |
| 10 | Dashboard prototype launched (internal) | Working dashboard; user acceptance testing | CSO + IHREC |
| 11 | Community validation pilot (LGBTQ+, Traveller, disability reps review findings) | Community validation report; narrative amendments | Community Advisory Board |
| 12 | Pilot evaluation; CDM v1.1 released; full rollout authorised | Evaluation report; go/no-go decision | Oversight Board |

### Phase 3: Full Rollout (Months 13–18)

| Month | Activity | Deliverable |
|-------|----------|-------------|
| 13 | All 31 LAs onboarded; API credentials issued; training completed | 100% LA registration |
| 14 | First full reporting cycle opens (2026 data) | Reporting period: 01/01/2026–31/12/2026 |
| 15 | Mid-cycle check-in; Grade C support intensified | Support visits; webinar series |
| 16 | LDAP submission deadline (31/03/2027) | 31 LDAPs submitted |
| 17 | Regional deduplication; RSR generation; national harmonisation | 8 RSRs; national dataset |
| 18 | National Dashboard launch; Annual Report published; Oireachtas briefing | Public launch; media; policy response |

### Phase 4: Sustain & Evolve (Months 19+)

- Biennial CDM review (Oversight Board + technical advisory group)
- Annual dashboard updates (CSO)
- Triennial comprehensive national assessment (ESRI CGE model recalibration)
- Continuous community advisory input
- International data sharing (Eurostat; Council of Europe; UN OHCHR) under data sharing agreements

---

## 9. COSTS & RESOURCING

### 9.1 One-Off Setup Costs

| Item | Cost (€) | Notes |
|------|----------|-------|
| CSO API Gateway + HSM + GovTech Cloud | 420,000 | 3-year contract |
| Dashboard development (public + authorised + local) | 380,000 | UX/UI; mapping; visualisation |
| Deduplication algorithm development | 180,000 | ML + probabilistic matching; peer review |
| Training programme (materials + delivery) | 220,000 | 200 staff; e-learning platform; certification |
| NGO accreditation + DSA legal | 85,000 | Templates; review; registration |
| Pilot evaluation + external audit | 95,000 | Independent assessment; DPC pre-consultation |
| **TOTAL SETUP** | **€1,380,000** | |

### 9.2 Annual Operating Costs

| Item | Cost (€/year) | Notes |
|------|---------------|-------|
| CSO / HRB technical staff (4 FTE) | 320,000 | Data stewards; API maintenance; helpdesk |
| Regional Hub coordination (8 part-time coordinators) | 240,000 | 0.5 FTE per CHO region |
| Grade C embedded support (6 counties × €15K) | 90,000 | On-site assistance; remote data entry |
| QA Panel + community validation | 75,000 | Honoraria; travel; review meetings |
| Dashboard maintenance + hosting | 65,000 | GovTech Cloud; updates; security patches |
| Training refresh + new staff onboarding | 35,000 | Annual refresher; e-learning updates |
| DPC compliance + external audit | 25,000 | Biennial DPC audit; annual penetration test |
| **TOTAL ANNUAL OPERATING** | **€850,000** | |

### 9.3 Local Authority Costs (Absorbed Locally)

| Grade | Staff Time (FTE-days/year) | Estimated Cost (€/year) |
|-------|---------------------------|------------------------|
| A | 20 days | 4,000 |
| B | 35 days | 7,000 |
| C | 60 days + NGO/academic partnership | 12,000 |

*Note: Local Authority costs are absorbed within existing budgets (Section 39 service agreements; HSE CHO coordination; local RIA capacity). No additional exchequer funding required for LA participation beyond the national operating budget.*

---

## 10. RISK REGISTER

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Grade C authorities fail to submit** | Medium | High | Embedded support; NGO partnership; remote data entry service; deadline extension with justification |
| **Data quality inconsistency across LAs** | High | High | Automated validation; regional review; QA audit; Grade C mandatory peer review; imputation protocol |
| **Victim re-identification from dashboard** | Low | Very High | Pseudonymisation; small cell suppression; ED-level data never public; DPC audit; HSM salt rotation |
| **Community distrust leading to boycott** | Medium | High | Community Advisory Board; opt-out protocol; trauma-informed design; transparent governance; no penalty for non-participation |
| **Political interference in findings** | Medium | High | Independent Oversight Board (judicial chair); CSO statistical independence; pre-registration of methodology; peer review |
| **Technical failure (API outage, breach)** | Low | High | GovTech Cloud redundancy; SFTP fallback; 72-hour breach protocol; cyber insurance |
| **Deduplication errors (false merge / false distinct)** | Medium | Medium | Probabilistic thresholds; manual review for 70–90% matches; audit trail; annual algorithm recalibration |
| **CGE model mis-specification** | Medium | Medium | ESRI peer review; sensitivity analysis; alternative I-O scenario; triennial recalibration |
| **Funding discontinuation** | Medium | Very High | Multi-annual funding (3-year cycles); cost-benefit evidence (1:33 BCR); Oireachtas committee ownership; EU funding exploration |

---

## 11. SUCCESS METRICS & KPIs

| KPI | Target | Measurement |
|-----|--------|-------------|
| **Submission rate** | 100% of 31 LAs submit LDAP by deadline | CSO tracking |
| **Data completeness** | ≥ 90% of fields completed across all LDAPs | Automated scoring |
| **Validation pass rate** | ≥ 95% of LDAPs pass on first submission | API logs |
| **Deduplication accuracy** | < 2% false merge rate; < 5% false distinct rate | QA Panel audit |
| **Community validation sign-off** | 100% of national reports signed by Community Advisory Board | Board minutes |
| **Dashboard uptime** | ≥ 99.5% availability | GovTech monitoring |
| **Public engagement** | ≥ 10,000 unique dashboard views/month within 12 months of launch | Analytics |
| **Policy uptake** | ≥ 3 legislative or regulatory actions traceable to dashboard findings within 24 months | Oireachtas tracker |
| **Victim opt-out rate** | < 5% (indicates trust) | Consent registry |
| **Cost per victim tracked** | < €150/victim (system efficiency) | Total operating cost / national victim count |

---

## 12. DOCUMENT CONTROL

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | June 2026 | National Assessment Working Group | Initial federated data protocol |

**Companion Documents:**
- Sonic Harm EIA Template — Ireland (Local Level, v1.0)
- National Adaptation Supplement (v1.0)
- National Worked Example — Ireland 2025 (v1.0)
- Cork City Worked Example (Local Demonstration, v1.0)

**Next Review:** Following completion of Phase 1 (Infrastructure) and Phase 2 (Pilot) — Month 12.

---

*This protocol is designed for the Republic of Ireland. For all-island or cross-border implementation, alignment with UK GDPR, Northern Ireland Executive RIA, PSNI data protocols, and NI Statistics and Research Agency (NISRA) standards would be required.*
