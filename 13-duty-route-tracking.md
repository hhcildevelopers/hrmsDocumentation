# 13. Duty-route tracking pilot

[← Handbook](README.md) · [Field Portal](04-employee-field-portal.md) · [Attendance review](05-attendance-review.md)

Duty-route tracking records **reported phone locations** during an open attendance duty. It is a development pilot intended to start with Field Officers. It is **off for every employee by default**. HR may enable it for another employee when that use has been approved. A route shows where the phone reported being, with its accuracy and any gaps; it does not prove the exact path travelled or continuous presence at work. Tracking points do not change punches, worked hours, leave or payroll.

## HR: turn tracking on or off

In Admin, select the correct company and open **Employees → employee details → Tracking**. Change **Track during active duty**, then choose **Save setting**. **Saved: On** or **Saved: Off** confirms the stored state. The phone picks up the change the next time it checks the current duty with the server. If another edit changed the setting, refresh and review before saving again. Viewing routes and changing the setting require their respective HR or Super Administrator permissions.

For a company-wide review, open **Duty tracking** in the Admin sidebar. Choose **Duty month**, search by employee name or code, and select **Routes**. Under **Duties**, use **Punch-in date** to find a specific day within that month; clear it to return to the month's list. Use Previous/Next duty-page controls when needed and select the duty by its site and in/out times. Choose **Change employee** to return to the employee list.

On desktop the selected route appears beside the duty list; expand **Reported points** to inspect timestamps and accuracy. On phones use the **Duties**, **Map** and **Points** tabs. **Refresh tracking** reloads the selected scope. You can also review duties on the employee's **Tracking** tab.

The selected company controls historical duty access. A transfer does not move an old route to the new company: review it under its original company. The tracking switch is available for the employee's current company; an old-company historical review does not let HR change the current setting.

The route summary shows reported point count, gaps and **Last observed**. The point list includes observation time, server receipt time, estimated accuracy and coordinates; **Delayed** means upload happened after observation. Map lines connect reports only and break across long gaps. **S/E** mark the first/last reported positions, and circles show estimated accuracy. **No tracking record** or **No reported locations** does not mean the employee was absent; punch times can still be present.

If more than 500 points exist, only the first 500 are shown; **Last shown** is then the last displayed point, not necessarily the last recorded one. If **Map is unavailable** appears, use **Reported points** or the phone's **Points** tab and ask IT to check Maps access and billing. Do not infer a travelled route from punch-in/out locations alone.

## Employee: what happens on the phone

### Hitech HRMS Android pilot

1. Use your enrolled attendance phone. Once your punch-in is confirmed on the first eligible duty, select **Set up tracking** on **Home**, read the notice and choose **Continue**. Allow precise location and notifications when requested.
2. Once set up, keep the app open through punch-in so it can start tracking automatically. **Duty tracking active, including with the screen locked** and the ongoing Android notification show that tracking is running. **Last accepted point** is the time of the most recent location accepted by HRMS.
3. Confirm punch-out to stop tracking. A saved offline punch-out stops tracking on the phone while the punch awaits confirmation or HR review. If the punch-out is rejected and the duty is still open, reopen the app and select **Resume tracking** if shown.

If the app shows **Waiting for an accurate location**, turn on location and move to a safe spot with a clearer signal. If setup is required, check the app's location and notification permissions. If Android interrupts an eligible open duty, reopen the app and follow **Resume tracking** or **Retry** when offered. Your accepted punch remains recorded while you fix tracking. A saved offline punch-in can start tracking only after the server confirms an open duty and the app is open again.

### Field Portal in a browser

Keep the page open and visible while on duty and allow location for the official site. The browser samples at the site's reporting interval, usually **5–20 minutes**. It pauses when the page is hidden or the phone is locked, then checks the open duty when the page is visible again. **Last point** shows the last accepted upload.

### Connection loss and duty closure

The phone can temporarily keep up to **50 points** and retry when the connection returns. Points older than **15 minutes** or outside the authorized duty can be discarded. A delayed point shows both its observation and receipt times. Use **Punches** to verify attendance independently of the route.

Tracking ends at sign-out, a company change, or the tracking deadline six hours after the scheduled shift end. If HR disables tracking or closes your attendance by correction or exception, the phone stops when it next confirms the duty state. The Field Portal shows tracking status. Authorized HR reviews the route history.

## Retention and help

Raw route points are intended to be kept for **30 days**; the deployment administrator must run the scheduled purge for that limit to take effect. Older duties may remain visible without their location points. Only authorized HR/Super staff should open a route for an approved work purpose. Route access and switch changes are audited. Do not share route screenshots or coordinates through an unapproved channel.

If tracking stays paused or unavailable, check the current duty, enrolled phone, location permission and internet. Ask HR to check the employee switch and site policy if the problem continues. See [Common Errors & Solutions](08-common-errors-and-solutions.md#duty-route-tracking-pilot).

Before using this with real employees, HHCIL must approve the employee notice, monitoring purpose, route access, use of personal phones, and retention procedure. Locked-screen Android tracking is available for separate pilot testing. Automatic geofence-exit alerts remain outside the pilot scope.
