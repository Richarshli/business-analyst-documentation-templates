# Requirements Traceability Matrix (RTM)

Track how each business requirement connects to user stories, system modules, and UAT test cases from discovery through release sign-off.

## Requirement Entry Template

### REQ-XXX: Requirement Title

* **Business Objective:** State the business goal this requirement supports.
* **User Story Reference:** Link to the matching story in `User-Stories.md` (for example, Story 1).
* **Source / Stakeholder:** Name the requesting team or document.
* **System Module:** Identify the UI, API, or reporting component affected.
* **Priority:** High, Medium, or Low.
* **UAT Test Case ID:** Reference the matching test case in `UAT-Test-Cases.md` (for example, UAT-001).
* **Verification Status:** Planned, In Progress, Passed, or Blocked.
* **Notes:** Record open questions, dependencies, or change dates.

## Sample Entries (Aligned with `User-Stories.md`)

### REQ-001: Online Request Submission

* **Business Objective:** Reduce manual intake delays and let customers submit service requests directly.
* **User Story Reference:** Story 1 (Customer online request submission)
* **Source / Stakeholder:** Customer Operations
* **System Module:** Customer Portal / Request Form
* **Priority:** High
* **UAT Test Case ID:** UAT-001
* **Verification Status:** Planned
* **Notes:** Confirm required fields and confirmation email wording before UAT.

### REQ-002: Unified Customer Context for Support Representatives

* **Business Objective:** Shorten ticket handling time by showing key customer details in one view.
* **User Story Reference:** Story 2 (Support representative customer display)
* **Source / Stakeholder:** Support Team Lead
* **System Module:** Support Console / Customer Profile
* **Priority:** High
* **UAT Test Case ID:** UAT-002
* **Verification Status:** Planned
* **Notes:** Verify role-based access rules for sensitive customer fields.

### REQ-003: Manager Performance Reporting Dashboard

* **Business Objective:** Give managers visibility into team throughput and SLA adherence.
* **User Story Reference:** Story 3 (Manager reporting dashboards)
* **Source / Stakeholder:** Operations Management
* **System Module:** Reporting / Analytics Dashboard
* **Priority:** Medium
* **UAT Test Case ID:** UAT-003
* **Verification Status:** Planned
* **Notes:** Agree on refresh cadence and date-range filters during sprint review.
