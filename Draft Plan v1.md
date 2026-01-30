---
title: "Renal Failure and Incident Dementia in England: Target Trial Emulation Using OpenSAFELY"
short_title: "Renal failure → incident dementia (OpenSAFELY)"
version: "v1.0 (pre-registered)"
date: "2026-01-30"
registry: "Open Science Framework (OSF) — prospective registration (to be created prior to running analyses on real data)"
platform: "OpenSAFELY TRE (federated analytics)"
---

# Registered Protocol (OSF): Renal Failure and Incident Dementia

## 1. Administrative information

### 1.1 Investigators, affiliations, roles
To be completed in OSF record (PI, co-investigators, statistician, information governance lead).

### 1.2 Funding and conflicts
To be completed in OSF record (grant scheme, sponsor, relevant COIs).

### 1.3 Protocol status and amendments
This protocol is **prospectively pre-specified** and will be uploaded to OSF *prior* to executing analyses on real patient-level data.  
Amendments will be handled via OSF versioning with:
- an incremented semantic version number (e.g., v1.1),
- time-stamped change log,
- rationale and impact assessment (estimand/analysis/interpretation).

---

## 2. Background and rationale

Renal failure and advanced CKD are common, progressive conditions associated with systemic vascular injury, chronic inflammation, metabolic disturbance, and uraemic toxin accumulation—mechanisms plausibly linked to neurodegenerative and cerebrovascular pathways contributing to dementia. Observational evidence supports an association between advanced CKD and adverse cognitive outcomes, but causal interpretation is challenged by confounding (shared vascular/metabolic risk), detection bias (differential healthcare contact), exposure misclassification (code-only phenotyping), and competing mortality. This protocol specifies a target trial emulation using population-scale EHR with laboratory-defined kidney phenotypes, linkage to mortality, and reproducible analytics within a secure TRE.

Prior work motivating this study is cited in the OSF record and manuscript references.

---

## 3. Objectives and hypotheses

### 3.1 Primary objective
Estimate the effect of renal failure/advanced CKD on **incident all-cause dementia** among adults without prior dementia.

### 3.2 Secondary objectives
1. Quantify severity gradient (e.g., stage 4/5 CKD; stage 5; KRT).
2. Estimate effects on dementia subtypes (Alzheimer’s disease dementia; vascular dementia), where coding supports.
3. Account for **competing risk of death** and quantify its impact on dementia incidence estimation.
4. Evaluate effect modification by age, sex, ethnicity, deprivation, diabetes, and vascular disease burden.
5. Perform robustness checks for detection bias and residual confounding (negative controls; utilisation adjustment).

### 3.3 Primary hypothesis (directional)
\[
H_1:\ \beta_A > 0
\]
where \(\beta_A\) is the log hazard ratio for dementia comparing exposed vs unexposed under the primary estimand.

---

## 4. Study design: target trial emulation

### 4.1 Conceptual trial
A sequence of trials emulated from routine care data, comparing initiation/attainment of renal failure/advanced CKD status versus not, among individuals free of dementia at baseline.

### 4.2 Time origin and index date strategy
Primary strategy: **risk-set sampling** (aligned calendar time) with:
- exposed individuals indexed at first qualifying renal failure/advanced CKD event \(t_0\),
- comparators assigned the same \(t_0\) via risk-set selection under eligibility (not yet exposed at \(t_0\)).

Sensitivity strategy: fixed calendar index dates with time-varying exposure \(A_i(t)\).

### 4.3 Follow-up
From \(t_0+\delta\) to event/censoring, with \(\delta \in \{30,90\}\) days (pre-specified) to mitigate reverse causation and immediate ascertainment artefacts.

---

## 5. Data source and setting

### 5.1 Platform
OpenSAFELY TRE (federated analytics executed within data custodian environments). Outputs undergo disclosure control.

### 5.2 Data domains (expected)
- Primary care coded records: diagnoses, prescriptions, observations, selected laboratory measures.
- Linkage: mortality via ONS deaths; secondary care where available/approved; renal registry linkage (UKRR) where approved.

A data availability table will be included in OSF at registration time (workspace-specific).

---

## 6. Population

### 6.1 Inclusion criteria
At index \(t_0\):
- Age \(\ge 40\) years.
- Registered with a GP practice contributing data, with continuous registration for \(\ge 12\) months before \(t_0\).
- No prior dementia diagnosis:
\[
D_i(t<t_0)=0
\]
- No prior mild cognitive impairment (MCI) for primary analysis (MCI may be explored separately).

### 6.2 Exclusion criteria
- Prior dementia/MCI (as above).
- Missing key linkage identifiers where required for specified outcomes (implementation depends on workspace constraints).
- Optional pre-specified exclusions (recorded in OSF): neurodegenerative diseases with distinct dementia syndromes (e.g., Huntington’s), if judged to introduce heterogeneity.

---

## 7. Exposure definitions (pre-specified phenotypes)

Let \(A_i(t)\in\{0,1\}\) denote exposure status.

### 7.1 Primary exposure: laboratory-defined advanced CKD
Sustained eGFR < 30 ml/min/1.73m\(^2\) (stage 4/5), defined by two measurements separated by ≥90 days:
\[
A_i^{(eGFR<30)}(t_0)=\mathbb{I}\{\text{eGFR}_i(t_1)<30\ \land\ \text{eGFR}_i(t_2)<30\ \land\ |t_2-t_1|\ge 90\}
\]
with \(t_0=t_2\) (time of confirmation).

### 7.2 Secondary exposures
- Stage 5 CKD: sustained eGFR < 15.
- Kidney replacement therapy (KRT): dialysis and/or kidney transplant initiation, using curated codelists and registry linkage where available:
\[
A_i^{(KRT)}(t)=\mathbb{I}\{\text{dialysis}_i(t)=1 \lor \text{transplant}_i(t)=1\}
\]

### 7.3 Exposure classification hierarchy
If multiple exposures occur, classify by highest severity attained at/after \(t_0\) in severity-gradient analyses; for “any renal failure” main analysis, exposure is binary.

### 7.4 Measurement windows
Baseline kidney status will be summarised using the most recent labs in \([t_0-365, t_0)\), with pre-specified rules for multiple results (e.g., median of last 3 values, if available). Exact operational rules will be frozen in OSF.

---

## 8. Outcomes

### 8.1 Primary outcome: incident all-cause dementia
First recorded dementia diagnosis after \(t_0+\delta\):
\[
Y_i(t)=\mathbb{I}\{T_i^Y \le t\},\quad T_i^Y = \inf\{t>t_0+\delta:\ \text{dementia code present}\}
\]
using primary care diagnostic codes and linked secondary care codes (if available).

### 8.2 Secondary outcomes
- Alzheimer’s disease dementia
- Vascular dementia
- (Exploratory) MCI incidence

### 8.3 Outcome sensitivity definitions (pre-specified)
- Diagnosis-only (primary definition).
- Diagnosis + dementia-specific medication within a window \([T_i^Y-180, T_i^Y+180]\) days (supportive definition).

---

## 9. Competing events and censoring

### 9.1 Competing event
All-cause mortality:
\[
C_i(t)=\mathbb{I}\{T_i^C \le t\}
\]
from mortality linkage.

### 9.2 Censoring
Administrative end of study \(T_{\text{end}}\), deregistration, or end of data availability.

---

## 10. Covariates (confounders, proxies, and precision variables)

Let \(\mathbf{X}_i\) denote baseline covariates measured pre-\(t_0\):
- Demographics: age, sex, ethnicity.
- Socioeconomic: IMD.
- Vascular/metabolic: hypertension, diabetes, dyslipidaemia, BMI, smoking, atrial fibrillation, ischaemic heart disease, heart failure, stroke/TIA.
- Neuropsychiatric: depression, severe mental illness (optional).
- Medications: antihypertensives, statins, antidiabetics; anticholinergics/benzodiazepines/antipsychotics (as confounding and/or mediating proxies, specified in OSF).
- Healthcare utilisation proxies: consultation frequency, lab testing intensity (pre-specified operationalisation).

### 10.1 Missing data
Primary approach: missing-indicator categories for BMI/smoking/ethnicity plus complete-case sensitivity analyses and, if feasible in TRE constraints, multiple imputation sensitivity analyses (fully specified in OSF prior to execution).

---

## 11. Causal model and DAG (Mermaid)

The following DAG encodes the pre-specified causal assumptions. The minimal sufficient adjustment set is expected to include common causes of CKD and dementia (vascular/metabolic risk, demographics, deprivation), plus healthcare utilisation proxies to mitigate differential ascertainment.

```mermaid
graph TD
  %% Nodes
  A[Renal failure / advanced CKD (A)]
  Y[Incident dementia (Y)]
  D[Death (competing event)]
  U[Healthcare utilisation / contact intensity]
  V[Vascular & metabolic risk (HTN, DM, dyslipidaemia, obesity, smoking)]
  S[Stroke/TIA & cardiovascular disease]
  M[Medications (antihypertensives, statins, anticholinergics etc.)]
  G[Genetic/biological predisposition (unmeasured)]
  E[Age, sex, ethnicity]
  Z[Deprivation / IMD]

  %% Edges: causes of exposure and outcome
  E --> V
  E --> A
  E --> Y
  Z --> V
  Z --> A
  Z --> Y
  V --> A
  V --> S
  V --> Y
  S --> A
  S --> Y
  M --> A
  M --> Y
  G --> V
  G --> Y

  %% Competing risk
  A --> D
  V --> D
  S --> D
  E --> D
  Z --> D

  %% Detection/ascertainment
  A --> U
  V --> U
  E --> U
  Z --> U
  U --> Y

  %% Primary causal path of interest
  A --> Y
