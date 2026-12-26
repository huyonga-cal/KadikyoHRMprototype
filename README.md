# KADKYO Prototype

A static, front-end demonstration prototype based on the KADKYO Prototype Development Guide (Categories 01–03).

## Run offline
1. Extract the ZIP (if using the ZIP).
2. Open `index.html` in Chrome, Edge or Firefox.
3. No installation, server or internet connection is required.

## Deploy to Vercel (static)
1. Sign in to Vercel.
2. Choose **Add New → Project**.
3. Import this folder from a Git repository, or use Vercel's static deployment flow to upload the project.
4. Framework preset: **Other**. Build command: leave blank. Output directory: `.`.
5. Deploy. The entry point is `index.html`.

For GitHub: create a repository, upload `index.html` and this README, then import the repository into Vercel.

## Demo navigation
- Dashboard: portfolio view across client organisations and the three service categories.
- Category 01: client organisations, HR officer allocation, people, HR administration, onboarding, attendance and monthly reports.
- Category 02: candidate registration, vacancies, sourcing, screening/interviews, placement outcomes and replacement cases.
- Category 03: document control, template library, document generation, employee files, compliance and job descriptions.
- Governance: tasks/approvals, activity history and role model.

## Important prototype boundary
This is a client-side interactive prototype. Forms and state changes are simulated in the current browser session; they are not persisted to a database and do not create real accounts, upload files, send messages, or execute legally binding signatures. Authentication, server-side role enforcement, secure document storage, durable audit history, integrations and production security must be implemented and tested before real personal data is used.

All sample people and organisations are fictional. HR/recruitment/documentation policy values and coverage periods are illustrative assumptions requiring KADKYO validation. This is not a final legal, tax, payroll or statutory compliance specification.
