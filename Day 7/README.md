# Sprint 7: Designing Bulk-Safe Apex and Triggers

## 🎯 Sprint Objective

Refactor and design event-driven trigger architecture to be completely **bulk-safe**, ensuring business logic processes collections of records seamlessly without hitting Salesforce Governor Limits (such as 101 SOQL queries or 150 DML statements).

---

## 💡 Key Architectural Concepts & Principles

- **Collections Over Single Records:** Always treat `Trigger.new` and `Trigger.old` as collections rather than single records. Code must be capable of processing 1 to 200+ records in a single transaction.

- **State Change Detection:** Use `Trigger.oldMap` and `Trigger.newMap` to verify whether key fields (e.g., `Status__c`) actually changed before triggering expensive downstream processes, preventing unnecessary automation.

- **Separation of Database & Processing Logic:**

  - **Sets:** Used to collect unique foreign key IDs (e.g., `Student__c` and `Job__c` IDs).

  - **Bulk SOQL:** Queries data in a single database call outside processing loops (`WHERE Id IN :studentIds`).

  - **Maps:** Efficiently map records by ID (`Map<Id, SObject>`) for O(1) memory lookup inside loops.

  - **Bulk DML:** Accumulate updated records in a `List` or `Map` and execute a single `update` / `insert` call outside loops.

- **Trigger Delegation:** Triggers serve strictly as routing tables (Table of Contents), delegating execution to specialized service classes (`StudentService`, `ApplicationService`, `StatisticsService`).

---

## 🛠️ Sprint Deliverables & Refactored Engineering Work

### 1. Sprint 17: Bulk-Safe Eligibility Validation (`ApplicationService.cls`)

- **Requirement:** Validate CGPA, Backlogs, Branch, and Application Deadlines for up to 200 applications simultaneously.

- **Implementation:** Collected all student and job IDs into `Set<Id>`, fetched details using two bulk SOQL queries into `Map<Id, Student__c>` and `Map<Id, Job__c>`, and ran validations entirely in-memory without issuing any SOQL queries inside the iteration loop.

---

### 2. Sprint 18 & Refactoring Challenge: Bulk Student Status Update (`StudentService.cls`)

- **Requirement:** Whenever applications are inserted or statuses change, validate eligibility and update student placement statuses (`Placement_Status__c` / `Is_Placed__c`) safely.

- **Implementation:** Refactored inefficient inline-SOQL and inline-DML trigger logic into `StudentService.updateStudentStatusOnApplication()`, reducing query count from **400+** to **2 SOQL queries** and DML execution from **200+** to **1 DML operation** for 200 records.

---

### 3. Comprehensive Unit Testing (`ApplicationServiceTest.cls`)

- Validated that bulk insertion of **200 concurrent application records** completes successfully within a single transaction using `Test.startTest()` and `Test.stopTest()`.

---

## 📊 Summary of Optimization Impact

| **Metric / Scenario** | **Legacy / Unsafe Approach (200 Records)** | **Refactored Bulk-Safe Architecture** |
|---|---|---|
| **SOQL Query Count** | 400 Queries *(Fails with Limit Exception >100)* | **2 Queries** |
| **DML Statements** | 200 Operations *(Fails with Limit Exception >150)* | **1 Operation** |
| **Trigger Execution** | Monolithic Trigger Logic | Lightweight Routing to Service Layer |
| **Bulk Scalability** | Fails on Data Import / Integration | **Fully Bulk-Safe (200+ Records)** |
