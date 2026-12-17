# 5. Attendance review, corrections and supervisor exceptions

[← Handbook](README.md) · [Previous: field portal](04-employee-field-portal.md)

This page is for central administrators and authorized, site-granted Field Officers. First check the selected **company**. Review only sites within your company/site access. A dated duty is **not** attendance, and a reported GPS point is supporting evidence rather than proof the employee stayed at the post.

## Find attendance across your accessible sites

Open **Attendance review**. **Daily attendance**, **Late arrivals** (HR only), **Sessions** and **Offline punches** initially show **All accessible sites** in the selected company. Each record identifies its site and client. Search for a site and select it to narrow the results; clear the selection or choose **All accessible sites** to return to the company view. Field Officers see only sites with current operations access. The selected site applies across tabs.

**Day ledger requires a specific site** for day decisions and missing-duty restoration. Daily attendance, Day ledger and Late arrivals each use a single work date. Sessions normally uses a date range of up to 31 days; **Open sessions · all dates** lets you review older sessions still awaiting closure. Offline punches uses the bounded date range, and **Offline status** applies only to that tab. For overnight duty, use the shift's **start date**. Lists are paginated; use the next page for more records. Changing site filters returns to page 1 and keeps a selected historical work date. Switching company clears the old site's selection and open action dialogs.

After an employee transfers between companies, earlier attendance stays under the company and site recorded for that duty. Select the original company and work date to review it; you do not need the employee's current profile to find the historical attendance.

**Daily attendance** shows planned dated duties, including those with no session. **No attendance recorded** means no session was saved; it is not an automatic **Absent** decision. **Day ledger** also shows assigned workdays where a dated duty is missing, so HR can review them. The **Sessions** tab shows only sessions that actually exist.

- **Shift attendance sessions**: employee, shift, status, effective punch-in/out times, **Worked** duration and available method/evidence details. GPS evidence can include distance and policy version; office-network punches have no GPS position or distance.
- **Offline punch decisions**: employee, in/out event, observed and received time, reported distance/accuracy, current review status, and any previous decision reason.

If the session list is empty, confirm site and date range. If the offline-decision list is empty, confirm site, date range and status filter (default **Pending review**). No record is not the same as an approved record. Client users do not decide punches. The **Worked** value is elapsed time between accepted punches; active sessions have no final duration, and breaks/payroll rules are not applied. The employee's **Attendance** tab totals completed hours for a selected month.

Read each punch's actual proof label: GPS, QR, office network, remote Field Officer evidence or manual/exception time. A completed non-manual session is not automatically GPS-verified. Route points and map lines are a separate review aid and cannot replace a missing punch or justify inventing a location.

## Restore a missing scheduled duty

If a past scheduled workday appears in a muster as **Scheduled workday has no dated duty or decision**, open **Attendance review → Day ledger**. Choose the original site and the duty's work date, then find the employee. An eligible row shows **Restore scheduled duty**. Enter a factual reason of at least 10 characters and confirm. The action reconstructs the duty from the employee's historical assignment and Common Shift. It does **not** record a punch, mark the employee present, or mark them absent.

Only an HR Administrator or Super Administrator with `attendance.APPROVE` and `shift.CREATE` can restore it. Field Officers and employees cannot use this repair, and staff cannot repair their own attendance. If the button is absent or the action reports a conflict, check the historical assignment, shift, leave, holiday, day decision, and any existing duty or punch evidence. Ask HR to resolve that specific conflict; do not create a second employee or invent a punch.

After restoration, review the actual evidence. If both punches were missed but reliable evidence establishes the worked times, use **Daily attendance → Record attendance correction**. If the employee did not work and HR confirms absence, use **Day ledger → Mark AB** with a reason. Leave the day unresolved when the facts are unclear. An ungenerated past duty cannot be marked AB until the duty has been restored. See [Attendance reports](10-attendance-reports.md) for the report's grouped review and batch restoration option.

## Decide a provisional offline punch

Open a **Pending review** item and compare employee, shift, event kind, observed time, received time, distance, accuracy, and the applicable policy. Ask about unusual time gaps or device/network problems. This screen does not show a full map of each punch point; do not claim you verified a route from the displayed distance alone.

Choose **Approve** only if the evidence and explanation satisfy HHCIL's policy. The server revalidates the shift and sequence before applying a decision; an approval request can still fail. Choose **Reject** when it must not count. Both decisions require a **Review reason of at least 10 characters**. Write a factual reason another reviewer can understand:

- Appropriate approval example: `On-site duty confirmed by the shift supervisor; network outage recorded at 08:02.`
- Appropriate rejection example: `GPS evidence is outside the approved site boundary; employee asked to contact HR.`
- Inadequate example: `ok`.

After saving, check the new status and reviewer/time. An employee can refresh the **Punches** tab to see the outcome. Never approve to “clear the queue” without reviewing the evidence. If you lack an Approve button, you need the `attendance` approval permission **and** the correct site scope; ask Super Administrator rather than using another person's login.

## Exception punch-out

For an **active** session whose employee cannot make a normal on-site punch-out, select **Exception punch-out**. Enter the employee's verified **actual departure date and time** in the **site's timezone**, not the time at which you are filling out the form. If appropriate, **Use scheduled end (verify first)** can prefill the planned end; it is not evidence of the real departure. Enter a reason of at least 10 characters explaining how the departure was checked, for example `Phone lost power; site register and supervisor confirm departure at 20:05.`

The actual time must be after the accepted punch-in and no later than now. For example, if an employee punched in yesterday at 08:00 and really left at 20:05, enter **yesterday's 20:05**, not today's current time. After saving, check the resulting **Worked** hours in the sessions table. The session is marked **exception_completed**; there was no verified punch-out location. The action is audited and can activate a pending transfer after the old session closes. It does **not** certify a two-person handover.

## Record an attendance correction

Use this when **both punches were missed**, when an employee **punched in late but is still on duty**, when they **missed punch-out**, or when an already saved time is wrong. Choose the correct company and site, then choose the duty's **start date** in **Daily attendance**. Find the employee and tap **Record attendance correction**. Field Officers can use **Menu → Attendance corrections** in the Field Portal for sites they are granted. Employees and linked Field Officers cannot correct their own attendance; ask an HR or Super Administrator instead.

Enter the **actual** in and out dates/times in the **site's timezone**, plus a factual reason of at least 10 characters. For example: `Duty register and site supervisor confirm 08:05 arrival and 20:10 departure.` Tap **Review hours**, read the calculated duration, and check any warning about early start, late finish, or longer-than-planned work. If you edit the times or reason, review the hours again before saving. Confirm the warning only after checking the facts, then tap **Confirm and save**. The change applies immediately; there is no second approval step.

If the employee is **still working** and only the punch-in time needs correction, leave **Correct punch-in only; keep this duty open** selected. Enter the actual start time and reason, review, and save. The duty stays in progress; do not invent a punch-out time. Worked hours appear only after the employee later punches out or an authorized reviewer records the actual departure.

The entered period must overlap the selected duty, finish in the past, run in order, and be no longer than **16 hours**. You may enter time outside the planned shift if it is justified and you confirm the deviation. For example, for an 08:00–20:00 duty, an actual 07:45–20:15 period is allowed with the reason and warning confirmation; an 18-hour period is not.

The saved session uses these **effective** times for worked-hour totals. A manually entered side is labelled **not GPS-verified**. The original phone punch, GPS evidence, and earlier correction versions are never changed. Tap **History** on a duty to see who changed it, why, and the before/after times. The employee can refresh **Punches** to see the corrected result; the Client Portal site total also includes it and identifies how many sessions include manual time. These are elapsed hours, not a payroll decision.

## Review late arrivals and punch locations

In **Common → Leave policies**, an approved company policy can set late grace minutes, the number of late arrivals allowed per calendar month, the maximum late duration, and whether an arrival within those limits also needs approval. Internal employees arriving after grace must give a reason before punching in. The actual punch is accepted if its ordinary checks pass; exceeding either limit starts a pending HR review. In **Attendance review → Late arrivals**, choose the work date and optionally filter by site. Use **Show: Pending / All** and pagination to find a record, read its reason, then approve or reject with your own factual reason. You can reverse a decision later with a new reason. Pending or rejected late arrivals show a provisional/final **HD** after punch-out; approval restores the normal day code. Neither decision changes GPS evidence, actual hours, or pay automatically. Do not approve your own late arrival.

From a daily attendance row, use **View punch locations** to see the original in/out coordinates and GPS accuracy. Authorized site-granted Field Officers may view only their granted historical company/site records. A Field Officer employee marked for remote-location attendance may punch outside the site's circle, but still needs an enrolled phone, a current duty, a valid punch window, and accurate GPS. A map link is only a location aid; it does not prove continuous presence. Clients do not receive precise coordinates or private late reasons. Approximate street-address lookup is not enabled until HHCIL approves a geocoding provider and its privacy/billing terms.

## Attendance-phone settings and recovery

Super Administrators can open **App Configuration** to select **Limited changes** or **Unlimited changes** for attendance phones. The initial Limited value is `3`: this means three changes *after* the first enrollment, not three logins. Enter `0` to require an HR/Super Admin reset before each phone change. Each such reset grants one change. Changes apply at the next switch and do not erase employees' used counts or phone history. HR Administrators can view this policy but cannot edit it.

On an employee's detail page, open **Devices** to see the current phone, earlier phones, used count, and remaining allowance. If a lost or replaced phone prevents the employee from switching, a Super/HR Administrator with `employee.UPDATE` and `attendance.APPROVE` may choose **Reset change count**. Enter a factual reason of at least 10 characters, for example `Employee reported lost phone; identity checked by HR at Ahmedabad office.` A reset sets the used count to zero; it does **not** select a new phone or restore punches that only existed on the lost phone. The employee must sign in and choose **Use this phone for attendance**. Check reported missing punches through the normal attendance review/exception process, never by inventing a confirmed punch.

## Escalate instead of guessing

If a worker reports “saved on phone,” ask them to reconnect and check the **Punches** result; do not mark it confirmed verbally. If the result is **Checking with server**, ask them not to submit a new punch until the original reference is checked. If several staff at one site suddenly fail GPS checks, verify the active geofence policy version and physical duty point with HR; do not widen the radius without approval and a real-phone site test. For an incorrect duty, ask HR to check the current assignment and common shift. If you suspect abuse, preserve the event details and follow HHCIL's investigation procedure; GPS uncertainty alone is not conclusive misconduct.

For the separate HR-enabled duty-route pilot, authorized HR/Super staff use **Duty tracking** or the employee's **Tracking** tab. It shows reported points and gaps from an open attendance duty; it does not change the punch review decision. See [Duty-route tracking](13-duty-route-tracking.md). This Attendance review screen still does not provide continuous background location, automated exit/no-show alerts, or a two-person handover decision.

After daily attendance, leave and day decisions are reconciled, authorized HR/Super staff can prepare a period muster in **Reports → Attendance**. See [Attendance reports](10-attendance-reports.md). The report will show a `?` for unresolved days and will not finalize while they remain; the daily attendance view itself does not turn a missing punch into absence.
