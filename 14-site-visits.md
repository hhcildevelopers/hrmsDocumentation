# 14. Field Officer site visits and prospects

[← Handbook](README.md) · [Field Portal](04-employee-field-portal.md)

A Field Officer can record a **regular visit** to an authorized site or a **planned visit** linked to a one-time plan. Either may involve a prospect for a new client: a prospect does not need an existing client or site. Visits do not punch in/out or prove a travelled route.

## Find your visits and plans

Open **Visits** in the Field Portal's bottom bar and check the company name above the page. It starts on **Plans** with **Due today** selected. Choose **Overdue** or **All** to check other planned visits. **My visits** shows submitted visits and offers **All** or **Follow-up**. **Prospects** shows active new-client prospects. Each tab loads its own results when opened. Select **Load more** for additional records or **Refresh** to reload the current tab and filter.

If the connection drops, rows already loaded for the current filter can remain visible. Changing the tab or filter while offline clears those rows. Reconnect to load the selected view before treating an empty screen as a confirmed result. Recording, planning, opening details and loading more records need internet.

## Prepare a prospect for a new client

In Admin, open **Site visits → Prospects → Add prospect**. In the Field Portal, open **Visits → Prospects → Add prospect**. Check the company and enter the intended visit location.

| Field | Training example | What to check |
| --- | --- | --- |
| Prospect name | `UAT New Facilities Prospect` | Required, 3–180 characters. |
| Visit address | `UAT Office, Test Road 12` | Required, 8–500 characters; enough detail to find the location. |
| City / State | `Surat` / `Gujarat` | Both required, 3–100 characters; a two-letter state abbreviation is too short. |
| Contact name | `UAT Contact` | Optional in both portals. Leave unknown details blank. |
| Contact phone / email in Admin | Optional approved test contact | A supplied email must be valid. The Field Portal prospect form offers Contact name only. |

Correct field messages before saving. If a prospect is missing, check the company and whether it was merged or converted before creating another.

## Field Officer: record a regular visit

1. Open **Visits** in the bottom bar while online and choose **Record visit**.
2. Select a granted site or an active company prospect. No client record is required for a prospect visit.
3. Enter **Purpose**, such as `UAT routine gate review`, and **Notes**, such as `UAT supervisor reviewed the synthetic duty register`. Purpose is 3–250 characters and notes 3–5,000.
4. Choose **Take photo** to use the phone camera or a supported webcam. Allow camera access, capture and check the thumbnail. Use **Retake photo** or **Remove photo** to correct it. Include **1–3 JPG/PNG photos**, up to **5 MB each**.
5. The form shows **GPS location required**. Allow location access when prompted. If the portal cannot get your location, turn on location services, allow access and select **Retry location**.
6. Select **Submit visit** and wait for confirmation. The actual time comes from the server. If the response is lost, use **Retry submission** in the open form. If you already closed it, check **My visits** before starting another visit.

The browser needs the official HTTPS portal and camera permission. The Hitech HRMS Android pilot opens the phone's camera and returns the photo to the visit draft. Check the thumbnail before submitting. If Android closed the app and the draft was lost, reopen the visit and take the photo again. Use approved synthetic photos for acceptance.

## Plan and complete a visit

HR can assign a one-time visit to an authorized Field Officer. In **Visits → Plans**, filter by **Due today**, **Overdue** or **All**. Use **Plan visit** to create your own plan. Select a site or prospect, purpose, start and end. Check the local date and time before saving. The end must be later than the start. A plan needs a submitted visit to be completed, and a regular visit does not create a recurring schedule.

Select **Complete visit** on the plan so the submission links to it. The destination and purpose are filled from the plan. Add your notes, take photos and allow location access when submitting. Early and late visits keep their actual submission time. Use **My visits → Follow-up → Details** to find requests for a response. In Admin, authorized staff can reschedule or cancel plans with a reason.

When closing an edited visit, plan, prospect or follow-up response, the Field Portal asks **Discard changes?**. Choose **Keep editing** to retain the open form or **Discard** to close it without saving. Back while a form is open stays on Visits and closes the form or asks about its edits first. After closing it, press Back again if you want to return to the previous page. This protects work during portal navigation. Reloading, signing out or the phone closing the app can still lose unsaved form entries and photos, so submit and check confirmation before leaving.

## HR: review, map and follow-up

Open **Site visits** in the selected company and choose **Visits**, **Planned visits** or **Prospects**. Use search, status/available filters and page controls. Open a visit to inspect purpose, notes, actual time, photos and linked plan.

When reported GPS exists, **Open in Google Maps** opens that point in a new tab and shares its coordinates with Google. It is the phone's report, not the site's configured center; check accuracy. The action is absent without GPS, while photos and notes remain available.

Mark the visit reviewed or request follow-up with a clear reason. The submitting officer can respond with text and optional photos using **Take photo** or **Choose existing photo**. Earlier evidence and decisions remain. HR can merge duplicates or link a prospect to an already-created client and optional site in the same company without rewriting old visits.

## Recover from a problem

- **Site missing:** HR checks company, active site and operations grant.
- **Validation error:** correct the highlighted field; use a full state name, useful address, valid optional email and permitted photos.
- **Camera denied/unavailable:** allow camera access for the official portal in your browser or for Hitech HRMS in Android settings. Use a camera-equipped device to record the visit.
- **Location unavailable:** turn on location services, allow the portal to access your location and choose **Retry location**. The open form keeps your notes and photos for the retry.
- **Offline or uncertain save:** reconnect and check the saved list before retrying. Visits do not join the offline attendance queue.
- **Record changed:** refresh before editing rather than overwriting a newer plan, prospect or review.

Only authorized staff and the submitting officer can access permitted records/photos; clients have no access. Historical visits stay with the original company. Evidence retention defaults to 365 days, is visible to authorized administrators and depends on the operations retention procedure. HHCIL acceptance is required before real visits/photos are used.
