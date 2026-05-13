# Cybersecurity & Data Protection Architecture: PMIS Ghana

## 1. Zero-Trust Security Framework
The PMIS operates under a "Never Trust, Always Verify" model. No user or system is trusted by default, regardless of their location on the network.

### 1.1 Identity and Access Management (IAM)
*   **Multi-Factor Authentication (MFA):** Mandatory for all staff logins (Biometric or Hardware Token/OTP).
*   **Role-Based Access Control (RBAC):** Strict enforcement of the Principle of Least Privilege (PoLP).
    *   *Example:* A Medical Officer can view health records but cannot edit sentencing data.
*   **Just-in-Time (JIT) Elevation:** Temporary access elevation for emergency maintenance, requiring dual-authorization.

### 1.2 Network Segmentation
*   **Micro-segmentation:** Prison nodes are isolated from each other. Communication only occurs with the central cloud.
*   **VPN Tunnels:** All inter-facility traffic is encapsulated in IPSec or WireGuard VPN tunnels.
*   **WAF (Web Application Firewall):** Protection against OWASP Top 10 threats at the API Gateway level.

---

## 2. Encryption Standards

### 2.1 Encryption at Rest
*   **Database:** AES-256 transparent data encryption (TDE) for all database volumes.
*   **Field-Level:** Highly sensitive fields (Medical info, Biometrics) are encrypted using keys stored in a Hardware Security Module (HSM).
*   **Backups:** Encrypted before being written to off-site storage.

### 2.2 Encryption in Transit
*   **Web/API:** Mandatory TLS 1.3 with HSTS (HTTP Strict Transport Security).
*   **Internal Sync:** Certificate-based mutual TLS (mTLS) between Prison Nodes and the Central Cloud.

---

## 3. Compliance & Data Protection (Act 843)
The system is designed to comply with the **Ghana Data Protection Act, 2012 (Act 843)**.

### 3.1 Data Minimization
The system only collects data necessary for the legal management of the prisoner and their rehabilitation.

### 3.2 Right to Access & Correction
Prisoners (via legal representatives or supervised kiosks) can view their records to ensure accuracy, as mandated by the Nelson Mandela Rules and Act 843.

### 3.3 Data Retention & Disposal
*   **Automatic Archiving:** Records are archived 10 years after release or death.
*   **Secure Erasure:** Mechanism for permanent deletion of records when legally ordered (e.g., pardons or expungements).

### 3.4 Data Protection Officer (DPO) Portal
A dedicated dashboard for the Prisons Service DPO to monitor compliance, data access logs, and respond to Subject Access Requests (SAR).

---

## 4. Threat Detection & Response

### 4.1 SIEM Integration
All system, application, and audit logs are streamed in real-time to a Security Information and Event Management (SIEM) system (e.g., ELK Stack or Splunk).

### 4.2 Insider Threat Detection
AI-driven monitoring of user behavior to detect anomalies (e.g., an officer accessing records of a high-profile inmate not under their supervision).

### 4.3 Immutable Audit Logs
Audit logs are written to "Write Once, Read Many" (WORM) storage to prevent tampering by administrators or hackers.

---

## 5. Resilience & Disaster Recovery
*   **Real-time Backups:** Transactional logs are streamed to the DR site every 60 seconds.
*   **Ransomware Protection:** Air-gapped daily backups and immutable snapshots.
*   **Annual Drills:** Mandatory failover testing to the DR site twice per year.
