# Architecture overview and operational concept

**Assessment date:** 24 November 2026  
**Scope:** the application in this repository. This document describes the code as it exists, not an already approved production deployment. Recommendations and decisions still needed are marked as such.

## 1. Purpose and boundaries

The application digitizes the GWF quality notification form, supports review and visual signatures, and maintains shared quality notification (QN) and special release (Sonderfreigaben, SFR) tracking tables. It can import historical Excel overviews and export tracking tables to Excel. The interface supports English and German; the PDF form and tracking column headings retain their original language.

This is a browser application with a Node.js API and a local SQLite database. It is not an integration with an ERP, a corporate identity provider, SharePoint, or an external document archive. The tagged EG certificate-checking skill is a separate process and is not an application dependency or integration.

### Current implementation versus operating proposal

| Area | Implemented today | Proposed operating decision |
| --- | --- | --- |
| Hosting | Vite development server and an Express API; no production hosting configuration in the repository | IT to choose and operate an internal host, reverse proxy, TLS certificates and service manager |
| Database | One SQLite database on the API host | Persistent local disk, restricted access, tested backups and a single API instance |
| Identity | Local email/password accounts and self-registration | Decide and implement corporate identity and access policy before production |
| Mail | Optional Resend API, otherwise messages are logged | Obtain approval for the provider and data transfer, configure delivery and monitoring |
| Operations | Console output and manual commands | Assign owners; implement monitoring, backup, recovery and release procedures |
| Signatures | User-supplied image and review metadata embedded in generated PDF | Quality/legal owner to decide whether this meets the applicable approval and retention requirements |

No hosting platform, recovery objective, support schedule, retention period, service-level agreement or production approval can be inferred from the repository.

## 2. System architecture

```text
GWF user, web browser
  React UI, hash routes, local draft text, PDF generation and preview
      |
      | same-origin HTTPS in proposed deployment; JSON /api requests
      v
Internal reverse proxy / static web host (proposed, not configured here)
  static Vite build --------------> browser
  /api ---------------------------> Express API, one Node.js process
                                      |          |
                                      v          v
                              SQLite database   Resend HTTPS API (optional)
                              on persistent disk   -> email recipient
                                      ^
                                      |
                         historical .xlsx files on startup / manual import
```

In development, Vite serves the frontend on port 5173 and proxies `/api` to the API on port 3001. The Express application exposes the API; it does **not** serve the production frontend. A production web server or reverse proxy must serve the built frontend and forward `/api` to the API under the same origin. `vite preview` is a build-preview tool, not the proposed production web server.

### Technology and responsibilities

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Frontend | JavaScript, JSX, React 18, CSS, Vite 6 | Forms, authentication screens, hash navigation, EN/DE text, tracking UI, browser API calls |
| API | JavaScript ES modules, Node.js, Express 5 | Authentication, authorization checks, notifications, review workflow, tracking and Excel exports |
| Database | SQLite via Node's built-in `node:sqlite` | Users, sessions, notifications, review data, signatures and tracking records |
| PDF | `@react-pdf/renderer`, `pdfjs-dist` | Build a PDF in the browser; rasterize its pages for preview and signature positioning |
| Excel | ExcelJS | Read historical `.xlsx` workbooks and create filtered tracking exports |
| Email | Node `fetch` to Resend | Review, change-request, final-signature and password-reset notifications |
| Development | npm, Vite, `concurrently`, PDF rendering/comparison tools | Install dependencies, run the app, build assets and inspect PDF layouts |

The repository does not specify a Node engine version. Node **v24.19.0** was present when this document was prepared; select an IT-supported Node release compatible with `node:sqlite`, the npm scripts' Node flags and the locked dependencies, then verify it in the target environment. `package-lock.json` records dependency resolution. Python scripts in `tools/` are optional PDF comparison utilities, not a runtime dependency of the application.

## 3. How the application works

### 3.1 Access and profile

1. A user opens the application and registers with a name, email and password, or signs in. Registration is currently open to anyone who can reach the endpoint; there is no domain restriction, invitation or email verification.
2. The server stores a salted `scrypt` password hash and creates a 14-day session. The browser receives an `HttpOnly`, `SameSite=Lax` cookie; `Secure` is added when `NODE_ENV=production`.
3. A user may set a signing role (`E`, `SCM`, `P`, `GF`, `QM`, `SALES`) and a PNG/JPEG signature image in their profile. These are signing attributes, not administrative or access-control roles. Accounts with a role can be selected as reviewers; a reviewer also needs a signature to sign.
4. A forgotten-password request creates a single-use token valid for 60 minutes and sends a link by email when mail is configured. A password reset invalidates existing sessions. Without mail configuration the link is written to the server log, which is not an acceptable production delivery mechanism.
5. On logout the current session is removed. Users can delete their own account with their password; this also deletes their authored notifications and associated review data. See the retention warning below.

Login has a process-local limit of ten failed attempts per email and IP in 15 minutes. Reset requests are limited per email in memory. These controls reset on restart and are not shared across instances.

### 3.2 Create and complete a notification

1. The author opens a new form and enters section 1 identification, section 2 problem and images, section 3 root cause, section 4 parts disposition, section 5 process disposition, section 6 corrective actions and section 7 communication information. Rich text and inline or attached images are supported.
2. A PDF preview is generated from the same PDF component used for download. PDF rendering happens in the browser, not on the API.
3. Changes to an editable draft are autosaved approximately two seconds after the last edit. An unsaved new form also has a browser-local recovery copy **without images**. Page-close saves are best effort; users must check the save indicator before leaving, particularly after adding images.
4. The first server save creates the record and allocates an internal tracking number of the form `YY-NNN`, based on the highest number already known for that year, including imported rows. The QN number entered in the form is a separate field; do not assume the two are automatically synchronized.
5. The author can save as a draft or mark it completed. The API checks the status and that data is an object, but does **not** enforce a set of required business fields before completion. Quality must define and implement any mandatory checks before relying on completion as validation.

### 3.3 Review, corrections and signatures

```text
draft -> completed -> submitted -> signed
                         |
                         +-> changes_requested -> submitted -> signed
signed -- add reviewer --> submitted
```

1. The author chooses at least one account with a signing role and submits the completed form. The API records the reviewers, changes the status to `submitted`, locks form content and attempts an email to each reviewer.
2. A reviewer opens the form through the review list or the emailed link. Email links contain an intended account identifier; the client asks for the correct account, while the API independently applies its own access checks.
3. A reviewer can add section-level notes. To request changes they must have at least one open note and explicitly send the request. The status changes to `changes_requested`; the author is notified by email on a best-effort basis.
4. The author edits the form and marks notes resolved. All notes must be resolved before resubmission. Resubmission replaces the reviewer assignments and clears previous signatures because content may have changed.
5. A reviewer with a signing role and stored image places and applies their signature. Open notes block signing. The server stores a copy of the signature image, signing time and optional page/position. Once every assigned reviewer has signed, the status becomes `signed` and the author is notified.
6. Additional reviewers can be added after submission or signing. Existing signatures remain; adding a reviewer to a signed record moves it back to `submitted` until all have signed.
7. Users can download the rendered PDF. It is generated from current form data and approvals; the application does not store an immutable final PDF or use a cryptographic digital signature. Signatures are mapped into the PDF by role; multiple reviewers using the same role require business verification of the resulting output.

### 3.4 Tracking and Excel

1. Signed app-created QNs appear in the shared QN tracking table, grouped by year. Historical and manually created QN rows without form content also appear there, but cannot open an app-generated form/PDF.
2. For app-created QNs, the tracking view initially derives the QN tracking number and article number; most other tracking cells are entered manually. A manual tracking-cell override is stored separately and takes precedence over the underlying value; resetting it restores the underlying value. Tracking status is separate from the form's review workflow status.
3. Sonderfreigaben tracking is a separate shared table. Its records are entered in the table or imported; there is no linked notification form or PDF.
4. Signed-in users can filter, edit, add rows, change custom columns and export the filtered year to `.xlsx`. Custom columns support text, date or list values. Tracking columns and entries are shared, not private per user.
5. On API startup, the app scans configured folders for `.xlsx` files, imports the first worksheet and skips existing numbers and empty reserved rows. It logs counts and errors. Existing records are **not** updated from changes to the Excel files, so import is not a two-way synchronization. Check logs for row-level errors and reconcile results before using imported data.

## 4. Data and access model

### Data locations

| Data | Current location |
| --- | --- |
| Accounts, password hashes, sessions and reset-token hashes | SQLite |
| Form JSON, including image data; tracking numbers and indexed summary fields | SQLite `notifications` |
| Reviewers, comments, signing timestamps, signature images and placement | SQLite `approvals`, `comments` and user profile |
| QN tracking overrides/custom columns; SFR records and custom values | SQLite tracking and SFR tables |
| Unsaved new-form text and selected UI language | Browser local storage; form recovery excludes images |
| Generated PDFs and Excel exports | User's browser/download location; no automatic server-side archive |
| Historical source workbooks | Configured import folders on the API host |

SQLite uses write-ahead logging (WAL). The database may have `-wal` and `-shm` sidecar files while running. The application creates tables and applies schema changes on startup; there is no separate versioned migration framework or automatic migration rollback. The SQLite database, exports, source spreadsheets, signatures and logs may contain business or personal information and require an appropriate classification and access policy.

### Actual authorization boundaries

| Action | Current behavior |
| --- | --- |
| Register | Anyone able to reach registration can create an account |
| Draft | The author can access and change their draft |
| Non-draft form | Any signed-in account can open non-imported non-draft notifications read-only; authors and assigned reviewers have additional workflow actions |
| Submit/edit | The notification author controls editing and sending, subject to workflow state |
| Notes/signing | Assigned reviewers can add notes or sign subject to workflow state; the author resolves notes |
| Shared tracking | Any signed-in account can read, modify and export both tables, including custom columns; SFR rows and imported QN rows can be deleted |
| Account and records | Author can delete their own notification even after signing; reviewer deletion from their list hides it for that reviewer. Self-service account deletion removes authored records |

The reviewer directory endpoint is registered outside the authenticated notification/tracking route guards, so reviewer names, email addresses and signing roles can currently be retrieved without login by anyone who can reach the API. Profile endpoints also lack an explicit authentication guard and must not be relied on as a complete access boundary. Restrict network exposure and fix and test these controls before production.

There is no full immutable audit trail, approval administration, dedicated administrator role, data-loss prevention or record-retention enforcement. QN tracking overrides retain the latest editor and timestamp for certain fields, not complete change history. A signature image is not a certificate-based or tamper-evident signature. Review legal and quality requirements before using it as evidence of formal approval.

## 5. Configuration

The npm server scripts load an optional `.env` file and Node's system CA support. Do not commit `.env`, secrets, database files or backups. Use a protected service environment or approved secret store in production.

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Express listening port | `3001` |
| `QN_DATA_DIR` | Directory containing `notifications.db` | `data` under repository root |
| `QN_OVERVIEW_DIR` | QN `.xlsx` import directory | `docs/Uebersichten` |
| `QN_SONDERFREIGABEN_DIR` | SFR `.xlsx` import directory | `docs/Sonderfreigaben` |
| `NODE_ENV` | Set to `production` for a Secure session cookie | Not set by server script |
| `APP_URL` | External application URL used in email links | `http://localhost:5173` |
| `RESEND_API_KEY` | Resend API credential | Unset: mail is logged instead of sent |
| `MAIL_FROM` | Sender address accepted by Resend | Resend onboarding address; configure an approved verified sender |
| `QN_API` | Vite development proxy target | `http://localhost:3001` |

The API's JSON request limit is 25 MB, including encoded images. Reverse proxy limits must be compatible. Use TLS and `NODE_ENV=production` together; a Secure cookie will not work over plain HTTP. Direct `node` commands do not automatically load `.env` unless the corresponding Node flag is supplied; set `QN_DATA_DIR` explicitly for administrative scripts so they do not accidentally operate on the default database.

## 6. Proposed deployment and access

The following is a **proposal**, not infrastructure already supplied by this repository.

1. Assign an application owner, quality process owner, IT service owner and data/privacy owner. Confirm the deployment environment, classification, user population, data residency and email-provider approval.
2. Implement and test the access and retention gaps in section 8. Restrict the application to authorized users and trusted corporate networks; network restriction alone is not a substitute for application authorization.
3. Provision a managed internal host with supported Node, persistent local storage, a dedicated least-privilege service account, restricted file permissions, OS patching and time synchronization. Run one API instance against the SQLite database; do not use separate container-local databases or assume multi-instance operation is supported.
4. Install the locked dependencies on a build system with `npm ci`; run `npm run build`. Deploy the resulting `dist` assets and the API code/dependencies as a versioned release. Keep configuration, data and backups outside the release directory. No deployment automation is currently provided.
5. Configure an internal TLS reverse proxy to serve `dist`, forward `/api` to the API and restrict direct access to the API port. The frontend calls `/api` at the origin root; a subpath-only deployment requires additional design and testing. Configure service startup/restart under an appropriate OS service manager, not a developer terminal.
6. Set `NODE_ENV=production`, `APP_URL` to the externally accessible HTTPS origin, a persistent `QN_DATA_DIR`, import folders and approved email settings. Restrict write access to the database and import folders and avoid using live historical spreadsheets as writable shared storage.
7. Before first production start, back up any existing database, stage and reconcile the historical files, then start the API and inspect import output. Automatic imports run on every start; pointing to old folders can re-import rows that were deleted from the database.
8. Perform acceptance checks using authorized test accounts and non-sensitive test data: registration/access policy, login/logout/reset, save/reopen, review/change request/resubmit, signatures, PDF output, both tracking tables, Excel import/export and email delivery. Confirm backups and a restore test before business use.

## 7. Operations runbook

### Local development

From the repository root, with a compatible Node and npm installed:

```powershell
npm ci
npm run dev:full
```

Open `http://localhost:5173`. The server uses the configured database and automatically imports from the configured folders: use a separate `QN_DATA_DIR` and separate test import folders when testing, never a shared production database. Stop both development processes with Ctrl+C. `npm run dev` alone starts only Vite; it needs a separate API process for application data.

Other useful commands:

```powershell
npm run build
npm run test:pdf
node --env-file-if-exists=.env scripts\import-tracking.js
node --env-file-if-exists=.env scripts\import-tracking.js --sf
node --env-file-if-exists=.env tools\users.mjs list
```

The import command can also take a file or folder and, for a file, an optional sheet name. It writes to the configured database. The user CLI supports password reset and deletion, but the password-reset command takes a password as a command-line argument, which may be exposed in shell history or process listings. Avoid it for production secrets until a safer administrative procedure exists. CLI `delete` is not the same code path as self-service account deletion; assess its effects on linked workflow records before use.

### Routine operation

| Frequency | Proposed responsibility |
| --- | --- |
| Continuous | Monitor endpoint availability, service restarts, disk space, database errors, import errors and mail-provider failures; route alerts to the service owner |
| Daily | Verify successful database backup and review failed mail/import logs; avoid exposing reset links or personal data in broadly accessible logs |
| Regularly, as agreed | Review user access, OS/Node/dependency updates, certificate expiry, backup retention and restore-test results |
| Each release | Review changes, back up, test in staging with a restored/sanitized copy where permitted, deploy, run smoke checks, record version and rollback decision |

There is no dedicated health endpoint, metrics system, alerting, mail queue, retry mechanism or delivery-status UI in the code. `/api/auth/me` returns 401 without a session and must not be interpreted as a failing API merely because it is unauthenticated. Mail sending is asynchronous and best effort: a successful workflow response does not prove that the recipient received an email. Until reliable delivery is implemented, users need an agreed manual way to check their review queue and contact reviewers.

### Backup and restore

1. Set a business-approved recovery point objective, recovery time objective, backup schedule, retention and access controls. SQLite contains signatures and account/session data as well as business records; encrypt and protect backups accordingly.
2. Use a SQLite-aware online backup or a coordinated backup after cleanly stopping all writers. **Do not copy only `notifications.db` while the application is running:** committed changes may still reside in the WAL. Never delete or replace WAL/SHM files of a live database.
3. Back up release version, required configuration, secret-recovery procedure and relevant source workbooks separately. A database backup does not automatically archive downloaded PDFs or spreadsheets. If an immutable final PDF is required, define and implement its archiving and backup separately.
4. Periodically restore to an isolated host and verify database integrity, application startup and representative users, notifications, approvals and tracking data. Record the outcome and recovery time.
5. For a real recovery, stop the API and all other database writers, preserve the current database and its sidecars for investigation, restore a **consistent** backup into the configured data directory, and start a compatible release. Check startup migrations and imports, log in, inspect representative records and confirm business acceptance. Reverting application code alone may not reverse schema/data changes; plan database rollback and potential loss of post-backup changes explicitly.

### Incident and change handling

- **Cannot sign in:** check service and proxy availability, cookie/TLS configuration, account status and login throttling. Verify `APP_URL` and mail delivery for resets. Do not share reset tokens or signature images in support tickets.
- **Save or image failure:** check UI save status, API errors, payload/proxy limits and disk space. Browser recovery excludes images and is not a substitute for a confirmed server save.
- **Missing review email:** inspect provider and server logs; confirm the assigned reviewer and have them check the review list. Do not assume the workflow failed merely because mail did.
- **Missing tracking row:** check the review status, year and filters. App-created QNs show in tracking only after all reviewers sign. Imported rows have no form/PDF.
- **Import discrepancies:** inspect startup or manual import output and workbook headers/first sheet. Correct source data in a test environment and reconcile; a repeated import skips existing numbers rather than updating them.
- **Data loss or unauthorized access:** preserve evidence, restrict access through the approved incident process, notify the responsible owners and restore only under the agreed recovery plan.

## 8. Decisions and work required before production

1. **Identity and authorization:** decide SSO versus managed local accounts, disable or restrict open registration, protect all relevant endpoints, apply least-privilege roles to tracking and reviewer data, and test direct API access.
2. **Data preservation:** decide whether deletion of authored/signed records and entire accounts is acceptable. Implement retention, archival, recovery and audit controls consistent with quality and legal requirements.
3. **Approval validity:** agree whether image-based signatures suffice, prevent or handle conflicting same-role signatures, and decide whether an immutable, tamper-evident signed PDF and approval history are required.
4. **Validation and quality process:** define mandatory fields, number assignment and the relationship between the form number and tracking number; enforce the agreed rules on the server.
5. **Mail and privacy:** approve the external email provider, sender, content and data transfer; implement observable reliable delivery/retry and a support process. Ensure password-reset links are not exposed through production logs.
6. **Infrastructure and recovery:** choose hosting and ownership, network/TLS configuration, monitoring, log retention, backup/restore, RPO/RTO, change management and disaster recovery. Validate SQLite capacity and the single-instance assumption against expected load.
7. **Verification:** establish automated tests for authentication/authorization, workflow transitions, imports, deletion/retention, PDF output and backup restoration. The repository currently supplies a PDF rendering command, not a comprehensive automated application test suite.

## 9. Code map

| Concern | Source |
| --- | --- |
| Dependencies and commands | [package.json](../package.json), [vite.config.js](../vite.config.js) |
| Frontend routes and API client | [App.jsx](../src/App.jsx), [api.js](../src/api.js) |
| Form, review and preview | [FormPage.jsx](../src/components/FormPage.jsx), [PdfPreview.jsx](../src/components/PdfPreview.jsx) |
| PDF template and form data | [QualityNotificationPdf.jsx](../src/pdf/QualityNotificationPdf.jsx), [data.js](../src/pdf/data.js) |
| API and workflow | [index.js](../server/index.js), [auth.js](../server/auth.js), [mail.js](../server/mail.js) |
| SQLite schema and persistence | [db.js](../server/db.js) |
| Tracking and Excel import | [tracking.js](../server/tracking.js), [sonderfreigaben.js](../server/sonderfreigaben.js), [tracking-import.js](../server/tracking-import.js) |
| Administration and import commands | [users.mjs](../tools/users.mjs), [import-tracking.js](../scripts/import-tracking.js) |
