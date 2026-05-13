# System Architecture: National PMIS - Ghana

## 1. Overview
The PMIS architecture is designed for high availability, extreme security, and nationwide resilience, acknowledging the infrastructure variability between urban centers and remote prison camps.

---

## 2. Hybrid Centralized Architecture

### 2.1 Primary Hosting: Government Cloud (NITA)
*   **Centralized Core:** All primary processing and data storage reside in the National Information Technology Agency (NITA) secure cloud.
*   **Scalability:** Auto-scaling groups to handle varying loads during court peak hours.
*   **Availability:** Multi-availability zone deployment for failover.

### 2.2 On-Premise Disaster Recovery (DR)
*   **Physical Separation:** A dedicated DR site located in a different geographical region (e.g., Kumasi or Tamale) mirroring the primary data center.
*   **Recovery Point Objective (RPO):** < 15 minutes.
*   **Recovery Time Objective (RTO):** < 1 hour.

### 2.3 Edge Computing & Offline Capability
*   **Prison-Node Servers:** Each major prison facility (e.g., Nsawam, Ankaful) hosts a local "Prison-Node" (lightweight server).
*   **Local Persistence:** Local nodes store a subset of active prisoner data for their specific facility.
*   **Synchronization Engine:** A robust "Sync-and-Reconcile" service that handles:
    *   **Online Mode:** Real-time bi-directional sync with Central Cloud.
    *   **Offline Mode:** Local operations (intake, movement, medical) continue if the WAN link is down.
    *   **Conflict Resolution:** Last-write-wins or manual reconciliation for critical legal data.

---

## 3. Technology Stack

*   **Frontend:** React.js / Next.js (Web), React Native (Mobile/Tablet) for officers.
*   **Backend:** Microservices architecture using Node.js (TypeScript) or Go.
*   **API Gateway:** Kong or NGINX Plus managing authentication, rate limiting, and logging.
*   **Database:**
    *   **Relational:** PostgreSQL (Primary transactional store).
    *   **NoSQL:** Redis (Caching and session management).
    *   **Search Engine:** Elasticsearch (For fast prisoner lookups and reporting).
*   **Message Broker:** RabbitMQ or Kafka for asynchronous events (e.g., release alerts, court updates).

---

## 4. Integration Layer (RESTful APIs)

The system communicates with external stakeholders via a secure **Inter-Agency Integration Hub**:

### 4.1 Judicial Service Integration
*   **Push:** Court orders and warrants sent to PMIS.
*   **Pull:** PMIS verifies prisoner presence for virtual court appearances.

### 4.2 Ghana Police Service (GPS) Integration
*   **Push:** Biometric records and initial charge data from e-Justice/Criminal Records.
*   **Pull:** Criminal history lookups during classification.

### 4.3 Ghana Health Service (GHS) Integration
*   **Push/Pull:** Transfer of medical records for inmates requiring external hospitalization.

---

## 5. Network Architecture
*   **Secure Government WAN:** Utilizing the NITA dedicated fiber backbone.
*   **SD-WAN:** To manage redundant links (Fiber + Satellite/LTE) for remote prisons.
*   **Zero-Trust Access:** No direct internet exposure; all access via VPN and Secure Web Gateway.

---

## 6. Diagrammatic Representation (Logical)

```mermaid
graph TD
    subgraph "External Systems"
        JS[Judicial Service]
        GPS[Police Service]
        NIA[National ID Authority]
    end

    subgraph "NITA Government Cloud (Central)"
        AGW[Secure API Gateway]
        MS[Microservices: Registration, Sentence, Medical, etc.]
        DB[(Central PostgreSQL DB)]
        Sync[Central Sync Service]
    end

    subgraph "Prison Facility (Local Node)"
        LSync[Local Sync Agent]
        LApp[Local PMIS UI]
        LDB[(Local SQLite/PostgreSQL)]
    end

    JS <--> AGW
    GPS <--> AGW
    NIA <--> AGW
    AGW <--> MS
    MS <--> DB
    Sync <--> LSync
    LSync <--> LDB
    LApp <--> LDB
```
