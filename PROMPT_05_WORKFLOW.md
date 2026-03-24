# PROMPT 05 — WORKFLOW
# The Lucid Gallery · Build Order, MCP Setup & Deployment

> Feed this file to Claude Code at the START of a new session
> to orient it on where you are in the build and what to do next.
> Update the "Current Status" section yourself as you progress.

---

## Project Summary

**App:** The Lucid Gallery — personal cloud photo & video gallery
**Users:** 2–10 private users, admin-approved accounts only
**Stack:** Next.js 14 + Supabase + Cloudflare R2 + Capacitor
**Deploy:** Vercel (web) + App Store / Play Store (mobile)
**Security level:** High — all 5 threat vectors covered (see PROMPT_02_BACKEND.md)
**Prompts:** 5 files — DB, Backend, Frontend, Design, Workflow (this file)

---

## MCP Servers — Setup Guide

MCP servers let Claude Code interact directly with your services instead of asking you to copy-paste values. Set these up before starting.

### 1. Supabase MCP (highest priority)

Lets Claude Code read your live schema, run migrations, and check RLS policies.

```json
// ~/.claude/claude_desktop_config.json  (or Claude Code settings)
{
  "mcpServers": {
    "supabase": {
      "command": "npx",
      "args": [
        "-y",
        "@supabase/mcp-server-supabase@latest",
        "--access-token", "YOUR_SUPABASE_PERSONAL_ACCESS_TOKEN"
      ]
    }
  }
}
```

Get your token: supabase.com → Account → Access Tokens → Generate new token

**What this unlocks:**
- Claude Code can verify your schema matches what the code expects
- Can run `SELECT` queries to debug data issues
- Can inspect RLS policies without you pasting SQL output

---

### 2. GitHub MCP (strongly recommended)

Lets Claude Code create branches, commit code, and open PRs.

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_PAT"
      }
    }
  }
}
```

Get your token: github.com → Settings → Developer Settings → Personal Access Tokens → Classic → repo + workflow scopes

---

### 3. Filesystem MCP (built into Claude Code)

Already available — Claude Code can read/write files in your project directory. No setup needed.

---

### Combined config

```json
{
  "mcpServers": {
    "supabase": {
      "command": "npx",
      "args": ["-y", "@supabase/mcp-server-supabase@latest", "--access-token", "YOUR_SUPABASE_PAT"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_PAT" }
    }
  }
}
```

---

## Pre-Build Checklist (Do these BEFORE running Claude Code)

```
□ 1. Create Supabase project (supabase.com → New project)
      Note: Project URL + anon key + service role key

□ 2. Create Cloudflare account + R2 bucket
      Bucket name: lucid-gallery
      Enable public access
      Note: Account ID + Access Key ID + Secret Access Key

□ 3. Create GitHub repo: lucid-gallery

□ 4. Create Vercel project connected to GitHub repo

□ 5. Set up MCP servers (see above)

□ 6. Create .env.local from the template in PROMPT_02_BACKEND.md

□ 7. Install Node.js 20+ and Xcode (for iOS) / Android Studio (for Android)
```

---

## Build Order

Follow this exact sequence. Each phase depends on the previous one being stable.

### Phase 1 — Project Scaffolding
```
□ 1.1  npx create-next-app@latest lucid-gallery --typescript --tailwind --app --src-dir
□ 1.2  Install all dependencies (full list below)
□ 1.3  Configure tailwind.config.ts with design tokens (PROMPT_04_DESIGN.md)
□ 1.4  Set up globals.css (Inter font import, base resets)
□ 1.5  Configure next.config.ts (security headers, image domains)
□ 1.6  Create .env.local from template
□ 1.7  Create folder structure (PROMPT_03_FRONTEND.md)
□ 1.8  Set up TypeScript types (src/types/index.ts)
```

### Phase 2 — Database
```
□ 2.1  Install Supabase CLI: npm install -g supabase
□ 2.2  supabase init
□ 2.3  Create migration file: supabase/migrations/001_initial.sql
       (paste full SQL from PROMPT_01_DATABASE.md)
□ 2.4  supabase db push (runs against your remote project)
□ 2.5  Verify via Supabase MCP: check all tables + RLS policies exist
□ 2.6  Bootstrap first admin:
       UPDATE profiles SET role='admin', status='active' WHERE email='your@email.com';
□ 2.7  Set up Supabase client files:
       src/lib/supabase.ts (browser client)
       src/lib/supabase-server.ts (server client using service role)
```

### Phase 3 — Backend API
```
□ 3.1  Set up R2 client: src/lib/r2.ts
□ 3.2  Set up API guard utility: src/lib/api/guard.ts
□ 3.3  Set up file validation: src/lib/api/validateUpload.ts
□ 3.4  Rate limiter setup (Upstash or in-memory for dev)
□ 3.5  Auth routes:
       POST /api/auth/register
       POST /api/auth/login
       POST /api/auth/logout
□ 3.6  Photo routes:
       GET  /api/photos
       GET  /api/photos/search
       POST /api/upload/presign
       POST /api/photos
       PATCH /api/photos/[id]
       DELETE /api/photos/[id]
       POST /api/photos/[id]/share
       GET  /api/share/[token]  (public)
□ 3.7  Album routes:
       GET/POST /api/albums
       GET/PATCH/DELETE /api/albums/[id]
       POST /api/albums/[id]/photos
□ 3.8  Admin routes:
       GET  /api/admin/stats
       GET  /api/admin/users
       PATCH /api/admin/users/[id]
       GET  /api/admin/logs
□ 3.9  Middleware: src/middleware.ts
□ 3.10 Test all routes with curl / Postman before building UI
```

### Phase 4 — Core UI Components
```
□ 4.1  UI primitives: Button, Chip, Badge, Avatar, Spinner, Toast, Modal
□ 4.2  Layout: TopBar, BottomNav, GlassNav wrapper
□ 4.3  Gallery: Thumbnail (with blurhash), DateGroup, PhotoGrid
□ 4.4  Lightbox (yet-another-react-lightbox + plugins)
□ 4.5  UploadButton (FAB with progress ring)
□ 4.6  SelectionBar
□ 4.7  PullToRefresh
```

### Phase 5 — Pages
```
□ 5.1  Auth pages: /login, /register, /pending (awaiting approval)
□ 5.2  /photos — main library with date grouping + virtual scroll
□ 5.3  /albums — album list + album detail
□ 5.4  /favourites
□ 5.5  /trash
□ 5.6  /settings
□ 5.7  /share/[token] — public shared photo page
□ 5.8  /admin — stats dashboard
□ 5.9  /admin/users — user management
□ 5.10 /admin/logs — upload logs
```

### Phase 6 — State & Cache
```
□ 6.1  Zustand stores: photoStore, uploadStore, authStore
□ 6.2  SWR hooks: usePhotos, useAlbums
□ 6.3  IndexedDB cache: photoCache.ts
□ 6.4  Cache-first load strategy (IndexedDB → API merge)
□ 6.5  Optimistic updates for favourite, delete, restore
```

### Phase 7 — Upload Flow
```
□ 7.1  Client-side file picker + drag-drop zone
□ 7.2  EXIF extraction with exifr
□ 7.3  Blurhash generation (sharp, server-side via API or client WASM)
□ 7.4  SHA-256 hashing (Web Crypto API)
□ 7.5  Presign → PUT to R2 → POST metadata flow
□ 7.6  Upload queue with max 3 concurrent
□ 7.7  Progress tracking (axios upload progress events)
□ 7.8  Error handling + retry logic
```

### Phase 8 — PWA
```
□ 8.1  vite-plugin-pwa config (manifest + Workbox)
□ 8.2  Web app manifest with correct icons
□ 8.3  Service worker: CacheFirst for thumbnails, NetworkFirst for API
□ 8.4  Offline fallback page
□ 8.5  Test: install as PWA on iOS Safari + Android Chrome
```

### Phase 9 — Capacitor (Mobile)
```
□ 9.1  npx cap init
□ 9.2  npm install @capacitor/ios @capacitor/android
□ 9.3  Install plugins:
       @capacitor/filesystem
       @capacitor/background-runner
       @capacitor/network
       @capacitor/preferences
       @capacitor/app
□ 9.4  capacitor.config.ts setup
□ 9.5  npx cap add ios
□ 9.6  npx cap add android
□ 9.7  Camera sync: src/lib/sync/ (all 4 files)
□ 9.8  background-runner.js for periodic sync
□ 9.9  iOS: add NSPhotoLibraryUsageDescription to Info.plist
□ 9.10 Android: add READ_MEDIA_IMAGES + READ_MEDIA_VIDEO permissions
□ 9.11 npx cap sync && npx cap run ios
□ 9.12 npx cap sync && npx cap run android
```

### Phase 10 — Security Hardening
```
□ 10.1 Run security audit: npm audit
□ 10.2 Test rate limiting: 11 rapid login attempts → should get 429
□ 10.3 Test RLS: log in as user A, try to access user B's photos via API → should get 403
□ 10.4 Test file upload exploit: upload a .php file renamed to .jpg → should be rejected
□ 10.5 Test XSS: enter <script>alert(1)</script> in display name → should be escaped
□ 10.6 Test SQL injection: enter ' OR '1'='1 in search → should be safe (parameterised)
□ 10.7 Verify security headers with securityheaders.com
□ 10.8 Verify CSP is not blocking anything in browser console
```

### Phase 11 — Deployment
```
□ 11.1 Push to GitHub main branch
□ 11.2 Vercel auto-deploys from GitHub
□ 11.3 Set all env vars in Vercel dashboard
□ 11.4 Set NEXT_PUBLIC_APP_URL to your Vercel domain
□ 11.5 Update Supabase Auth → Site URL + Redirect URLs
□ 11.6 Test full flow on production URL
□ 11.7 iOS: Archive in Xcode → TestFlight → App Store (optional)
□ 11.8 Android: Release build in Android Studio → Play Store (optional)
```

---

## Full Dependency List

```bash
# Core
npm install next@14 react react-dom typescript @types/react @types/node

# Supabase
npm install @supabase/supabase-js @supabase/ssr

# R2 / S3
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner

# Validation & security
npm install zod react-hook-form @hookform/resolvers
npm install @upstash/ratelimit @upstash/redis

# State
npm install zustand swr

# UI & gallery
npm install react-photo-album @tanstack/react-virtual
npm install yet-another-react-lightbox
npm install react-blurhash blurhash

# Upload
npm install axios exifr file-type sharp

# Local storage
npm install idb

# Icons
npm install lucide-react

# Capacitor (install after web app is working)
npm install @capacitor/core @capacitor/cli
npm install @capacitor/ios @capacitor/android
npm install @capacitor/filesystem @capacitor/background-runner
npm install @capacitor/network @capacitor/preferences @capacitor/app

# PWA
npm install -D vite-plugin-pwa workbox-window

# Dev
npm install -D @types/node eslint eslint-config-next
```

---

## Current Status

> Update this section yourself as you complete phases.
> When starting a new Claude Code session, paste this section first
> so Claude Code knows exactly where you left off.

```
Phase 1 — Scaffolding:      [ ] Not started
Phase 2 — Database:         [ ] Not started
Phase 3 — Backend API:      [ ] Not started
Phase 4 — Core Components:  [ ] Not started
Phase 5 — Pages:            [ ] Not started
Phase 6 — State & Cache:    [ ] Not started
Phase 7 — Upload Flow:      [ ] Not started
Phase 8 — PWA:              [ ] Not started
Phase 9 — Capacitor:        [ ] Not started
Phase 10 — Security:        [ ] Not started
Phase 11 — Deployment:      [ ] Not started

Last completed task: —
Blockers: —
Notes: —
```

---

## How to Start a Claude Code Session

### First session (starting from scratch)
```
1. Open terminal in your project directory
2. Run: claude
3. Paste this message:

"I am building The Lucid Gallery app. Here are my 5 prompt files:
[paste PROMPT_01_DATABASE.md]
[paste PROMPT_02_BACKEND.md]
[paste PROMPT_03_FRONTEND.md]
[paste PROMPT_04_DESIGN.md]
[paste PROMPT_05_WORKFLOW.md]

Start with Phase 1 — Project Scaffolding. Work through the checklist
step by step, asking me before moving to the next phase."
```

### Resuming a session
```
1. Open terminal in your project directory
2. Run: claude
3. Paste this message:

"I am continuing work on The Lucid Gallery. Here are my prompt files:
[paste all 5 prompts]

Current status:
- Completed: Phases 1–3
- Currently on: Phase 4, step 4.3 (Thumbnail component)
- Blocker: blurhash not rendering correctly on iOS Safari

Please continue from where I left off."
```

---

## Common Debugging Scenarios

### "Photos not loading after upload"
```
1. Check browser network tab — is GET /api/photos returning data?
2. Check R2_PUBLIC_URL is set correctly in .env.local
3. Check Cloudflare R2 bucket has public access enabled
4. Verify thumbUrl() function in r2.ts is generating correct URL
5. Use Supabase MCP: SELECT * FROM photos ORDER BY created_at DESC LIMIT 5;
```

### "User can't log in after registering"
```
1. Check profiles table: SELECT status FROM profiles WHERE email='user@example.com';
2. If status='pending': admin needs to approve in /admin/users
3. If status='active' but still can't log in: check Supabase Auth logs
4. Check login_attempts table for rate limit blocks
```

### "Camera sync not working on iOS"
```
1. Check Info.plist has NSPhotoLibraryUsageDescription
2. Check Capacitor Filesystem permissions granted in iOS Settings
3. Check Wi-Fi is connected (sync only runs on Wi-Fi)
4. Check lastSyncedAt in Capacitor Preferences — might be too recent
5. Check background-runner.js is correct in www/ folder after cap sync
```

### "RLS blocking legitimate requests"
```
1. Use Supabase MCP to test the policy directly
2. Check the user's profile status is 'active'
3. Check JWT is being passed correctly (check Authorization header in network tab)
4. Check the server-side Supabase client uses service role key, not anon key
```

---

## Estimated Build Time

| Phase | Estimated time |
|---|---|
| 1 — Scaffolding | 30 min |
| 2 — Database | 45 min |
| 3 — Backend | 3–4 hours |
| 4 — Components | 2–3 hours |
| 5 — Pages | 3–4 hours |
| 6 — State & Cache | 1–2 hours |
| 7 — Upload flow | 2–3 hours |
| 8 — PWA | 1 hour |
| 9 — Capacitor | 2–3 hours |
| 10 — Security | 1–2 hours |
| 11 — Deploy | 1 hour |
| **Total** | **~18–25 hours** |
