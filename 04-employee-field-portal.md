# 4. Employee field attendance — phone guide

[← Handbook](README.md) · [Previous: common shifts and assignments](03-shift-scheduling.md) · [Next: attendance review →](05-attendance-review.md)

This page is for employees and Field Officers marking **their own** attendance. Use the official Field Portal link from Hitech Group on a phone with location services enabled. Sign in with your **Employee Code or username and password**. An unlinked Field Officer can sign in with a username for authorized operations, but has no personal duty to punch. Staff with access to more than one company choose the working company after sign-in. The web app offers **English / हिंदी**; the choice is remembered on this device.

For personal attendance you need an active employee profile linked to your login, a current site-and-common-shift assignment, and a dated duty. The site may offer GPS, Site QR, or Office Wi-Fi. The phone shows only the methods allowed for your duty. Employees explicitly marked **Field Officer** keep their separate remote-location GPS rule. Every method still requires the enrolled phone and correct duty window. Simply standing at the site does not create attendance.

## Find things on the phone

- **Home** shows the active duty first (including a night shift that started yesterday), otherwise a punchable duty or your next duty. It shows site, post, address, local time, status, and the main punch button above the map.
- **Shifts** lists upcoming duties in order and past duties separately. Past duties have no punch button. If a shift is missing, tap **Refresh**, then ask HR or your supervisor to check the current assignment and working days.
- **Punches** shows server attendance sessions, server review decisions, and punches saved on this phone. Choose a month and tap **Show history** to retrieve older server records. A saved-only punch on a different phone cannot appear until that phone syncs it.
- **Menu** opens a side panel with your name, **My profile** (including **Request profile changes**, **Nomination request** and **My documents**), **Grievances**, **My letters**, and **Sign out** when your account has the relevant access. Eligible employees also see **Leave** for requests and history. A permitted Field Officer can see **Collect documents**, **Transfer employees**, **Attendance corrections**, **Register employee**, **Site visits**, and, if granted more than one company, company choices. The language button is at the top left. The bell at the top right opens your notice inbox and shows an unread count; it does not send push or attendance alerts. See [Employee self-service](11-employee-self-service.md) for nomination steps and [Site visits](14-site-visits.md) for regular and planned visits, including prospects for new clients.

If Home says **Punch in opens at …**, wait until that time. If it says the shift can no longer be punched, contact the supervisor. Do not change your phone clock; the server checks the actual window. For a night shift, follow the date/time shown on the duty card, not just today's date.

If a duty is covered by approved leave, **Home** and **Shifts** show **On approved leave · CL/SL/PL**. The duty stays visible for reference. Home hides its GPS, QR and Office Wi-Fi punch-in buttons and location controls, and explains which work date is covered. A refresh that discovers approved leave also closes an open QR scanner or late-arrival form for that duty. An overnight duty uses its start work date, even after midnight. An already active attendance session keeps its normal punch-out option.

If you need to work on an approved leave day, contact HR to revoke the approval first, then tap **Refresh**. Normal duty, phone and punch-window rules still apply. A pending or rejected leave request does not block punch-in. Returning to Home/Shifts or reopening the visible portal refreshes the current status when online. A phone with cached approved leave keeps that restriction offline; it cannot learn about a new approval or revocation while disconnected. Reconnect and refresh, and check the server's final outcome for any previously queued punch.

## Field Officer: register an employee

Open **Menu → Register employee** while online and choose the company where you have access to the destination site. Select **Manual registration** to enter the employee's details, or **Aadhaar-verified registration** when DigiLocker is available and the employee agrees to that separate check. For DigiLocker, enter the Aadhaar number, open the provider page, complete sharing there, return to this app and tap **Check verification status**. Review any suggested name, birth date, gender and present address before filling the remaining fields. HRMS matches only the last four Aadhaar digits. If the provider cannot complete, switch to Manual; no partial employee was created. The final save creates the employee, first duty and login together, and shows the temporary password once. See [Create an employee and first duty](02-clients-sites-employees.md#create-an-employee-and-first-duty) for every required field and the consent rules.

## Before duty: check the correct site

Read the site name, post, address, and start time. Tap **Check my location** only when you want a fresh check. The phone asks for location permission. The screen then shows approximate GPS accuracy, straight-line distance to the site center, and whether the reading appears inside the configured boundary. The map can show directions after this check, but it does **not** draw the geofence circle. Showing directions sends the checked position to Google Maps. If the map is unavailable, the duty card and punch button can still work.

**A good location preview is not attendance.** A GPS punch requests a **new** reading and waits for the server's decision. QR also needs site GPS or the configured network; Office Wi-Fi uses the public IP seen by HRMS and does not require an invented GPS position. Do not walk away just because Check my location looked good; wait for the selected method's server confirmation.

## Punch in and punch out

Choose one of the methods shown on the duty card. **GPS** requests a fresh location inside the site boundary. **Site QR** opens the camera; scan the current poster while at the site. The server also requires a valid site GPS fix or the configured office network, so a copied poster alone will not work. **Office Wi-Fi** works only when the backend sees the site's configured public gateway IP. The browser cannot confirm the network name; VPN or shared-network routing can affect this check. QR and Wi-Fi require internet and use the server's receipt time. You may use different enabled methods for punch-in and punch-out.

1. At the assigned gate/post and within the allowed time, tap an available **Punch in** method. A Field Officer with remote-location attendance enabled may punch from another location. Allow camera or location access when the selected method requests it. Keep the screen open until the server responds.
2. Wait for **Attendance is confirmed**. Check the **Punches** tab for a confirmed/on-shift record. If it is waiting, saved, unknown, or rejected, it is **not** confirmed; read the displayed guidance.
3. At the end of duty, while still at the site and within the allowed time, choose an available **Punch out** method. A Field Officer may use the same remote-location rule as their punch-in. Again wait for server confirmation. An ordinary punch-out does **not** certify a handover to the incoming guard; follow HHCIL's existing handover procedure.
4. If your punch-out window has closed, tell your supervisor. An authorized person may record an **exception punch-out** with your verified **actual departure date/time** and a reason. It is marked as an exception, not a GPS-confirmed punch-out.

Completed duties show **worked hours**, calculated from accepted punch-in to punch-out. An open duty has no final total. These hours do not subtract breaks or apply payroll rules.

Use **Punches → Attendance month → Show history** to review daily records and the month's completed hours. Phase 1 uses this history and HR's attendance reports; there is no separate weekly-timesheet submission. A QR or office-network record is not labelled GPS-verified. Enabled methods and the current QR version are checked again at punch-out, so ask your supervisor if the options changed during your duty.

If HR has marked you as an **internal employee** and you arrive after the company's configured grace period, the app asks **You are late** and requires a reason of at least 10 characters. Submit a truthful reason; the punch can still be accepted. If you exceed the company's monthly count or per-arrival duration, the completed day is provisionally **half-day** until HR approves your late arrival. Rejection keeps the half-day mark. HR's decision does not change your original punch times or worked hours. An offline punch still needs the normal staff review. Contact HR if the reason or status appears wrong; do not submit another punch to replace it.

If a punch was missed or an accepted time is wrong, tell your supervisor the site, duty date, actual arrival/departure, and how those times can be checked. An authorized Field Officer or HR/Admin can record a reasoned correction; employees cannot do this themselves. Once saved, **Punches** shows the changed effective times and **Manually corrected — not GPS-verified**. This does not turn a manual time into a confirmed GPS punch. See [Attendance review and corrections](05-attendance-review.md).

The phone's GPS uncertainty matters. Example: a site requires **50 m or better**, but the phone reports **138 m**. The app will tell you to move to an open area and retry. Even a 30 m reading can fail near the edge of the site because the server adds the reported uncertainty to the distance from the center. Do not use a different person's account or ask someone else to punch for you.

## Using another phone

Sign in normally. You can still see your dated duties, confirmed attendance, and server review results. To punch from this phone, read the **Use this phone for attendance** card. It shows how many changes remain. The first phone enrollment is free; signing in again on the same phone does not use an allowance. The initial policy allows **three** changes, but a Super Administrator can change it in App Configuration; use the allowance shown on your phone.

Before you tap **Use this phone for attendance**, sync any punches saved only on the old phone. They do not move to the new phone. Signing in on the old phone ends your login on this one, so return and sign in here afterward. If the old phone is lost or its saved punch cannot be recovered, tell your supervisor and provide the shift and approximate time; do not claim the missing punch was confirmed. If your change limit is reached, ask HR to review and reset your used count with a reason. A reset does not itself switch phones.

You may switch during an active duty. The server keeps the same attendance session, but the new phone must meet the selected punch-out method's rules: a fresh valid fix for GPS, the current QR with its supporting proof, or the enabled office gateway match. The previous phone cannot make further punches or send its unsynced evidence after the switch. This browser identifier is an operational control, not proof of who physically held the phone.

## If your assignment changes

After a normal transfer or shift change, tap **Refresh** on Home/Shifts. Check the new site, shift and working days before travelling or attempting a punch. Earlier attendance remains in your server history. If you are already punched in at the old site, the phone can show **Transfer pending**: finish that session at the **old site** first. Do not try to punch at the destination while the transfer is pending. If a cross-company transfer signs you out after punch-out, sign in again with your Employee Code and current password. If the transfer is blocked or the new duty looks wrong, contact your supervisor.

Field Officers with transfer permission can open **Menu → Transfer employees**, search for an employee, inspect the current assignment, choose the destination site/post, common shift and working days, then provide a reason. They need access to both source and destination companies/sites. This needs internet and does not complete a physical handover. For the full rules, see [Common shifts and assignments](03-shift-scheduling.md).

For read-only personal details and document uploads, see [Employee records and documents](07-employee-records-and-documents.md).

For leave requests, balances and company holidays, see [Leave policies, requests and balances](09-leave-setup.md). Leave submission needs internet; it does not join the offline punch queue.

For profile corrections, grievances and notices, see [Employee self-service](11-employee-self-service.md). These actions need internet and a login linked to your own employee record.

For an issued appointment or contract-extension letter, open **Menu → My letters** while online. Use **View** to read the marked review copy, then **Accept** with a current JPG/PNG signature from My profile and the declaration checkbox. **Download** appears after acceptance. Notices and termination letters have View and Download without this acceptance step. See [Formalities letters](12-formalities-letter-previews.md).

## If internet is unavailable

The **No internet** banner means the server has **not confirmed** any new punch. QR and Wi-Fi cannot be used offline. In limited conditions, the phone may offer **Save punch in on phone** or **Save punch out for review** using GPS. This requires a fresh on-site GPS reading and a still-valid, previously downloaded shift/policy bundle. A bundle issued before site attendance settings changed goes to human review rather than automatic confirmation. Keep the already signed-in page open; after closing/reloading it, you may need to reconnect and sign in before using attendance. Browser storage is not guaranteed to survive clearing data, device loss, or reinstalling the app.

When connectivity returns, open **Punches** and tap **Sync punches** if needed. Status meanings:

| What you see | What it means | What to do |
| --- | --- | --- |
| **Confirmed** | Server accepted the punch or approved review was applied. | Keep the record; proceed with normal duty. |
| **Waiting to sync** | Evidence is only on this phone. | Reconnect; keep the phone data; sync. |
| **Checking with server** | The previous network response was lost; result is uncertain. | **Do not punch again.** Reconnect and sync/check status. |
| **Waiting for approval** | Offline evidence reached the server but needs a supervisor decision. | Tell your supervisor if it remains pending. |
| **Not accepted** | Server/reviewer rejected the evidence. | Read the reason and contact your supervisor promptly. |
| **Already sent — check attendance** | The same saved event was detected again. | Check session/confirmed status rather than making a new punch. |

Do not tell your supervisor “I punched successfully” if the phone says saved, queued, waiting, unknown, or rejected. Give the shift/site, approximate time, and any **Details for supervisor** reference when reporting a problem. Never share your password.

## If the phone cannot obtain a usable location

- **Permission denied:** turn on device location, allow location for the official HRMS website in browser settings, then retry.
- **GPS accuracy too weak:** move to a safe, open area **within the site**, wait for a better fix, and tap **Check again** or retry the punch. Do not cross a restricted area to improve GPS.
- **Outside boundary:** verify the duty site and enter the approved reporting area; if the configured pin/radius is wrong, ask the supervisor to escalate to HR. Do not change coordinates yourself.
- **No fresh position / timeout:** check that location services are enabled and try again. HTTPS is required for location outside local development.
- **Different phone/browser:** sign in, check the allowance, and use **Use this phone for attendance** after syncing old-phone evidence if possible. If the allowance is exhausted or evidence is missing, ask HR or your supervisor; creating another user is not the solution.
- **No duty / wrong duty:** ask HR or your supervisor to check the linked profile, current assignment, common shift, working days, and site policy. Routine duties are created automatically; you do not need a planner to publish them.

## Duty-route tracking pilot

HR can enable a separate duty-route tracking switch for an employee. It is off by default. When enabled, the Home screen shows **Duty route tracking** status after an accepted punch-in. While this page remains open and visible, the phone reports locations at the site's interval. **Last point** means the last upload the server accepted. If the page is hidden, the phone is locked, or GPS is unavailable, the route can have gaps. A missing route point does not cancel a valid punch, and route points are not payroll or attendance evidence.

Tracking stops when the open duty ends, HR disables it, you sign out, or the duty's tracking deadline passes. You can see your status, but this pilot does not show your route history in the Field Portal. Read [Duty-route tracking](13-duty-route-tracking.md) for the full steps and privacy limits. HHCIL must communicate and approve the real-employee monitoring procedure before using this pilot with staff. The portal does **not** track continuously in the background or raise automatic geofence-exit alerts. Only a server-confirmed punch counts as attendance.
