# Business Requirements Document: TaskFlow

Version 1.0 | Status: approved for development

## 1. Problem

Small teams (3-15 people) track work in chats and spreadsheets. Tasks get lost, nobody sees
the current status, and there is no quick overview of what is overdue.

## 2. Vision

TaskFlow is a lightweight web task tracker. A user registers, creates tasks with a
status, priority and due date, and sees a simple report of progress.

## 3. Goals and success criteria

| Goal | Measure |
|---|---|
| Replace chat-based task tracking | A user can create and complete a task in under 30 seconds |
| Give a progress overview | Report shows counts by status and the number of overdue tasks |
| Be easy to run and deploy | One command starts the whole system locally |
| Be reliable | Health endpoints on every service; availability target 99% in demo |

## 4. Scope

In scope:
- Registration and login
- Personal task management (create, list, edit, delete, filter by status)
- Priority and due date
- Statistics and CSV export

Out of scope (version 1):
- Team sharing and assignment, comments, attachments
- Email notifications, mobile apps
- Third-party login (OAuth)

## 5. Stakeholders

| Stakeholder | Role | Interest |
|---|---|---|
| End user | Uses the web app | Fast, simple task tracking |
| Product owner | Defines priorities | Delivered value, clear scope |
| DevOps engineer | Deploys and operates | Reproducible builds, monitoring, security |
| QA engineer | Verifies quality | Testable requirements, stable environments |

## 6. Assumptions and constraints

- The system runs in containers on Linux.
- Data is stored in PostgreSQL.
- Authentication is stateless (JWT).
- The project is a portfolio demo: free-tier cloud resources, limited load (about 50 users).

## 7. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Secrets committed to the repository | High | `.env` ignored, gitleaks in pre-commit and CI |
| Vulnerable base images or dependencies | High | Trivy scan in CI, Dependabot |
| Data loss | Medium | Named volumes, backup runbook |
| Scope creep | Medium | Fixed scope above, new ideas go to the backlog |

## 8. Release plan

| Milestone | Content |
|---|---|
| Sprint 1 | Requirements, database, API |
| Sprint 2 | Reports, web client, containers |
| Sprint 3 | CI/CD, security scan, QA, documentation, v1.0.0 |
