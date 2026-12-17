# Musterboard: Product Requirements Document

**Status:** Draft v0.3, open for community review. v0.3 adds the pilot academy's round 2 answers (Q63 to Q85); v0.2 folded in its answers to Q01 to Q62; see [section 13](#13-changes-in-v02-from-pilot-academy-answers) for what changed.

Items marked **[Q##]** depend on a question in [open-questions.md](open-questions.md). Each question has a working assumption, and this document builds to that assumption. Because academies differ, most of these behaviors should be **configuration settings**, not hard-coded rules.

## 1. Summary

Public-safety training academies (fire, EMS, rescue, police recruit and similar) schedule thousands of class meetings a year, staff them with part-time instructors, and keep permanent training records for tens of thousands of people. Many do this on legacy, single-organization systems that handle scheduling adequately but offer no online registration, no self-service for students or departments, manual certificate printing, business rules hidden in free-text notes, little or no contact data for students, and outdated security.

When the first pilot academy was asked for its top three problems, it named: code that is very hard to change, no support for phones, and too many manual steps for repetitive work such as adding courses. Musterboard therefore puts maintainability (configuration over code), mobile-first instructor screens, and bulk and duplicate tools first.

Musterboard is a web application that covers everything such a system does today and adds online registration with optional approval steps, self-service portals for students, instructors and departments, automated prerequisite checks, digital certificates with verification, mobile-first attendance that works offline, modern reporting, and an API that other systems and AI agents can use. Phase 1 must be able to fully replace a legacy system and import all of its history.

## 2. How to use this document (for contributors and AI coding agents)

- Requirements have IDs (for example **SCH-04**). Each has acceptance criteria where needed. Build and test against those.
- **MUST** = required for Phase 1. **SHOULD** = Phase 1 if time allows. **LATER** = designed for, not built.
- Anything marked **[Q##]** is an assumption pending each academy's answer. Prefer configuration settings over hard-coding for these.
- UX principles (UX-xx) and mobile requirements (MOB-xx) are in [ux-and-mobile.md](ux-and-mobile.md).
- The chosen stack is in [ADR 0001](adr/0001-architecture-and-headless-strategy.md).
- Never use real personal data in code, tests, fixtures or issues. Use [sample-data/](../sample-data/).

## 3. Goals and non-goals

**Goals**
- Replace a legacy academy system with no loss of capability or history. [Q02, Q60]
- Be easy to change: rules, lists, roles and templates are configuration, so new courses and policies need no developer. [Q01]
- Work well on phones, above all for instructors. [Q01, Q04]
- Remove repetitive manual steps: duplicate courses and versions, bulk scheduling and staffing. [Q01, Q07]
- Cut office effort on registration, rosters and certificates by moving them online.
- Give students, instructors and departments self-service access to their schedules and records. [Q05, Q35]
- Enforce prerequisites, qualifications and approvals as structured rules instead of notes. [Q10, Q15, Q16]
- Produce trustworthy data for leadership and for state or national reporting. [Q38, Q52]
- Be easy for any academy to adopt: configurable terminology, issuers, roles and rules.

**Non-goals for Phase 1**
- Hosting online course content (video, SCORM, quizzes). Online classes are scheduled and tracked only. [Q06]
- Taking payments or invoicing. Cost per session for sponsored (private) classes is recorded as data only. [Q48, Q49]
- Running payroll. Musterboard exports pay credits; payroll stays in the sponsoring organization's system. [Q29]

## 4. Users and roles

Roles are assigned per user; a user can hold several. Permissions are role-based only, with no per-user overrides. [Q59]

| Role | Who | Main abilities |
|---|---|---|
| System Admin | IT or academy admin | Everything, including users, roles, settings, audit log |
| Office Admin | Academy office staff [Q04] | Manage students, enrollments, rosters, certificates, departments, locations, reports |
| Program Development | Curriculum staff | Manage courses, versions, sessions, prerequisites, certifications, certificate templates |
| Scheduler | Class and instructor scheduler | Build schedule, staff classes, manage availability windows, cancel and reschedule |
| Director / Deputy | Academy leadership | Approve overrides, reciprocity and exceptions; view dashboards [Q46, Q47] |
| Instructor | Part-time and full-time instructors | See own schedule, set availability, take attendance and scores for assigned classes, view own qualifications and pay credits |
| Department Training Officer | Authorized people at each member department or agency [Q05] | View the agency's and members' training records and certificates. Optionally (setting): request firehouse classes, enroll or approve members. A sponsoring agency decides who attends its private classes. [Q48] |
| Student | Firefighters, recruits, EMS, outside trainees | Update profile and contact details; sign up through the public enrollment page; see upcoming classes, transcript and certificates [Q04, Q34, Q35] |
| Read Only | Auditors, oversight staff | View everything staff can view; no changes |

## 5. Domain model

A typical legacy academy model is **Course → Session → Class (one meeting)**, with rosters per meeting. Musterboard keeps sessions and meetings but adds **Course Version** and **Course Offering** so a cohort's run of a course, its roster and its completion are first-class records. [Q07, Q08] See [domain-model.md](domain-model.md) for the diagram.

### 5.1 Core entities

All tables have: `id` (UUID), `created_at`, `created_by`, `updated_at`, `updated_by`, `is_active`, and a `version` column for optimistic locking. All changes are written to the audit log.

| Entity | Key fields | Relationships and rules |
|---|---|---|
| Course | code (unique), name, category, description, is_public | Has many Course Versions. A course is the stable identity of a program (for example "Firefighter I"). New versions keep the course name; past students stay linked to the version they took. [Q07, Q11] |
| Course Version | course_id, version_label (for example "2027"), full_name_on_certificate, total_hours, effective_from, effective_to, status (draft, active, retired), notes, college_credit_institution, college_credit_hours, stipend_eligible, stipend_amount, certificate_hold_for_review (default off), expires (default off) | Has ordered Course Version Sessions, Prerequisite Rules, and one or more Certifications awarded. Only one active version per course for new offerings at a time. |
| Session | code, name, full_name, session_type, duration_hours, has_test, passing_score, instructor_pay_credits, is_active | Reusable building block; can belong to many course versions. [Q09] |
| Course Version Session | course_version_id, session_id, sequence, is_required, effective_from, effective_to | Ordered list of sessions that make up a version. |
| Course Offering | course_version_id, title, host_department_id, primary_location_id, start_date, end_date, capacity, waitlist_capacity, registration_opens, registration_closes, approval_mode (auto_if_prereqs_met, manual, staff_only), require_department_approval (default off), visibility (public, department, private), is_private, sponsoring_department_id, cost_per_session, session_count (derived), status (draft, scheduled, open, closed, completed, cancelled) | Groups the meetings of one run of a course and its enrollments. Attendance and completion are still tracked per meeting, so a student can make up a missed meeting in another offering. [Q08] Firehouse classes are offerings hosted by a department. A private offering is requested and paid for by an outside agency, which decides who attends, subject to prerequisites. [Q21, Q48] |
| Meeting | offering_id (nullable for standalone items), session_id, date, shift, start_time and end_time, location_id, host_department_id, status (scheduled, cancelled, completed), cancel_type (before_arrival, after_arrival), cancel_reason, pay_credit_override, notes | One scheduled class meeting. Has Instructor Assignments and Attendance. In shift-first mode, the shift is the scheduling unit and clock times default from it. [Q22, Q23, Q25] |
| Instructor Assignment | meeting_id, instructor_id, role_designation_id, status (proposed, confirmed, declined, cancelled), pay_credits | Instructor must hold a valid qualification for the session and role unless a scheduler overrides with a reason. |
| Enrollment | offering_id, person_id, requested_at (queue position), source (web form, staff, department, migrated), status (requested, pending_department, pending_prereq_review, enrolled, waitlisted, withdrawn, completed, failed, incomplete), requested_by, approved_by, prereq_override_reason | One per person per offering. Drives rosters for every meeting in the offering. Seats are allocated in requested_at order; a pending enrollment keeps its place. [Q34] |
| Attendance | meeting_id, enrollment_id, present (bool), hours, score, passed, remarks, recorded_by, recorded_at | One row per enrolled student per meeting. [Q37] |
| Person | first_name, middle_initial, last_name, suffix, date_of_birth, email, mobile_phone, other_phone, address, student_id (unique in-house ID, usable on confidential reports), state_id_number, student_code, department_id, instructor_start_date, member_type (firefighter, EMS, fire police, police, outside, cadet), guardian_name and guardian_consent (if under 18), is_instructor, is_student | One record per human; linked to at most one login. [Q36, Q38, Q40] |
| User Account | person_id, email/login, auth_provider, mfa_enabled, last_login, roles | [Q54] |
| Department | name, full_name, code, type (fire department, EMS agency, police, private organization, other), district or township, address, phone, is_private, training_officer person ids | [Q48, Q50] |
| Location | name, address, city, state, zip, type (academy, firehouse, online, virtual, self-paced, other) | Online, Virtual and Self-Paced are location types. |
| Resource | name, type (burn building, maze, smokehouse, tower, pool, apparatus, classroom), capacity | Resource Bookings link a resource to a meeting with conflict checks. SHOULD. [Q24] |
| Certification | name, issuer_id, certificate_template_id, additional_text, validity_months (nullable) | Awarded by course versions. [Q44, Q45] |
| Issuer | name, type (local, state, national, partner organization, other) | Configurable list of certifying bodies. |
| Certificate Template | name, issuer_id, layout definition (HTML/PDF), signatures | Editable by staff. |
| Earned Certification | person_id, certification_id, course_version_id, offering_id, awarded_date, expires_on, hours, certificate_number, verification_code, override (bool), override_reason, approved_by, source (completion, reciprocity, migrated), college_credit_hours, stipend_amount, stipend_status (not eligible, eligible, paid) | Issued automatically on completion (or held for review if the course says so), or by approval. [Q12, Q42] |
| Prerequisite Rule | course_version_id, rule_group, requirement_type (certification, course completion, member type, minimum age), target_id, max_age_months, exempt_member_types | Rules in the same group are OR; groups are AND. [Q15, Q17, Q18] |
| Reciprocity Request | person_id, course_or_certification requested, evidence files, status, reviewer, decision_date, reason | Recognition of outside training. [Q47] |
| Instructor Qualification | instructor_id, course_id, level (for example Lead, Support, Field; editable), granted_on, expires_on (optional), granted_by, status (in training, qualified, evaluator); plus Qualification Exceptions (session_id, add or remove, level) | Approval is given at course level and adjusted per session. Editable from the course screen and from the instructor's profile. [Q31] |
| Instructor Credential | instructor_id, credential_type_id, number, issued_on, expires_on (or not applicable), document | Only the highest credential in a ladder is displayed. [Q32] |
| Credential Type | name, ladder, rank, can_expire | Staff-managed. Example ladders: Instructor I < Live Fire Instructor < Instructor II < Live Fire Instructor in Charge; EMT < Paramedic. A higher rank implies the lower ones. [Q32] |
| Availability | instructor_id, date, shift or time range, status (available, unavailable) | Locked by a Staffing Lock or an existing assignment on that date, or by a monthly window, depending on the academy's setting. [Q28] |
| Staffing Lock | date range, scope, opened_by, opened_at, closed_at | Set by a scheduler while actively assigning instructors. [Q28] |
| Role Designation | name (Lead Instructor, Support Instructor, Field Instructor, Field Supervisor, Pump Test Instructor, EMT, Safety Officer, Evaluator, Proctor, Observer, In Training, Booth Operator, Reserve), default_pay_credits | Legacy rating codes can be imported as inactive. [Q27] |
| Staff Time Entry | person_id, date, category (maintenance, course development, per diem, other), hours or credits, approved_by | Shown on the class calendar as non-class entries or in a separate area (setting); included in the payroll export. [Q30] |
| Class Request | department_id, course_id, preferred dates, expected students, location, notes, status (submitted, approved, scheduled, declined) | [Q21] |
| Notification | recipient, channel (email, SMS later), template, payload, sent_at, status | |
| Audit Log | actor (person or agent), action, entity, entity_id, before, after, timestamp, ip, client | Immutable. Records whether a change came from the UI, the API or an agent. |

## 6. Functional requirements

### 6.1 Curriculum (CUR)
- **CUR-01 MUST** Staff can create, edit, retire and search courses, course versions and sessions. *Acceptance:* a Program Development user can create "Firefighter I" with version "2027" made of ordered sessions, and the version shows total hours as the sum of required session hours unless overridden.
- **CUR-02 MUST** Course versions have effective dates; new offerings can only use an active version; past offerings keep the version they ran under. [Q07]
- **CUR-03 MUST** A course version awards one or more certifications on completion.
- **CUR-04 MUST** Prerequisite rules are defined per course version with AND/OR groups, maximum age, and member-type exemptions. *Acceptance:* Firefighter II requires Firefighter I AND (Natural Gas AND LP Gas completed within 60 months) unless member type is exempt. [Q15, Q17, Q18]
- **CUR-05 SHOULD** Public catalog page and JSON feed of active courses and open offerings for the academy website. [Q14]
- **CUR-06 MUST** Every course has a required category from a managed list. [Q11]
- **CUR-07 MUST** Duplicate a course or course version in one action (sessions, hours, prerequisites, certifications, instructor approvals and notes copied), edit it, and publish it as a new version that keeps the same course name. Earlier students keep the version they took. *Acceptance:* changing one session of a course and publishing it as a new version takes under 10 minutes, and a transcript for an older completion still shows the older version. [Q01, Q07]
- **CUR-08 MUST** A course version can record college credit (institution, credit hours) and a stipend paid to the student on completion. Completions record credit hours and a stipend status (eligible, paid); a report lists stipend-eligible completions by period. [Q12]

### 6.2 Scheduling (SCH)
- **SCH-01 MUST** Schedulers create course offerings and generate their meetings from the version's session list, then adjust dates, times and locations per meeting.
- **SCH-02 MUST** Calendar views (day, week, month, list) filterable by course, session, session type, instructor, department, location and status, for both classes and instructors.
- **SCH-03 MUST** Two scheduling modes per installation. *Shift-first* (the pilot academy's choice): meetings and instructor availability are by shift (for example AM, PM, Night), each shift has a default start and end time, and a scheduler can change the clock times of a single meeting to tell outside agencies when to arrive. *Time-first*: meetings have real start and end times and the shift is derived for reporting. [Q25]
- **SCH-04 MUST** Cancelling a meeting or offering requires a reason and a type, and notifies assigned instructors and enrolled students. *Cancelled before arrival:* pay credits default to zero; a scheduler can mark "pay anyway". *Cancelled after arrival* (for example the host agency did not show up): instructors receive a configurable share of their pay credits, default 50%. [Q22, Q23]
- **SCH-05 MUST** Departments submit class requests online (from a department login, or a public request form if department logins are off); schedulers approve, decline or convert them to offerings. [Q21]
- **SCH-06 SHOULD** Resource booking with conflict warnings for facilities and equipment. [Q24]
- **SCH-07 MUST** Standalone meetings without an offering (pump tests, special sessions, field drills) are supported.
- **SCH-08 MUST** Bulk copy of a schedule pattern (for example, copy a semester to next year).
- **SCH-09 MUST** Private (sponsored) offerings: mark an offering private and name the sponsoring agency, which decides who attends, subject to prerequisites. Staff set the price: a standard cost per session (installation setting, editable per offering). Session count = classes x instructors per class; total cost = session count x cost per session, updated as instructors are assigned. Private offerings never appear on the public schedule. A report lists them by agency and period. No invoicing. [Q48]

### 6.3 Instructors and staffing (INS)
- **INS-01 MUST** Instructors enter availability on a month calendar (by shift or time range), from a phone or computer. Lock policy is a setting. *Staffing lock* (the pilot academy's choice): availability can change at any time except while a scheduler has a Staffing Lock open for those dates, or for a date on which the instructor is already assigned; a blocked change tells the instructor why. *Monthly window:* entry closes on a set day and staff can reopen it. [Q28]
- **INS-02 MUST** When staffing a meeting, the system lists instructors who are approved for the course and level, available, and not double-booked. Each row shows time at the academy and classes assigned year to date, month to date and in the past two weeks. Default sort: fewest assignments in the past two weeks (configurable). Schedulers confirm. [Q26]
- **INS-03 MUST** Assigning an unqualified or unavailable instructor needs an override reason and is logged.
- **INS-04 MUST** Instructors are approved to teach at course level with a level (for example Lead, Support, Field; staff can add, rename or remove levels), and approval can be added or removed for individual sessions. Approvals are managed from the course screen and from the instructor's profile. Optional expiry and evaluator sign-off. *Acceptance:* approving an instructor for a course once makes them eligible for all its sessions. [Q31]
- **INS-05 MUST** Instructor credentials from a staff-managed list of credential types arranged in ladders; profiles show only the highest credential in each ladder. Each credential has an expiry date or "not applicable". SHOULD: reminders 60 and 30 days before expiry. [Q32]
- **INS-06 MUST** Instructors see their schedule, receive email on assignment and change, and can subscribe to a calendar feed that works in Outlook, Google Calendar and Apple Calendar. Email reminders before each class are optional per instructor. [Q33]
- **INS-07 MUST** Pay credits per assignment (from session default, role default, or override) with a monthly export (CSV) per instructor for payroll. [Q29]
- **INS-08 SHOULD** Staff time entries for part-time instructors who also do maintenance, course development or per diem work, shown on the class calendar or in a separate area (setting), included in the payroll export. [Q30, Q85]
- **INS-09 MUST** Send Schedule: staff pick one or more instructors, a date range and recipients, and email each schedule. [Q33]

### 6.4 Registration and enrollment (REG)
- **REG-01 MUST** Students register for open offerings through a public sign-up page that the academy links from its own website; each sign-up arrives as an enrollment with a time stamp. Staff can register anyone; Department Training Officers can register members if enabled. [Q34]
- **REG-02 MUST** Approval mode per offering: *first come, first approved* (approved automatically in order while prerequisites are met and seats remain), *manual approval* by staff, or *staff only*. Department approval is an optional extra step, off by default. Private offerings use the sponsor's list (SCH-09). [Q34, Q48]
- **REG-03 MUST** Prerequisite check runs automatically at registration. If prerequisites are not met or cannot be determined, the student is still enrolled as *Pending* and keeps their place in line until staff verify. Staff can override with a reason; a setting allows a hard block per course. [Q15, Q16, Q34]
- **REG-04 MUST** Capacity and waitlist with automatic promotion and notification. Seats and waitlist order follow sign-up time, including for Pending students. [Q34]
- **REG-05 MUST** Withdrawals by student, department or staff, with reason.
- **REG-06 MUST** Duplicate-person detection at registration (student ID, name, date of birth, department, state ID number). Possible duplicates are flagged for staff to merge; the system never merges on its own. [Q39]
- **REG-08 MUST** Student IDs are generated by the system and contain no personal data. Academies migrating from a scheme built from names or government ID digits keep the old value as a searchable legacy ID, shown only to staff. Other identifiers (state ID and similar, for outside agencies) are stored as typed external IDs. Never store full Social Security numbers. [Q82]
- **REG-07 MUST** Under-18 registrants require guardian consent before enrollment is confirmed. [Q40]

### 6.5 Attendance, results and completion (ATT)
- **ATT-01 MUST** Attendance is recorded per meeting; default is blank, not present. Capture mode is a setting: *office entry from sign-in sheets* (the pilot academy's choice: instructors do not record student information on phones) or *instructor entry* on phone, tablet or desktop. [Q37, Q57, Q64, Q66]
- **ATT-02 MUST** For sessions with a test, record score; pass is computed from the session's passing score. Staff can change attendance, hours, scores and pass/fail with a reason, and the change is logged. [Q37]
- **ATT-03 MUST** Printable sign-in sheet per meeting, pre-filled with the roster, with lines for walk-ins and make-ups.
- **ATT-06 MUST** Fast office entry from sign-in sheets: roster in sheet order, "mark all present" then exceptions, inline scores and hours, keyboard-only. *Acceptance:* a 30-student roster with three absences entered in under 2 minutes. [Q66]
- **ATT-07 LATER** Student QR self check-in confirmed by the instructor. [Q67]
- **ATT-04 MUST** Completion is tracked per session. An enrollment is complete when every required session has been attended, in this offering or as a make-up in another offering (any location, now or later), and all tests passed. Whether a make-up may come from a newer version of the course is a setting (default: yes, if the version contains the same session). Staff can mark complete with an override reason. [Q08]
- **ATT-05 MUST** Make-up tracking: staff add a student to a single meeting of another offering as a make-up; the student's record shows make-ups still owed per course. [Q08]

### 6.6 Certifications and certificates (CER)
- **CER-01 MUST** When completion requirements are met, the system issues the Earned Certifications and emails the certificate automatically. A per-course setting can hold certificates for staff review instead (off by default). [Q42]
- **CER-02 MUST** Certificates render as PDF from editable templates per issuer, with certificate number, hours, dates and a verification QR code and URL. [Q43, Q44]
- **CER-03 MUST** Public verification page shows name, certification, date and status for a verification code, and nothing else.
- **CER-04 MUST** Students download their certificates; departments download their members' certificates; staff can bulk print.
- **CER-05 SHOULD** Expiring certifications with reminders and recertification paths, turned on course by course (off by default). [Q45]
- **CER-06 MUST** Requirement overrides need Director/Deputy approval with a reason. [Q46]
- **CER-07 MUST** Reciprocity requests with document upload, review and approval, producing an Earned Certification with source "reciprocity". [Q47]

### 6.7 Self-service portals (POR)
- **POR-01 MUST** Student portal: profile and contact details (the main need), upcoming classes and pending sign-ups, transcript (all completions including migrated history), certificates. [Q04, Q35]
- **POR-02 SHOULD** Department portal: member list and member transcripts and certificates (read only). Pending approvals, class requests and enrolling members are settings, off by default (the pilot academy wants view-only). [Q05, Q73]
- **POR-03 MUST** Instructor portal, phone-first around what instructors do most: class calendar and own schedule, submitting and changing availability, assignments. Also qualifications, credentials, pay credit history, and attendance-taking when that capture mode is on. [Q63]

### 6.8 Notifications (NOT)
- **NOT-01 MUST** Email for: registration received, approved, waitlisted, promoted, cancelled; meeting reminders (48 hours before); instructor assignment, change and cancellation; certificate issued; credential or certification expiring.
- **NOT-02 MUST** Staff-editable email templates.
- **NOT-03 SHOULD** Text messages (SMS) through a swappable adapter, with a per-installation monthly cap; each person picks text, email or both. Default: text for students and instructors, email for departments. [Q69]

### 6.9 Reporting (RPT)
- **RPT-01 MUST** Every list exports to CSV, Excel and PDF. [Q53]
- **RPT-02 MUST** Standard reports: offering roster, meeting sign-in sheet, student transcript, instructor schedule, instructor pay credits by period, classes by course/department/location/year, completions and pass rates, cancellations. [Q51]
- **RPT-03 SHOULD** Leadership dashboard: students trained, training hours delivered, pass rate, instructor utilization, department participation, by year and month. [Q52]
- **RPT-04 SHOULD** Pluggable export for state or national training-record reporting; each jurisdiction's format is an adapter. [Q38]
- **RPT-05 MUST** Any person-level report can show the student ID instead of names, for sharing reports confidentially. [Q38]
- **RPT-06 MUST** Reports for stipend-eligible completions (CUR-08) and private offerings with session count and cost (SCH-09). [Q12, Q48]

### 6.10 Administration (ADM)
- **ADM-01 MUST** Manage lookups: course categories, session types, role designations, issuers, departments, locations, resources, certificate templates, member types.
- **ADM-02 MUST** User and role management; account lock and unlock; deactivate.
- **ADM-03 MUST** Audit log viewer, filterable by user, entity and date.
- **ADM-04 MUST** System settings for every [Q##]-dependent behavior listed above.
- **ADM-05 MUST** Configurable terminology for key labels (for example "Department" vs "Agency", "Session" vs "Module") so academies can use their own words.

### 6.11 API and agents (API)
- **API-01 MUST** Every action available in the UI is available through a documented, versioned API described by an OpenAPI spec. The web UI uses the same API.
- **API-02 MUST** API access uses the same roles and permissions as the UI; tokens are scoped to a user and can be revoked.
- **API-03 SHOULD** An MCP server exposes safe, task-level tools (for example "find qualified instructors for a meeting", "show my schedule", "draft an offering") to AI agents, acting as a signed-in user. See ADR 0001.
- **API-04 MUST** Agent and API writes that change records go through the same validation, approval and audit rules as the UI. High-impact actions (issuing certificates, overrides, bulk cancels) require human confirmation.
- **API-05 MUST** Full data export (CSV) and a read API for departments, so an academy is never locked in.

### 6.12 Sign-in and identity (IDN)
- **IDN-01 MUST** Sign in with **Microsoft** (Entra ID / Microsoft 365, work or school and personal accounts) and **Google** (Google Workspace and Gmail accounts) using OpenID Connect.
- **IDN-02 MUST** Standard **email and password** accounts that anyone can create, with email verification, password reset, and optional passkeys and magic links.
- **IDN-03 MUST** Optional multi-factor authentication (authenticator app or passkey) for all users; administrators can require it per role.
- **IDN-04 MUST** One person can link several sign-in methods (for example Google and email) to the same account. Matching on verified email only; never merge accounts silently.
- **IDN-05 MUST** Administrators choose which sign-in methods are enabled, and can restrict staff roles to the organization's domain (for example only `@yourdepartment.org` through Microsoft).
- **IDN-06 SHOULD** Generic OIDC and SAML for other identity providers (Okta, state identity systems).

### 6.13 Email, calendar and deployment integrations (INT)
- **INT-01 MUST** Email sending through a swappable adapter: **Microsoft 365** (Microsoft Graph or SMTP), **Google Workspace / Gmail** (Gmail API or SMTP relay), **generic SMTP**, or an email API provider. Configured in admin settings, with a "send test email" button.
- **INT-02 SHOULD** Optional **calendar sync**: instructors and students can connect their Google Calendar or Microsoft Outlook calendar so assignments and classes appear and update automatically. Every user also gets a read-only iCal feed that works with any calendar (INS-06).
- **INT-03 LATER** SMS through a swappable adapter (for example Twilio).
- **INT-04 MUST** Deployment is not tied to one provider. Railway is the documented default; the same container images run anywhere with Docker Compose (on-premises server, Azure, Google Cloud, AWS or another host). All provider-specific settings are environment variables. See [deployment.md](deployment.md).

## 7. Key workflows

### 7.1 Firehouse class, from request to certificate
1. Department Training Officer submits a class request (course, preferred dates, expected students).
2. Scheduler approves and creates a course offering hosted by the department, generating meetings from the course version.
3. System proposes qualified, available instructors per meeting; scheduler confirms; instructors are emailed.
4. Department enrolls members (or members self-register and the department approves); prerequisite checks run.
5. Instructors take attendance and enter scores per meeting.
6. When all required sessions are complete, the enrollment completes, certifications are created and released, and students and the department are notified.
7. Monthly, the pay credit export goes to payroll.

### 7.2 Academy open-enrollment class
As above, except the offering is created by the scheduler with enrollment mode "open" and visibility "public", and appears on the website feed.

### 7.3 Reciprocity
Student or department submits outside training evidence; Office Admin reviews; Director/Deputy approves; an Earned Certification is created with source "reciprocity".

## 8. Non-functional requirements

- **Security:** HTTPS only. Sign-in with Microsoft, Google, or email and password, with MFA (see IDN). Sign-in strength can vary by role: MFA required for staff and admin roles by default; instructors get the easiest safe option (one-time code or passkey, then a long-lived session on their own phone, default 60 days). Role-based access enforced on the server. Personal data encrypted at rest. [Q54]
- **Privacy and retention:** training records kept permanently by default (configurable); personal contact data visible only to staff, the person, and their department's training officer; data export and correction on request. [Q41]
- **Accessibility and design standard:** WCAG 2.2 AA. One established component system (shadcn/ui on Radix primitives with Tailwind CSS), following current platform conventions: responsive layouts, light and dark themes, keyboard support, clear focus states, and consistent patterns for lists, forms and dialogs. See [ux-and-mobile.md](ux-and-mobile.md). [Q58]
- **Devices:** responsive; attendance and instructor screens designed mobile-first. See [ux-and-mobile.md](ux-and-mobile.md). [Q57]
- **Performance:** calendar month view with 500 meetings renders in under 2 seconds; list pages under 1 second for 50,000-row tables with server-side paging.
- **Availability and backup:** 99.5% during academy operating hours; point-in-time restore; nightly backups with 30-day retention plus a daily copy in a second region or provider; restores tested before go-live and quarterly. [Q55]
- **Scale:** designed for 100,000 people, 200,000 meetings and 500,000 attendance rows without redesign.
- **Auditability:** every create, update and delete recorded in the audit log.
- **Time zone:** one configurable time zone per installation; all times stored in UTC.
- **Multi-tenancy:** LATER. Phase 1 is one academy per installation, but avoid choices that would block hosting several academies later.
- **Self-hostable:** one documented way to run the whole system with Docker Compose, plus guidance for a managed cloud.

## 9. Technical approach

See [ADR 0001: Architecture and headless strategy](adr/0001-architecture-and-headless-strategy.md) (accepted). In short: TypeScript end to end, PostgreSQL, an API-first backend described by OpenAPI, a React installable web app (PWA) for every screen, and an MCP server so AI agents can use the system.

## 10. Data migration

See [migration.md](migration.md).

## 11. Release plan

- **Phase 1 (legacy replacement):** curriculum with duplicate and versioning, college credit and stipends; scheduling (shift-first or time-first) with private offerings and both cancellation types; instructors with course-level approvals, credentials, availability locks, workload counts, calendar feeds and Send Schedule; mobile-first instructor portal; public sign-up with first-come queue and prerequisite checks; waitlists; attendance with make-ups; automatic digital certificates; student portal; notifications; standard and confidential reports; API; migration toolkit.
- **Phase 2:** department portal, class requests from department logins, reciprocity workflow, resource booking, dashboard, reporting adapters, MCP server.
- **Phase 3:** online content delivery, SMS, payments if needed, deeper integrations, multi-tenancy.

v0.2 moved the student portal, online sign-up and waitlists into Phase 1 after the pilot academy's answers (Q01, Q04, Q34, Q35). Pilot academies often switch systems in their quietest period, so plan cut-over around the academy calendar rather than a fixed date. [Q03]

## 12. Success measures (for an adopting academy)

- 100% of legacy history migrated and reconciled.
- Within 6 months of launch: at least 70% of enrollments submitted online; at least 80% of active students with an email address or mobile number; certificates issued within 2 business days of completion.
- Zero instructor double-bookings; all assignments respect qualifications or have a logged override.
- A new course version made by duplicating an existing one in under 10 minutes.
- At least 80% of active instructors check their schedule on a phone or through the calendar feed.

## 13. Changes in v0.2 from pilot academy answers

The first pilot academy answered Q01 to Q62 (55 answered, 7 still under discussion). 43 answers confirmed the working assumption, some with added detail. These answers changed it:

| Area | Change | Q |
|---|---|---|
| Goals | Top problems are hard-to-change code, no phone support, and repetitive manual steps; goals and Phase 1 re-ranked around them | Q01 |
| Users | Fewer departments than legacy records suggest: about a dozen office staff, around 100 instructors (mostly on phones); students mainly update their profile | Q04 |
| Courses | Duplicate and modify a course while keeping its name and old students' versions (CUR-07); keep college credit and add stipends (CUR-08) | Q07, Q12 |
| Attendance | Track by individual meeting; make-ups at another location or later offering count (ATT-04, ATT-05) | Q08 |
| Scheduling | Shift-first scheduling with editable clock times (SCH-03); "cancelled after arrival" with half pay (SCH-04); private sponsored classes with cost per session (SCH-09) | Q22, Q23, Q25, Q48 |
| Instructors | Availability locks only while staff assign or once assigned (INS-01); workload counts in the staffing list (INS-02); course-level approvals with session exceptions (INS-04); credential ladders (INS-05); calendar feeds and Send Schedule (INS-06, INS-09); staff time stays on the calendar (INS-08) | Q26, Q28, Q30 to Q33 |
| Registration | Public sign-up link, first come first approved or manual approval, Pending keeps its place in line; department approval optional (REG-01 to REG-04) | Q34 |
| Certificates | Issued automatically on completion (CER-01); expiry off by default (CER-05) | Q42, Q45 |
| Attendance (v0.3) | Instructors don't record student data on phones and offline isn't needed: office entry from pre-filled sign-in sheets becomes a capture mode (ATT-01, ATT-03, ATT-06); QR check-in LATER | Q63 to Q67 |
| Portals (v0.3) | Instructor phone use is calendar and availability (POR-03); department access view-only by default (POR-02); students sign in with email | Q63, Q68, Q73 |
| Other (v0.3) | SMS to SHOULD with a cap (NOT-03); private class cost = standard rate x classes x instructors (SCH-09); system-generated student IDs with legacy ID (REG-08); staff time for instructors only (INS-08) | Q69, Q82, Q83, Q85 |
| Reports | Confidential reports by student ID (RPT-05) | Q38 |
| Security | SSO and MFA not required by the pilot's IT; sign-in strength varies by role, easiest for instructors | Q54 |

New follow-up questions Q71 to Q85 are in [open-questions.md](open-questions.md).
