# Placement Management System
## Triggers & Event Automation

## Overview

This repository contains the event-driven trigger architecture and specialized service layer for the **Placement Management System**.

The implementation follows Salesforce Apex best practices by keeping triggers lightweight and delegating all business logic to dedicated service classes. This results in a clean, modular, scalable, and maintainable automation framework.

---

## Architecture

### Design Principles

- **Separation of Concerns**
  - Triggers only respond to database events (`before insert`, `after insert`, `after update`).
  - No business logic, SOQL, or DML operations are written inside triggers.

- **Service Layer Pattern**
  - Business logic is delegated to specialized Apex service classes.
  - Each service has a single responsibility.

- **Open/Closed Principle**
  - New automation (notifications, integrations, statistics, etc.) can be added with minimal trigger modifications.
  - Existing functionality remains unchanged when introducing new features.

---

# Completed Sprints

## Sprint 13 – Responding to a New Application (Validation)

### User Stories
- US-13
- US-16

### Objective

Automatically validate student applications before they are committed to the database.

### Implementation

- Created `ApplicationTrigger.trigger`
- Implemented `before insert` logic
- Delegated validation to:

```apex
ApplicationService.validateNewApplications(Trigger.new);
```

### Validations Performed

- Student CGPA eligibility
- Active backlog verification
- Application deadline validation

Invalid applications are rejected using:

```apex
app.addError();
```

This guarantees consistent validation regardless of whether records are created through:

- Salesforce UI
- Flow
- Data Loader
- REST API
- Apex

---

## Sprint 14 – Updating Placement Statistics

### User Story

- US-14

### Objective

Automatically mark students as placed whenever an application is approved.

### Implementation

Extended the trigger to support:

- `after insert`
- `after update`

Created:

- `StatisticsService.cls`

When an application first reaches the **Approved** status:

```text
Application
        ↓
Approved?
        ↓
StatisticsService
        ↓
Student.Is_Placed__c = true
```

Responsibilities of `StatisticsService`:

- Collect Student IDs
- Query related students
- Update `Is_Placed__c`
- Perform bulk update

---

## Sprint 15 – Sending Notifications

### User Story

- US-15

### Objective

Notify stakeholders whenever an application status changes.

Supported status changes include:

- Submitted
- Approved
- Rejected

### Implementation

Created:

- `NotificationService.cls`

Trigger responsibilities:

- Detect status changes
- Pass changed applications to the notification service

```apex
NotificationService.sendStatusNotifications(statusChangedApps);
```

The notification service handles:

- Querying related records
- Preparing notification data
- Event logging
- Future email integration

This keeps communication logic completely independent of trigger logic.

---

## Sprint 16 – Preparing for Future Requirements

### User Stories

- US-16
- US-17

### Objective

Notify the Alumni Office whenever a student secures placement without rewriting existing business logic.

### Implementation

Created:

- `AlumniService.cls`

Added only one additional delegation call inside the trigger:

```apex
AlumniService.processApprovedApplications(newlyApprovedApps);
```

The service:

- Retrieves student information
- Logs alumni notifications
- Serves as the integration point for future external systems

This demonstrates the extensibility of the architecture.

---

# Project Structure

```text
force-app/
└── main/
    └── default/
        ├── classes/
        │   ├── ApplicationService.cls
        │   ├── StatisticsService.cls
        │   ├── NotificationService.cls
        │   └── AlumniService.cls
        │
        ├── objects/
        │   └── Student__c/
        │       └── fields/
        │           └── Is_Placed__c.field-meta.xml
        │
        └── triggers/
            └── ApplicationTrigger.trigger
```

---

# Final Apex Code

## 1. ApplicationTrigger.trigger

```apex
trigger ApplicationTrigger on Application__c (before insert, after insert, after update) {

    // --- SPRINT 13: Validation before insert ---
    if (Trigger.isBefore && Trigger.isInsert) {
        ApplicationService.validateNewApplications(Trigger.new);
    }

    // --- SPRINT 14, 15 & 16: After Insert / After Update Automation ---
    if (Trigger.isAfter) {
        List<Application__c> newlyApprovedApps = new List<Application__c>();
        List<Application__c> statusChangedApps = new List<Application__c>();

        for (Application__c app : Trigger.new) {
            Boolean isApprovedNow = app.Status__c == 'Approved';

            if (Trigger.isInsert) {
                if (isApprovedNow) {
                    newlyApprovedApps.add(app);
                }
                statusChangedApps.add(app);
            } else if (Trigger.isUpdate) {
                Application__c oldApp = Trigger.oldMap.get(app.Id);
                Boolean statusChanged = app.Status__c != oldApp.Status__c;

                if (isApprovedNow && oldApp.Status__c != 'Approved') {
                    newlyApprovedApps.add(app);
                }

                if (statusChanged) {
                    statusChangedApps.add(app);
                }
            }
        }

        // Sprint 14
        if (!newlyApprovedApps.isEmpty()) {
            StatisticsService.updatePlacementStatistics(newlyApprovedApps);
        }

        // Sprint 15
        if (!statusChangedApps.isEmpty()) {
            NotificationService.sendStatusNotifications(statusChangedApps);
        }

        // Sprint 16
        if (!newlyApprovedApps.isEmpty()) {
            AlumniService.processApprovedApplications(newlyApprovedApps);
        }
    }
}
```

---

## 2. StatisticsService.cls

```apex
public with sharing class StatisticsService {

    public static void updatePlacementStatistics(List<Application__c> approvedApplications) {
        if (approvedApplications == null || approvedApplications.isEmpty()) return;

        Set<Id> studentIds = new Set<Id>();

        for (Application__c app : approvedApplications) {
            if (app.Student__c != null) {
                studentIds.add(app.Student__c);
            }
        }

        if (studentIds.isEmpty()) return;

        List<Student__c> studentsToUpdate = [
            SELECT Id, Name, Is_Placed__c
            FROM Student__c
            WHERE Id IN :studentIds
            WITH USER_MODE
        ];

        for (Student__c student : studentsToUpdate) {
            student.Is_Placed__c = true;
        }

        if (!studentsToUpdate.isEmpty()) {
            update As User studentsToUpdate;
        }
    }
}
```

---

## 3. NotificationService.cls

```apex
public with sharing class NotificationService {

    public static void sendStatusNotifications(List<Application__c> changedApplications) {

        if (changedApplications == null || changedApplications.isEmpty()) return;

        Set<Id> appIds = new Set<Id>();

        for (Application__c app : changedApplications) {
            appIds.add(app.Id);
        }

        Map<Id, Application__c> appDetailsMap = new Map<Id, Application__c>([
            SELECT Id,
                   Status__c,
                   Student__r.Name,
                   Job__r.Name
            FROM Application__c
            WHERE Id IN :appIds
            WITH USER_MODE
        ]);

        for (Application__c app : changedApplications) {

            Application__c fullApp = appDetailsMap.get(app.Id);

            if (fullApp == null) continue;

            System.debug(
                'NOTIFICATION EVENT: Application for ' +
                fullApp.Student__r.Name +
                ' for position ' +
                fullApp.Job__r.Name +
                ' changed status to: ' +
                fullApp.Status__c
            );
        }
    }
}
```

---

## 4. AlumniService.cls

```apex
public with sharing class AlumniService {

    public static void processApprovedApplications(List<Application__c> approvedApplications) {

        if (approvedApplications == null || approvedApplications.isEmpty()) return;

        Set<Id> studentIds = new Set<Id>();

        for (Application__c app : approvedApplications) {
            if (app.Student__c != null) {
                studentIds.add(app.Student__c);
            }
        }

        if (studentIds.isEmpty()) return;

        Map<Id, Student__c> studentMap = new Map<Id, Student__c>([
            SELECT Id,
                   Name,
                   Branch__c
            FROM Student__c
            WHERE Id IN :studentIds
            WITH USER_MODE
        ]);

        for (Application__c app : approvedApplications) {

            Student__c student = studentMap.get(app.Student__c);

            if (student != null) {
                System.debug(
                    'ALUMNI OFFICE NOTIFICATION: Student ' +
                    student.Name +
                    ' (' +
                    student.Branch__c +
                    ') has successfully secured a placement!'
                );
            }
        }
    }
}
```

---

# Architecture Flow

```text
                    Application__c
                          │
                ApplicationTrigger
                          │
      ┌───────────────────┼────────────────────┐
      │                   │                    │
      ▼                   ▼                    ▼
ApplicationService   StatisticsService   NotificationService
                                              │
                                              ▼
                                       AlumniService
```

---

# Key Features

- Lightweight trigger architecture
- Bulkified Apex code
- Service-layer design pattern
- Separation of concerns
- User mode SOQL and DML
- Scalable event-driven automation
- Easy extension for future integrations
- Governor-limit friendly implementation
- Salesforce Apex best practices

---

## Future Enhancements

- Platform Events for asynchronous processing
- Queueable Apex for notification delivery
- Email Alerts integration
- Slack or Microsoft Teams notifications
- External Alumni Office REST API integration
- Custom Metadata-driven notification rules
- Trigger handler framework for enterprise-scale projects

---

**Placement Management System**  
Salesforce Apex | Trigger Architecture | Event-Driven Automation
