# PROMPT 03 — FRONTEND
# The Lucid Gallery · React / Next.js / Capacitor

> Feed this file to Claude Code when working on any UI component,
> page, PWA config, or Capacitor mobile integration.

---

## Stack

- **Framework:** Next.js 14 App Router + React 18 + TypeScript (strict)
- **Build:** Vite (for Capacitor web build) + Next.js (for SSR/API)
- **PWA:** `vite-plugin-pwa` + Workbox
- **Mobile:** Capacitor 5 (iOS + Android)
- **Styling:** Tailwind CSS v3 — design tokens in `tailwind.config.ts` (see PROMPT_04_DESIGN.md)
- **Photo grid:** `react-photo-album` (justified rows layout)
- **Virtual scroll:** `@tanstack/virtual`
- **Lightbox:** `yet-another-react-lightbox` with Video + Zoom plugins
- **Blur placeholders:** `react-blurhash`
- **Icons:** `lucide-react`
- **State:** Zustand
- **Data fetching:** `swr` for caching + revalidation
- **Local DB:** `idb` (IndexedDB)
- **Forms:** `react-hook-form` + `zod`
- **Upload progress:** `axios` (for upload progress events)
- **EXIF:** `exifr`
- **Blurhash generation:** `blurhash` + `sharp` (server-side thumbnail gen)
- **Animations:** CSS transitions only (no heavy animation libraries)

---

## Project File Structure

```
src/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   ├── pending/
│   │   │   └── page.tsx          # Shown to users awaiting approval
│   │   └── layout.tsx
│   ├── (gallery)/
│   │   ├── photos/
│   │   │   └── page.tsx          # Main library — date-grouped
│   │   ├── albums/
│   │   │   ├── page.tsx          # Album list
│   │   │   └── [id]/page.tsx     # Album detail
│   │   ├── favourites/
│   │   │   └── page.tsx
│   │   ├── trash/
│   │   │   └── page.tsx
│   │   ├── settings/
│   │   │   └── page.tsx
│   │   └── layout.tsx            # BottomNav + TopBar live here
│   ├── admin/
│   │   ├── page.tsx              # Admin dashboard
│   │   ├── users/page.tsx
│   │   ├── logs/page.tsx
│   │   └── layout.tsx
│   ├── share/
│   │   └── [token]/page.tsx      # Public shared photo page
│   └── layout.tsx                # Root layout: fonts, providers
├── components/
│   ├── gallery/
│   │   ├── PhotoGrid.tsx         # Virtualized date-grouped grid
│   │   ├── DateGroup.tsx         # One date section
│   │   ├── Thumbnail.tsx         # Single photo tile
│   │   ├── Lightbox.tsx          # Full-screen viewer
│   │   ├── UploadButton.tsx      # FAB + drag-drop zone
│   │   └── SelectionBar.tsx      # Appears when photos selected
│   ├── layout/
│   │   ├── BottomNav.tsx
│   │   ├── TopBar.tsx
│   │   └── PullToRefresh.tsx
│   ├── admin/
│   │   ├── UserTable.tsx
│   │   ├── StorageBar.tsx
│   │   └── LogTable.tsx
│   └── ui/
│       ├── Button.tsx
│       ├── Chip.tsx
│       ├── Avatar.tsx
│       ├── Badge.tsx
│       ├── Modal.tsx
│       ├── Toast.tsx
│       └── Spinner.tsx
├── hooks/
│   ├── usePhotos.ts              # SWR hook for paginated photos
│   ├── useUpload.ts              # Upload queue + progress
│   ├── useSelection.ts           # Multi-select logic
│   ├── useSync.ts                # Capacitor camera roll sync
│   └── useInfiniteScroll.ts
├── lib/
│   ├── supabase.ts               # Browser Supabase client
│   ├── api.ts                    # Typed fetch wrapper
│   ├── cache/
│   │   └── photoCache.ts         # IndexedDB cache
│   └── sync/
│       ├── cameraSync.ts
│       ├── uploader.ts
│       ├── deduplicator.ts
│       └── scheduler.ts
├── stores/
│   ├── photoStore.ts
│   ├── uploadStore.ts
│   └── authStore.ts
└── types/
    └── index.ts
```

---

## TypeScript Types

```typescript
// src/types/index.ts

export type UserRole   = 'admin' | 'user'
export type UserStatus = 'pending' | 'active' | 'rejected'

export interface Profile {
  id:            string
  display_name:  string
  email:         string
  avatar_url:    string | null
  role:          UserRole
  status:        UserStatus
  storage_used:  number
  upload_count:  number
  last_active_at: string | null
  created_at:    string
}

export interface Photo {
  id:            string
  owner_id:      string
  file_key:      string
  thumb_key:     string | null
  original_name: string
  file_size:     number
  mime_type:     string
  width:         number | null
  height:        number | null
  duration_sec:  number | null
  blurhash:      string | null
  taken_at:      string | null
  created_at:    string
  latitude:      number | null
  longitude:     number | null
  device_model:  string | null
  is_favourite:  boolean
  is_deleted:    boolean
  shared_token:  string | null
}

export interface Album {
  id:             string
  owner_id:       string
  name:           string
  description:    string | null
  cover_photo_id: string | null
  photo_count:    number
  created_at:     string
}

export interface DateGroup {
  label:  string    // e.g. "21 March" | "March 2024" | "March 2023"
  date:   string    // ISO date string for the group
  photos: Photo[]
}

export interface UploadItem {
  id:       string
  file:     File
  status:   'queued' | 'hashing' | 'uploading' | 'processing' | 'done' | 'error'
  progress: number   // 0–100
  error?:   string
  photo?:   Photo
}
```

---

## Pages

### `/photos` — Main Library

```tsx
// app/(gallery)/photos/page.tsx
// This is the primary page — it must feel as smooth as native iOS Photos

// Data flow:
// 1. On mount: load cached DateGroups from IndexedDB instantly (zero-flash)
// 2. Fetch fresh data from GET /api/photos in background (SWR)
// 3. Merge fresh data with cache, update IndexedDB
// 4. On pull-to-refresh: force SWR revalidation

// Date grouping logic:
function groupPhotosByDate(photos: Photo[]): DateGroup[] {
  const now = new Date()
  const thirtyDaysAgo = subDays(now, 30)
  const startOfYear = startOfYear(now)

  return groupBy(photos, photo => {
    const date = new Date(photo.taken_at ?? photo.created_at)
    if (date >= thirtyDaysAgo) return format(date, 'd MMMM')          // "21 March"
    if (date >= startOfYear)   return format(date, 'MMMM yyyy')       // "January 2025"
    return format(date, 'MMMM yyyy')                                   // "March 2023"
  })
}
```

### Grid layout per date group

| Photo count | Layout |
|---|---|
| 1 | Full-width hero, aspect-ratio 16/9 |
| 2 | Two equal columns, square aspect |
| 3 | Full-width hero top + 2-col row below |
| 4 | 2×2 grid, square aspects |
| 5+ | `react-photo-album` justified rows, `targetRowHeight={200}`, `spacing={3}` |

### `/albums`

- Grid of album cards (2-col on mobile, 3-col on tablet)
- Each card: cover photo, album name, photo count
- Tap → album detail page with justified photo grid
- Long press → rename / delete album

### `/favourites`

- Same grid as /photos but filtered to `is_favourite = true`
- Uses `GET /api/photos?favourite=true`

### `/trash`

- Same grid but `is_deleted = true`
- Banner: "Photos are permanently deleted after 30 days"
- Two actions per photo: Restore | Delete Permanently
- "Empty Trash" button (confirm modal required)

### `/settings`

- Profile section: avatar, display name, email (read-only)
- Storage section: used / total (progress bar)
- Security section: change password
- App section: sync settings, cache size, sign out
- Account section: delete account (dangerous, confirm modal)

### `/admin`

- Stats cards: total users, total storage, uploads today
- Recent upload logs table (last 50)
- Link to /admin/users and /admin/logs

### `/admin/users`

Table columns: Name | Email | Status | Role | Storage Used | Uploads | Last Active | Actions

Actions:
- Approve (pending → active)
- Reject (pending → rejected)
- Suspend (active → pending)
- Change role (user ↔ admin)
- View their upload logs

Per-user storage bar (visual indicator of how much they've used).

### `/admin/logs`

Filterable table: User | Filename | Size | Type | Status | IP | Date

---

## Key Components

### `<Thumbnail />`

```tsx
interface ThumbnailProps {
  photo:    Photo
  size:     'sm' | 'md' | 'lg'
  selected: boolean
  onTap:    () => void
  onLongPress: () => void
}

// Render order:
// 1. Container div with rounded-thumb, overflow-hidden, relative
// 2. <BlurhashCanvas> absolutely fills container (shown while loading)
// 3. <img> opacity-0 initially, transitions to opacity-100 on load
//    src = thumbUrl(photo.file_key, 400) from Cloudflare Image Resize
//    loading="lazy"
// 4. On img onLoad: crossfade (blurhash fades out, img fades in) over 200ms
// 5. Video badge (bottom-left): glass pill with play icon + duration
//    Shown when: mime_type.startsWith('video/')
// 6. Favourite badge (top-right): heart icon
//    Shown when: is_favourite = true
// 7. Selection overlay (when selected):
//    Semi-transparent primary/25 overlay + checkmark circle top-right
// 8. Long press (500ms touch hold) → trigger onLongPress

// NEVER show original file — always use Cloudflare-resized thumbnail URL
```

### `<UploadButton />`

```tsx
// Floating Action Button in BottomNav — also acts as drop zone

// States:
// - Idle: blue circle with + icon
// - Uploading: circular progress ring around the button
//   progress = average of all active uploads
// - Complete: brief green checkmark flash, then back to idle

// Click behaviour:
// - Opens file picker: accept="image/*,video/*" multiple
// - On mobile (Capacitor): opens native media picker instead

// Drag-and-drop:
// - When file is dragged over the window, show full-screen drop overlay
// - Drop → add to upload queue

// Upload queue (Zustand uploadStore):
// - Max 3 concurrent uploads
// - Each upload: hash → presign → PUT to R2 → POST /api/photos
// - Show per-file progress in a small bottom sheet / toast list
```

### `<Lightbox />`

```tsx
// Use yet-another-react-lightbox

import Lightbox from 'yet-another-react-lightbox'
import Video from 'yet-another-react-lightbox/plugins/video'
import Zoom  from 'yet-another-react-lightbox/plugins/zoom'
import Download from 'yet-another-react-lightbox/plugins/download'

// Config:
// - Background: rgba(10, 10, 15, 0.97)
// - Toolbar buttons: Download, Share, Favourite, Delete, Close
// - Swipe to navigate between photos
// - Pinch to zoom on images
// - Videos: autoplay, controls visible
// - Download: calls GET /api/photos/[id]/download which returns presigned URL
// - Share: calls POST /api/photos/[id]/share, copies URL to clipboard
// - Favourite: PATCH /api/photos/[id] { is_favourite: !current }
// - Delete: PATCH /api/photos/[id] { is_deleted: true } (move to trash)
```

### `<SelectionBar />`

```tsx
// Appears at top when 1+ photos selected (slides down from above TopBar)
// Content: "{n} selected" | Share | Favourite | Add to Album | Delete | Cancel
// Uses same glassmorphism style as TopBar
// Cancel → clears selection
```

### `<BottomNav />`

```tsx
// 5 items: Photos | Albums | [Upload FAB] | Favourites | Settings
// Glassmorphism: bg-surface/85 backdrop-blur-nav
// Ghost border top only
// Active item: icon + label in primary colour
// FAB (centre): raised circle, primary gradient, slight shadow-ambient
// NEVER hide labels — always icon + label (DESIGN.md rule)
// Upload FAB shows progress ring when uploading
```

---

## Capacitor Camera Sync

### Setup

```typescript
// capacitor.config.ts
import { CapacitorConfig } from '@capacitor/cli'

const config: CapacitorConfig = {
  appId: 'com.lucidgallery.app',
  appName: 'The Lucid Gallery',
  webDir: 'out',
  server: { androidScheme: 'https' },
  plugins: {
    BackgroundRunner: {
      label:     'com.lucidgallery.sync',
      src:       'background-runner.js',
      event:     'syncPhotos',
      repeat:    true,
      interval:  180,       // every 3 hours
      autoStart: true,
    },
  },
}
```

### Sync flow

```typescript
// src/lib/sync/cameraSync.ts

export async function runSync(): Promise<void> {
  // Guard: Wi-Fi only
  const net = await Network.getStatus()
  if (net.connectionType !== 'wifi') return

  // Guard: user must be authenticated
  const session = await supabase.auth.getSession()
  if (!session.data.session) return

  // Load last sync timestamp
  const { value } = await Preferences.get({ key: 'lastSyncedAt' })
  const since = value ? new Date(value) : new Date(0)

  // Read camera roll (Capacitor Filesystem)
  const media = await getNewMediaSince(since)
  if (!media.length) return

  // Batch hash check (deduplication)
  const hashes = await Promise.all(media.map(m => hashFile(m.path)))
  const { existing } = await api.post<{ existing: string[] }>('/api/sync', { hashes })
  const toUpload = media.filter((_, i) => !existing.includes(hashes[i]))

  // Upload each new file
  for (const item of toUpload) {
    await uploadFile(item, hashes[media.indexOf(item)])
  }

  // Save sync timestamp
  await Preferences.set({ key: 'lastSyncedAt', value: new Date().toISOString() })
}

// Hash: SHA-256 of full file using Web Crypto API
async function hashFile(path: string): Promise<string> {
  const { data } = await Filesystem.readFile({ path, encoding: Encoding.UTF8 })
  const buf = Uint8Array.from(atob(data as string), c => c.charCodeAt(0))
  const hash = await crypto.subtle.digest('SHA-256', buf)
  return Array.from(new Uint8Array(hash)).map(b => b.toString(16).padStart(2, '0')).join('')
}
```

### Sync triggers

```typescript
// src/hooks/useSync.ts
// Call this hook in the root gallery layout

export function useSync() {
  useEffect(() => {
    // 1. On mount / app resume
    runSync()
    App.addListener('resume', runSync)

    // 2. On Wi-Fi reconnect
    Network.addListener('networkStatusChange', ({ connectionType }) => {
      if (connectionType === 'wifi') runSync()
    })

    return () => { App.removeAllListeners() }
  }, [])
}
```

---

## PWA Configuration

```typescript
// vite.config.ts (used for Capacitor web build)
VitePWA({
  registerType: 'autoUpdate',
  workbox: {
    globPatterns: ['**/*.{js,css,html,ico,png,svg,webp,woff2}'],
    runtimeCaching: [
      {
        urlPattern: /\/api\/photos(\?.*)?$/,
        handler: 'NetworkFirst',
        options: {
          cacheName: 'api-photos',
          networkTimeoutSeconds: 5,
          expiration: { maxEntries: 20, maxAgeSeconds: 3600 },
        },
      },
      {
        // R2 thumbnails — cache aggressively
        urlPattern: ({ url }) => url.hostname.includes('r2.dev'),
        handler: 'CacheFirst',
        options: {
          cacheName: 'r2-thumbnails',
          expiration: { maxEntries: 2000, maxAgeSeconds: 60 * 60 * 24 * 60 },
        },
      },
    ],
  },
  manifest: {
    name:             'The Lucid Gallery',
    short_name:       'Lucid',
    description:      'Your personal cloud gallery',
    theme_color:      '#faf9fe',
    background_color: '#faf9fe',
    display:          'standalone',
    orientation:      'portrait-primary',
    start_url:        '/photos',
    icons: [
      { src: '/icons/icon-192.png', sizes: '192x192', type: 'image/png' },
      { src: '/icons/icon-512.png', sizes: '512x512', type: 'image/png' },
      { src: '/icons/icon-512.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' },
    ],
  },
})
```

---

## IndexedDB Cache

```typescript
// src/lib/cache/photoCache.ts
import { openDB } from 'idb'

const DB_NAME    = 'lucid-gallery-cache'
const DB_VERSION = 1

export const db = openDB(DB_NAME, DB_VERSION, {
  upgrade(db) {
    // Photos store — keyed by id, indexed by taken_at
    const photos = db.createObjectStore('photos', { keyPath: 'id' })
    photos.createIndex('taken_at', 'taken_at')
    photos.createIndex('owner_id', 'owner_id')

    // Key-value meta store
    db.createObjectStore('meta', { keyPath: 'key' })
    // Keys used:
    // 'nextCursor'     → string | null
    // 'lastFetchedAt'  → ISO string
    // 'totalCount'     → number
  },
})

// On app start: load from IndexedDB first for instant render
// Then fetch from API and merge (add new, remove deleted)
export async function getCachedPhotos(): Promise<Photo[]> {
  return (await db).getAll('photos')
}

export async function upsertPhotos(photos: Photo[]): Promise<void> {
  const tx = (await db).transaction('photos', 'readwrite')
  await Promise.all(photos.map(p => tx.store.put(p)))
  await tx.done
}
```

---

## State Management (Zustand)

```typescript
// src/stores/uploadStore.ts
interface UploadStore {
  queue:      UploadItem[]
  isUploading: boolean
  addFiles:   (files: File[]) => void
  updateItem: (id: string, patch: Partial<UploadItem>) => void
  clearDone:  () => void
}

// src/stores/photoStore.ts
interface PhotoStore {
  groups:     DateGroup[]
  total:      number
  cursor:     string | null
  isLoading:  boolean
  setGroups:  (groups: DateGroup[]) => void
  addGroup:   (group: DateGroup) => void
  updatePhoto:(id: string, patch: Partial<Photo>) => void
  removePhoto:(id: string) => void
}

// src/stores/authStore.ts
interface AuthStore {
  user:       Profile | null
  isLoading:  boolean
  setUser:    (user: Profile | null) => void
}
```

---

## Performance Rules

1. **Never render more than 2 viewport-heights of DOM nodes.** Use `@tanstack/virtual` for the DateGroup list.
2. **Always use Cloudflare-resized thumbnails**, never the original file URL, in the grid.
3. **Lazy load images** with `loading="lazy"` + native IntersectionObserver.
4. **Blurhash first** — show blurhash placeholder before any network request for the image.
5. **Optimistic updates** — when user marks a favourite or moves to trash, update UI instantly, then sync with API. Roll back on error.
6. **Prefetch next page** when user is within 3 date groups of the end of the list.
7. **Debounce search input** 300ms before calling `/api/photos/search`.
8. **Batch photo metadata** — group API calls, never call API per-photo.

---

## Auth Forms Security

```tsx
// Login + Register forms use react-hook-form + zod
// All inputs: autocomplete attributes set correctly
//   email: autocomplete="email"
//   password: autocomplete="current-password"
//   new password: autocomplete="new-password"

// Anti-XSS: never use dangerouslySetInnerHTML
// Never store sensitive data in localStorage — use httpOnly cookies (Supabase SSR)
// CSRF: Supabase session cookies are SameSite=Lax by default

// Error messages: generic for auth failures
// NEVER say "email not found" or "wrong password" separately
// ALWAYS say: "Invalid email or password"
```

---

## Build Commands

```bash
# Development
npm run dev

# Build for web (PWA)
npm run build

# Capacitor: sync web build to native projects
npx cap sync

# Run on iOS simulator
npx cap run ios

# Run on Android emulator  
npx cap run android

# Open in Xcode (for App Store build)
npx cap open ios

# Open in Android Studio (for Play Store build)
npx cap open android
```
