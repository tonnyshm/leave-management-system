# Leave Management System

A microservices leave-management platform for HR teams: staff sign in with Google, apply for
leave with attachments, and managers and admins approve or reject requests, with balances that
accrue automatically every month.

Built with **Spring Boot 3 (Java 17)**, **Vue 3 + Tailwind CSS**, **MySQL** and **Docker Compose**.

## Features

- **Google sign-in (OAuth 2.0).** The first user to sign in becomes the admin; admins can
  promote other users to manager or admin.
- **Leave requests with attachments.** Staff apply for leave and upload supporting documents,
  which are stored on Cloudinary.
- **Approval workflow.** Managers and admins approve or reject requests with a comment; staff
  get email notifications.
- **Automatic balances.** A scheduled job adds 1.66 days of PTO on the 1st of every month. On
  1 January, balances above the carry-over cap (5 days by default) are reduced to the cap.
  Both values can be changed through leave policies.
- **Configurable leave types and policies** (e.g. PTO, sick, compassionate, maternity).
- **Team visibility.** Dashboards and a team calendar show who is on leave.
- **Rwandan public holidays** shown in the app.
- **Reports.** Admins can view leave reports and export them to CSV.

## Architecture

```mermaid
graph LR
    UI[Vue 3 frontend<br/>Nginx :5173] -->|REST + Google ID token| AUTH[auth-service<br/>Spring Boot :8081]
    UI -->|REST + Google ID token| LEAVE[leave-service<br/>Spring Boot :8082]
    LEAVE -->|user roles| AUTH
    AUTH --> ADB[(MySQL<br/>africa_hr_auth)]
    LEAVE --> LDB[(MySQL<br/>africa_hr_leave)]
    LEAVE --> CLD[Cloudinary<br/>attachments]
    LEAVE --> SMTP[Gmail SMTP<br/>notifications]
```

| Component | Responsibility |
|---|---|
| `auth-service` | Google OAuth login, users and roles (staff, manager, admin) |
| `leave-service` | Leave requests, approvals, balances and accrual, policies, holidays, reports |
| `leave-management-frontend` | Vue 3 single-page app served by Nginx |

Each service owns its own MySQL database. Both services validate Google-issued JWTs as OAuth 2.0
resource servers, and `leave-service` calls `auth-service` to look up user roles.

## Quick start

Requirements: [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

```bash
git clone https://github.com/tonnyshm/leave-management-system.git
cd leave-management-system

# 1. Backend configuration
cp .env.example .env
# edit .env: database passwords, Google OAuth client, Gmail app password, Cloudinary keys

# 2. Frontend configuration (Vite reads it at build time)
cp leave-management-frontend/.env.example leave-management-frontend/.env

# 3. Build and start everything
docker compose up --build
```

Then open http://localhost:5173.

### First run

1. Sign in with a first Google account. It becomes the **admin**.
2. As admin, open the Admin Panel and **create leave types** (e.g. PTO, Sick Leave). Staff
   can't apply until at least one exists.
3. Sign in with a second Google account (a **staff** user) and, as admin, **assign it a PTO
   balance**.
4. As staff, apply for leave with an attachment. Then, as admin, approve or reject it and check
   the CSV report.

### Configuration

All secrets are read from environment variables. Nothing sensitive is committed.

| Variable | Used by | Purpose |
|---|---|---|
| `AUTH_DB_PASSWORD`, `LEAVE_DB_PASSWORD` | MySQL, both services | Database root passwords |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | auth-service | Google OAuth client ([create one](https://console.cloud.google.com/apis/credentials)); add `http://localhost:5173` as an authorised JavaScript origin |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | leave-service | Gmail address and [app password](https://myaccount.google.com/apppasswords) for notifications |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | leave-service | Attachment storage |
| `FRONTEND_URL` | both services | Allowed origin for CORS and redirects (default `http://localhost:5173`) |
| `VITE_AUTH_API_BASE_URL`, `VITE_LEAVE_API_BASE_URL`, `VITE_GOOGLE_CLIENT_ID` | frontend | API locations and Google client ID |

## API overview

| Service | Base path | Examples |
|---|---|---|
| auth-service | `/api/users` | `GET /me`, `GET /{email}/role` |
| auth-service | `/api/admin/manage` | `PUT /promote`, `GET /list_users` |
| leave-service | `/api/leaves` | `POST /apply` (multipart), `GET /my-history`, `GET /team-on-leave` |
| leave-service | `/api/leaves/admin` | `POST /{leaveId}/approve`, `POST /{leaveId}/reject`, `GET /reports/export` |
| leave-service | `/api/balance` | Leave balances and adjustments |
| leave-service | `/api/leaves/types`, `/api/public-holidays` | Leave types, Rwandan holidays |

## Project structure

```
.
├── auth-service/                # Spring Boot: authentication and user roles
├── leave-service/               # Spring Boot: leave workflow, balances, reports
├── leave-management-frontend/   # Vue 3 + Tailwind CSS, served by Nginx
├── docker-compose.yml           # Two MySQL databases, both services and the frontend
└── .env.example                 # Template for the backend secrets
```

## Notes

- The schema is created by Hibernate with `ddl-auto=create-drop`, so data is reset whenever a
  service restarts. Switch to `update` or migrations for anything beyond local development.
- Public holidays are read from timeanddate.com, so that site must be reachable.
- Large attachment uploads can be slow, depending on network speed.
