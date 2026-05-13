# Functional Specifications: National Prisoner Management Information System (PMIS) - Ghana

## 1. Introduction
The Ghana PMIS is designed to be the definitive source of truth for the lifecycle of every individual in the custody of the Ghana Prisons Service. It emphasizes security, operational efficiency, and a transition from punitive-only models to modern rehabilitative approaches.

---

## 2. Core Mandatory Modules

### 2.1 Prisoner Registration & Intake
*   **National Unique ID (NID):** Automated generation of a unique prisoner ID linked to Ghana Card (NIA) data.
*   **Biometric Enrollment:** Integration with high-res fingerprint and iris scanning at intake.
*   **Digital Dossier:** Capture of physical descriptors, scars, marks, and tattoos (SMT).
*   **Court/Case Capture:** Linking of case numbers, presiding judges, and police charge sheets.
*   **Initial Classification:** Automated security categorization based on offense severity and initial risk assessment.

### 2.2 Court System Integration (Secure API)
*   **Real-time Warrant Verification:** Read-only access to Judicial Service servers to verify warrants of commitment.
*   **Appeal Tracking:** Automated updates when an inmate files an appeal, ensuring legal timelines are met.
*   **Digital Charge Sheets:** Integration with the Ghana Police Service (GPS) to pull original charge details.
*   **Sentencing Orders:** Electronic receipt of court judgments to eliminate manual entry errors.

### 2.3 Sentence & Time Management
*   **Precision Calculation Engine:** Automated calculation of Earliest Date of Discharge (EDD) and Full Term Date (FTD).
*   **Remission Management:** Automated logic for earning/forfeiting remission based on disciplinary records.
*   **Parole Eligibility:** Tracking of "time served" thresholds for parole board referrals.
*   **Overstay Detection:** Real-time dashboard alerts for any inmate nearing their release date or whose legal authority for detention has expired.

### 2.4 Prison Transfers & Movements
*   **Inter-Prison Transfers:** Digital workflow for transfer requests, approvals, and logistics (escort details).
*   **External Movements:** Real-time tracking of inmates at hospitals, courts, or work programs via mobile tablets.
*   **Movement Logs:** Immutable timestamps for every "out-gate" and "in-gate" event.
*   **Authorized Escorts:** Verification of officer credentials for all movements.

### 2.5 Health & Medical Records (e-Health)
*   **Intake Screening:** Mandatory medical and mental health assessment within 24 hours of arrival.
*   **Chronic Care Tracking:** Management of HIV, TB, and other infectious diseases with restricted "need-to-know" access.
*   **Medication Administration Records (MAR):** Digital logs of dispensed prescriptions.
*   **Tele-medicine Integration:** Support for remote consultations with specialists to reduce transport risks.

### 2.6 Discipline & Incident Management
*   **Offense Records:** Logging of internal disciplinary infractions.
*   **Use-of-Force Reporting:** Mandatory structured reporting for every use-of-force incident, including body-cam link metadata (where available).
*   **Adjudication Workflow:** Digital management of internal disciplinary hearings and outcomes.

### 2.7 Intelligence & Security Risk Assessment
*   **Risk Scoring:** Dynamic scoring based on behavior, gang affiliations, and escape history.
*   **Association Mapping:** Identification of "keep-aparts" (inmates who must not be housed together).
*   **Intelligence Alerts:** Real-time notifications to security officers for high-risk movements.

### 2.8 Visitations & Communication
*   **Visitor Management:** Biometric registration of visitors and relationship verification.
*   **Legal Access:** Priority scheduling and secure logging for legal counsel visits.
*   **Call Logging:** Monitoring and logging of prisoner telephone calls (with legal exclusions).
*   **Inmate Self-Service Kiosks:** Allow inmates to check their own release dates, medical appointments, and canteen balances (Singapore model).

### 2.9 Release, Parole & Reintegration
*   **Pre-Release Planning:** Workflow starts 6 months prior to EDD, identifying housing and employment needs.
*   **Parole Board Portal:** Secure interface for board members to review case files and submit decisions.
*   **Community Integration:** Secure hand-off protocols to NGOs and Social Welfare departments.

### 2.10 Audit, Compliance & Reporting
*   **Dynamic Dashboards:** Real-time population stats (national, regional, facility levels).
*   **Overcrowding Heatmaps:** Visual indicators of facilities exceeding capacity.
*   **Human Rights Reporting:** Automated generation of reports required by international bodies (UN/AU) and the Commission on Human Rights and Administrative Justice (CHRAJ).

---

## 3. Advanced Features (Global Benchmarks)

### 3.1 Through-Care Rehabilitation (Singapore Model)
*   **Rehab Program Matching:** AI-driven matching of inmates to vocational or educational programs based on their risk-needs-responsivity (RNR) profile.
*   **Family Linkage Focus:** Facilitating "Video Visits" for families in remote regions.

### 3.2 The "Import Model" & Normalization (Norway Model)
*   **Education Integration:** Direct API links with the Ghana Education Service (GES) to allow inmates to continue certified schooling and sit for WAEC exams.
*   **Vocational Certification:** Tracking of skills acquired (carpentry, tailoring) to provide a digital "Skills Passport" upon release.

### 3.3 AI-Driven Anomaly Detection
*   **Predictive Analytics:** Identifying patterns of behavior that precede violence or self-harm.
*   **Sentence Anomaly Detection:** Flagging inconsistent sentencing data that deviates from standard penal codes for human review.

---

## 4. International Standards Compliance
*   **Nelson Mandela Rules:** Separation of untried vs. convicted, juveniles vs. adults, and civil vs. criminal prisoners.
*   **Bangkok Rules:** Specific provisions for the health and hygiene needs of women prisoners.
