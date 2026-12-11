# Student Record Management System — SRS

Task 1 — Requirement Analysis & SRS Document
Prepared for: Aahana Sinha
CodeOrbit Tech | Software Development Internship
Version 1.0 | December 2026


## 1. Purpose and scope

The proposed application enables a single authorized operator to maintain student records locally using a menu-driven C++17 command-line interface. It replaces repetitive manual record lookup and grade calculation with consistent operations. This document specifies intended behavior, not verified implementation results.

In scope: create, list, search, update and delete records; validate inputs; persist records locally; calculate grades and performance summaries. Out of scope: web access, multi-user synchronization, authentication implementation, attendance, fees and institutional integrations.


## 2. Users and operating environment

Primary actor: a teacher or administrative operator with authorized access to the computer. Assumptions: one operator at a time, synthetic data for demonstrations, writable local storage, Windows or Linux terminal and a C++17 compiler. No internet connection is required at runtime.


## 3. Data and business rules

| Field | Rule |
| --- | --- |
| Roll number | Positive integer; unique identifier. |
| Name | Non-empty text; trim surrounding whitespace. |
| Marks | Finite numeric value from 0 to 100 inclusive. |
| Grade | Derived from marks; not manually editable. |

Proposed grade bands: A+ ≥ 90; A ≥ 80; B ≥ 70; C ≥ 60; D ≥ 50; F below 50. Passing threshold: 50. Average is the arithmetic mean; an empty list displays no average or a clearly labelled zero summary.


## 4. Functional requirements

| ID | Required behavior | Acceptance criterion |
| --- | --- | --- |
| FR-01 | Add a student record. | Valid unique roll, name and marks are stored. |
| FR-02 | List all records. | Display roll, name, marks and grade; show an empty-state message. |
| FR-03 | Search by roll number. | Return matching record or a not-found message. |
| FR-04 | Update existing record. | Valid changes persist; roll remains unique. |
| FR-05 | Delete a record. | Existing record is removed after confirmation; cancel preserves it. |
| FR-06 | Validate input. | Reject duplicate rolls, blank names and invalid marks without changing data. |
| FR-07 | Persist records locally. | Saved records are restored after restart; report storage errors. |
| FR-08 | Show performance summary. | Display count, average, passed and failed totals. |
| FR-09 | Navigate and exit. | Invalid menu input is handled; exit ends the session cleanly. |


## 5. Non-functional requirements

| ID | Quality target |
| --- | --- |
| NFR-01 | Usability: numbered menu, clear prompts and actionable error messages. |
| NFR-02 | Performance: search and list within 2 seconds for 1,000 records on a typical laptop; target to be measured. |
| NFR-03 | Reliability: failed validation must not modify saved records; report file errors. |
| NFR-04 | Maintainability: separate record logic, storage and interface where practical. |
| NFR-05 | Portability: build using a standards-compliant C++17 compiler. |
| NFR-06 | Privacy: restrict access using OS file permissions; use fictional records in public repositories. |


## 6. Use case model

Actor: authorized operator. All operations are initiated through the CLI; persistent storage supports record operations.

```text
Operator -> Student Record Management System -> Local data file
Operations: Add, List, Search, Update, Delete, Summary, Exit
```


## 7. Use case scenarios

| Use case | Main flow and alternatives |
| --- | --- |
| UC-01 Add student | Precondition: menu open. Enter roll, name and marks; validate; save; confirm. Duplicate or invalid input: reject and retry. Postcondition: one new record. |
| UC-02 Search student | Enter roll; display match. If absent, show not-found message. No data changes. |
| UC-03 Update / delete | Select existing roll; enter changes or confirm deletion; save. Missing roll or cancelled deletion leaves data unchanged. |
| UC-04 View summary | Select summary; calculate totals and average. Empty data produces a clear empty-state summary. |


## 8. User stories

US-01: As an operator, I want to add validated records so that duplicate or invalid entries are prevented. (FR-01, FR-06)

US-02: As an operator, I want to find and maintain records quickly so that student information stays accurate. (FR-02–05)

US-03: As an operator, I want saved records and grade summaries so that I can review performance across sessions. (FR-07–08)


## 9. Requirements traceability and acceptance tests

| Test ID / requirement | Scenario | Expected result |
| --- | --- | --- |
| AT-01 / FR-01,02 | Add roll 101, Demo Student, 95; list. | One record with grade A+. |
| AT-02 / FR-03 | Search 101 and 999. | Match and not-found respectively. |
| AT-03 / FR-04 | Update 101 marks to 80. | Grade A; changes saved. |
| AT-04 / FR-05 | Cancel, then confirm deletion. | Record retained, then removed. |
| AT-05 / FR-06 | Duplicate roll; blank name; -1, 101, NaN marks. | Rejected; data unchanged. |
| AT-06 / FR-07 | Save record; restart application. | Record restored. |
| AT-07 / FR-08 | Marks 95, 50, 30; then empty list. | Average 58.33; 2 pass, 1 fail; safe empty state. |
| AT-08 / FR-09 | Enter invalid menu option, then exit. | Error prompt; clean exit. |
| AT-09 / NFR-02,03 | 1,000 records; simulate unwritable storage. | Meet timing target; report failure. |


## 10. Constraints and review

Local storage format and exact error recovery strategy are implementation decisions. The grading scale, deletion confirmation and performance target are proposed requirements to be reviewed against the actual Task 3 application. Acceptance tests above are planned, not reported as executed. Before submission, review the specification and reconcile any differences with the implementation.

Reference: CodeOrbit Tech, two-month Software Development Internship task instructions, Task 1: Requirement Analysis & SRS Document.
