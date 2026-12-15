# 10. Attendance reports

[← Handbook](README.md) · [Leave guide](09-leave-setup.md) · [Next: employee self-service →](11-employee-self-service.md)

The **Reports → Attendance** page lets an HR Administrator or Super Administrator view a company's attendance muster and save a report version. Select the correct company at the top of the Admin Portal first.

1. Choose a site or **All sites in selected company**.
2. Choose a period: calendar month, **21 to 20**, **26 to 25**, or **Custom dates**. Custom dates may cover 1 to 31 consecutive days. For a 21-to-20 report ending in October, choose October as the ending month; the report covers 21 September through 20 October.
3. Add a Payment Date only if needed for the report heading. This does not mean anyone was paid.
4. Click **Preview**. Scroll the table sideways to see all dates and totals. An all-sites preview has a separate section for each site in the selected company. A `?` marks a day that needs review, not an absence. Expand **Review issues by date** under that site to see the employee and reason. **Review day** opens the matching site, date and employee in **Attendance review → Day ledger**. Resolve the source in Attendance review or **Leave requests**, then preview again.
5. Once the period has ended and no days are unresolved, click **Finalize**. Confirm the selected company, site, dates and day codes. Use the saved version's **PDF** or **Excel** buttons to download the same saved data in either format. Preview by itself does not create a downloadable version.
6. If source attendance changes later, open the saved report under **Saved report versions** and **Reopen** it with a reason of at least 10 characters. Preview again and finalize a new numbered version. The older version remains available for audit, including its original downloads.

## When a scheduled duty is missing

For **Scheduled workday has no dated duty or decision**, use **Review day** to inspect the historical assignment and evidence. Authorized HR/Super staff can select **Restore scheduled duty** in the Day ledger and enter a reason of at least 10 characters. The duty alone is restored. HR must then decide whether the day needs a reasoned **AB** decision, a documented attendance correction, approved leave, or further investigation. The system never turns a missing punch into AB automatically.

For several eligible past dates at one site, **Restore missing duties** in the report's grouped issues can restore up to **50** at a time. Enter a factual reason. Each date is checked separately; conflicts involving an assignment, leave, holiday, existing duty or punch evidence remain for individual review. Refresh the preview after restoration and resolve every remaining `?` before finalizing. Staff cannot restore their own attendance, and this action requires the attendance approval and shift creation permissions. See [Attendance review](05-attendance-review.md#restore-a-missing-scheduled-duty) for the single-day steps.

Common codes: `P` attended, `PW` worked an approved weekly off, `HD` half-day due to pending or rejected late approval, `WO` weekly off, `H` approved holiday without attendance or leave, `AB` absence explicitly marked by HR, `CO` compensatory off, and `CL`/`SL`/`PL` approved leave. A worked holiday or conflicting evidence currently appears as `?` until HR resolves the coding rule; do not force a different code to finish the report. Hours use the effective times after any authorized correction; a manual correction is **not GPS verified**. These codes and hours do not calculate wages.

If **Finalize** is unavailable, check for `?` days, a period that has not ended, or missing report permission. Ask HR to resolve the source records; changing the browser date will not help. If a PDF or Excel download fails, open the saved version again and try once more, then give IT the report version and error message. Do not send the downloaded employee report to another client or company.

Use the shared table under **Saved report versions** to find an earlier period/site/version and select **Open**. Search, available column filters and page controls narrow the saved list; they do not recalculate the snapshot. Check the version and status before downloading or reopening it. A failed list request is different from no saved reports.

This report remains subject to HHCIL's PDF layout and reconciliation approval before real use or client release. Word export and salary-derived data are not available. The Client Portal has a separate **Musters** view for the latest finalized **site-specific** versions, but PDF/Excel access stays disabled until HHCIL approves the client release and the backend release switch is enabled. A company-wide version is not a client download. A saved report remains unchanged if source attendance or leave changes later; HR must review and create a new version where needed.
