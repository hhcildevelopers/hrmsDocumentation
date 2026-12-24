# 17. Phase 1 client acceptance

[← Handbook](README.md) · [Admin dashboard](15-admin-dashboard.md) · [Client Portal](16-client-portal.md)

Use the separate **HTTPS staging** service supplied by HHCIL. Its records are synthetic examples for training and acceptance, not live attendance or payroll instructions. Ask the release coordinator for the correct portal links, company, role and test account privately. Do not upload real identity documents or reuse real passwords for this round.

## What to review first

| Your role | Start here | Check the outcome |
| --- | --- | --- |
| HR / Super Administrator | Select the agreed company and open Dashboard | Figures match the company's lists; review arrows open the right pending queue. |
| HR onboarding tester | Register Aarav Test with the supplied synthetic details and assignment | One employee, assignment and login; required fields/consent checked. Use Save Personal for profile/identity changes. |
| HR import tester | Download the selected company's template, choose dropdowns, validate and import a small synthetic file | Row errors are understandable; no partial batch; credentials include employee names and are handed over privately. |
| Employee / Field Officer | Check the assigned duty, swipe to punch in and out, and try **Open confirmation** on a separate duty. Open the next duty if it appears on Home. | Each accepted punch is recorded once. **Punches** and HR show matching times, method and completed hours. A future duty displays when punch-in opens. |
| Employee / Field Officer | Check the bottom tabs and Menu using the supplied linked employee and officer accounts. An officer with visits and personal attendance uses **Home → Quick actions → Shifts**. | Personal and officer tasks match the account. **Sign out** and Hitech HRMS remain at the bottom of Menu. The Android app shows its installed version. |
| Field Officer | Open [Quick Call](04-employee-field-portal.md#quick-call-for-field-officers). Search for a synthetic employee by name or code and tap the supplied test number to open the dialer. | Contacts are limited to current assignments at granted sites in the selected company. The dialer shows the correct number and lets you decide whether to place the call. |
| Field Officer with two company grants | Finish the open form, then use **Menu → Switch company** to change the working company. | The selected company is marked and the portal reloads into the destination. Records and permitted tasks match that company. If switching fails, the previous company remains selected and a retry is available. |
| Attendance reviewer | Review a missed punch, past missing duty, leave or late arrival | Reasoned changes retain history; no automatic absence or invented GPS. |
| Employee and HR | Send a profile change and a 60/40 nomination, then review in the HR queues | Pending changes do not replace active records; approval updates only the intended fields/set. |
| Employee and HR | Send a test grievance, reply/resolve, publish and open a notice | Correct company/recipient, clear status/history; no promise of SMS/email/push delivery. |
| Field Officer and HR | Submit a regular visit and complete a planned new-client prospect visit. | The officer captures photos and records a current GPS location. HR can review the evidence and request follow-up. |
| Field Officer | Edit visit notes, press Back and choose **Keep editing**. On a separate check, disconnect, change the Plans filter, then reconnect. | Back retains the open edited form until you choose to discard or submit. The offline filter change clears the previous results, and reconnect loads the selected filter. |
| HR / Client | Reconcile a completed period and permitted site attendance | Reports, effective hours and current/past versus upcoming records agree; another client's records are inaccessible. |

Use the corresponding handbook chapter for each form. The release coordinator can provide HHCIL's detailed manual cases, smoke checklist and short client checklist.

## Features that may need a separate test window

DigiLocker needs the approved sandbox service. Office Wi-Fi needs the intended office network and backend connection. Route maps need working Maps setup. Private uploads, client downloads and letter issuance also depend on deployment settings and release approval.

Browser tracking needs the Field Portal open and visible. Test locked-screen reporting separately with the approved **Hitech HRMS** Android pilot build and a synthetic employee on an enrolled phone. Record the app version shown at the bottom of **Menu**.

1. Finish setup on an eligible duty. Verify the Android notification after the confirmed punch-in, including while Home is still refreshing. Lock the phone and have HR check the reported points.
2. Interrupt reporting during the open duty, then reopen the app while connected. Verify that the Android notification and reporting return automatically after the eligibility check.
3. Confirm that a saved offline punch-out stops reporting while it awaits review. On a separate test, reject the offline punch-out and verify recovery when the duty is still eligible. A confirmed punch-out ends reporting.
4. While the first-time setup dialog is open, have HR disable tracking for the test account. Check that the dialog closes after the app picks up the change and that the punch remains in **Punches**.

See [Duty-route tracking](13-duty-route-tracking.md#hitech-hrms-android-pilot) for the employee and HR steps.

The coordinator can start core UAT while such a dependency is unavailable. Record the affected check as **Blocked**, or **Deferred** only when the owner agrees to its exclusion. Include the owner, reason, next action, retest date and client's scope acknowledgement. Do not mark it Pass. Confirm that unavailable features give safe guidance and do not expose another person's data.

## What this phase does not accept

- Payroll runs, payslips, automatic statutory deductions, payable-day rules, break deductions and overtime calculations. Stored salary/rate amounts are inputs and previews.
- A separate weekly timesheet. Current employee Punches/monthly hours and HR attendance reports provide Phase 1 work-hour review.
- Biometric punching, automatic exit/no-show alerts or two-person shift handover. Locked-screen Android tracking has its own pilot checks and approval.
- Real identity/file sharing, monitoring or legal letter wording without HHCIL's separate approvals. The original nomination “5 tables” wording still needs clarification.

## Report an issue and finish the review

Record the portal/page, selected company, synthetic employee or client code, steps, expected result, actual result and visible error/time. Provide a cropped screenshot when useful. Keep passwords, OTPs, full identity/bank values and private documents out of support messages. For an uncertain punch/import/save, inspect its existing result before creating another.

Use **Not Run**, **Pass**, **Fail**, **Blocked** or **Deferred** for each check. A permission bypass, company/client data leak, corrupted import or incorrect attendance cannot be treated as an optional-service blocker. Stop the affected test scope and report it immediately.

After fixes are retested, HR/operations, the client reviewer and release owner record the accepted scope, open defects and deferred dependencies using the sign-off template from the release coordinator. Client UAT approval is followed by a separate production-readiness decision.
