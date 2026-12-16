# Domain model

This is the Musterboard data model at a glance. Field-level detail is in the [PRD, section 5](prd.md#5-domain-model).

## Core ideas

- A **Course** is the stable identity of a program ("Firefighter I"). It has **Course Versions** over time, each made of ordered, reusable **Sessions**.
- A **Course Offering** is one cohort running one version. It has **Meetings** (scheduled class meetings) and **Enrollments**.
- **Attendance** is recorded per enrollment per meeting. When the completion rule is met, the person earns the version's **Certifications**.
- **Instructors** are people with **Qualifications** (per session or course and role) and **Availability**. **Instructor Assignments** put them on meetings in a **Role Designation**.
- **Departments** host firehouse classes, sponsor private classes (choosing who attends), optionally approve member enrollments, and see their members' records.
- Completion is tracked **per meeting**: a student can make up a missed meeting in another offering, at another location or later.

## Entity relationship diagram

```mermaid
erDiagram
    COURSE ||--o{ COURSE_VERSION : "has versions"
    COURSE_VERSION ||--o{ COURSE_VERSION_SESSION : "made of"
    SESSION ||--o{ COURSE_VERSION_SESSION : "used in"
    COURSE_VERSION ||--o{ PREREQUISITE_RULE : requires
    COURSE_VERSION }o--o{ CERTIFICATION : awards
    CERTIFICATION }o--|| ISSUER : "issued by"
    CERTIFICATION }o--|| CERTIFICATE_TEMPLATE : "printed on"
    COURSE_VERSION ||--o{ COURSE_OFFERING : "runs as"
    COURSE_OFFERING ||--o{ MEETING : "scheduled as"
    SESSION ||--o{ MEETING : "taught in"
    MEETING }o--o| LOCATION : "held at"
    MEETING }o--o| DEPARTMENT : "hosted by"
    MEETING ||--o{ INSTRUCTOR_ASSIGNMENT : "staffed by"
    PERSON ||--o{ INSTRUCTOR_ASSIGNMENT : teaches
    ROLE_DESIGNATION ||--o{ INSTRUCTOR_ASSIGNMENT : "as"
    COURSE_OFFERING ||--o{ ENROLLMENT : enrolls
    PERSON ||--o{ ENROLLMENT : "student in"
    ENROLLMENT ||--o{ ATTENDANCE : records
    MEETING ||--o{ ATTENDANCE : ""
    PERSON ||--o{ EARNED_CERTIFICATION : earned
    CERTIFICATION ||--o{ EARNED_CERTIFICATION : ""
    PERSON ||--o{ INSTRUCTOR_QUALIFICATION : holds
    SESSION ||--o{ INSTRUCTOR_QUALIFICATION : "for"
    PERSON ||--o{ INSTRUCTOR_CREDENTIAL : holds
    CREDENTIAL_TYPE ||--o{ INSTRUCTOR_CREDENTIAL : "of type"
    COURSE ||--o{ INSTRUCTOR_QUALIFICATION : "approved for"
    DEPARTMENT ||--o{ COURSE_OFFERING : sponsors
    PERSON ||--o{ AVAILABILITY : declares
    PERSON }o--o| DEPARTMENT : "member of"
    PERSON ||--o| USER_ACCOUNT : "signs in as"
    DEPARTMENT ||--o{ CLASS_REQUEST : submits
    PERSON ||--o{ RECIPROCITY_REQUEST : submits
    MEETING ||--o{ RESOURCE_BOOKING : reserves
    RESOURCE ||--o{ RESOURCE_BOOKING : ""
```

## How a typical legacy academy system maps to this model

Many academy systems share the same shape: one table of courses, a table of sessions, a "class" table where each row is a single meeting of a session, a roster per meeting, and one user table for students, instructors and staff. Common traits:

- **No course versions.** Each new edition of a course is a separate course record, so a program's history is spread over many records.
- **No cohort.** The roster is per meeting, so "who took Firefighter I together" has to be inferred.
- **Rules in notes.** Prerequisite details, approvals and pay rules sit in free-text comments.
- **Shifts instead of times.** Meetings are scheduled by AM, PM or Night shift. Some academies want to keep this (shift-first mode), with a default clock time per shift.
- **Payroll on the calendar.** Non-teaching staff time is entered as fake "sessions".
- **Sparse contact data.** Very few students have email or phone numbers on file.

| Legacy concept | Musterboard |
|---|---|
| Course (one per edition) | Course + Course Version (editions grouped under one course using a reviewed mapping) |
| Session | Session |
| Course-session link | Course Version Session |
| Class (one meeting) | Meeting |
| Class instructor | Instructor Assignment |
| Class roster | Attendance, plus a synthetic Enrollment and Offering per migrated course run |
| User account (student/instructor flags) | Person, plus User Account where the person signs in |
| User certification | Earned Certification (source "migrated") |
| Instructor-session qualification | Instructor Qualification |
| Designation codes | Role Designation (legacy codes inactive) |
| "Reciprocity" courses | Earned Certification (source "reciprocity") |
| "After arrival" flag on a class | Meeting cancelled after arrival (partial pay) |
| Per-session instructor lists | Course-level Instructor Qualification plus session exceptions (grouped by a reviewed mapping) |
| College credit fields | Course Version college credit |
| Payroll "sessions" | Staff Time Entry |

See the [migration guide](migration.md) for the process.
