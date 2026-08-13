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

