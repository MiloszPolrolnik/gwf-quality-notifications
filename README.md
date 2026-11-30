# GWF Quality Notifications

An internal application for creating, reviewing, signing, and tracking GWF Quality Notifications and Sonderfreigaben.

## Overview

Users can create a Quality Notification, save it as a draft, generate a PDF, and submit it to selected reviewers. Reviewers can add comments, request changes, and sign the form. The application also provides yearly tracking tables that can be imported from and exported to Excel.

The user interface is available in English and German. The generated PDF follows the original form layout.

## Technology

- **Frontend:** React and Vite
- **Backend:** Node.js and Express
- **Database:** SQLite, stored in a local database file
- **PDF generation:** `@react-pdf/renderer`
- **Excel import and export:** ExcelJS

The frontend communicates with the backend through a JSON API. The backend stores application data in SQLite. No separate database server is required.

## Main features

- User registration, login, logout, and password reset
- User profiles with a role and stored signature
- Quality Notification forms with draft autosave
- PDF preview and download
- Review workflow with selected reviewers
- Reviewer comments linked to form sections
- Change requests and comment resolution
- Signatures placed on the PDF
- Lists for drafts, requested changes, review tasks, and history
- Yearly Quality Tracking and Sonderfreigaben tables
- Search, filters, editable cells, and custom tracking columns
- Excel import when the server starts, and Excel export from the tracking tables
- Email notifications through Resend when email settings are configured

A notification generally follows this workflow:

```text
Draft -> Completed -> Submitted for review -> Signed
                                      |
                                      -> Changes requested
```

## Data and imports

By default, the SQLite database is created at:

```text
data/notifications.db
```

On startup, the server imports `.xlsx` files from:

- `docs/Uebersichten` for Quality Notification tracking
- `docs/Sonderfreigaben` for Sonderfreigaben tracking

Existing notification numbers are skipped, so importing the same files again does not create duplicate records.

## Getting started

Install dependencies:

```bash
npm install
```

Start the frontend and API server together:

```bash
npm run dev:full
```

The Vite development server is available at `http://localhost:5173`. The API server uses port `3001` by default.

To start only the frontend:

```bash
npm run dev
```

To build the frontend for production:

```bash
npm run build
```

To render the empty PDF scenario for verification:

```bash
npm run test:pdf
```

## Configuration

Configuration is read from environment variables. A `.env` file can be used when running the server.

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | API server port | `3001` |
| `QN_DATA_DIR` | Directory for the SQLite database | `data` |
| `QN_OVERVIEW_DIR` | Directory containing Quality Notification Excel overviews | `docs/Uebersichten` |
| `QN_SONDERFREIGABEN_DIR` | Directory containing Sonderfreigaben Excel overviews | `docs/Sonderfreigaben` |
| `APP_URL` | Public application URL used in email links | `http://localhost:5173` |
| `RESEND_API_KEY` | Resend API key for sending email | Not set |
| `MAIL_FROM` | Sender address for email notifications | Resend's onboarding address |

If `RESEND_API_KEY` is not set, email messages are written to the server log instead of being sent. Do not commit API keys or other secrets to the repository.

## Project structure

- `src/` - React application, user interface, API client, and PDF components
- `src/components/` - Forms, lists, tracking tables, and other interface components
- `src/pdf/` - PDF layout, form sections, and PDF data helpers
- `server/` - Express API, authentication, database access, email, and tracking imports
- `scripts/` - Utility scripts
- `tools/` - PDF rendering and verification tools
- `docs/` - Source forms, Excel overviews, and sample documents
- `public/` - Static assets, logo, and fonts

## TODO

- Deploy the application to a production server.
- Integrate the GWF API for sending email notifications.
- Integrate an API to save completed Quality Notifications to GWF SharePoint.
