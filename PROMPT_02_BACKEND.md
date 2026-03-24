# PROMPT 02 — BACKEND
# The Lucid Gallery · Next.js API Layer

> Feed this file to Claude Code when working on API routes,
> middleware, auth, file upload, or any server-side logic.

---

## Stack

- **Framework:** Next.js 14 (App Router) — API routes only in this file
- **Runtime:** Node.js 20 on Vercel
- **Auth:** Supabase Auth + `@supabase/ssr` for server-side session handling
- **File storage:** Cloudflare R2 via `@aws-sdk/client-s3` + `@aws-sdk/s3-request-presigner`
- **File validation:** `file-type` (magic bytes check), `sharp` (image processing + blurhash), `exifr` (EXIF extraction)
- **Rate limiting:** `@upstash/ratelimit` + `@upstash/redis` (or in-memory for dev)
- **Input validation:** `zod` on every route — no exceptions
- **Logging:** Supabase `upload_logs` table

---

## Environment Variables

```bash
# .env.local — never commit this file

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...          # safe to expose
SUPABASE_SERVICE_ROLE_KEY=eyJ...              # server only, never expose

# Cloudflare R2
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=lucid-gallery
R2_PUBLIC_URL=https://pub-xxxx.r2.dev         # public CDN base URL

# App
NEXT_PUBLIC_APP_URL=https://yourdomain.vercel.app
ADMIN_EMAIL=your@email.com                    # bootstrap first admin

# Rate limiting (Upstash Redis — free tier)
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

---

## Security Architecture

Every API route must implement ALL of the following layers in order:

```
Request
  │
  ├─ 1. HTTPS only (enforced by Vercel)
  ├─ 2. Rate limiter (IP-based, per-route limits)
  ├─ 3. CSRF token check (for mutating routes)
  ├─ 4. Session validation (Supabase Auth)
  ├─ 5. Account status check (must be 'active')
  ├─ 6. Role check (admin routes only)
  ├─ 7. Input validation (Zod schema)
  ├─ 8. Business logic
  └─ 9. Structured response
```

### Shared middleware utility

Create `src/lib/api/guard.ts`:

```typescript
import { createServerClient } from '@supabase/ssr'
import { NextRequest, NextResponse } from 'next/server'
import { z, ZodSchema } from 'zod'
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(30, '1 m'),  // default: 30 req/min
})

export type GuardOptions = {
  requireAdmin?: boolean
  rateLimit?: { requests: number; window: string }
  schema?: ZodSchema
}

export async function withGuard<T>(
  req: NextRequest,
  options: GuardOptions,
  handler: (ctx: { user: any; profile: any; body: T; supabase: any }) => Promise<NextResponse>
): Promise<NextResponse> {
  // 1. Rate limiting
  const ip = req.headers.get('x-forwarded-for') ?? '127.0.0.1'
  const { success } = await ratelimit.limit(ip)
  if (!success) return NextResponse.json({ error: 'Too many requests' }, { status: 429 })

  // 2. Session
  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { cookies: { get: (n) => req.cookies.get(n)?.value, set: () => {}, remove: () => {} } }
  )
  const { data: { user }, error } = await supabase.auth.getUser()
  if (error || !user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  // 3. Profile + status check
  const { data: profile } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', user.id)
    .single()

  if (!profile || profile.status !== 'active') {
    return NextResponse.json({ error: 'Account not active' }, { status: 403 })
  }

  // 4. Admin check
  if (options.requireAdmin && profile.role !== 'admin') {
    return NextResponse.json({ error: 'Forbidden' }, { status: 403 })
  }

  // 5. Body validation
  let body: T = {} as T
  if (options.schema && req.method !== 'GET') {
    try {
      const raw = await req.json()
      body = options.schema.parse(raw)
    } catch (e) {
      return NextResponse.json({ error: 'Invalid request body', details: e }, { status: 400 })
    }
  }

  // 6. Update last_active_at (non-blocking)
  supabase.from('profiles').update({ last_active_at: new Date().toISOString() })
    .eq('id', user.id).then(() => {})

  return handler({ user, profile, body, supabase })
}
```

---

## API Routes

### Auth routes

#### `POST /api/auth/register`
```typescript
// Zod schema
const RegisterSchema = z.object({
  email: z.string().email().max(255),
  password: z.string().min(8).max(72)
    .regex(/[A-Z]/, 'Must contain uppercase')
    .regex(/[0-9]/, 'Must contain number')
    .regex(/[^a-zA-Z0-9]/, 'Must contain special character'),
  display_name: z.string().min(2).max(50).trim()
    .regex(/^[a-zA-Z0-9 _-]+$/, 'No special characters'),
})

// Logic:
// 1. Rate limit: 5 attempts per IP per hour
// 2. Validate with RegisterSchema
// 3. supabase.auth.signUp() — creates auth.users row
// 4. Profile is auto-created by trigger with status='pending'
// 5. Return: { message: 'Registration submitted. Awaiting admin approval.' }
// DO NOT return session token — user cannot log in until approved
```

#### `POST /api/auth/login`
```typescript
// Rate limit: 10 attempts per IP per 15 minutes
// On failure: log to login_attempts table
// On 10th failure from same IP in 15min: return 429, block for 15min

const LoginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(1).max(72),
})

// Logic:
// 1. Check login_attempts for this IP — if >10 in 15min → 429
// 2. supabase.auth.signInWithPassword()
// 3. If success: check profiles.status
//    - 'pending' → return 403 { error: 'Account pending approval' }
//    - 'rejected' → return 403 { error: 'Account not approved' }
//    - 'active' → return session, set httpOnly cookies
// 4. Log attempt (success/fail) to login_attempts
// Always return same error message for wrong email OR wrong password
// (prevents user enumeration)
```

#### `POST /api/auth/logout`
```typescript
// Requires valid session
// supabase.auth.signOut()
// Clear auth cookies
```

---

### Photo routes

#### `GET /api/photos`
```typescript
// Rate limit: 60/min
// Auth required, status=active

const QuerySchema = z.object({
  cursor: z.string().optional(),   // ISO timestamp for pagination
  limit: z.coerce.number().min(1).max(100).default(50),
  trash: z.coerce.boolean().default(false),
  favourite: z.coerce.boolean().default(false),
})

// Logic:
// 1. Parse query params with QuerySchema
// 2. Query: SELECT * FROM photos WHERE owner_id = user.id
//           AND is_deleted = {trash}
//           AND (favourite = false OR is_favourite = true)
//           AND (cursor IS NULL OR taken_at < cursor)
//           ORDER BY taken_at DESC LIMIT limit+1
// 3. If results.length > limit → there is a next page
// 4. Return: { photos: Photo[], nextCursor: string | null }
// NEVER return another user's photos — always filter by owner_id
```

#### `GET /api/photos/search`
```typescript
const SearchSchema = z.object({
  q: z.string().min(1).max(100).trim(),
  limit: z.coerce.number().min(1).max(50).default(20),
})

// Use parameterised .rpc() call with the search SQL from PROMPT_01_DATABASE.md
// Sanitise q: strip any SQL special chars before passing to ilike
// Never allow raw SQL from client
```

#### `POST /api/upload/presign`
```typescript
// Rate limit: 20/min per user

const PresignSchema = z.object({
  fileName: z.string().max(255)
    .regex(/^[a-zA-Z0-9._\- ]+$/, 'Invalid filename'),
  mimeType: z.enum([
    'image/jpeg','image/png','image/webp','image/heic',
    'image/gif','image/tiff','video/mp4','video/quicktime',
    'video/x-msvideo','video/webm'
  ]),
  fileSize: z.number().int().min(1).max(5 * 1024 * 1024 * 1024), // 5GB max
})

// Logic:
// 1. Validate schema
// 2. Generate fileKey: `photos/${user.id}/${randomUUID()}.${ext}`
// 3. Generate thumbKey: `thumbs/${user.id}/${randomUUID()}.webp`
// 4. Create presigned PUT URL via S3 PutObjectCommand
//    - ContentType must match mimeType
//    - ContentLength must match fileSize (prevents size spoofing)
//    - Expires in 15 minutes
// 5. Return: { uploadUrl, fileKey, thumbKey, expiresAt }
```

#### `POST /api/photos`
```typescript
// Called AFTER successful R2 upload
// Rate limit: 20/min

const CreatePhotoSchema = z.object({
  fileKey:       z.string().regex(/^photos\/[a-f0-9-]+\/[a-f0-9-]+\.[a-z0-9]+$/),
  thumbKey:      z.string().regex(/^thumbs\/[a-f0-9-]+\/[a-f0-9-]+\.webp$/).optional(),
  originalName:  z.string().max(255),
  fileHash:      z.string().regex(/^[a-f0-9]{64}$/),  // SHA-256 hex
  fileSize:      z.number().int().positive(),
  mimeType:      z.string(),
  width:         z.number().int().positive().optional(),
  height:        z.number().int().positive().optional(),
  durationSec:   z.number().positive().optional(),
  blurhash:      z.string().max(100).optional(),
  takenAt:       z.string().datetime().optional(),
  latitude:      z.number().min(-90).max(90).optional(),
  longitude:     z.number().min(-180).max(180).optional(),
  deviceModel:   z.string().max(100).optional(),
})

// Security checks:
// 1. Verify fileKey starts with `photos/${user.id}/` — prevents path traversal
// 2. Check file actually exists in R2 (HeadObjectCommand) — prevents phantom records
// 3. Check file_hash not already in DB for this user (deduplication)
// 4. Insert into photos table
// 5. Insert success row into upload_logs
// 6. Return: { photo: Photo }
```

#### `PATCH /api/photos/[id]`
```typescript
const UpdatePhotoSchema = z.object({
  is_favourite: z.boolean().optional(),
  is_deleted:   z.boolean().optional(),
  is_hidden:    z.boolean().optional(),
}).refine(obj => Object.keys(obj).length > 0, 'At least one field required')

// Verify photo.owner_id === user.id before update
// Never allow updating file_key, owner_id, file_hash, or file_size
```

#### `DELETE /api/photos/[id]`
```typescript
// This is a HARD delete — only called from trash (already soft-deleted)
// Verify is_deleted = true before proceeding
// 1. Verify ownership
// 2. Delete from R2: DeleteObjectCommand for both file_key and thumb_key
// 3. Delete from DB (cascade removes album_photos rows)
// 4. Return 204
```

#### `POST /api/photos/[id]/share`
```typescript
// Generate or revoke a public share token
const ShareSchema = z.object({ action: z.enum(['create', 'revoke']) })

// create: generate crypto.randomUUID() as shared_token, set shared_at
// revoke: set shared_token = null, shared_at = null
// Return: { shareUrl: string | null }
// Share URL format: https://yourdomain.com/share/{shared_token}
```

#### `GET /api/share/[token]`
```typescript
// PUBLIC route — no auth required
// Rate limit: 30/min per IP

// 1. Validate token format (UUID)
// 2. Query: SELECT * FROM photos WHERE shared_token = token AND is_deleted = false
// 3. Return minimal photo data (no owner_id, no file_hash, no internal keys)
// 4. Return a signed download URL (expires in 1 hour) via GetObjectCommand presign
```

---

### Album routes

#### `GET /api/albums`
```typescript
// Returns user's albums with cover photo and count
// Filter: owner_id = user.id only
```

#### `POST /api/albums`
```typescript
const CreateAlbumSchema = z.object({
  name: z.string().min(1).max(100).trim(),
  description: z.string().max(500).trim().optional(),
})
```

#### `POST /api/albums/[id]/photos`
```typescript
const AlbumPhotosSchema = z.object({
  photoIds: z.array(z.string().uuid()).min(1).max(500),
})
// Verify ALL photoIds belong to user before inserting
```

---

### Admin routes (all require role='admin')

#### `GET /api/admin/users`
```typescript
// Returns all profiles with storage_used, upload_count, last_active_at, status
// Pagination: limit/offset
```

#### `PATCH /api/admin/users/[id]`
```typescript
const AdminUserUpdateSchema = z.object({
  status: z.enum(['active', 'rejected', 'pending']).optional(),
  role:   z.enum(['admin', 'user']).optional(),
})
// Log every admin action to upload_logs or a separate audit table
```

#### `GET /api/admin/logs`
```typescript
// Returns upload_logs with user info joined
// Filterable by: user_id, status, date range
// Paginated: limit/offset, max 100 per page
```

#### `GET /api/admin/stats`
```typescript
// Returns:
// - total users (by status)
// - total storage used (sum of all profiles.storage_used)
// - uploads today / this week / this month
// - recent failed uploads
```

---

## File Upload Security

### File validation flow (runs server-side after upload)

Because presigned URLs go directly to R2, validation is done when the client calls `POST /api/photos` after upload:

```typescript
// src/lib/api/validateUpload.ts

import { S3Client, GetObjectCommand, HeadObjectCommand } from '@aws-sdk/client-s3'
import { fileTypeFromStream } from 'file-type'

const ALLOWED_MIME_TYPES = new Set([
  'image/jpeg','image/png','image/webp','image/heic',
  'image/gif','image/tiff','video/mp4','video/quicktime',
  'video/x-msvideo','video/webm'
])

const MAX_IMAGE_SIZE = 500 * 1024 * 1024   // 500MB
const MAX_VIDEO_SIZE = 5 * 1024 * 1024 * 1024  // 5GB

export async function validateUploadedFile(fileKey: string, claimedMime: string): Promise<void> {
  // 1. HeadObject to verify file exists and get server-side size
  const head = await s3.send(new HeadObjectCommand({ Bucket: R2_BUCKET, Key: fileKey }))

  // 2. Check file size limits
  const size = head.ContentLength ?? 0
  if (claimedMime.startsWith('video/') && size > MAX_VIDEO_SIZE) throw new Error('File too large')
  if (claimedMime.startsWith('image/') && size > MAX_IMAGE_SIZE) throw new Error('File too large')

  // 3. Stream first 4KB and check magic bytes
  const obj = await s3.send(new GetObjectCommand({
    Bucket: R2_BUCKET, Key: fileKey,
    Range: 'bytes=0-4095'
  }))
  const detected = await fileTypeFromStream(obj.Body as any)

  // 4. Detected MIME must match claimed MIME
  if (!detected || !ALLOWED_MIME_TYPES.has(detected.mime)) {
    // Delete the file from R2 — it's invalid
    await s3.send(new DeleteObjectCommand({ Bucket: R2_BUCKET, Key: fileKey }))
    throw new Error('Invalid file type')
  }

  if (detected.mime !== claimedMime) {
    await s3.send(new DeleteObjectCommand({ Bucket: R2_BUCKET, Key: fileKey }))
    throw new Error('File type mismatch')
  }
}
```

---

## R2 Client Setup

```typescript
// src/lib/r2.ts — server only, never import in client components

import { S3Client } from '@aws-sdk/client-s3'

export const r2 = new S3Client({
  region: 'auto',
  endpoint: `https://${process.env.R2_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId:     process.env.R2_ACCESS_KEY_ID!,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
  },
})

export const R2_BUCKET  = process.env.R2_BUCKET_NAME!
export const R2_PUBLIC  = process.env.R2_PUBLIC_URL!

// Thumbnail URL helper — uses Cloudflare Image Resizing
export function thumbUrl(fileKey: string, width = 400): string {
  return `${R2_PUBLIC}/${fileKey}?width=${width}&format=webp&quality=80`
}

// Original download URL (presigned, expires 1 hour)
export async function signedDownloadUrl(fileKey: string): Promise<string> {
  const { getSignedUrl } = await import('@aws-sdk/s3-request-presigner')
  const { GetObjectCommand } = await import('@aws-sdk/client-s3')
  return getSignedUrl(r2, new GetObjectCommand({ Bucket: R2_BUCKET, Key: fileKey }), { expiresIn: 3600 })
}
```

---

## Security Headers

Add to `next.config.ts`:

```typescript
const securityHeaders = [
  { key: 'X-DNS-Prefetch-Control',       value: 'on' },
  { key: 'Strict-Transport-Security',    value: 'max-age=63072000; includeSubDomains; preload' },
  { key: 'X-Frame-Options',              value: 'SAMEORIGIN' },
  { key: 'X-Content-Type-Options',       value: 'nosniff' },
  { key: 'Referrer-Policy',              value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy',           value: 'camera=(), microphone=(), geolocation=()' },
  { key: 'Content-Security-Policy',      value: [
    "default-src 'self'",
    "script-src 'self' 'unsafe-eval' 'unsafe-inline'",   // Next.js needs these
    "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
    "font-src 'self' https://fonts.gstatic.com",
    `img-src 'self' blob: data: ${process.env.R2_PUBLIC_URL}`,
    `media-src 'self' blob: ${process.env.R2_PUBLIC_URL}`,
    `connect-src 'self' ${process.env.NEXT_PUBLIC_SUPABASE_URL} https://*.r2.dev`,
    "frame-ancestors 'none'",
  ].join('; ')},
]
```

---

## Middleware (Next.js)

```typescript
// src/middleware.ts
// Runs on EVERY request before page/route handlers

export async function middleware(request: NextRequest) {
  // 1. Redirect HTTP → HTTPS (Vercel handles this, but be explicit)
  // 2. Validate Supabase session on all /(gallery) routes
  // 3. Redirect unauthenticated users to /login
  // 4. Redirect authenticated but pending/rejected users to /pending
  // 5. Redirect non-admin users away from /admin routes
  // 6. Refresh session cookie on each request (Supabase SSR pattern)
}

export const config = {
  matcher: [
    '/(gallery)/:path*',
    '/admin/:path*',
    '/api/((?!auth|share).*)' // Protect all API routes except auth + public share
  ]
}
```

---

## Error Response Format

All API errors must follow this shape:

```typescript
type ApiError = {
  error: string           // Human-readable message
  code?: string           // Machine-readable code e.g. "RATE_LIMITED"
  details?: unknown       // Zod validation errors only
}

// HTTP status codes:
// 400 — Bad request / validation error
// 401 — Not authenticated
// 403 — Authenticated but forbidden (pending, wrong role, wrong owner)
// 404 — Not found
// 409 — Conflict (e.g. duplicate upload)
// 413 — File too large
// 415 — Unsupported media type
// 429 — Rate limited
// 500 — Internal server error (never expose stack trace)
```

---

## Cloudflare R2 Setup Steps

```
1. Cloudflare dashboard → R2 → Create bucket: "lucid-gallery"
2. Settings → Public access: Enable (for thumbnail CDN reads)
3. Custom domain (optional): media.yourdomain.com → R2 bucket
4. R2 → Manage API Tokens → Create token:
   - Permissions: Object Read & Write
   - Bucket: lucid-gallery
5. Copy Account ID, Access Key ID, Secret Access Key → .env.local
6. Enable Cloudflare Image Resizing on your domain (free with R2)
```
