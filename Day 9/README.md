# Day 09: Student Placement Portal (LWC Engineering Journey)

## Executive Summary & Engineering Journey

This repository documents the end-to-end engineering journey of designing, refactoring, and delivering the **Student Placement Portal** on Salesforce using **Lightning Web Components (LWC)** and Apex Service Architecture.

---

## 1. Business Problem

### What User Problem Did We Solve?
University placement cell administrators and students previously lacked a unified, real-time interface for placement management. 
- **Student Pain Points**: Students had no single dashboard to view their profile, check job eligibility criteria (CGPA, backlogs, branch), inspect job descriptions, submit applications, or monitor active placement offers.
- **Administrative & Data Integrity Risks**: Business logic (eligibility enforcement, backlog limits, branch constraints, and duplicate checks) was fragmented, creating risks of invalid applications or duplicate submissions.

### The Solution
We engineered a modular **Student Placement Portal** that provides:
1. Real-time profile summary and placement status badge.
2. Dynamic job card discovery displaying Company, Role, Package (LPA), Location, and Deadline.
3. One-click application submission with automated backend eligibility and duplicate checks.
4. Real-time application history and interview status tracking.
5. Active job offer highlights banner.

---

## 2. Component Architecture

```
                              ┌──────────────────────────────────────────────┐
                              │           studentPlacementPortal             │
                              │         (Master Portal Container)            │
                              └──────────────────────┬───────────────────────┘
                                                     │
         ┌──────────────────┬────────────────────────┼────────────────────────┬──────────────────┐
         ▼                  ▼                        ▼                        ▼                  ▼
┌─────────────────┐ ┌───────────────┐        ┌───────────────┐        ┌───────────────┐  ┌───────────────┐
│ studentSummary  │ │ offerSummary  │        │ eligibleJobs  │        │ jobCard (xN)  │  │myApplications │
│  (Profile View) │ │(Active Offers)│        │  (Container)  │        │ (Child Card)  │  │(App History)  │
└─────────────────┘ └───────────────┘        └───────┬───────┘        └───────────────┘  └───────────────┘
                                                     │                        ▲
                                                     └────── Downward Data ───┤
                                                             Upward Event ────┘
```

| Component | Responsibility | Inputs (`@api`) | Output Events |
|---|---|---|---|
| `studentPlacementPortal` | Master dashboard orchestrating global student profile selection and tab navigation. | None | None |
| `studentSummary` | Displays student profile details (Name, Branch, CGPA, Placement Badge). | `studentId` | None |
| `eligibleJobs` | Parent container for job retrieval, refresh state, and handling application submissions. | None | None |
| `jobCard` | Independent child component presenting single job position details and "View Details" modal. | `job`, `isProcessing` | `applyjob` |
| `myApplications` | Data table displaying submitted applications, application status, and interview stage. | `studentId` | None |
| `offerSummary` | Congratulations banner and list view displaying secured job offers. | `studentId` | None |

---

## 3. Data Flow Architecture

Information travels from the Salesforce Multi-Tenant Database to the user's browser via a structured 5-stage pipeline:

```
[Salesforce DB: Job__c, Student__c, Application__c]
                      │
                      ▼
[Apex Service: ApplicationService.cls] (@AuraEnabled SOQL Query)
                      │
                      ▼
[LWC Wire Adapters / Imperative Call] (@wire(getJobs), submitApplication)
                      │
                      ▼
[LWC Controller: JavaScript Reactive State] (@track jobs, selectedStudentId)
                      │
                      ▼
[HTML Template Rendering] ({job.Company_Name__c}, template for:each)
```

1. **Database Layer**: `Job__c`, `Student__c`, and `Application__c` records store placement metadata.
2. **Apex Service Layer**: `ApplicationService.cls` executes optimized SOQL queries and applies business logic contracts (`without sharing` for service queries).
3. **LWC Wire & Imperative Layer**: LWC controllers wire Apex methods using `@wire` for reactive data fetching or invoke imperative Apex for DML operations.
4. **Reactive State Management**: Component `@track` properties update upon receiving wired data payloads.
5. **Template Rendering**: LWC engine updates the DOM via declarative HTML bindings.

---

## 4. User Interaction Flow: Apply Button Click

When a student clicks the **Apply** button on a `jobCard`, the following event-driven execution pipeline is triggered:

```text
[User Clicks "Apply" Button on jobCard]
                 │
                 ▼
[jobCard.js: handleApplyClick()]
                 │
                 ▼
[Dispatch Upward Custom Event: new CustomEvent('applyjob', { detail: { jobId } })]
                 │
                 ▼
[eligibleJobs.js: handleApplyJob(event)]
                 │  - Validates student selection
                 │  - Sets isProcessing = true (activates spinner, disables buttons)
                 ▼
[Imperative Apex Call: ApplicationService.submitApplication({ studentId, jobId })]
                 │
                 ▼
[Apex Backend Execution]
                 │  1. Check Deadline (Deadline__c >= TODAY)
                 │  2. Check Duplicate Application (checkDuplicateApplication)
                 │  3. Check Student Eligibility (CGPA, Backlogs, Branch)
                 │  4. Insert Application__c Record via DML
                 ▼
[Apex Returns Response String: "SUCCESS: ..."]
                 │
                 ▼
[eligibleJobs.js Promises Handlers]
                 │  .then(): Dispatches ShowToastEvent ('success' variant)
                 │  .then(): Invokes refreshApex(wiredJobsResult)
                 │  .finally(): Resets isProcessing = false
```

---

## 5. Visual UI States & Screenshots

Detailed visual representations of all UI states are documented in [screenshots/SCREENSHOTS.md](file:///c:/Users/premm/Desktop/Projects/salesforce/PlacementManagement/Day-09-LWC/screenshots/SCREENSHOTS.md).

1. **Eligible Jobs View**: Grid listing of open job cards with company names, LPA packages, locations, and deadlines.
2. **In-Flight Loading State**: `<lightning-spinner>` overlay with disabled controls to prevent duplicate submissions.
3. **Application Success State**: Green `ShowToastEvent` banner confirming successful submission.
4. **Error & Empty State**: Red error toasts for duplicate/eligibility violations, and empty state notice when no open jobs exist.

---

## 6. Key Engineering Decisions

### Decision 1: Eligibility & Validation Logic Maintained Centrally in Apex
- **Rationale**: Application eligibility rules (CGPA requirements, backlog limits, branch restrictions, deadlines, and duplicate checks) represent core business logic.
- **Why**: Keeping validation in `ApplicationService.cls` guarantees that Apex triggers, REST APIs, batch jobs, and LWCs enforce identical validation contracts without duplicating rules in JavaScript.

### Decision 2: Separation of `jobCard` into an Independent Child Component
- **Rationale**: Presenting an individual job posting and capturing user interactions is an isolated UI responsibility.
- **Why**: Parent `eligibleJobs` component handles state, data fetching, and event orchestration, while child `jobCard` remains purely presentational and reusable.

### Decision 3: Imperative Apex Call for DML Execution
- **Rationale**: Wire adapters in LWC are designed for read-only reactive data retrieval. DML record insertion is an explicit state-modifying action triggered by a button click.
- **Why**: Imperative calls allow explicit `.then()`, `.catch()`, and `.finally()` block handling to control loading spinners, toast messages, and state reset.

---

## 7. Challenges Faced & Resolution

### Problem
During unit and batch testing (`PlacementCategoryBatchTest`, `ExpiredJobSchedulerTest`), Apex DML operations failed with `System.DmlException: Operation failed due to fields being inaccessible`.

### Root Cause
Service and batch classes were executing DML using `WITH USER_MODE` or `update As User`. In automated test runs and scheduled batch contexts without an active UI session, field-level security (FLS) for custom fields (`Placement_Category__c`, `Status__c`) was restricted for the context user, aborting execution.

### Resolution
- Created a `Placement_Management_Admin` Permission Set with Read/Edit access to all custom fields.
- Assigned the Permission Set to test users in unit test setups.
- Refactored automated batch jobs (`PlacementCategoryBatch`, `ExpiredJobBatch`) to execute `without sharing` with system DML and clean SObject instantiation (`new Application__c(Id = app.Id, Placement_Category__c = category)`).
- Achieved 100% test pass rate across all Apex test classes.

---

## 8. Learnings & Shift in Mindset

Developing this project evolved my software design mindset in three core areas:

1. **Component-Driven Mindset**: Interfaces should be assembled from small, single-purpose components rather than built as monolithic pages.
2. **Strict Component Boundaries**: Data flows down via immutable `@api` properties; events communicate up via custom events (`CustomEvent`).
3. **Resilient Asynchronous UX**: Every user interaction that triggers a network request must explicitly handle loading states, disabled buttons, and informative toast feedback.

<img width="1920" height="1080" alt="Screenshot 2026-08-12 105540" src="https://github.com/user-attachments/assets/c32826ba-08f3-467e-a769-4720083c4a25" />
<img width="1920" height="1020" alt="Screenshot 2026-08-12 105555" src="https://github.com/user-attachments/assets/c453aa3a-7f31-4fed-b6f1-0977d999bce1" />
