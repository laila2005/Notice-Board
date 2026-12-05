# Course Notice Board — Application (`app/`)

**Owner:** Member 2 (Application Developer) — *Priority Blocker in Week 9*  
**Stack:** Node.js + Express + PostgreSQL (`pg`)

## Agreed App Contract (Used by All 4 Deployment Ways)

1. **Port:** Listen on `process.env.PORT || 3000`.
2. **Environment Variables:**
   - `DB_HOST`
   - `DB_PORT` (default `5432`)
   - `DB_USER`
   - `DB_PASSWORD`
   - `DB_NAME` (default `noticeboard`)
3. **Database Table Auto-Init (on startup):**
   ```sql
   CREATE TABLE IF NOT EXISTS announcements (
     id SERIAL PRIMARY KEY,
     title TEXT NOT NULL,
     course TEXT NOT NULL,
     message TEXT NOT NULL,
     created_at TIMESTAMP DEFAULT NOW()
   );
   ```
4. **Endpoints (Keep Minimal — Extra Features Carry 0 Marks):**
   - `GET /` — Render the notice board listing announcements newest first (`ORDER BY created_at DESC`) + form to post a new announcement.
   - `POST /announcements` — Insert a new announcement (`title`, `course`, `message`) and redirect to `/`.
   - `GET /health` — Return HTTP `200 OK` (useful for verifying container/Pod readiness).

## Planned Files
- `package.json`
- `server.js`
- `public/` or `views/` (minimal HTML/CSS)
