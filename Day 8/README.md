# Sprint 08 — Asynchronous Apex & Large Data Architecture

## Overview & Business Context

As the **Placement Management System** grows, critical business processes—such as external integrations, large-scale historical recalculations, and daily administrative updates—can no longer execute synchronously within the user's primary database transaction.

In **Sprint 08**, we offloaded secondary and heavy data processing to asynchronous Apex execution channels. This guarantees immediate user interface responsiveness while keeping all background calculations compliant with Salesforce Governor Limits.

---

## Architectural Objectives

1. **Synchronous vs. Asynchronous Boundary:** Protect primary user transactions by executing core validations synchronously and delegating heavy or external tasks to the background.

2. **Queueable Job Chaining:** Structure sequential background tasks (e.g., synchronizing placement details externally before sending student notifications).

3. **Large-Volume Processing:** Use **Batch Apex** to process hundreds of thousands of historical application records without breaching CPU time, Heap size, or DML limits.

4. **Time-Driven Automation:** Use **Scheduled Apex** combined with **Batch Apex** to handle recurring time-based business rules (e.g., closing expired job openings every morning at 6:00 AM).

---

## Component Architecture & System Design

```text
[ User Action / Trigger ]
          │
          ▼
┌──────────────────────────┐
│   Synchronous Layer      │ ── (Primary DML & User Response)
└──────────┬───────────────┘
           │
     System.enqueueJob()
           │
           ▼
┌──────────────────────────┐
│   ExternalPlacementSync   │ ── (Queueable Job A: External Callout)
└──────────┬───────────────┘
           │
     System.enqueueJob() (If Success)
           │
           ▼
┌──────────────────────────┐
│ PlacementNotificationJob  │ ── (Queueable Job B: Process Notifications)
└──────────────────────────┘

──────────────────────────────────────────────────────────────────

┌──────────────────────────┐
│   ExpiredJobScheduler    │ ── (Schedulable: 6:00 AM Daily)
└──────────┬───────────────┘
           │
    Database.executeBatch()
           │
           ▼
┌──────────────────────────┐
│     ExpiredJobBatch      │ ── (Batchable: Processes Expired Jobs in Chunks)
└──────────────────────────┘
