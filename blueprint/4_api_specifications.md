# API Specifications: PMIS Integration Hub

## 1. Overview
The PMIS uses a secure RESTful API architecture to facilitate inter-agency collaboration. All endpoints require OAuth2 authentication, TLS 1.3, and digital signatures for integrity.

---

## 2. Judicial Service (Courts) ↔ PMIS

### 2.1 Notify New Commitment (Inbound to PMIS)
*   **Endpoint:** `POST /api/v1/integration/court/warrant`
*   **Description:** Triggered when a judge signs a warrant of commitment (conviction or remand).
*   **Payload Example:**
    ```json
    {
      "court_id": "ACCRA-HC-01",
      "warrant_id": "W-2023-9981",
      "prisoner_nia": "GHA-722345123-4",
      "case_details": {
        "charge": "Robbery under Section 149",
        "sentence_type": "DETERMINATE",
        "duration_months": 120,
        "effective_date": "2023-10-25"
      },
      "digital_warrant_url": "https://judiciary.gov.gh/docs/w/2023-9981.pdf"
    }
    ```

### 2.2 Verify Inmate Presence (Outbound from Court)
*   **Endpoint:** `GET /api/v1/integration/prisoner/status/{nia_number}`
*   **Description:** Allows the court to check if an inmate is currently in custody before a hearing.

---

## 3. Ghana Police Service (GPS) ↔ PMIS

### 3.1 Initial Intake Data (Inbound to PMIS)
*   **Endpoint:** `POST /api/v1/integration/police/intake`
*   **Description:** Transfer of biometric and initial booking data from the police station to the prison system upon arrival.
*   **Payload Example:**
    ```json
    {
      "police_booking_id": "GPS-ACC-102",
      "fingerprint_template_v1": "...",
      "arrest_details": {
        "location": "Ridge, Accra",
        "arresting_officer_id": "OFF-9921",
        "items_seized_flag": true
      }
    }
    ```

### 3.2 Criminal Record Update (Bi-directional)
*   **Endpoint:** `PATCH /api/v1/integration/criminal-records/{prisoner_id}`
*   **Description:** Synchronizes internal prison behavior and vocational training to the national criminal record for future reference by police.

---

## 4. Internal API Examples (Prison Node ↔ Central Cloud)

### 4.1 Sync Local Changes
*   **Endpoint:** `POST /api/v1/sync/push`
*   **Payload:** Array of encrypted event objects representing local changes made during offline periods.

---

## 5. Security & Governance

### 5.1 Authentication
*   **Protocol:** OAuth 2.0 Client Credentials Flow.
*   **MFA:** Required for administrative API access.

### 5.2 Rate Limiting
*   **External Agencies:** 5,000 requests per hour (standard).
*   **Internal Nodes:** 50,000 requests per hour.

### 5.3 Logging
Every API call is logged in the `IntegrationLog` table with:
*   `request_timestamp`
*   `originating_ip`
*   `agency_identifier`
*   `payload_hash` (for non-repudiation)
*   `response_status`
