# Musterboard: Product Requirements Document

**Status:** Draft v0.1, open for community review.

Items marked **[Q##]** depend on a question in [open-questions.md](open-questions.md). Each question has a working assumption, and this document builds to that assumption. Because academies differ, most of these behaviors should be **configuration settings**, not hard-coded rules.

## 1. Summary

Public-safety training academies (fire, EMS, rescue, police recruit and similar) schedule thousands of class meetings a year, staff them with part-time instructors, and keep permanent training records for tens of thousands of people. Many do this on legacy, single-organization systems that handle scheduling adequately but offer no online registration, no self-service for students or departments, manual certificate printing, business rules hidden in free-text notes, little or no contact data for students, and outdated security.

Musterboard is a web application that covers everything such a system does today and adds online registration with department approval, self-service portals for students, instructors and departments, automated prerequisite checks, digital certificates with verification, mobile-first attendance that works offline, modern reporting, and an API that other systems and AI agents can use. Phase 1 must be able to fully replace a legacy system and import all of its history.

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
- Cut office effort on registration, rosters and certificates by moving them online.
- Give students, instructors and departments self-service access to their schedules and records. [Q05, Q35]
- Enforce prerequisites, qualifications and approvals as structured rules instead of notes. [Q10, Q15, Q16]
- Produce trustworthy data for leadership and for state or national reporting. [Q38, Q52]
- Be easy for any academy to adopt: configurable terminology, issuers, roles and rules.

**Non-goals for Phase 1**
- Hosting online course content (video, SCORM, quizzes). Online classes are scheduled and tracked only. [Q06]
- Taking payments or invoicing. [Q49]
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
| Department Training Officer | Chief or training officer at each member department [Q05] | Request firehouse classes, approve or submit member enrollments, view members' records and certificates |
| Student | Firefighters, recruits, EMS, outside trainees | Register, see schedule, transcript and certificates, update contact details |
| Read Only | Auditors, oversight staff | View everything staff can view; no changes |

## 5. Domain model

A typical legacy academy model is **Course → Session → Class (one meeting)**, with rosters per meeting. Musterboard keeps sessions and meetings but adds **Course Version** and **Course Offering** so a cohort's run of a course, its roster and its completion are first-class records. [Q07, Q08] See [domain-model.md](domain-model.md) for the diagram.

### 5.1 Core entities

All tables have: `id` (UUID), `created_at`, `created_by`, `updated_at`, `updated_by`, `is_active`, and a `version` column for optimistic locking. All changes are written to the audit log.

| Entity | Key fields | Relationships and rules |
|---|---|---|
| Course | code (unique), name, category, description, is_public | Has many Course Versions. A course is the stable identity of a program (for example "Firefighter I"). [Q11] |
| Course Version | course_id, version_label (for example "2027"), full_name_on_certificate, total_hours, effective_from, effective_to, status (draft, active, retired), notes | Has ordered Course Version Sessions, Prerequisite Rules, and one or more Certifications awarded. Only one active version per course for new offerings at a time. |
| Session | code, name, full_name, session_type, duration_hours, has_test, passing_score, instructor_pay_credits, is_active | Reusable building block; can belong to many course versions. [Q09] |
| Course Version Session | course_version_id, session_id, sequence, is_required, effective_from, effective_to | Ordered list of sessions that make up a version. |
| Course Offering | course_version_id, title, host_department_id, primary_location_id, start_date, end_date, capacity, waitlist_capacity, registration_opens, registration_closes, enrollment_mode (open, department_approval, staff_only), visibility (public, department, private), status (draft, scheduled, open, closed, completed, cancelled) | A cohort running a course. Has many Meetings and Enrollments. Firehouse classes are offerings hosted by a department. [Q21] |
| Meeting | offering_id (nullable for standalone items), session_id, date, start_time, end_time, shift (derived), location_id, host_department_id, status (scheduled, cancelled, completed), cancel_reason, pay_credit_override, notes | One scheduled class meeting. Has Instructor Assignments and Attendance. [Q25] |
| Instructor Assignment | meeting_id, instructor_id, role_designation_id, status (proposed, confirmed, declined, cancelled), pay_credits | Instructor must hold a valid qualification for the session and role unless a scheduler overrides with a reason. |
| Enrollment | offering_id, person_id, status (requested, pending_department, pending_prereq_review, enrolled, waitlisted, withdrawn, completed, failed, incomplete), requested_by, approved_by, prereq_override_reason | One per person per offering. Drives rosters for every meeting in the offering. |
| Attendance | meeting_id, enrollment_id, present (bool), hours, score, passed, remarks, recorded_by, recorded_at | One row per enrolled student per meeting. [Q37] |
| Person | first_name, middle_initial, last_name, suffix, date_of_birth, email, mobile_phone, other_phone, address, state_id_number, student_code, department_id, member_type (firefighter, EMS, fire police, police, outside, cadet), guardian_name and guardian_consent (if under 18), is_instructor, is_student | One record per human; linked to at most one login. [Q36, Q38, Q40] |
| User Account | person_id, email/login, auth_provider, mfa_enabled, last_login, roles | [Q54] |
| Department | name, full_name, code, type (fire department, EMS agency, police, private organization, other), district or township, address, phone, is_private, training_officer person ids | [Q48, Q50] |
| Location | name, address, city, state, zip, type (academy, firehouse, online, virtual, self-paced, other) | Online, Virtual and Self-Paced are location types. |
| Resource | name, type (burn building, maze, smokehouse, tower, pool, apparatus, classroom), capacity | Resource Bookings link a resource to a meeting with conflict checks. SHOULD. [Q24] |
| Certification | name, issuer_id, certificate_template_id, additional_text, validity_months (nullable) | Awarded by course versions. [Q44, Q45] |
| Issuer | name, type (local, state, national, partner organization, other) | Configurable list of certifying bodies. |
| Certificate Template | name, issuer_id, layout definition (HTML/PDF), signatures | Editable by staff. |
| Earned Certification | person_id, certification_id, course_version_id, offering_id, awarded_date, expires_on, hours, certificate_number, verification_code, override (bool), override_reason, approved_by, source (completion, reciprocity, migrated) | Issued on completion or by approval. |
| Prerequisite Rule | course_version_id, rule_group, requirement_type (certification, course completion, member type, minimum age), target_id, max_age_months, exempt_member_types | Rules in the same group are OR; groups are AND. [Q15, Q17, Q18] |
| Reciprocity Request | person_id, course_or_certification requested, evidence files, status, reviewer, decision_date, reason | Recognition of outside training. [Q47] |
| Instructor Qualification | instructor_id, session_id or course_id, role_designation_id, granted_on, expires_on, granted_by, status (in training, qualified, evaluator) | [Q31] |
| Instructor Credential | instructor_id, credential type (Instructor I/II, EMT, CPR, medical clearance), number, issued_on, expires_on, document | [Q32] |
| Availability | instructor_id, date, shift or time range, status (available, unavailable) | Entry window controlled by Availability Window settings. [Q28] |
| Role Designation | name (Lead Instructor, Support Instructor, Field Instructor, Field Supervisor, Pump Test Instructor, EMT, Safety Officer, Evaluator, Proctor, Observer, In Training, Booth Operator, Reserve), default_pay_credits | Legacy rating codes can be imported as inactive. [Q27] |
| Staff Time Entry | person_id, date, category (maintenance, course development, per diem, other), hours or credits, approved_by | Keeps non-teaching staff time off the class calendar. [Q30] |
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

### 6.2 Scheduling (SCH)
- **SCH-01 MUST** Schedulers create course offerings and generate their meetings from the version's session list, then adjust dates, times and locations per meeting.
- **SCH-02 MUST** Calendar views (day, week, month, list) filterable by course, session, session type, instructor, department, location and status, for both classes and instructors.
- **SCH-03 MUST** Meetings have real start and end times; a shift (for example AM, PM, Night) is derived for reporting from configurable time ranges. [Q25]
- **SCH-04 MUST** Cancelling a meeting or offering requires a reason and notifies assigned instructors and enrolled students. Pay credits for cancelled meetings default to zero; a scheduler can mark "pay anyway". [Q22]
- **SCH-05 MUST** Departments submit class requests online; schedulers approve, decline or convert them to offerings. [Q21]
- **SCH-06 SHOULD** Resource booking with conflict warnings for facilities and equipment. [Q24]
- **SCH-07 MUST** Standalone meetings without an offering (pump tests, special sessions, field drills) are supported.
- **SCH-08 MUST** Bulk copy of a schedule pattern (for example, copy a semester to next year).

### 6.3 Instructors and staffing (INS)
- **INS-01 MUST** Instructors enter availability on a month calendar (by shift or time range) inside an open availability window; schedulers can open, close and reopen windows per person or for everyone. [Q28]
- **INS-02 MUST** When staffing a meeting, the system lists instructors who are qualified for the session and role, available, and not double-booked, ranked by fewest assignments in the last 90 days (ranking configurable). Schedulers confirm. [Q26]
- **INS-03 MUST** Assigning an unqualified or unavailable instructor needs an override reason and is logged.
- **INS-04 MUST** Instructor qualifications per session or course and role, with optional expiry and evaluator sign-off. [Q31]
- **INS-05 SHOULD** Instructor credentials with expiry and reminders 60 and 30 days before expiry. [Q32]
- **INS-06 MUST** Instructors see their schedule, receive email on assignment and change, and can subscribe to an iCal feed. [Q33]
- **INS-07 MUST** Pay credits per assignment (from session default, role default, or override) with a monthly export (CSV) per instructor for payroll. [Q29]
- **INS-08 SHOULD** Staff time entries with supervisor approval, included in the payroll export. [Q30]

### 6.4 Registration and enrollment (REG)
- **REG-01 MUST** Students register for open offerings online; Department Training Officers can register their members; staff can register anyone. [Q34]
- **REG-02 MUST** Enrollment mode per offering: open, department approval required, or staff only.
- **REG-03 MUST** Prerequisite check runs at registration. Default behavior is warn and route to staff review; a setting allows hard block per course. Overrides need a reason. [Q16]
- **REG-04 MUST** Capacity and waitlist with automatic promotion and notification.
- **REG-05 MUST** Withdrawals by student, department or staff, with reason.
- **REG-06 MUST** Duplicate-person detection at registration (name, date of birth, department, state ID number) and a staff merge tool. [Q39]
- **REG-07 MUST** Under-18 registrants require guardian consent before enrollment is confirmed. [Q40]

### 6.5 Attendance, results and completion (ATT)
- **ATT-01 MUST** Instructors take attendance per meeting on phone, tablet or desktop; default is blank, not present. [Q37, Q57]
- **ATT-02 MUST** For sessions with a test, record score; pass is computed from the session's passing score and can be overridden with a reason.
- **ATT-03 MUST** Printable sign-in sheet per meeting as a fallback.
- **ATT-04 MUST** Completion rule: an enrollment is complete when all required sessions are attended (or made up in another offering of the same version) and all tests passed. Staff can mark complete with an override reason.
- **ATT-05 MUST** Make-up tracking: attending a missing session in another offering counts toward completion.

### 6.6 Certifications and certificates (CER)
- **CER-01 MUST** On completion, the system creates Earned Certifications for the version's certifications and queues them for staff release (setting to auto-release per course). [Q42]
- **CER-02 MUST** Certificates render as PDF from editable templates per issuer, with certificate number, hours, dates and a verification QR code and URL. [Q43, Q44]
- **CER-03 MUST** Public verification page shows name, certification, date and status for a verification code, and nothing else.
- **CER-04 MUST** Students download their certificates; departments download their members' certificates; staff can bulk print.
- **CER-05 SHOULD** Expiring certifications with reminders and recertification paths. [Q45]
- **CER-06 MUST** Requirement overrides need Director/Deputy approval with a reason. [Q46]
- **CER-07 MUST** Reciprocity requests with document upload, review and approval, producing an Earned Certification with source "reciprocity". [Q47]

### 6.7 Self-service portals (POR)
- **POR-01 MUST** Student portal: profile and contact details, upcoming classes, registration, transcript (all completions including migrated history), certificates. [Q35]
- **POR-02 MUST** Department portal: member list, member transcripts and certificates, pending approvals, class requests, upcoming classes hosted. [Q05]
- **POR-03 MUST** Instructor portal: schedule, availability, assignments, attendance-taking, qualifications, credentials, pay credit history.

### 6.8 Notifications (NOT)
- **NOT-01 MUST** Email for: registration received, approved, waitlisted, promoted, cancelled; meeting reminders (48 hours before); instructor assignment, change and cancellation; certificate issued; credential or certification expiring.
- **NOT-02 MUST** Staff-editable email templates.
- **NOT-03 LATER** SMS.

### 6.9 Reporting (RPT)
- **RPT-01 MUST** Every list exports to CSV, Excel and PDF. [Q53]
- **RPT-02 MUST** Standard reports: offering roster, meeting sign-in sheet, student transcript, instructor schedule, instructor pay credits by period, classes by course/department/location/year, completions and pass rates, cancellations. [Q51]
- **RPT-03 SHOULD** Leadership dashboard: students trained, training hours delivered, pass rate, instructor utilization, department participation, by year and month. [Q52]
- **RPT-04 SHOULD** Pluggable export for state or national training-record reporting; each jurisdiction's format is an adapter. [Q38]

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

- **Security:** HTTPS only. Sign-in with Microsoft, Google, or email and password, with MFA (see IDN). Role-based access enforced on the server. Personal data encrypted at rest. [Q54]
- **Privacy and retention:** training records kept permanently by default (configurable); personal contact data visible only to staff, the person, and their department's training officer; data export and correction on request. [Q41]
- **Accessibility and design standard:** WCAG 2.2 AA. One established component system (shadcn/ui on Radix primitives with Tailwind CSS), following current platform conventions: responsive layouts, light and dark themes, keyboard support, clear focus states, and consistent patterns for lists, forms and dialogs. See [ux-and-mobile.md](ux-and-mobile.md). [Q58]
- **Devices:** responsive; attendance and instructor screens designed mobile-first. See [ux-and-mobile.md](ux-and-mobile.md). [Q57]
- **Performance:** calendar month view with 500 meetings renders in under 2 seconds; list pages under 1 second for 50,000-row tables with server-side paging.
- **Availability:** 99.5% during academy operating hours; nightly backups with 30-day retention; point-in-time restore.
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

- **Phase 1 (legacy replacement):** curriculum, scheduling, instructors and availability, enrollment with prerequisite checks, attendance and completion, digital certificates, staff and instructor portals, notifications, standard reports, API, migration toolkit.
- **Phase 2:** student and department self-service portals, class requests, waitlists, reciprocity workflow, resource booking, dashboard, reporting adapters, MCP server.
- **Phase 3:** online content delivery, SMS, payments if needed, deeper integrations, multi-tenancy.

Phase order is a working assumption; answers to Q01, Q03, Q05 and Q34 may move portals into Phase 1 for a given academy.

## 12. Success measures (for an adopting academy)

- 100% of legacy history migrated and reconciled.
- Within 6 months of launch: at least 70% of enrollments submitted online; at least 80% of active students with an email address or mobile number; certificates issued within 2 business days of completion.
- Zero instructor double-bookings; all assignments respect qualifications or have a logged override.
