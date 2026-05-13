# Claude Sessions

> Paste exported Claude conversations here, newest at top, with a date header.
> This file gives Claude Code full context on all planning decisions made in chat.

---

## Session — 2026-05-09 — Sprints 1–4 build session (Claude Code)

**What was built:**

### Sprint 1 — Docker + Scaffold
- `docker-compose.yml` with 4 services: mariadb:11, backend (Node/nodemon), frontend (Vite), nginx:alpine
- `.env` and `.env.example` with all required vars
- Backend scaffolded: Express, dotenv, mysql2, cors, multer 2.x, jsonwebtoken, bcrypt 6.x (0 vulnerabilities)
- Frontend scaffolded via `npm create vite@latest` (React 19)
- `GET /api/health → { status: 'ok' }` confirmed working on port 3001 and through nginx on port 80
- All route/service/middleware stubs created for Sprints 2–8

### Sprint 2 — Auth
- `backend/src/db/migrate.js` — migration runner that auto-runs numbered .sql files on startup, tracks applied migrations in `schema_migrations` table, retries up to 5× if DB not ready
- `001_users.sql` — users table with family_id
- `POST /api/auth/register`, `POST /api/auth/login` (JWT, 7d), `GET /api/auth/me`
- `requireAuth`, `requireAdmin`, `requireStudent` middleware in `middleware/auth.js`
- Frontend: Login page, ProtectedRoute (redirects to /login; optional role param), Dashboard with sign-out
- Vite proxy configured: `/api` → `http://backend:3001` (works through nginx and standalone)
- **Lesson learned:** `docker compose up --build` reuses anonymous volumes. Must `docker compose down` first when package.json changes so new node_modules image layer is used.

### Sprint 3 — Curriculum CRUD
- `002_curriculum.sql` — subjects, units, lessons tables with `ON DELETE CASCADE` FKs
- `routes/subjects.js` — GET/POST/PATCH/DELETE, admin only, filtered by `family_id`
- `routes/units.js` — GET/POST/PATCH/DELETE, admin only, `family_id` enforced via subjects JOIN
- `routes/lessons.js` — admin CRUD + student read-only (active only); `?all=1` param returns all lessons with subject/unit context for dropdowns
- Frontend: Curriculum page (admin) — drill-down subjects → units → lessons with inline add/edit/delete, color dots per subject
- Frontend: Lessons page (student) — same drill-down structure, read-only, active lessons only
- Dashboard updated with role-aware nav cards

### Sprint 4 — Assignments
- `003_assignments.sql` — assignments + submissions tables. `submissions` has `notes TEXT` field added (not in original schema plan) to support student text at submission time.
- `GET /api/auth/students` — added to auth routes; admin only; returns students in same family (used for assignment creation dropdown)
- `routes/assignments.js` — GET (role-filtered), POST (admin), PATCH (admin), DELETE (admin). All family_id checks via JOIN through lesson→unit→subject.
- `routes/submissions.js` — GET (admin or student's own), POST (student only, one per assignment, status → submitted), PATCH (admin grades, status → graded)
- Frontend: Assignments page handles both roles in one file (AdminAssignments / StudentAssignments components). Admin: lesson dropdown grouped by subject, inline grading form. Student: submit form with notes textarea, grade/feedback display.
- Dashboard: Assignments nav card added

**Key patterns established:**
- `family_id` enforcement via JOIN chain — subjects (direct), units→subjects, lessons→units→subjects, assignments→lessons→units→subjects, submissions→assignments→...
- Ownership helper functions (`ownedUnit`, `ownedLesson`, `ownedAssignment`) used before every mutation
- All FKs use `ON DELETE CASCADE` — deleting a subject removes everything beneath it cleanly

**Test accounts (family_id=1):**
- Admin: richard@example.com / secret123
- Student: student@example.com / secret123

**Current state:** App fully functional through Sprint 4. Running at http://localhost (nginx) and http://localhost:3001 (backend direct). Next: Sprint 5 — Photo upload.

---

## Session — 2026-05-09 — Initial planning conversation

**Summary of key decisions made:**

- Student: 11yo, 6th grade, starting next year
- Goals: Florida B.E.S.T. standards compliance, early HS graduation, Associates degree, AGI-prepared learner
- Parent background: ServiceNow architect (15yr IT), Navy MTS E-6 (4yr)
- Prior tools used: Copilot, Gemini for planning; Trello for curriculum content

**Stack decisions:**
- Node.js + Express backend
- React (Vite) frontend
- MariaDB database
- Docker + Docker Compose for containerization
- Windows dev environment with WSL2
- DigitalOcean VPS for future hosting

**AI integration decisions:**
- Claude API (claude-sonnet-4-20250514) for photo analysis and standards tagging
- No AI built into the app UI for MVP
- KhanMigo placeholder: reserved route /api/tutor and ai_sessions table only
- Standards auto-tagging: pass lesson description to Claude, receive FL B.E.S.T. codes

**Role decisions:**
- Two roles: admin (parent) and student (child)
- Student view is transparent — she sees what standards she's meeting and why
- Transparency is an intentional pedagogical choice, not just a UI feature

**Product ambition:**
- Long-term: package for sale to other homeschool families
- family_id added to all core tables in Sprint 2 for multi-tenancy
- Docker Compose is the distribution mechanism for self-hosting

**Photo upload decisions:**
- Both student work photos (handwritten submissions) and parent reference photos
- Claude vision API analyzes photos, generates tags + summary + matched FL standards
- Local storage for MVP, Cloudflare R2 via abstracted mediaService.js later

**Build order confirmed:**
1. Docker + scaffold
2. Auth (JWT, two roles, family_id)
3. Curriculum CRUD (subjects → units → lessons)
4. Assignments + submissions
5. Photo upload
6. Claude AI pipeline
7. Dashboards (admin + student)
8. FL standards DB + auto-tagging

**Approach:**
- Claude Code as primary build tool (agentic, reads local files)
- context/ folder holds all AI session history
- ARCHITECTURE.md is the session anchor
- Trello export → seed data migration script
- Parent owns schema and security review; Claude Code executes

---

_Add new sessions above this line_
