# UX principles and mobile strategy

This document covers the usability problems that keep coming up with learning management and training records systems, how Musterboard avoids them, and how the app works on phones. Requirement IDs here (UX-xx, MOB-xx) extend the [PRD](prd.md).

## 1. Common LMS pain points and how Musterboard avoids them

Industry surveys and reviews repeat the same complaints about learning management systems: they are hard to use, slow for administrators, weak at reporting, and poor on phones. Usability is regularly cited as a leading reason organizations switch products. The "Musterboard response" column is acceptance criteria for the related requirements.

| # | Common complaint | Typical in legacy academy systems | Musterboard response | Related |
|---|---|---|---|---|
| P1 | Too many clicks and confusing navigation | Nested windows and ribbon menus; an instructor opens several screens to reach a roster | Role-based home screen showing "what I need to do today". Every common task within 3 taps or clicks of home. Global search. No nested windows. | UX-01, UX-02 |
| P2 | Poor search and filtering | Huge grids of courses, locations and students with per-column filters | Type-ahead search on people, courses, sessions and locations. Saved filters. Sensible defaults (active only, current year). | UX-03 |
| P3 | Administrator burden: one-at-a-time data entry | Thousands of class meetings and instructor assignments created by hand each year | Bulk actions everywhere: copy a session, apply a meeting pattern, assign instructors to many classes, mark all present, issue certificates in batch. Never ask for the same data twice (WCAG 2.2 SC 3.3.7). | UX-04 |
| P4 | Reports are hard to get, rigid, or need IT | Separate report servers and fixed templates | Reports live in the app, filter like any list, and export to Excel or PDF in one click. | RPT |
| P5 | Poor mobile experience | Desktop-only screens | Mobile-first design for field tasks; other screens responsive; heavy admin screens desktop-primary by design. | MOB-01 to MOB-16 |
| P6 | Records are not trustworthy | Paper sign-in sheets typed in later; attendance and pass rates near 100% suggest bulk entry after the fact | Instructors take attendance on their phone during class, with a time stamp and who recorded it. Office staff can correct it, with an audit trail. | ATT, MOB-05 |
| P7 | Confusing enrollment; students do not know whether they are registered | Enrollment handled by staff outside the system | One clear status per registration (Requested, Approved, Waitlisted, Enrolled, Completed), visible to the student, the department and the academy. Confirmation after every change. | REG, NOT |
| P8 | Notification overload, or none at all | Almost no student contact data on file | Few, useful messages (schedule change, assignment, cancellation, certificate ready, expiring certification). Each user picks email or text. Daily digest default for administrators. | NOT, UX-07 |
| P9 | Slow pages and timeouts | Large grids load slowly | Server-side paging and search; under 2 seconds on 4G for mobile-first screens. | MOB-12 |
| P10 | Not accessible | Never tested against WCAG | WCAG 2.2 AA, including target size, focus not obscured, dragging alternatives and accessible sign-in. | UX-08, MOB-08 |
| P11 | Certificates are hard to find, prove or share | Printed by office staff from report templates | Students download their own PDFs; each has a QR code to a public verification page; transcripts export as PDF. | CER, MOB-09 |
| P12 | Data trapped in the system | No API | Documented full export (CSV), a public API and an MCP server, so Musterboard never becomes the next data silo. | API |

## 2. Design principles (UX-xx)

| ID | Principle | What it means for the build |
|---|---|---|
| UX-01 | Task-first home screens | Each role lands on its tasks (for example "Today's classes" for instructors, "Approvals waiting" for department training officers). No generic dashboard of widgets. |
| UX-02 | Three taps to anything common | Take attendance, view my schedule, find a student, download a certificate: each within 3 taps or clicks of home. |
| UX-03 | Search before browse | A global search box on every page. Every list has search, filter and sort; filters are kept in the URL so views can be bookmarked and shared. |
| UX-04 | Bulk by default | Any action that can apply to one record can apply to a selected set, with a preview before committing. |
| UX-05 | Plain fire-service language | Use the academy's terms (course, session, class, roster, certification), configurable per installation. No internal codes on screen. |
| UX-06 | Forgiving | Undo for 10 seconds after destructive actions where possible; otherwise confirm. Drafts autosave. Errors say how to fix the problem. |
| UX-07 | Quiet notifications | Only events the user cares about, on the channel they choose, with a digest option. |
| UX-08 | Accessible and readable outdoors | WCAG 2.2 AA; 4.5:1 text contrast minimum, a high-contrast theme for sunlight, body text at least 16px on phones. |
| UX-09 | One design system | One component library (shadcn/ui on Radix) so every screen behaves the same. |
| UX-10 | Show status, not just data | Badges for registration status, certification expiry and staffing gaps, so users see what needs attention without reading every row. |

## 3. Mobile web strategy

Musterboard is one responsive web application, installable as a Progressive Web App. There are no native iOS or Android apps in the first release.

Why web, not native: one codebase, no app-store review, instant updates, and the same sign-in. The tasks that need a phone (attendance, schedules, certificates) need no device features beyond the camera for QR scanning, which works in mobile browsers.

### 3.1 Screen tiers

- **Mobile-first:** designed and tested on a phone first.
- **Responsive:** designed for desktop, fully usable on a phone.
- **Desktop-primary:** full function on desktop or tablet; a phone shows a read-only or limited view with an "Open on a computer to edit" message.

| Screen or workflow | Main user | Tier |
|---|---|---|
| Instructor "Today" (my classes, location, map link) | Instructor | Mobile-first |
| Take attendance / roster | Instructor | Mobile-first |
| Scores, pass/fail, skill sign-off | Instructor | Mobile-first |
| Student QR self check-in | Student | Mobile-first (optional) |
| Availability; accept or decline assignments | Instructor | Mobile-first |
| My schedule, registrations, certificates (wallet) | Student | Mobile-first |
| Public certificate verification page | Anyone | Mobile-first |
| Notifications inbox | All | Mobile-first |
| Course catalog and session search; request a seat | Student, department | Responsive |
| Department approvals and roster | Department training officer | Responsive |
| Person profile and training history (view) | Office, instructor | Responsive |
| Curriculum and course builder; prerequisites | Program development | Desktop-primary |
| Schedule builder; calendar views | Scheduler | Desktop-primary |
| Instructor staffing board | Scheduler | Desktop-primary |
| Certificate templates and batch issue | Office | Desktop-primary |
| Reports and exports | Admins | Desktop-primary (phone: summary) |
| System admin, lookups, data import | Admins | Desktop-primary |

### 3.2 Mobile requirements (MOB-xx)

| ID | Priority | Requirement |
|---|---|---|
| MOB-01 | MUST | Mobile-first and Responsive screens work from 360px wide with no horizontal page scrolling (test at 320px too, per WCAG 1.4.10 Reflow). |
| MOB-02 | MUST | Touch targets at least 44 by 44 CSS px on mobile-first screens and never below 24 by 24 CSS px anywhere (WCAG 2.2 SC 2.5.8). |
| MOB-03 | MUST | Phone navigation uses a bottom tab bar of at most 5 items for the role's main tasks; desktop uses a left sidebar. Same routes on both. |
| MOB-04 | MUST | Phone forms are single-column with labels above fields, the right input types and keyboards, autocomplete attributes, and native date and time pickers. |
| MOB-05 | MUST when instructor attendance is on | Attendance: one row per student with a large Present / Absent / Late toggle, "Mark all present" then exceptions, search within the roster, and a sticky Save bar that does not cover content (WCAG 2.2 SC 2.4.11). |
| MOB-06 | SHOULD when instructor attendance is on (not needed by the pilot academy) | Offline attendance and scores: entries are saved on the device (IndexedDB) and sent when the connection returns. The screen shows "Saved on this phone, not yet sent" until the server confirms. Conflicts are flagged for the office, never silently overwritten. |
| MOB-07 | LATER | Today's classes and rosters are cached for offline viewing. |
| MOB-08 | MUST | Every drag action (staffing board, calendar) has a tap or button alternative (WCAG 2.2 SC 2.5.7). |
| MOB-09 | MUST | Certificates display well on a phone and download as PDF; each has a QR code to the public verification page, which shows only name, certification, dates and status. |
| MOB-10 | SHOULD | Installable PWA (manifest, icons, service worker). Push notifications are optional and secondary to text and email. |
| MOB-11 | LATER | Student QR self check-in with a short-lived code; the instructor can override. |
| MOB-12 | MUST | Mobile-first screens load in under 2 seconds and respond to taps in under 200ms (Interaction to Next Paint) on a mid-range Android phone over 4G. |
| MOB-13 | MUST | Phone sign-in without retyping a long password: long-lived sessions on trusted devices plus SSO or a one-time code (WCAG 2.2 SC 3.3.8). |
| MOB-14 | MUST | Wide tables on phones become stacked cards with 3 to 4 key fields and a tap to open details. |
| MOB-15 | SHOULD | Desktop-primary screens on a phone show a read-only summary and "Open on a computer to edit". |
| MOB-16 | SHOULD | Any roster can print as a sign-in sheet with a QR code, as a paper fallback. |

### 3.3 Implementation guidance

- **Layout:** mobile-first CSS with breakpoints near 640px, 768px and 1024px (Tailwind defaults). Container queries for cards used in both phone lists and desktop side panels.
- **Routing:** one URL per screen for every device. Notification links deep-link to the exact class or roster.
- **Offline:** a service worker (for example Workbox or Serwist) caches the app shell and today's data. Queue attendance writes in IndexedDB with client-generated IDs so retries are idempotent. Background Sync is not available in every browser, so also flush the queue on focus and on the `online` event.
- **Data:** keep mobile payloads small. A roster call returns only what the attendance screen needs.
- **Components:** bottom sheets instead of modal dialogs on phones; sticky action bars; skeleton loaders; no hover-only controls.
- **Outdoor use:** high-contrast theme, 16px minimum body text, one-thumb controls.
- **Testing:** real iPhone Safari and Android Chrome (latest two versions), Playwright device emulation in CI, axe accessibility checks on every page, Lighthouse mobile performance on mobile-first screens.
- **Shared or personal devices:** phone sessions expire after a configurable idle time; offline data is cleared on sign-out; the verification page exposes no contact details.

## Sources

- W3C, Understanding WCAG 2.2 SC 2.5.8 Target Size (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- W3C, What's New in WCAG 2.2: https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- Nielsen Norman Group, mobile input checklist: https://www.nngroup.com/articles/mobile-input-checklist/
- MDN, Progressive web apps: offline and background operation: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation
- U.S. Web Design System: https://designsystem.digital.gov
- Brandon Hall Group, "The LMS is Still Hard to Use": https://brandonhall.com/the-lms-is-still-hard-to-use/
- Capterra, Common UX problems with learning management systems: https://www.capterra.com/resources/problems-with-learning-management-systems/
