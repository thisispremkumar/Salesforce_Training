# Student Placement Portal - Sprint 10: Component Communication, Forms, LDS and Reusable LWC Architecture

## Chapter 10 Overview

Sprint 10 transforms isolated Lightning Web Components into a cohesive enterprise application architecture. Rather than relying on a single "god component", the application is designed as a network of focused components that cooperate through clean communication channels, Lightning Data Service (LDS), imperative Apex, client/server validation, and reactive data refreshing.

---

## 1. Component Tree Architecture

```text
StudentPlacementPortal (Master Orchestrator Component)
│
├── StudentSummary (Displays student profile overview & placement status)
│   └── StatusBadge (Reusable status badge)
│
├── StudentProfile (Sprint 28: Profile editing form with client & server validation)
│
├── EligibleJobs (Retrieves & displays eligible job postings)
│   ├── JobCard (Displays job card details, dispatches viewdetails, apply, favorite events)
│   └── EmptyState (Sprint 30: Reusable empty state display)
│
├── MyApplications (Displays student applications list & status)
│   ├── StatusBadge (Reusable status badge)
│   └── EmptyState (Reusable empty state display)
│
└── OfferSummary (Displays active job placement offers)
    ├── StatusBadge (Reusable status badge)
    └── EmptyState (Reusable empty state display)
```

---

## 2. Component Communication Flow

### Parent → Child Communication (Data Flow Downward)
- **State Ownership:** `StudentPlacementPortal` owns the active `selectedStudentId` state.
- **`@api` Properties:** The parent passes `studentId` down to child components via `@api studentId`:
  ```html
  <c-student-summary student-id={selectedStudentId}></c-student-summary>
  <c-student-profile student-id={selectedStudentId}></c-student-profile>
  <c-eligible-jobs student-id={selectedStudentId}></c-eligible-jobs>
  <c-my-applications student-id={selectedStudentId}></c-my-applications>
  <c-offer-summary student-id={selectedStudentId}></c-offer-summary>
  ```
- **`@api` Public Methods:** Parent calls public methods exposed on child components (e.g. `refreshSummary()`, `refreshJobs()`, `refreshApplications()`, `refreshOffers()`).

### Child → Parent Communication (Event Flow Upward)
- **`c-job-card` → `c-eligible-jobs` (Sprint 27):**
  - `viewdetails`: Dispatched when user clicks View Details (`detail: { jobId }`).
  - `apply` / `applyjob`: Dispatched when user clicks Apply (`detail: { jobId }`).
  - `favorite`: Dispatched when user clicks Bookmark icon (`detail: { jobId, isFavorite }`).
- **`c-student-profile` → `c-student-placement-portal` (Sprint 28 & 29):**
  - `profilesaved`: Dispatched when student updates profile details/CGPA (`detail: { studentId, studentRecord }`).
- **`c-eligible-jobs` → `c-student-placement-portal` (Sprint 31):**
  - `applicationsubmitted`: Dispatched when application submission succeeds (`detail: { studentId, jobId }`).
- **`c-empty-state` → Parent:**
  - `action`: Dispatched when empty state action button is clicked.

---

## 3. Data Strategy

| Mechanism | Usage Location | Architectural Reason |
| :--- | :--- | :--- |
| **Lightning Data Service (LDS)** | `StudentProfile` / `StudentSummary` | Used for standard single-record load/updates, taking advantage of automatic client caching and zero Apex overhead for simple reads. |
| **Wired Apex (`@wire`)** | `getStudents`, `getJobs`, `getStudentApplications`, `getStudentOffers` | Used for multi-record lists, relational SOQL queries (joining `Job__r`), and filtered dataset retrieval. |
| **Imperative Apex** | `submitApplication`, `updateStudentProfile` | Used for explicit user actions (Save Profile, Submit Application) requiring transactional feedback, custom validation, and toast notifications. |
| **Reactive Refresh (`refreshApex`)** | `StudentPlacementPortal`, `EligibleJobs`, `StudentSummary`, `MyApplications` | Used to invalidate Apex client cache and update UI when student CGPA or application status changes. |

---

## 4. Validation Strategy

### Client-Side Validation (Browser UX)
- **Location:** `StudentProfile.js`
- **Purpose:** Checks HTML5 inputs (`checkValidity()`, `reportValidity()`) and verifies required fields (Phone, Email, Branch, CGPA) and valid CGPA numerical range (0.00 to 10.00) before invoking server calls.
- **Benefit:** Instant UI feedback, highlighting invalid fields without unnecessary network latency.

### Server-Side Validation (Business Security & Data Integrity)
- **Location:** `ApplicationService.cls` (`updateStudentProfile`, `submitApplication`, `validateNewApplications`)
- **Purpose:** Enforces authoritative business constraints (CGPA bounds, deadline expiration, duplicate application check, branch eligibility, max backlogs).
- **Benefit:** Guarantees data integrity regardless of client source or direct API access ("Client Validation Is Not Business Security").

---

## 5. Reusable Components

1. **`c-empty-state` (Sprint 30):**
   - Renders formatted empty states with custom title, message, icon, and optional action button.
   - Used across `EligibleJobs`, `MyApplications`, `OfferSummary`, and `StudentPlacementPortal`.
2. **`c-status-badge` (Section 10.13):**
   - Renders standard SLDS status badges with color themes (`success`, `warning`, `error`, `info`) based on status text.
   - Used across `StudentSummary`, `MyApplications`, and `OfferSummary`.

---

## 6. Debugging Story & Architectural Decision

### Debugging Story
During integration testing of Sprint 29, updating a student's CGPA in `studentProfile` saved successfully to Salesforce, but `eligibleJobs` continued to display job opportunities based on the student's old CGPA.
- **Root Cause:** `eligibleJobs` relied on cached Apex wire results (`getJobs`) and was unaware that the student's profile had been modified in a sibling component.
- **Solution:** We established an event-driven reactive refresh architecture: `studentProfile` dispatches a `profilesaved` event to `studentPlacementPortal`, which calls `refreshJobs()` on `eligibleJobs` executing `refreshApex()`.

### Key Architectural Decision
**Decision:** We chose a **Mediator Parent Pattern** over direct sibling references or global state stores.
- **Reason:** Keeping data ownership in `studentPlacementPortal` and routing changes via custom events (`profilesaved`, `applicationsubmitted`) ensures zero direct coupling between `studentProfile`, `eligibleJobs`, and `myApplications`, keeping components reusable and testable in isolation.

---

## 7. Project Learning Notes & Retrospective

Detailed answers for Sprint Retrospective questions 1-7, Interview Corner questions 1-12 & Scenario, and Debug This! Architecture Review Situations 1-6 are documented in [learning-notes/sprint-10.md](file:///c:/Users/premm/Desktop/Projects/salesforce/PlacementManagement/learning-notes/sprint-10.md).

---

## 8. Sprint 11 – Salesforce APIs, REST Integration, Named Credentials & External Systems

### Business Problem
When a student application is selected (`Application__c.Status__c = 'Selected'`), candidate details must automatically sync to an external recruiting company's candidate management platform so recruiters can process interviews and updates without manual data entry.

### External System Interface & API Contract
* **Endpoint:** `callout:Recruitment_API/candidates`
* **HTTP Method:** `POST`
* **Content-Type:** `application/json`
* **JSON Payload:**
  ```json
  {
    "applicationId": "a005g000001ABCDEF",
    "idempotencyKey": "APP-a005g000001ABCDEF-20260813",
    "studentId": "STU10045",
    "name": "Ananya Sharma",
    "email": "ananya@example.com",
    "branch": "CSE",
    "cgpa": 8.4,
    "jobId": "JOB1007",
    "company": "KSquare Technologies",
    "role": "Salesforce Developer",
    "selectionDate": "2026-08-13"
  }
  ```

### Integration Data Flow Architecture
1. **Selection Event:** User updates `Application__c.Status__c = 'Selected'`.
2. **Trigger Dispatch:** `ApplicationTrigger` detects selection state change and sets `Integration_Status__c = 'Pending'`.
3. **Asynchronous Callout Hand-off:** Trigger enqueues `CandidateSyncQueueable` implementing `Database.AllowsCallouts`.
4. **Named Credential Execution:** `CandidateSyncService` issues HTTP POST request using `callout:Recruitment_API/candidates`.
5. **Response Processing:**
   - **200 / 201 Created:** Save `External_Candidate_Id__c` and set `Integration_Status__c = 'Sent'`.
   - **400 / 401 / 403:** Log failure message in `Integration_Error__c` and set `Integration_Status__c = 'Failed'`.
   - **500 / Timeout:** Set `Integration_Status__c = 'Retry Required'` for automated batch processing.
6. **Nightly Batch Processing:** `ScheduledCandidateSync` triggers `BatchCandidateSync` to retry records marked `Retry Required`.

### Authentication Mechanism
* Endpoints and authorization parameters are configured declaratively using Salesforce **Named Credentials** (`Recruitment_API`).
* **Zero secrets in Apex:** No hard-coded usernames, passwords, or bearer tokens in code repository.

### Error Handling & Retry Strategy
* **Failure Logging:** HTTP error status codes and exception stack traces are captured on `Application__c.Integration_Error__c` alongside `Last_Integration_Attempt__c`.
* **Retry Queue:** Server errors (500/503) or callout timeouts transition integration state to `Retry Required`, picked up by nightly batch jobs.

### Idempotency Strategy
* **Duplicate Prevention:** Every callout payload contains a unique `idempotencyKey` formatted as `APP-<ApplicationId>-<Date>`. The external system evaluates this header to update existing candidate submissions rather than creating duplicate candidate records upon retries.

### Integration Pattern Rationale
* **Point-to-Point (Sprint 11 Direct Callout):** Chosen for simplicity and direct 1-to-1 sync between Salesforce and the recruitment system.
* **Middleware (MuleSoft):** Recommended when integrating multiple enterprise platforms (ERP, HR, Legacy DB) to handle enterprise orchestration, routing, rate limiting, and centralized error queues.

### Synchronous vs. Asynchronous Strategy
* **Synchronous (Certification Verification - Integration A):** Used when the user is actively waiting on an LWC screen for instant verification results.
* **Asynchronous (Candidate Selection Sync - Integration B):** Used for background candidate processing to ensure external network delays never block core Salesforce database transactions.
* **Scheduled Batch (Nightly Retry - Integration C):** Used to process high-volume bulk or retry datasets during off-peak hours respecting system governor limits.

