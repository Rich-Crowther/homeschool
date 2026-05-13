# Homeschool Hub — Product Brief
*Derived from discovery session — May 2026*
*Feed this file to Claude Code at the start of every build session.*

---

## The Product

A **mobile-first standards mapping tool** for a homeschool family. The core loop is simple: student captures a photo of completed work, AI maps it to Florida B.E.S.T. standards, parent reviews and approves, and the system builds a portfolio and compliance record over the school year.

This is **not** a lesson management system, a gradebook, or a curriculum planner. Those problems are solved by Trello and binders. This solves the capture → evidence → compliance gap.

---

## The Problem

Homeschool work happens on paper, outdoors, in the kitchen, at swim practice. None of it is captured today. Florida law requires a portfolio of work samples and a body of evidence for the annual evaluation. This tool creates that evidence automatically, mapped to real standards, with near-zero friction for the student.

---

## Users

| Role | Device | Primary Actions |
|---|---|---|
| **Student (Becky, ~11yo)** | Phone (no mobile data) | Capture work, add notes, sync when on wifi |
| **Parent — Richard** | Phone + Web | Review queue, tag override, reports, evaluator demo |
| **Co-teacher — Wife** | Phone + Web | Review queue, weekly summaries |
| **Evaluator** | Web (demo only) | View portfolio, standards coverage — no login needed for demo |

All family accounts share a `family_id`. Schema stays multi-tenant for future packaging.

---

## Platform

- **PWA** (Progressive Web App) — React + Vite + Service Worker
- Works fully offline on phone; syncs when wifi is available
- Responsive web view for dashboards and reports (desktop/tablet)
- **Self-hosted** via Docker Compose on DigitalOcean (primary)
- Cloud hosting is a future option — abstract storage from day one via `mediaService.js`

---

## The Core Flow

```
1. CAPTURE
   Becky opens app → taps camera icon → takes photo
   Optional: adds a short text note for context
   Client-side quality check runs immediately (blur, min resolution, file size)
   If check fails → prompt to retake (friendly message, not an error)

2. QUEUE (offline-aware)
   Entry saved locally (IndexedDB) with status: pending_sync
   If wifi available → "Sync now" button appears + push notification
   On sync → entry uploads to server with status: pending_review
   No Claude API call yet.

3. PARENT REVIEW
   Richard or wife sees pending_review entries in review queue
   They see the photo + student note
   Options: Approve (triggers AI processing) | Reject (returns to student with note)
   This is the primary cost control gate.

4. AI TAGGING (Claude Vision — triggered on Approve)
   Single API call per entry.
   Prompt asks Claude to return:
     - subject_label: (e.g. "Mathematics", "Science", "Language Arts")
     - best_code: Florida B.E.S.T. standard code (e.g. "MA.6.NSO.2")
     - best_description: plain-English name of that standard
     - work_description: 1–2 sentences describing what this work demonstrates
     - reasoning: populated only when no direct B.E.S.T. match — explains the mapping logic
   Always attempt a B.E.S.T. mapping. Force one if needed; populate reasoning field.
   Use Claude Haiku for cost efficiency. Sonnet reserved for future audio/video.
   Store raw response + parsed fields. Never reprocess unless explicitly requested.

5. PARENT TAG REVIEW
   Parent sees AI output. Can accept as-is or override any field.
   Override UI: dropdown choice lists for subject + B.E.S.T. codes + free text "Other"
   Option to create a new custom tag (for non-standard topics like "AI Literacy", "Financial Literacy")
   Custom tags stored in a `custom_tags` table, reusable across entries.
   Entry status → published.

6. STUDENT VIEW
   Becky can see her own published entries, tags, and standards mapped.
   No review/approval actions — view only.
   Transparency is intentional. She should understand what she's demonstrating.
```

---

## Data Model (Revised)

```sql
-- Keep from existing build
users              (id, family_id, name, email, role, password_hash)
families           (id, name)

-- Drop from existing build
subjects, units, lessons, assignments, submissions  ← REMOVE

-- New tables
entries (
  id, family_id, student_id,
  photo_path,           -- local file path, abstracted via mediaService
  student_note,         -- optional text from student at capture time
  status,               -- pending_sync | pending_review | processing | published | rejected
  captured_at,          -- device timestamp (important for offline entries)
  synced_at,
  reviewed_by,          -- parent user_id
  reviewed_at,
  created_at
)

entry_tags (
  id, entry_id,
  subject_label,        -- AI or parent-assigned
  best_code,            -- FL B.E.S.T. standard code
  best_description,     -- plain-English standard name
  work_description,     -- what this work demonstrates
  reasoning,            -- populated when mapping is a stretch
  source,               -- 'ai' | 'parent_override'
  custom_tag_id         -- FK to custom_tags if applicable
)

custom_tags (
  id, family_id,
  label,                -- e.g. "AI Literacy", "Financial Literacy", "Horsemanship"
  category              -- subject area grouping
)

weekly_summaries (
  id, family_id,
  week_start,
  generated_at,
  content_json          -- AI-generated summary payload
)
```

---

## API Cost Controls

1. **Client-side quality gate** — blur detection (Laplacian variance), minimum resolution (800×600), maximum file size check before upload. Bad photos never leave the phone.
2. **Parent review gate** — Claude API is only called *after* a parent approves the entry. No auto-processing.
3. **Process once, store always** — raw Claude response stored in DB. Never re-call the API for the same entry unless parent explicitly requests a re-tag.
4. **Model selection** — Haiku for all MVP tagging. Add a config flag `AI_MODEL` in `.env` so it's easy to upgrade per-entry type later.
5. **No speculative calls** — no background jobs that process entries without a parent trigger.

---

## Reporting (MVP)

### Weekly Summary
- Audience: Richard, wife, Becky
- Trigger: manual ("Generate this week's summary") or scheduled (Friday)
- Content: entries logged this week, subjects covered, standards touched, one highlight per subject
- Format: readable digest (not a formal document), stored in `weekly_summaries`

### Portfolio Export (Year-End / Evaluator)
- Generates a PDF-ready report per FL homeschool guidelines (§1002.41)
- Organized by subject, with beginning/middle/end-of-year samples flagged
- "Best of quarter" auto-selection: highest-confidence entry per subject per quarter
- Parent can override selections before export
- Includes: student name, school year dates, standards coverage summary, work samples with descriptions

---

## What to Salvage from Existing Build

| Component | Decision | Notes |
|---|---|---|
| Docker Compose | ✅ Keep | Works fine, keep 4-service structure |
| Auth (JWT, roles, family_id) | ✅ Keep | Solid, family_id multi-tenancy preserved |
| Express scaffold | ✅ Keep | Routes, middleware patterns are good |
| Migration runner | ✅ Keep | Useful, keep the pattern |
| React + Vite frontend | ✅ Keep | Rebuild pages, keep the scaffold |
| subjects / units / lessons tables | ❌ Remove | Replaced by entries + tags model |
| assignments / submissions tables | ❌ Remove | Replaced by capture flow |
| Curriculum CRUD pages | ❌ Remove | Not needed |
| Assignment pages | ❌ Remove | Not needed |

---

## MVP Scope — Must Have for June Dry Run

- [ ] PWA setup with service worker (offline support)
- [ ] IndexedDB local queue for offline entries
- [ ] Capture flow: camera → optional note → client-side quality check → queue
- [ ] Wifi detection + "Sync now" button + notification
- [ ] Upload to server → `pending_review` status
- [ ] Parent review queue (Approve / Reject with note)
- [ ] Claude Haiku tagging pipeline (triggered on Approve)
- [ ] Tag display + parent override UI (dropdowns + free text + create custom tag)
- [ ] Student view of published entries
- [ ] Weekly summary generation
- [ ] Basic portfolio export (PDF or printable HTML)
- [ ] Three user roles: student, parent, co-teacher

---

## Post-MVP Backlog (Do Not Build Now)

- Video upload and processing
- In-app audio narration capture and transcription
- Logging non-photo work types (books read, YouTube watched, journal entries)
- Other standards systems (Common Core, NGSS, etc.)
- Executive KPI dashboard with drill-down analytics
- Standards coverage gap alerts ("you haven't touched Science in 3 weeks")
- Quiz / assessment features
- App Store packaging (iOS / Android)
- Public launch / multi-family SaaS

---

## Build Order (Recommended Sprints)

```
Sprint 1 — Teardown + PWA Foundation
  Remove old curriculum/assignment tables and pages
  Add PWA manifest + service worker
  Set up IndexedDB wrapper for offline queue

Sprint 2 — Capture Flow
  Camera UI → note → client-side quality check → local queue
  Wifi detection → sync trigger → upload to server
  entries table migration

Sprint 3 — Review Queue
  Parent review UI (pending entries list, approve/reject)
  Reject flow (notify student with note)

Sprint 4 — AI Pipeline
  Claude Haiku integration
  Tagging prompt (subject + B.E.S.T. code + description + reasoning)
  entry_tags table + store raw response
  Tag display on entry

Sprint 5 — Tag Override + Custom Tags
  Override UI (dropdowns, free text, create new)
  custom_tags table
  Student view of published entries

Sprint 6 — Reporting
  Weekly summary generation
  Portfolio export (printable / PDF)
  "Best of quarter" auto-selection logic

Sprint 7 — Polish + Dry Run Prep
  Notification system (wifi sync reminder)
  Co-teacher role UI
  End-to-end test with real school day simulation
```

---

## Environment Variables (additions to .env)

```
AI_MODEL=claude-haiku-4-5-20251001
AI_MAX_TOKENS=500
QUALITY_MIN_WIDTH=800
QUALITY_MIN_HEIGHT=600
QUALITY_MAX_FILE_MB=10
```

---

## How to Use This File with Claude Code

Start every build session with:
```
Read APP-PRODUCT-BRIEF.md before touching any code.
We are building the Homeschool Hub app per this brief.
Current sprint: [X]. Today's task: [specific task].
Do not build anything in the Post-MVP Backlog.
```

---

*Discovery session conducted May 2026. Revisit this brief before starting Post-MVP work.*
