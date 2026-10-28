# VisionCare Cloud — foundation v1

A **real Next.js/TypeScript project scaffold** for a multilingual, multi-clinic ophthalmology SaaS. It is **not a production EMR**.

## Run locally

1. Install Node.js 20.9+ and npm.
2. `npm install`
3. `npm run dev`
4. Open `http://localhost:3000` (redirects to `/ar/dashboard`).
5. Switch languages using the header: Arabic / Sorani Kurdish / English.

## Deploy

Deploy as a Next.js application on a host with supported Node.js runtime, e.g. Vercel. This is **not** a static Cloudflare Workers ZIP. Cloudflare Workers deployment requires a compatible Next.js adapter (such as OpenNext) and additional configuration. Never upload `.env` secrets to the client.

## Database

`supabase/migrations/001_foundation.sql` defines clinics, memberships, patients, encounters, eye exams, appointments and audit events. It includes a first pass at tenant isolation with Supabase RLS. Run the migration only in a **new development Supabase project** after review. It is **not connected** to the UI. Never use real patient data for this demo.

## Current implemented scope

- Working Next.js App Router navigation across four pages
- Three complete sets of UI labels in `locales/*.json`
- RTL Arabic/Sorani and LTR English
- Responsive dashboard with clearly marked fictitious metrics and sample patient rows
- PostgreSQL schema with clinic-scoped foreign keys, membership helper, RLS policies

## Not yet implemented / not safe for clinical use

- Authentication and session management, user invitations, clinic onboarding
- Role-specific permissions, audit-event capture and immutable audit retention
- Real CRUD, patient search, appointment workflow, clinical charts and imaging uploads
- Secure file storage, encryption/key management, backups and restore drills
- Regulatory/legal review, consent, retention policy, security testing, production monitoring
- Localization of user-entered clinical content

## Next implementation milestone

Build Supabase Auth with server-side session handling, clinic provisioning through trusted server code, tested per-role RLS, patient registration and phone search. Add integration tests proving Clinic A cannot read or mutate Clinic B data, and that unauthorized staff cannot see clinical information. Do not deploy to handle real patient records until security and compliance reviews are complete.
