# Hitech Group HRMS — user handbook

This handbook explains what the HRMS currently does, in everyday language. It is for Super Administrators, HR Administrators, Field Officers, employees, attendance reviewers, and Client Portal users. Screens and buttons depend on your access; if you cannot see an action, ask your administrator rather than using someone else's account.

**Field Portal Home, Quick Call and client acceptance guidance updated 24 December 2026.** For the first client acceptance round, use the separate HTTPS staging service and synthetic training records supplied by HHCIL. Start with [Phase 1 client acceptance](17-phase-1-client-acceptance.md).

> All people, dates, codes, addresses, and coordinates below are **training examples**. Confirm real employee and site details before saving them.

## Dates and times on screen

Most read-only dates appear as **DD-MM-YYYY** and recorded times as **hh:mm:ss AM/PM**. For example, `03-11-2026, 05:38:45 PM` is shown in India time. The Field Portal Home card shows a shorter time range for same-day duties and includes both dates for overnight duties. The work date is the day the duty starts in the site's local time. Date and time entry fields may look different depending on your browser. Attendance correction and exception entry fields use the site's timezone, as explained in [Attendance review](05-attendance-review.md).

## Find your guide

| Your work | Read |
| --- | --- |
| Begin Phase 1 client acceptance and report a problem | [Client acceptance guide](17-phase-1-client-acceptance.md) |
| Sign in, select a company, manage users or roles | [Sign-in and access](01-sign-in-and-access.md) |
| Read company figures and open pending HR work | [Admin dashboard](15-admin-dashboard.md) |
| Use the Client Portal, review site hours and current/upcoming duties | [Client Portal](16-client-portal.md) |
| Create clients, sites, geofences or employees | [Clients, sites and employees](02-clients-sites-employees.md) |
| Set a common shift, assign duty or transfer an employee | [Common shifts and assignments](03-shift-scheduling.md) |
| Punch on a phone or work as a Field Officer | [Field Portal](04-employee-field-portal.md) |
| Find and call an employee at a granted site | [Quick Call for Field Officers](04-employee-field-portal.md#quick-call-for-field-officers) |
| Review punches, working hours or exceptions | [Attendance review](05-attendance-review.md) |
| Fix a problem or understand a term | [Troubleshooting and terms](06-troubleshooting-and-terms.md) |
| Enter private profile/bank details or handle documents | [Employee records and documents](07-employee-records-and-documents.md) |
| Understand an error and follow recovery steps | [Common Errors & Solutions](08-common-errors-and-solutions.md) |
| Set up leave, open balances, request or review leave, and handle late arrivals | [Leave policies, requests and balances](09-leave-setup.md) |
| Preview, finalize and download attendance muster reports | [Attendance reports](10-attendance-reports.md) |
| Request a profile correction or nomination, raise a grievance, or read/publish a notice | [Employee self-service](11-employee-self-service.md) |
| Preview, edit, issue or accept a Formalities letter | [Formalities letters](12-formalities-letter-previews.md) |
| Enable or review duty-route tracking | [Duty-route tracking pilot](13-duty-route-tracking.md) |
| Record or review Field Officer site visits | [Site visits](14-site-visits.md) |

The Field Portal uses **Home · Shifts · Punches · Menu** for employees with personal attendance. Officers with visit access see **Visits** in the bottom bar and can open their own schedule through **Home → Quick actions → Shifts**. Officers without a linked employee record see the tools available to their account. See the [phone navigation guide](04-employee-field-portal.md#find-things-on-the-phone) for tabs, Menu groups and where to find the app version. For company selection and recovery steps, see [Company switching](01-sign-in-and-access.md#choose-a-company-and-switch-safely).

## Normal setup and attendance flow

1. A Super Administrator grants central staff access to the right **company** and gives them only the permissions they need. A Field Officer also needs an operations grant for the site where they will register employees.
2. In the selected company, HR creates the client and site, adds a post if needed, and confirms the site's GPS duty point and geofence. A client's site belongs to that one company.
3. HR or an authorized Field Officer chooses Manual or optional DigiLocker registration, then enters an Auto or Manual Employee Code, active Department/Designation/Employment Type, the site, common shift and working weekdays. Both registration choices require the employee's Aadhaar number and collection consent; DigiLocker needs separate verification consent. The final save creates the employee, first duty assignment and Employee-only login together. Share the one-time password privately. Older saved employees can still use the separate account-link action.
4. An authorized administrator uses **Common → Shifts** and the other Common masters for group-wide options. The system creates dated duties automatically from each assignment. No routine roster generation or publication is needed.
5. The employee checks the duty and selects an available **GPS, Site QR or Office Wi-Fi** method. Swipe right to punch or choose **Open confirmation**, then check **Punches** for the result. Every method checks the duty window and enrolled phone. A permitted Field Officer or HR Administrator can transfer an employee within their grants. See the [Field Portal guide](04-employee-field-portal.md).
6. An authorized reviewer uses **Attendance review** for offline punches, exceptional punch-outs, immediate reasoned corrections, daily decisions and late arrivals. **Day ledger** also shows assigned past workdays missing a dated duty; authorized HR can restore an eligible duty, then review the evidence before recording attendance or absence. Effective in/out time appears as worked hours, with manual time clearly labelled; it is **not** a payroll calculation.
7. For eligible employees, HR applies an approved company leave policy and opens each leave-year balance. The employee then requests leave in the Field Portal, and HR decides it in **Leave requests**. HR may preview and finalize a company-scoped muster in **Reports → Attendance** after unresolved days are reconciled.
8. A linked employee can ask HR to correct personal details, submit a nomination for review, send a grievance, and read notices from the Field Portal. HR reviews **Profile requests**, **Nomination requests**, and **Grievance desk** in the selected company and publishes messages under **Notices**.
9. Authorized HR chooses a suitable Formalities style, checks the employee, Company, assignment and required letter details, then reviews a saved preview before issuing it. A linked employee sees the current issued copy in **My letters**. Appointment and extension letters require the employee's signature and acceptance before Download appears.

For example, a guard assigned to Site A, the 08:00–20:00 common shift, and Monday–Saturday will see a dated duty on those days. If transferred to Site B and the 20:00–08:00 shift, new duties follow the new assignment. Older attendance stays with Site A. If the guard is already punched in, the transfer waits until the Site A session is closed.

## What is and is not available

- The Admin Portal is company-aware. Super Administrators can work across active companies; other staff need a company grant. The Client Portal shows scoped Sites, Employees and Attendance for its linked client. Its site-specific finalized muster downloads remain gated on HHCIL's release approval.
- Employees and Field Officers use the **Field Portal** in a browser. The **Hitech HRMS** Android app is available to designated pilot testers and supports locked-screen route reporting on an eligible duty after setup. Browser route reporting needs a visible page. See [Duty-route tracking](13-duty-route-tracking.md).
- Offline punches are provisional until the server accepts or an authorized reviewer approves them. A saved-on-phone message is not attendance confirmation.
- Use **Punches** for daily employee records and monthly completed hours, and **Reports → Attendance** for HR's period review. A separate weekly timesheet is deferred for this phase. Break deductions, overtime calculations, payroll and payslips are not calculated by these attendance totals.
- Staff-reviewed documents are **not** provider-verified identity documents. Optional DigiLocker Aadhaar document matching is available in the development onboarding baseline when configured; it compares only the last four digits of the entered number. It does not verify the other eight digits. Payroll and payslips remain later work.
- Formalities has eight supplied default styles, reusable edited versions and named Custom letters in its development baseline. Previews are marked **PREVIEW - NOT ISSUED** and stay with HR. Only current issued letters appear in the linked employee's **My letters**; clients have no letter access. Production issuance and each style's real use await HHCIL's wording, signing-authority, retention and storage approval. See [Formalities letters](12-formalities-letter-previews.md).
- Leave requests, late-arrival review, attendance reports, profile requests, employee nomination requests, grievances, notices and Field Officer site visits have development baselines. HHCIL's policy/report approval and employee/HR/operations acceptance are still needed before live use. The muster day codes and worked hours are not a paid-day or salary calculation.
- Duty-route tracking is an HR-enabled development pilot, off for each employee until authorized HR enables it. It records reported points and gaps, not a verified travelled path or attendance decision. Real employee monitoring needs HHCIL's notice, access and retention approval.
- A common shift is a time pattern; an assignment is where and when a person should work; a dated duty is the particular day's plan; a confirmed punch is attendance evidence. None alone proves the person stayed at the post throughout the shift.

## Before a real-site pilot

Have an Hitech Group owner approve each company's access, employee setup, site address, duty-point pin, radius, GPS accuracy, timezone, shift hours, working days, and offline-review procedure. Test punch-in and punch-out on a real phone at the actual duty point. Do not rely on a map search result or desktop location alone. HR/legal must approve leave and late rules, and HR/operations must accept the muster layout and day-code decisions before those features are used for real records. HHCIL should also review the handbook's role names, support contacts, and Hindi wording before sharing it with end users.


For staging acceptance, HHCIL may begin the core workflows while an optional service is unavailable. Record its checks as **Blocked** or an explicitly agreed **Deferred** item, with an owner and retest date; do not mark them passed. Payroll development follows the agreed later phase. See the [client acceptance guide](17-phase-1-client-acceptance.md) for the review order and release boundaries.
