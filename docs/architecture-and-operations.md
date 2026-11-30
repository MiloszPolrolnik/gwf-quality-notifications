## Architecture overview: GWF Quality Notifications


**In brief:** This is an internal application for creating and approving Quality Notification forms, and maintaining yearly records of notifications.


**Technology**


- **JavaScript:** React builds the browser interface. Node.js and Express handle the application logic and data.
- **SQLite:** The database is stored in a file used by the application. It does not need a separate database server.
- **Vite:** Runs and builds the application.
- **PDF and Excel:** The application generates PDF forms and Excel reports.


```text
User
  ↓
Browser application (React)
  ↓ API requests
Server (Node.js + Express)
  ├── SQLite database
  ├── Email notifications (Resend, when configured)
  └── Excel import and export
```


**What users can do**


1. **Create a notification:** Fill out a form, save a draft, preview it, or download it as a PDF.
2. **Submit it for review:** Selected reviewers can add comments, request changes, and sign the form. The author receives email notifications when email delivery is configured.
3. **Manage notifications:** View drafts, notifications that need changes, history, and items awaiting review.
4. **Manage tracking records:** Quality Tracking and Sonderfreigaben provide yearly records that users can filter, edit, and export to Excel. Existing Excel files are imported when the server starts.


The interface is available in **English and German**. The PDF keeps the layout of the original form.
