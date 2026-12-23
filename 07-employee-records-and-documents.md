# 7. Employee personal details, bank details and documents

[← Handbook](README.md) · [Previous: troubleshooting](06-troubleshooting-and-terms.md)

These records are more private than the ordinary employee list. Work in the **correct company**, open **Employees → View**, and check the employee's name and code before entering anything. Only authorized HR/Super staff can edit personal and bank details. Field Officers may collect documents only for employees at granted sites when they have the required document permission. A client cannot open an employee's private HR record.

## Personal, identity and addresses

Open **Personal**. The **Employee profile** card contains the code, department, designation, employment type, name, contact details, joining date, employment status and gender. The **Identity & addresses** section below it contains the name as Aadhaar, guardian relationship/name, date of birth, PAN, Aadhaar and addresses. Expand **Field Portal Login Account** only when you need to check or change the employee's linked login. Select a relationship from Common; if an old value is marked legacy, ask HR to review it. Enter the real date of birth if known; do not invent an estimated date. Present and permanent addresses may match, but confirm that with the employee. Unknown optional fields may be left blank and completed later.

Use the one **Save Personal** button to save changes in Employee profile and Identity & addresses together. A successful save updates both sections as one change. If the page says the employee details changed while you were editing, refresh and review the latest values before saving again; your older form must not overwrite another HR edit. **Leave** eligibility and the other tabs have their own save actions.

Open **Other details** for background, domicile, languages, qualification, exit details, emergency contacts, references and relatives. Select the domicile from the India state/union-territory list, and choose one or more known languages (use Other for a custom language). Use **Save other details** for the background and exit fields; contacts have their own Add/Edit/Delete actions.

Personal contains Aadhaar and PAN. **Statutory & bank** contains UAN, PF, ESIC and bank accounts. Use **Save statutory details** for PF/ESIC fields; bank-account changes are separate versioned actions. These ID fields have format checks:

| Field | What to enter | Avoid |
| --- | --- | --- |
| UAN | Exactly 12 digits, if issued | Spaces, a phone number, or a made-up UAN |
| ESIC | 10–17 digits, if issued | Guessing a number from another document |
| PAN | Five letters, four digits, one letter | Spaces or another person's PAN |
| Aadhaar | Exactly 12 digits, only under HHCIL's approved collection procedure | Using a screenshot or unapproved copy as proof of verification |

Example PAN **format**: `ABCDE1234F` (a fictional pattern; do not save this as an employee's ID). The form can hide or show entered numbers while editing. Collect only details HHCIL has approved and verified through its own procedure. Entering a number here does **not** verify it with UIDAI, Surepass or another KYC provider. During development, use synthetic data only; live full identity-data collection needs HHCIL's consent, retention and security policy first.

## Aadhaar verification status

On a saved employee's **Personal** details, authorized staff can see the Aadhaar status and use **Verify KYC** when the provider is available. This is separate from entering the number and requires the employee's consent to verification. A successful **DigiLocker document match** means the shared document's last four Aadhaar digits matched the entered number. It does **not** establish that the other eight entered digits match. Do not describe an uploaded or staff-reviewed document as provider verified.

An employee registered with the DigiLocker option should show the document match on their saved record without repeating verification. If the page briefly shows no status while loading, wait or refresh. If it still shows **KYC Pending**, check that the DigiLocker step actually completed in HRMS for this employee. Changing the saved Aadhaar number makes the earlier verification stale; a fresh check is then needed. Editing unrelated personal fields does not erase the match. See [Common Errors & Solutions](08-common-errors-and-solutions.md) before retrying or creating another employee.

Employees open **Field Portal → Menu → My profile** to see their own read-only details, including their full ID and current bank account numbers. These values are private: do not share screenshots or leave the portal open on a shared phone. Other employees, Field Officers viewing someone else's record, and clients cannot open this private record. If anything is wrong, use **Request profile changes** on that page; HR reviews the request before the record changes. See [Employee self-service](11-employee-self-service.md).

## Bank account: make a new version

In **Statutory & bank → Bank accounts**, enter the official **Account holder name**, **Bank name**, **IFSC**, and **Full account number** twice. Choose Savings, Current or Salary only if known. IFSC has four letters, `0`, then six letters/numbers; for example, `ABCD0XXXXXX` is a **format illustration**, not a real branch. An account number must have 6–35 digits. Copy it from an approved bank proof and compare both entries before saving.

Choose **Add bank account**. The added account becomes current and all earlier versions stay in the table. To use an older account again, choose **Make current** on its row and confirm; the system copies it into a new current version. There is no delete or in-place account-number edit. Authorized Super/HR staff see full history; the linked employee sees the full current account in My profile. Do not put account numbers in notes, filenames, screenshots or support messages.

## Family, nominees and pay terms

Open **Family & nominees**. Authorized Super/HR staff see full details for the selected company; Field Officers and clients do not. Add family members separately from nominees. Choose each relationship from Common. The compact tables show existing rows with Edit and Delete actions; deletion is audited. You may record a family member's date of birth, mobile, address, occupation, education and whether they live with the employee. Ask only for information needed for the HR record.

Add nominees with their percentage shares. Optional Aadhaar and blood group may be recorded only when needed; entering Aadhaar requires confirmation that its holder consented. A stored number is **not** UIDAI/Surepass verification. Use synthetic numbers during development until HHCIL approves collection, retention and protection. HR can save an incomplete set while preparing it. Choose **Mark nomination complete** only when shares total exactly 100%; reopen a completed nomination before editing. Check names and shares with the employee.

Employees with a linked Field Portal login can now prepare and send a **Nomination request** from their own profile. This is a separate request, not an immediate change to the active HR record. In **Nomination requests** in the Admin Portal, authorized HR/Super staff compare the current and proposed sets, then approve the entire set or reject it with a reason. The existing nomination remains active until approval. See [Employee self-service](11-employee-self-service.md) for the employee and HR steps.

To inspect older pay-term entries, open **Salary → Earlier pay-term history for HR review**. This history is read-only in the current Admin screen. Monthly entries may show a pay-scale basis of calendar days, working days or fixed days such as 26; older entries may say **Not specified**. These records do not calculate payroll or issue a payslip. Use the current Salary version workflow for new salary changes.

For the current detailed salary setup, authorized HR opens **Common → Designation Rates**. Choose the designation and **Common**, **company**, or **client** scope, then enter an effective date and the approved earning and deduction amounts. A client rate takes priority over a company rate, which takes priority over a Common rate. The form shows Gross Pay, Total Deduction and Take-home previews; these are entered-value summaries, **not statutory or payroll calculations**. Saving a revision creates a new dated version; retiring a rate keeps its history. In **Rate history**, search by designation or client, switch **Show all versions** on to see earlier versions, and use the page controls below the table. Use **Export All Data** or **Export Last Rate Data** only for an authorized review.

On the employee's **Salary** tab, check **Employee Salary** and its **As-on date**. The label shows whether the employee inherits a designation rate or has a **Manual employee override**. A missing rate is shown as **Rate not configured**; it does not silently become a zero salary. HR can choose **Create manual salary version** for an individually agreed salary or **Return to inherited rate** to resume the applicable designation rate. Earlier versions remain in **Salary version history**. After a client transfer or designation change, review any active manual override against the new context. Gross, CTC and Take-home are previews, not a payslip. A monthly appointment preview also needs a complete, reconciling salary annexure; see [Formalities letter previews](12-formalities-letter-previews.md).

Employees can view their family and nominee details in **Field Portal → My profile** and request a replacement nomination for HR review. Contact HR to correct family details or ask about pay terms.

## Upload a document

Open **Documents** on the employee's Admin detail page. Choose **Aadhaar front**, **Aadhaar back**, **PAN**, **Voter ID**, **Bank proof**, **Signature**, **Passport-size photo**, **Police verification**, or **Medical insurance**. Police verification and medical insurance are optional. Upload either file when it becomes available.

1. Choose the type **before** selecting the file. Use a PDF, JPG or PNG no larger than **5 MB**. A passport-size photo must be **JPG or PNG**, not PDF. Do not put an Aadhaar/PAN/account number in the filename.
2. Inspect the **Before upload** preview. Confirm it is the correct employee, correct side of the document, readable and upright. If it is wrong, choose **Choose another file**. A preview is for checking the file, not identity verification.
3. Choose **Upload version** and wait for success. The new file becomes the current version of that type; earlier versions remain in history unless separately removed.
4. Use **View** to inspect a saved file, or **Download** if your authorized task requires a copy. Downloads require a signed-in, permitted user; do not forward private files casually.

An employee can also open **Menu → My profile → My documents** in the Field Portal to upload permitted documents and view/download their own records. An authorized Field Officer uses **Menu → Collect documents**, searches for an employee at a granted site, selects the person, checks their identity, and uploads. Uploading requires a connection; it is not an offline punch queue.

The status **Received** means a file was uploaded. **Staff-reviewed** means a permitted staff member inspected it using **Mark reviewed**. Neither status means the number or identity was verified by a government or KYC service. Do not tell an employee or client that a file is KYC-verified on the strength of these labels.

When client document sharing is enabled, the linked client can see the current staff-reviewed versions for employees at its assigned sites, including police verification and medical insurance. Use **Client preview** to check what the client can see. Authorized HR can use **Hide from client** on an individual version.

## Correct or remove a wrong file

For a clearer or updated document, upload a new version of the same type. For a wrong employee's file or a file that should not be retained, an Admin user with **Document → Delete** permission can choose **Delete**, select a reason and confirm. This blocks access to that version and removes its private stored file; an audit record remains. An older version does **not** automatically become current. If the button is disabled, ask a Super Administrator to review permissions—do not use someone else's account. Employees and Field Officers should report a wrong file to authorized staff; they cannot delete it themselves.

Always confirm the employee and company before handling a sensitive record. Share documents only through HHCIL-approved channels, and do not use live personal documents in a local development database.
