# Assessment & Scoring Frameworks for Sonic Harm Programs
## Global, EU, and Irish Standards — A Comparative Guide
**Version:** 1.0 | **Date:** June 2026 | **Author:** Transparency-X Research Program

---

## 1. Introduction

This document identifies and compares the **standard methodologies used globally, within the EU, and in Ireland** for assessing, scoring, and benchmarking programs related to sonic harm, acoustic violence, environmental noise, and technology-facilitated abuse. It also provides a **grant funding benchmarking framework** specific to the Transparency-X Sonic Harm Research Program.

**Key Finding:** There is **no single global or EU standard for assessing intentional sonic harm** (harassment, violence, terrorism, genocide). Existing standards focus on **environmental noise** (unintentional, industrial, transport). The Sonic Harm Registry (SHR) and related projects fill this gap by adapting existing methodologies and creating new assessment frameworks.

---

## 2. Global / International Standards

### 2.1 WHO Environmental Noise Guidelines for the European Region (2018)

The **WHO 2018 Environmental Noise Guidelines** are the most authoritative global reference for noise-related health impact assessment. They replaced the 1999 guidelines with a stronger evidence base and broader health outcomes.

| Parameter | Detail |
|:---|:---|
| **Core Metrics** | Lden (day-evening-night weighted level) and Lnight (night-time level) |
| **Key Thresholds** | Road traffic: Lnight >45 dBA; Lden >53 dBA. Aircraft: Lnight >40 dBA; Lden >45 dBA. Railway: Lnight >44 dBA; Lden >54 dBA. Wind turbines: Lnight >45 dBA; Lden >53 dBA |
| **Health Outcomes** | Cardiovascular disease, metabolic effects (diabetes), mental health, cognitive impairment in children, annoyance, sleep disturbance, hearing impairment |
| **Dose-Response** | Exposure-response functions (ERFs) for "highly annoyed" (%HA) and "highly sleep disturbed" (%HSD) |
| **Assessment Method** | Measurement or calculation at most exposed facade, outdoors, reflecting long-term average exposure |
| **Key Innovation** | First WHO guidelines to explicitly include cardiovascular disease and cognitive impairment in children |

**How to Apply to Sonic Harm Programs:**
- Use WHO ERFs to estimate population health burden from specific noise sources
- Calculate Disability-Adjusted Life Years (DALYs) lost to noise exposure
- Compare intervention outcomes against WHO threshold reductions
- Note: WHO guidelines do **not** cover intentional sonic harm (harassment, terrorism, genocide) — they assume environmental/industrial sources

### 2.2 ISO 1996 — Environmental Noise Assessment

**ISO 1996** is the international standard for describing, measuring, and assessing environmental noise. It is referenced by the EU Environmental Noise Directive and adopted by most member states.

| Part | Year | Focus |
|:---|:---:|:---|
| ISO 1996-1 | 2016 | Basic quantities and assessment procedures — defines LAeq, rating level, adjustments for impulsiveness, tonality, low-frequency content; community annoyance prediction |
| ISO 1996-2 | 2017 | Determination of sound pressure levels — measurement protocols, instrumentation, meteorological conditions, uncertainty |
| ISO 1996-3 | 2022 | Objective method for measurement of prominence of impulsive sounds and adjustment of LAeq |

**Assessment Approach:**
1. **Descriptor Selection:** Choose appropriate noise descriptor (LAeq, Lmax, statistical levels)
2. **Calculation:** Apply adjustments for special characteristics (+5 dB for impulsiveness, +5 dB for tonality, +2–6 dB for low-frequency content)
3. **Prediction:** Use rating levels to estimate long-term annoyance response
4. **Uncertainty Reporting:** Explicitly determine and report measurement uncertainty

**How to Apply to Sonic Harm Programs:**
- Use ISO 1996-2 for field measurement protocols in evidence gathering
- Apply ISO 1996-1 adjustments for **tonality** and **impulsiveness** — critical for assessing deliberate acoustic harassment (e.g., banging, alarms, high-frequency emitters)
- Note: ISO 1996 does not specify limits — it provides the methodology for national standards to set limits

### 2.3 ISO 12913 — Soundscape Perception Assessment

**ISO 12913** provides the framework for assessing **soundscapes** — the acoustic environment as perceived by people, in context.

| Element | Detail |
|:---|:---|
| **Method** | Questionnaire-based perceptual attributes (PA) on 5-point Likert scale |
| **8 Perceptual Attributes** | Pleasant, vibrant, eventful, chaotic, annoying, monotonous, uneventful, calm |
| **2 Principal Dimensions** | Eventfulness and Pleasantness (calculated from PAs) |
| **Sound Source Categories** | Traffic noise, other noise, sounds from human beings, natural sounds |
| **Well-being Integration** | WHO-5 well-being index incorporated in SSID Protocol |

**How to Apply to Sonic Harm Programs:**
- Use ISO 12913 to assess **acoustic genocide** and **acoustic heritage destruction** — the perceptual destruction of culturally significant soundscapes
- Apply the "pleasantness" destruction as a metric for cultural harm
- Note: ISO 12913 is qualitative/perceptual — it complements but does not replace SPL measurement

### 2.4 NIST Cyber Risk Scoring (CRS) — Technology-Facilitated Abuse

While not acoustic-specific, the **NIST Cybersecurity Framework (CSF)** and **Cyber Risk Scoring (CRS)** methodology provides the most mature framework for assessing technology-facilitated harm — directly applicable to tech abuse components of sonic harm.

| Element | Detail |
|:---|:---|
| **5 Core Functions** | Identify, Protect, Detect, Respond, Recover |
| **Maturity Scale** | Partial → Risk Informed → Repeatable → Adaptive |
| **Scoring Methodology** | Risk factors × weights × impact ratings; "apples-to-apples" comparison across enterprise |
| **Continuous Monitoring** | ISCM (Information Security Continuous Monitoring) for ongoing authorization |

**How to Apply to Sonic Harm Programs:**
- Adapt NIST CSF functions to **tech abuse defence**: Identify (stalkerware detection), Protect (device hardening), Detect (anomaly monitoring), Respond (incident response), Recover (account restoration)
- Use NIST CRS maturity scoring for organisational readiness assessment (e.g., Garda cybercrime capability, healthcare provider digital security)

---

## 3. EU Standards & Frameworks

### 3.1 Environmental Noise Directive 2002/49/EC (END)

The **END** is the primary EU legislative framework for environmental noise assessment and management.

| Element | Detail |
|:---|:---|
| **Scope** | Environmental noise from roads, railways, airports, industry |
| **Exclusions** | "Noise from domestic activities, noise created by neighbours, noise at workplaces or inside means of transport" |
| **Obligations** | Strategic noise mapping (every 5 years); noise action plans; informing public; reporting to EEA |
| **Assessment Methods** | Annex II: Common noise assessment methods (CNOSSOS-EU) |
| **Harmful Effects** | Annex III: Dose-effect relations for cardiovascular disease, sleep disturbance, annoyance, cognitive impairment |

**Critical Gap for Sonic Harm:**
The END explicitly **excludes** "noise from domestic activities" and "noise created by neighbours." This means **acoustic harassment in housing, voice harassment in communities, and sound harassment in families are completely outside the END's scope.** This is the primary legal gap that SonicPolicy aims to address.

### 3.2 CNOSSOS-EU (Common Noise Assessment Methods in Europe)

**CNOSSOS-EU** is the unified calculation methodology mandated by the END since 2018 (Commission Directive (EU) 2015/996, amended 2020/2021).

| Element | Detail |
|:---|:---|
| **Sources Covered** | Road traffic, railways, aircraft, industrial |
| **Calculation Method** | Point sources with direction-specific sound power; propagation under homogeneous and favourable conditions |
| **Meteorology** | Air absorption (temperature, humidity) + favourable propagation occurrence (wind, temperature gradient) |
| **Population Exposure** | Dwellings, population, schools, hospitals exposed to Lden >55 dBA, >65 dBA, >75 dBA |
| **Irish Implementation** | EPA Research 383 (Good Practice Guide); TII meteorological correction factors (RE-ENV-07007) |

**How to Apply to Sonic Harm Programs:**
- CNOSSOS-EU is **not directly applicable** to intentional sonic harm (it models traffic/industry)
- However, its **propagation modelling** (NMPB2008/NORD2000 basis) can be adapted for point-source harassment (e.g., directional speakers, subwoofers)
- Its **population exposure methodology** can be adapted for community-level acoustic harassment mapping

### 3.3 EU Program Evaluation Standards

The **OECD DAC Evaluation Criteria** (revised 2019, guidance 2021) provide the standard framework for assessing development and research programs in the EU and globally.

| Criterion | Definition | Application to Sonic Harm |
|:---|:---|:---|
| **Relevance** | Is the intervention doing the right things? | Does the program address a genuine gap in sonic harm protection? |
| **Coherence** | How well does the intervention fit? | Alignment with WHO guidelines, EU END, national noise policy, human rights frameworks |
| **Effectiveness** | Is the intervention achieving its objectives? | Are toolkit users safer? Are legal gaps closing? Are health outcomes improving? |
| **Efficiency** | How well are resources being used? | Cost per user reached, cost per legal case supported, cost per policy change achieved |
| **Impact** | What difference does the intervention make? | Reduction in sonic harm incidents, improvement in survivor wellbeing, systemic legal change |
| **Sustainability** | Will the benefits last? | Institutionalisation of training, legislative permanence, funding continuity |

---

## 4. Irish Standards & Approaches

### 4.1 EPA Strategic Noise Mapping (Round 4, 2024–2028)

Ireland's **Environmental Protection Agency (EPA)** implements the END through 5-yearly strategic noise mapping rounds.

| Element | Detail |
|:---|:---|
| **Implementing Body** | Transport Infrastructure Ireland (TII) for roads; Irish Rail for railways; DAA for airports; EPA for industry |
| **Current Methodology** | CNOSSOS-EU:2020 (from Round 4 onwards; previously CRTN interim method) |
| **Action Planning** | Noise Action Plans required for agglomerations >100,000 population and major roads/railways/airports >6m movements |
| **Public Information** | Noise maps published on EPA website; public consultation on action plans |
| **Health Integration** | WHO 2018 dose-effect curves used to estimate population highly annoyed/sleep disturbed |

**Key Irish Innovation — No Statutory Limits:**
Unlike many EU member states, Ireland has **not set statutory noise limits** in primary legislation. The END is implemented through administrative action (noise action plans) rather than enforceable limits. This creates both flexibility and ambiguity:
- **Flexibility:** Action plans can be tailored to local context
- **Ambiguity:** No clear legal threshold for enforcement; reliance on WHO guidelines and "reasonableness"
- **Implication for Sonic Harm:** Victims of acoustic harassment have **no statutory SPL threshold** to cite in legal proceedings — this is a major gap that SonicPolicy aims to address

### 4.2 EPA Guidance Note on Noise Action Planning (Round 4)

The EPA's **revised draft guidance note** for Round 4 (2024–2028) introduces several assessment innovations:

| Innovation | Detail |
|:---|:---|
| **Health-Based Prioritisation** | Priority Important Areas (PIAs) selected using health impact (people highly annoyed/sleep disturbed) rather than just exceedance of thresholds |
| **Quiet Areas** | Identification and protection of quiet areas in agglomerations — first systematic Irish approach to acoustic heritage |
| **Lower Action Planning Threshold** | Lden >55 dBA (previously >65 dBA) triggers action planning — aligning with WHO 2018 |
| **Upper Exposure Threshold** | Lden >80 dBA triggers urgent action; Lden 75–80 dBA triggers investigation |
| **Lower Exposure Threshold** | Lden <45 dBA considered "good" acoustic environment |
| **Noise Monitoring** | Requirement for long-term noise monitoring in PIAs |

**Gap for Sonic Harm:**
The EPA guidance focuses on **transport and industrial noise**. It does not address:
- Neighbour noise / anti-social behaviour
- Intentional acoustic harassment
- Low-frequency / infrasound
- Tech abuse (digital surveillance combined with acoustic harm)

### 4.3 HSA Noise at Work Regulations

The **Health and Safety Authority (HSA)** regulates workplace noise under the Safety, Health and Welfare at Work (General Application) Regulations 2007 (Schedule 1).

| Parameter | Detail |
|:---|:---|
| **Exposure Limit Value** | L_E,p,d = 87 dBA (daily personal noise exposure) |
| **Upper Exposure Action Value** | L_E,p,d = 85 dBA |
| **Lower Exposure Action Value** | L_E,p,d = 80 dBA |
| **Peak Sound Pressure** | p_peak = 200 Pa (140 dBA re 20 μPa) |
| **Health Surveillance** | Required for employees regularly above 85 dBA |
| **Hearing Protection** | Mandatory above 85 dBA; provide above 80 dBA |

**How to Apply to Sonic Harm Programs:**
- HSA standards apply to **workplace noise** — not domestic or community acoustic harassment
- However, they provide a **benchmark for occupational acoustic violence** (e.g., call centre workers, manufacturing employees)
- The **Lower Action Value (80 dBA)** is a useful reference for "significant noise" in employment contexts
- Note: HSA does not regulate **low-frequency noise** or **infrasound** specifically

### 4.4 Irish Legal Evidence Standards

| Standard | Detail |
|:---|:---|
| **Civil Cases** | Balance of probabilities (more likely than not, >50%) |
| **Criminal Cases** | Beyond reasonable doubt |
| **Noise Nuisance** | "Materially interfering with the ordinary comfort of human existence" (Sturges v. Bridgman [1879]) |
| **Equal Status / Discrimination** | Prima facie case + shift to respondent to disprove |
| **Data Protection (GDPR)** | Burden on data controller to demonstrate compliance |
| **Medical Evidence** | Expert testimony (acoustic engineer, ENT, psychiatrist) typically required for complex cases |

---

## 5. Comparative Assessment Framework Matrix

| Criterion | WHO 2018 | ISO 1996 | ISO 12913 | END/CNOSSOS-EU | EPA Ireland | SHR/SonicShield |
|:---|:---|:---|:---|:---|:---|:---|
| **Scope** | Environmental noise health | Environmental noise measurement | Soundscape perception | Strategic environmental noise | National environmental noise | All sonic harm types (environmental + intentional) |
| **Indicators** | Lden, Lnight, %HA, %HSD | LAeq, rating level, adjustments | Perceptual attributes, pleasantness, eventfulness | Lden, population exposure, dwellings | Lden, PIA health impact, quiet areas | 24 SHR sub-categories, ICEL-Risk, CSHII |
| **Dose-Response** | CVD, diabetes, cognitive, sleep, annoyance | Community annoyance prediction | Well-being (WHO-5) | CVD, sleep, annoyance | Highly annoyed/sleep disturbed | Health, legal, financial, social, cultural cascade |
| **Intentional Harm** | Not covered | Not covered | Partial (cultural) | Explicitly excluded | Not covered | Core focus |
| **Tech Abuse** | Not covered | Not covered | Not covered | Not covered | Not covered | Core focus (SonicShield) |
| **Legal Admissibility** | Persuasive (guidelines) | Methodological standard | Emerging standard | EU law (binding) | Administrative guidance | Forensic framework (evidence grading) |
| **LGBTQ+ Specific** | Not covered | Not covered | Not covered | Not covered | Not covered | Core focus (SonicShield) |
| **Community Voice** | Limited | Limited | Participatory | Public consultation | Public consultation | Survivor-centred, co-designed |

---

## 6. Grant Funding Benchmarking Framework

### 6.1 Funding Stages & Assessment Criteria

The Transparency-X Sonic Harm Research Program uses a **staged funding model** with increasing rigour at each stage.

| Stage | Amount | Duration | Primary Assessment Criteria | Key Benchmarks |
|:---|:---:|:---:|:---|:---|
| **Stage 0: Concept** | €0 (in-kind) | 3–6 months | Research gap identified; taxonomy drafted; stakeholder consultation | Literature review; consultation notes; draft taxonomy |
| **Stage 1: Seed** | €50,000–€100,000 | 12 months | Proof of concept; initial user testing; legal review; health advisory | 50+ user consultations; 1 pilot legal case; 1 health provider partnership; v0.5 toolkit |
| **Stage 2: Development** | €100,000–€300,000 | 18 months | Full toolkit development; community testing; evidence validation; Garda liaison | 200+ downloads; 10+ case studies; 3+ legal successes; 5+ healthcare referrals; v1.0 launch |
| **Stage 3: Scale** | €300,000–€750,000 | 24 months | National rollout; institutional partnerships; policy engagement; training delivery | 1,000+ downloads; 50+ trained professionals; 1+ legislative submission; 3+ media features; v2.0 PWA |
| **Stage 4: Sustainability** | €750,000+ | 36 months | Systemic integration; international expansion; research publication; self-sustaining funding | 5,000+ downloads; 200+ trained professionals; 1+ statutory amendment; 2+ peer-reviewed papers; 3+ country adaptations |

### 6.2 Assessment Rubric for Grant Applications

| Criterion | Weight | Scoring (1–5) | What Funders Look For |
|:---|:---:|:---:|:---|
| **Relevance & Need** | 20% | 1=Trivial need; 5=Critical unmet need with evidence | Clear gap in existing provision; demographic data; stakeholder testimony; alignment with funder priorities |
| **Innovation & Differentiation** | 15% | 1=Replicates existing; 5=Breakthrough approach | Novel methodology; unique intersection (sonic + tech + LGBTQ+); no direct competitors |
| **Evidence Base** | 15% | 1=Anecdotal; 5=Rigorous peer-reviewed | SHR taxonomy grounding; legal instrument citations; health outcome data; case law references |
| **Feasibility & Risk** | 15% | 1=Unrealistic; 5=Highly achievable with contingency | Realistic timeline; identified risks with mitigation; team capacity; partnership letters |
| **Impact Potential** | 15% | 1=Minimal; 5=Transformative systemic change | Measurable outcomes; theory of change; cascade analysis; policy change pathway |
| **Value for Money** | 10% | 1=Expensive per outcome; 5=Highly efficient | Cost per beneficiary; cost per legal case; cost per policy change; volunteer leverage |
| **Sustainability** | 10% | 1=Dependent on perpetual funding; 5=Self-sustaining within 3 years | Diversified funding plan; earned income potential; institutional buy-in; open-source model |

**Minimum Threshold for Funding:** 3.0/5.0 average across all criteria, with no single criterion below 2.5.

### 6.3 Progress Benchmarks by Project

| Project | Stage 1 Benchmarks | Stage 2 Benchmarks | Stage 3 Benchmarks | Stage 4 Benchmarks |
|:---|:---|:---|:---|:---|
| **SonicHarm** | v1.0 taxonomy published; 5+ legal instruments mapped; peer review by 3+ academics | v2.0 published; 15+ instruments; case law database; international citation | v3.0 published; 24 sub-categories; UN/ICC engagement; adopted by 2+ national bodies | Global standard; ISO liaison; incorporated into 5+ national legal frameworks |
| **SonicMap-Gov** | 5 departments mapped; preliminary risk scores; TD briefing | 18 departments; verified KPIs; inter-departmental cascade; v2.0 published | SHII calculation; National Risk Assessment submission; Dail committee presentation | Annual SHII report; government adoption; budget allocation for acoustic harm |
| **SonicMap-Civil** | 3 entity types mapped; 20+ intersections; pilot community | 5 entity types; 72 intersections; CSHII formula; v1.0 published | Community validation; 5+ case studies; media coverage; local authority adoption | National CSHII dashboard; CSO integration; annual reporting |
| **SonicShield** | v0.5 draft; 10+ survivor consultations; 1 legal partner; 1 health partner | v1.0 published; 200+ downloads; 10+ case studies; 3+ legal successes; Garda liaison | v2.0 PWA; 1,000+ downloads; 50+ professionals trained; 1+ legislative submission | 5,000+ downloads; 200+ professionals; statutory amendment; 3+ country adaptations |
| **SonicIndex** | Formula drafted; 3+ data sources identified; pilot calculation | Validated formula; 10+ data sources; annual calculation; published report | Integrated into SonicMap; real-time dashboard; policy briefs | International comparator; UN indicator status; global adoption |
| **SonicEvidence** | Standard drafted; 3+ legal practitioners consulted; 1 pilot case | v1.0 published; 10+ cases using standard; judicial acceptance; training delivered | v2.0; Garda forensic unit adoption; court-approved; international citation | Global forensic standard; ISO liaison; incorporated into legal education |
| **SonicPolicy** | 5 gaps identified; draft amendments; 1 TD engagement | 12 gaps; 3 draft bills; committee submission; media coverage | 1+ bill introduced; 3+ amendments passed; statutory instrument | Comprehensive acoustic harm legislation; model law for other jurisdictions |
| **SonicTrain** | 1 module drafted; 3+ practitioners consulted; pilot delivery | 3 modules; 50+ trained; accreditation; evaluation | 5 modules; 200+ trained; institutional adoption; CPD status | National training mandate; university curriculum; international licensing |

### 6.4 Funder-Specific Alignment

| Funder Type | Relevant Projects | Alignment Strategy |
|:---|:---|:---|
| **HSE / Department of Health** | SonicShield, SonicTrain (healthcare), SonicHarm | Health outcome focus; burden of disease reduction; service integration; mental health priority |
| **Department of Justice / An Garda Síochána** | SonicShield, SonicTrain (Garda), SonicPolicy, SonicEvidence | Crime prevention; victim support; evidence quality; training mandate |
| **Department of Housing / Local Government** | SonicMap-Civil, SonicShield, SonicPolicy | Housing stability; anti-social behaviour; tenant rights; homelessness prevention |
| **EPA / Department of Environment** | SonicHarm, SonicMap-Gov, SonicMap-Civil, SonicIndex | Environmental noise; strategic noise mapping; health impact; climate co-benefits |
| **IHREC / Equality Bodies** | SonicShield, SonicMap-Civil, SonicPolicy | Human rights; discrimination; intersectionality; marginalised communities |
| **IRC / SFI (Research Councils)** | SonicHarm, SonicIndex, SonicEvidence, SonicData | Academic rigour; peer review; publication plan; PhD/postdoc training |
| **EU Horizon Europe** | SonicGlobal, SonicData, SonicPolicy | Cross-border collaboration; policy harmonisation; innovation; SDG alignment |
| **Foundations (One Foundation, Community Foundation)** | SonicShield, SonicMap-Civil, SonicArchive | Community impact; grassroots empowerment; cultural preservation; lived experience |
| **Tech Philanthropy (Mozilla, Omidyar)** | SonicShield (tech abuse), SonicAlert, SonicSafe | Digital rights; privacy; open-source; innovation; user empowerment |
| **International (UN Trust Fund, OSCE, Council of Europe)** | SonicGlobal, SonicHarm, SonicPolicy | Human rights; rule of law; cross-border; model legislation; capacity building |

### 6.5 Key Performance Indicators (KPIs) for Funders

| KPI Category | Specific KPI | Target (Year 1) | Target (Year 3) | Target (Year 5) |
|:---|:---|:---:|:---:|:---:|
| **Reach** | Toolkit downloads | 500 | 5,000 | 20,000 |
| **Reach** | Professionals trained | 25 | 200 | 500 |
| **Reach** | Countries adapted | 0 | 3 | 10 |
| **Impact** | Survivors reporting improved safety | 20 | 150 | 500 |
| **Impact** | Legal cases supported | 5 | 50 | 150 |
| **Impact** | Legislative gaps closed | 0 | 2 | 5 |
| **Impact** | Peer-reviewed publications | 1 | 5 | 12 |
| **Impact** | Media features / policy citations | 2 | 15 | 40 |
| **Efficiency** | Cost per survivor supported | €2,500 | €1,500 | €1,000 |
| **Efficiency** | Cost per legal case | €5,000 | €3,000 | €2,000 |
| **Efficiency** | Cost per policy change | N/A | €150,000 | €100,000 |
| **Sustainability** | % funding from diversified sources | 20% | 40% | 60% |
| **Sustainability** | Earned income (training, consultancy) | €0 | €20,000 | €50,000 |

---

## 7. Recommended Assessment Approach for Transparency-X

### 7.1 Hybrid Framework

Given the gaps in existing standards, Transparency-X recommends a **hybrid assessment approach**:

| Layer | Standard / Framework | Application |
|:---|:---|:---|
| **Physical Acoustic Measurement** | ISO 1996-2 + WHO 2018 thresholds | SPL measurement, dose-response, health impact |
| **Perceptual / Cultural Assessment** | ISO 12913 + UNESCO 2003 | Soundscape significance, acoustic heritage, community attachment |
| **Legal / Rights Assessment** | ECHR Art. 8 + UN CAT + OECD DAC | Human rights compliance, evidentiary standards, program merit |
| **Tech / Digital Assessment** | NIST CSF + GDPR | Stalkerware detection, digital security, data protection |
| **Program Evaluation** | OECD DAC 6 criteria + Logic Model | Relevance, coherence, effectiveness, efficiency, impact, sustainability |
| **Financial Benchmarking** | Custom grant rubric (above) | Stage-gate funding, KPI tracking, value-for-money |

### 7.2 Annual Review Cycle

| Quarter | Activity |
|:---|:---|
| **Q1** | Data collection: user surveys, case outcomes, health metrics, legal results |
| **Q2** | Analysis: CSHII update, KPI dashboard, gap analysis, funder reporting |
| **Q3** | Stakeholder review: survivor advisory panel, practitioner feedback, academic peer review |
| **Q4** | Publication: annual report, policy brief, toolkit update, funding applications |

### 7.3 External Validation

| Validation Type | Frequency | Provider |
|:---|:---:|:---|
| **Academic peer review** | Annual | Independent academics (acoustics, law, public health) |
| **Legal review** | Bi-annual | Practising barristers/solicitors |
| **Survivor validation** | Quarterly | Lived experience advisory panel |
| **Funder audit** | Annual | Independent auditor (financial + impact) |
| **Digital security audit** | Bi-annual | Penetration testing firm |

---

## 8. Sources

### International Standards
- WHO (2018). Environmental Noise Guidelines for the European Region. Copenhagen: WHO Regional Office for Europe.
- ISO 1996-1:2016. Acoustics — Description, measurement and assessment of environmental noise — Part 1: Basic quantities and assessment procedures.
- ISO 1996-2:2017. Acoustics — Description, measurement and assessment of environmental noise — Part 2: Determination of sound pressure levels.
- ISO 1996-3:2022. Acoustics — Description, measurement and assessment of environmental noise — Part 3: Objective method for the measurement of prominence of impulsive sounds and for adjustment of LAeq.
- ISO 12913 (series). Acoustics — Soundscape.
- NIST (2020). Cybersecurity Framework Version 1.1. Gaithersburg, MD: National Institute of Standards and Technology.
- NIST (2021). Cyber Risk Scoring (CRS) Program Overview.

### EU Instruments
- Directive 2002/49/EC of the European Parliament and of the Council of 25 June 2002 relating to the assessment and management of environmental noise.
- Commission Directive (EU) 2015/996 of 19 May 2015 establishing common noise assessment methods pursuant to Directive 2002/49/EC.
- Commission Delegated Directive (EU) 2021/1226 of 21 December 2020 amending Directive 2002/49/EC.
- OECD (2021). Applying Evaluation Criteria Thoughtfully. Paris: OECD Development Assistance Committee.

### Irish Standards
- EPA (2024). Revised Draft Guidance Note on Noise Action Planning (Round 4).
- EPA (2020). Research 383: Towards a Good Practice Guide for Implementing CNOSSOS-EU in Ireland.
- TII (2022). RE-ENV-07007: Common Noise Assessment Methods in Europe (CNOSSOS-EU): Meteorological Correction Factors for Ireland.
- Safety, Health and Welfare at Work (General Application) Regulations 2007 (S.I. No. 299 of 2007), Schedule 1: Noise.
- Environmental Protection Agency Act 1992 (as amended).

### Evaluation Frameworks
- CDC (2025). Program Evaluation Framework: Step 2 — Describe the Program (Logic Model). Atlanta: Centers for Disease Control and Prevention.
- EvalCommunity (2025). Logic Model: A Comprehensive Guide To Program Planning, Implementation, And Evaluation.
- OECD DAC (2019). Better Criteria for Better Evaluation: Revised Evaluation Criteria Definitions and Principles for Use.

---

**Document Control:**
- Version: 1.0
- Date: June 2026
- Status: Research Framework
- Distribution: Open
- Next Review: December 2026

**End of Document**
