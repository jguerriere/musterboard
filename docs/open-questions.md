# Open questions for adopting academies

Academies run differently. These questions capture the decisions that change how Musterboard behaves. The PRD builds to the **working assumption** in each row and makes the behavior configurable where it can.

**How to help:** answer these for your academy in a GitHub Discussion (category "How academies work"). Leave out names and personal details. Patterns across several academies tell us which defaults to choose.

Priority: **1** = needed first, **2** = needed before build, **3** = can decide later.

**Pilot academy answers (v0.2):** the first pilot academy answered Q01 to Q62. Where its answer changed the default, the working assumption below now reflects it and is marked *(pilot)*. Other academies may answer differently, which is why these stay settings. Round 2 (Q63 to Q85) answers are marked *(pilot)* too. Follow-up questions raised by the answers are Q71 to Q85 at the end.

## Goals and scope

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q01 | What are the three biggest problems with your current system that a new one must fix? | *(pilot)* Code that is hard to change, no phone support, too many manual steps for repetitive tasks such as adding courses. | 1 |
| Q02 | Should the new system fully replace the old one, or run alongside it for a while? | Full replacement, with a short overlap for testing. | 1 |
| Q03 | Is there a target go-live date or a deadline driving it (license end, system retirement)? | *(pilot)* No fixed date; cut over in the academy's quietest period once fully vetted. | 1 |
| Q04 | Who uses the system, and roughly how many of each role? | *(pilot)* About a dozen office staff, around 100 active instructors (mostly on phones), and well over 100 departments and agencies; students mainly update their profile. | 1 |
| Q05 | Should department chiefs or training officers have their own logins? | *(pilot, under discussion)* Read-only access to the agency's and members' records is welcome; enrolling and requests to be decided. | 1 |
| Q06 | Should the system deliver online learning itself, or only schedule and track it? | Track only in Phase 1. | 1 |

## Courses and curriculum

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q07 | When a course changes (for example a new edition of Firefighter I), should it be a new version of the same course? | *(pilot)* Yes, and staff must be able to duplicate or modify a course quickly, keep its name, and keep earlier students on the version they took. | 2 |
| Q08 | Should a "course offering" group the students taking all sessions of a course together? | *(pilot)* Offerings group meetings, but completion is tracked per meeting, because students make up missed meetings at another location or in a later offering. | 1 |
| Q09 | Are some sessions shared by several courses (for example a common final exam)? | Sharing is allowed. | 3 |
| Q10 | Which rules that live in free-text notes today should the system enforce? | Prerequisites, certificate hours and approval steps become structured rules. | 2 |
| Q11 | How should courses be categorized for reporting (firehouse, field, online, outside training, specialty)? | One required category list per installation. | 3 |
| Q12 | Do you need college-credit tracking? | *(pilot)* Yes, keep college credit; also record stipends some courses pay on completion. | 3 |
| Q13 | Which retired courses must come across, with what history? | All courses and history migrate, marked inactive. | 2 |
| Q14 | Should the course catalog publish to your public website automatically? | Yes: a public catalog and schedule feed. | 2 |

## Prerequisites

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q15 | How do you decide today whether a student meets a prerequisite, and who checks? | Staff check manually today. | 1 |
| Q16 | Should the system block enrollment or just warn when a prerequisite is missing? | Warn, and let staff override with a reason; hard block configurable per course. *(pilot)* Automatic check, student held as Pending in their place in line until staff verify. | 1 |
| Q17 | Do some prerequisites expire (for example a course must be under 5 years old)? | Yes: a rule can have a maximum age. | 2 |
| Q18 | How do exemptions work (for example EMS personnel exempt from some prerequisites)? | Exemptions by member type or by staff override. | 2 |
| Q19 | Do you use prerequisite "levels" or grades? | Not needed unless academies ask. | 3 |

## Scheduling

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q20 | Who builds the class schedule, and how far ahead? | Office staff build a year ahead; changes all year. | 1 |
| Q21 | How do departments request a class at their firehouse today? Should that move into the system? | Yes: online class requests. | 1 |
| Q22 | When a class is cancelled, who is told, are instructors paid, and are students moved? | Notify everyone automatically; no pay unless staff mark it; half pay when cancelled after arrival *(pilot)*. | 2 |
| Q23 | Do you track any special flags on a class meeting (late start, after-arrival, weather)? | *(pilot)* "Cancelled after arrival" (host agency no-show) is needed; instructors get half pay. | 3 |
| Q24 | Should facilities and equipment be booked (burn building, maze, tower, pool, apparatus)? | Yes, as resource bookings. | 2 |
| Q25 | Do you schedule by shift (AM, PM, Night) or by real start and end times? | *(pilot)* Schedule by shift, with a default clock time per shift that can be changed per class for outside agencies. | 2 |

## Instructors

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q26 | How are instructors chosen for a class: availability, qualifications, seniority, rotation? | System suggests qualified, available instructors; staff confirm. *(pilot)* Show time at the academy and assignments year to date, month to date and past two weeks. | 1 |
| Q27 | Do you have legacy rating codes on instructor assignments that can be retired? | Import as inactive; keep clear role designations. | 3 |
| Q28 | When does availability entry close each month, and who can reopen it? | *(pilot)* No monthly cut-off; locked only while staff are assigning, and for dates already assigned. | 2 |
| Q29 | How do teaching credits or hours turn into pay? Do you need a payroll export? | Monthly export of credits per instructor. | 1 |
| Q30 | Do you track non-teaching staff time (maintenance, course development, per diem)? | *(pilot, under discussion)* Keep it on the class calendar as today for now. | 2 |
| Q31 | How are instructors approved to teach a course or session, and does approval expire? | *(pilot)* Approve at course level with Lead/Support/Field levels (editable), adjust per session; manage from course and instructor screens. | 2 |
| Q32 | Which instructor credentials do you track (Instructor I/II, EMT, CPR, medical clearance)? | *(pilot)* Instructor I, Live Fire Instructor, Instructor II, Live Fire Instructor in Charge, EMT, Paramedic; ladders show only the highest; expiry may be not applicable. | 2 |
| Q33 | Do instructors want reminders or calendar invites for their schedule? | *(pilot)* Calendar feed for Outlook, Google and Apple; optional email reminders; staff "send schedule" by email. | 2 |

## Students and registration

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q34 | How do students sign up today? Should registration, chief approval and waitlists move online? | *(pilot)* Sign-up link on the academy website feeds the system; per class, manual approval or first come, first approved when prerequisites are met. | 1 |
| Q35 | Should students have their own login for transcripts and certificates? | Yes. | 1 |
| Q36 | Should email or mobile phone be required for students? | Required for new students; collected over time for existing ones. | 1 |
| Q37 | What is recorded per student per class: attendance, hours, scores, skill sign-offs? | Attendance and hours per session, scores for tests, pass/fail per course. | 1 |
| Q38 | Do you report training records to a state agency or national registry? In what format? | Pluggable reporting export per jurisdiction. *(pilot)* Student ID also used to keep reports confidential. | 2 |
| Q39 | How do you handle duplicate student records? Is there a reliable unique ID? | Match on name, date of birth, department and state ID; staff merge. | 2 |
| Q40 | Are minors in scope (cadet or explorer programs)? Is guardian consent needed? | Yes; guardian consent for under-18s. | 2 |
| Q41 | What records-retention and privacy rules apply (public records law, local policy)? | Keep training records permanently; restrict personal details. | 2 |

## Certificates

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q42 | How is a certificate issued today, from completion to the student receiving it? | *(pilot)* Issue electronically as soon as requirements are met. | 1 |
| Q43 | Should certificates be digital with a verification code? | Yes; printing still possible. | 1 |
| Q44 | Which certifying bodies do you issue for (local, state, national, partner organizations)? | Configurable issuer list with editable templates. | 2 |
| Q45 | Do certifications expire or need refreshers (CPR, HazMat, dive)? | *(pilot)* Enable per course; most courses do not expire. | 2 |
| Q46 | Who can approve awarding a certificate without all requirements met? | Director/Deputy only, with a reason, logged. | 2 |
| Q47 | How do you recognize outside training (reciprocity)? | Online request with document upload and approval. | 2 |

## Departments and partners

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q48 | Do you distinguish member departments from private or outside organizations? | Yes, with a department type. *(pilot)* "Private" also describes a class requested and paid for by an outside agency, which picks attendees; record session count and cost per session. | 3 |
| Q49 | Do outside organizations pay for training? Do you need invoicing? | No payments in Phase 1. | 1 |
| Q50 | Do large agencies (police, corrections, EMS) have special requirements? | Treated like any other department. | 3 |

## Reports

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q51 | Which reports do you use most today? | Rosters, sign-in sheets, certificates, instructor hours, annual statistics. | 1 |
| Q52 | What numbers does leadership watch? | Students trained, hours delivered, pass rates, instructor use, department participation. | 2 |
| Q53 | Who needs to export data to Excel or PDF? | Export on every list for staff. | 3 |

## Technology and IT

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q54 | Does your IT require single sign-on, multi-factor login and HTTPS? | *(pilot)* Not required, but best practice; vary by role, and make instructor sign-in as easy as possible. | 1 |
| Q55 | Where may the system be hosted: your data center, cloud, or a hosted service? Any purchasing rules? | *(pilot)* Secure cloud with redundant backup. Single cloud provider by default; self-hosting supported. See [deployment.md](deployment.md). | 1 |
| Q56 | Which other systems must it connect to (payroll, HR, state reporting, website, email, eLearning)? | Email, website feed and payroll export first. | 1 |
| Q57 | Do instructors need to use it on a phone or tablet on the training ground? | Yes. | 2 |
| Q58 | Are there accessibility requirements (Section 508, WCAG)? | WCAG 2.2 AA. | 2 |
| Q59 | Are these roles right: Admin, Office Admin, Program Development, Scheduler, Instructor, Department Training Officer, Student, Read-only? | Yes, with no per-user tweaks. | 2 |

## Data migration

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q60 | How much history must move? | All of it. | 1 |
| Q61 | Who will help clean up data (duplicates, placeholders, uncategorized courses)? | An academy staff member reviews a clean-up list. | 2 |
| Q62 | Can you get a database export or schema from your current system? | *(pilot, under discussion)* Not yet known; plan for a fallback extract. | 1 |

## Mobile and usability

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q63 | Which tasks do instructors need to do on a phone during or right after class? | *(pilot)* Check the class calendar and submit or change availability. | 1 |
| Q64 | What devices do instructors use? Are personal phones allowed in class? Gloves? | *(pilot)* Phones allowed, but not used to record course or student information. | 2 |
| Q65 | How reliable is coverage at your training grounds? Must rosters work offline? | *(pilot)* Offline attendance not needed. | 1 |
| Q66 | Who records attendance today, when, and how? | *(pilot)* Paper sheets typed in later by the office. | 1 |
| Q67 | Would students check themselves in with a QR code? | *(pilot)* Would consider. | 3 |
| Q68 | Will students sign in with email or mobile number? | *(pilot)* Email; phone viewing is nice to have. | 2 |
| Q69 | Should messages go by text, email or both? Is there a texting budget? | Text first for students and instructors; email for departments. | 2 |
| Q70 | What frustrates office staff, instructors and departments most today? | *(pilot)* Slow navigation, manual entry, hard-to-get reports, poor phone support. | 1 |


## Follow-up questions (v0.2)

Raised by the pilot academy's answers. Other academies are welcome to answer them too.

| ID | Question | Working assumption | P |
|---|---|---|---|
| Q71 | What does "fully vetted" mean before cut-over: a parallel run, a test period with real classes, sign-off by whom? | 2 to 3 months of parallel running, signed off by academy leadership. | 1 |
| Q72 | Many legacy departments and instructors are no longer current. Who marks which are, so the rest migrate as inactive? | Staff mark current ones during clean-up. | 2 |
| Q73 | For department access: who gets it, and can they only view records, or also enroll members and request classes? | *(pilot)* View members' records only. | 1 |
| Q74 | Can a missed meeting be made up in a later offering that uses a newer version of the course? Is there a time limit? | Yes if the session is the same; no limit unless set per course. | 2 |
| Q75 | Stipends: who pays, fixed per course or not, and is a report or export needed? What college-credit details are kept? | Fixed per course; monthly report; college and credit hours. | 2 |
| Q76 | For "cancelled after arrival", do all assigned instructors get half pay, and who records it? | All get 50%; the scheduler records it. | 2 |
| Q77 | What default start time does each shift have when telling outside agencies? | Configurable per installation. *(pilot)* AM 0800, PM 1300, NT 1900. | 2 |
| Q78 | While staff are assigning, what is locked (one month, a date range, everyone)? Can an assigned instructor ask for a change? | Staff lock a date range for everyone; assigned instructors send a change request. | 2 |
| Q79 | Should approvals to teach a course expire or need renewal? | No by default; optional per course. | 3 |
| Q80 | Should a credential be required to teach some sessions (for example live-fire training)? | Yes; a session can name a required credential. | 2 |
| Q81 | Should the system host the public sign-up page (linked from the academy website) or receive submissions from an existing form? Do any classes need a chief's approval? | The system hosts it; chief approval optional per class. | 1 |
| Q82 | Which number is the unique student ID (state ID, legacy code, or a new number), and who assigns it? | The system assigns one; the state ID is stored separately. *(pilot)* Uses an ID built from name letters and government ID digits; Musterboard keeps that as a legacy ID and generates new ones (REG-08). | 1 |
| Q83 | Is cost per session set per course, or agreed per private class? | *(pilot)* Staff set it from an editable standard cost per session; session count = classes x instructors per class. | 3 |
| Q84 | May instructors sign in with a code by text or email and stay signed in on their own phone for 30 to 90 days? | Yes, 60 days; staff roles need MFA. | 1 |
| Q85 | Should staff time stay on the class calendar and in the payroll export exactly as today? | *(pilot)* Yes, but only for instructors doing that work, not full-time office staff. | 2 |
