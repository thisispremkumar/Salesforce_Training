# Placement Management System – Engineering Sprint

## Overview
This repository contains the implementation of **Part III: Engineering Sprint** for the **Placement Management System**. The goal of this sprint is to orchestrate end-to-end enterprise business transactions in Salesforce using **Apex, SOQL, DML, and Lightning Web Components (LWC)**.

---

## 🎯 Sprint Objectives
- **Data Integrity & Security:** Enforce user-mode security (`WITH USER_MODE`, `insert As User`) across all database queries and executions.
- **Service-Oriented Architecture:** Isolate core business logic inside `ApplicationService.cls` to maintain clean separation of concerns.
- **Selective Data Retrieval:** Execute targeted SOQL queries retrieving only essential fields required for business decisions.
- **Business Rule Validations:** Enforce duplicate checks, deadline verifications, CGPA, and backlog eligibility rules *before* performing database updates.
- **Dynamic LWC Dashboard:** Connect `placementHome` component to Apex to provide real-time status updates and user feedback via toast notifications.

---

## 🚀 Implemented User Stories

| Story ID | Requirement | Implementation Details | Status |
| :--- | :--- | :--- | :--- |
| **US-7** | Retrieve student information | SOQL queries student CGPA, backlogs, and branch details dynamically. | ✅ Complete |
| **US-8** | Retrieve job criteria | SOQL retrieves minimum CGPA, backlog limits, allowed branches, and deadlines. | ✅ Complete |
| **US-9** | Prevent duplicate applications | Checks `Application__c` records for existing student and job pairings prior to submission. | ✅ Complete |
| **US-10** | Create and save applications | Inserts a new `Application__c` record with `Submitted` status upon validation success. | ✅ Complete |
| **US-11** | Update application status | Updates job application lifecycle state (`Submitted`, `Approved`, `Rejected`). | ✅ Complete |
| **US-12** | User feedback notifications | Dispatches green success toasts or red validation error toasts directly to the UI. | ✅ Complete |

---

## 🛠️ Data Model & Architecture

### Custom Objects & Relationships
1. **Student (`Student__c`)**
   - Fields: `CGPA__c` (Number), `Active_Backlogs__c` (Number), `Branch__c` (Text)
2. **Job (`Job__c`)**
   - Fields: `Min_CGPA__c` (Number), `Max_Backlogs__c` (Number), `Allowed_Branch__c` (Text), `Deadline__c` (Date)
3. **Application (`Application__c`)**
   - Fields: `Student__c` (Master-Detail), `Job__c` (Master-Detail), `Applied_Date__c` (DateTime), `Status__c` (Picklist)

---

## 🔄 Transaction Flow Sequence

```text
Receive LWC Request
       ↓
Retrieve Student Record (SOQL)
       ↓
Retrieve Job Record (SOQL)
       ↓
Check Duplicate Application
       ↓
Validate Eligibility Rules (CGPA, Backlogs, Deadline)
       ↓
Create Application Record (DML)
       ↓
Return Toast Confirmation to LWC
