# PROMPT 01 — DATABASE
# The Lucid Gallery · Supabase / PostgreSQL

> Feed this file to Claude Code when working on anything database-related:
> schema, migrations, RLS policies, indexes, or Supabase config.

---

## Stack

- **Provider:** Supabase (PostgreSQL 15)
- **Auth:** Supabase Auth (email + password only)
- **ORM:** None — use Supabase client (`@supabase/supabase-js`) with typed queries
- **Migrations:** Supabase CLI (`supabase/migrations/`)
- **MCP:** Supabase MCP server is connected — use it to inspect schema and run queries directly

---

## User & Auth Model

Supabase Auth manages `auth.users`. We extend it with a `profiles` table.

**Account approval flow:**
1. User registers via `/register` — account is created in `auth.users`
2. A corresponding `profiles` row is created with `status = 'pending'`
3. Admin reviews pending users in the admin panel
4. Admin approves → `status = 'active'` → user can log in
5. Admin rejects → `status = 'rejected'` → user sees a rejection message

**Role system:**
- `role = 'admin'` — full access, can manage users, view all activity logs
- `role = 'user'` — can only see and manage their own photos

---

## Full Migration

File: `supabase/migrations/001_initial.sql`

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================
create extension if not exists "pgcrypto";
create extension if not exists "pg_trgm"; -- for ILIKE search performance

-- ============================================================
-- PROFILES
-- ============================================================
create table public.profiles (
  id               uuid primary key references auth.users(id) on delete cascade,
  display_name     text not null,
  email            text not null,
  avatar_url       text,
  role             text not null default 'user' check (role in ('admin', 'user')),
  status           text not null default 'pending' check (status in ('pending', 'active', 'rejected')),
  storage_used     bigint not null default 0,    -- bytes, updated on upload/delete
  upload_count     int not null default 0,
  last_active_at   timestamptz,
  created_at       timestamptz not null default now(),
  updated_at       timestamptz not null default now()
);

-- Auto-create profile on user signup
create or replace function public.handle_new_user()
returns trigger language plpgsql security definer set search_path = public as $$
begin
  insert into public.profiles (id, email, display_name, status)
  values (
    new.id,
    new.email,
    coalesce(new.raw_user_meta_data->>'display_name', split_part(new.email, '@', 1)),
    'pending'
  );
  return new;
end;
$$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_new_user();

-- ============================================================
-- PHOTOS
-- ============================================================
create table public.photos (
  id             uuid primary key default gen_random_uuid(),
  owner_id       uuid not null references public.profiles(id) on delete cascade,
  file_key       text not null unique,       -- R2 object key: "photos/{owner_id}/{uuid}.jpg"
  thumb_key      text,                       -- R2 key: "thumbs/{owner_id}/{uuid}.webp"
  original_name  text not null,              -- original filename from upload
  file_hash      text not null,              -- SHA-256 of full file, for deduplication
  file_size      bigint not null,            -- bytes
  mime_type      text not null
                   check (mime_type in (
                     'image/jpeg','image/png','image/webp','image/heic',
                     'image/gif','image/tiff','video/mp4','video/quicktime',
                     'video/x-msvideo','video/webm'
                   )),
  width          int,
  height         int,
  duration_sec   float,                      -- video duration
  blurhash       text,                       -- e.g. "LGF5?xYk^6#M@-5c,1J5@[or[Q6"
  taken_at       timestamptz,                -- from EXIF DateTimeOriginal; fallback: created_at
  created_at     timestamptz not null default now(),
  latitude       float,
  longitude      float,
  device_model   text,
  is_favourite   boolean not null default false,
  is_deleted     boolean not null default false,  -- soft delete → trash
  deleted_at     timestamptz,                -- set when is_deleted = true
  is_hidden      boolean not null default false,
  shared_token   text unique,                -- set when user creates a public share link
  shared_at      timestamptz
);

-- ============================================================
-- ALBUMS
-- ============================================================
create table public.albums (
  id             uuid primary key default gen_random_uuid(),
  owner_id       uuid not null references public.profiles(id) on delete cascade,
  name           text not null,
  description    text,
  cover_photo_id uuid references public.photos(id) on delete set null,
  photo_count    int not null default 0,     -- maintained by trigger
  created_at     timestamptz not null default now(),
  updated_at     timestamptz not null default now()
);

create table public.album_photos (
  album_id   uuid not null references public.albums(id) on delete cascade,
  photo_id   uuid not null references public.photos(id) on delete cascade,
  added_at   timestamptz not null default now(),
  primary key (album_id, photo_id)
);

-- ============================================================
-- UPLOAD LOGS (for admin panel)
-- ============================================================
create table public.upload_logs (
  id           uuid primary key default gen_random_uuid(),
  user_id      uuid not null references public.profiles(id) on delete cascade,
  photo_id     uuid references public.photos(id) on delete set null,
  file_name    text not null,
  file_size    bigint not null,
  mime_type    text not null,
  status       text not null check (status in ('success', 'failed', 'rejected')),
  error_msg    text,
  ip_address   inet,
  user_agent   text,
  created_at   timestamptz not null default now()
);

-- ============================================================
-- RATE LIMIT TRACKING (brute force protection)
-- ============================================================
create table public.login_attempts (
  id           uuid primary key default gen_random_uuid(),
  ip_address   inet not null,
  email        text,
  attempted_at timestamptz not null default now(),
  success      boolean not null default false
);

-- ============================================================
-- INDEXES
-- ============================================================
-- Photos: most common queries
create index idx_photos_owner_taken   on public.photos (owner_id, taken_at desc) where is_deleted = false;
create index idx_photos_owner_fav     on public.photos (owner_id, is_favourite) where is_favourite = true and is_deleted = false;
create index idx_photos_trash         on public.photos (owner_id, deleted_at desc) where is_deleted = true;
create index idx_photos_hash          on public.photos (file_hash);
create index idx_photos_shared_token  on public.photos (shared_token) where shared_token is not null;
create index idx_photos_taken_at      on public.photos (taken_at desc);

-- Search: trigram index for ILIKE on original_name
create index idx_photos_name_trgm     on public.photos using gin (original_name gin_trgm_ops);

-- Album search
create index idx_albums_name_trgm     on public.albums using gin (name gin_trgm_ops);

-- Admin queries
create index idx_upload_logs_user     on public.upload_logs (user_id, created_at desc);
create index idx_login_attempts_ip    on public.login_attempts (ip_address, attempted_at desc);
create index idx_profiles_status      on public.profiles (status);

-- ============================================================
-- TRIGGERS
-- ============================================================

-- Update album photo_count when album_photos changes
create or replace function update_album_count()
returns trigger language plpgsql as $$
begin
  if TG_OP = 'INSERT' then
    update public.albums set photo_count = photo_count + 1, updated_at = now()
    where id = NEW.album_id;
  elsif TG_OP = 'DELETE' then
    update public.albums set photo_count = greatest(photo_count - 1, 0), updated_at = now()
    where id = OLD.album_id;
  end if;
  return null;
end;
$$;

create trigger trg_album_count
  after insert or delete on public.album_photos
  for each row execute procedure update_album_count();

-- Update profile storage_used and upload_count when photos change
create or replace function update_profile_storage()
returns trigger language plpgsql as $$
begin
  if TG_OP = 'INSERT' then
    update public.profiles
    set storage_used = storage_used + NEW.file_size,
        upload_count = upload_count + 1,
        updated_at   = now()
    where id = NEW.owner_id;
  elsif TG_OP = 'DELETE' then
    update public.profiles
    set storage_used = greatest(storage_used - OLD.file_size, 0),
        upload_count = greatest(upload_count - 1, 0),
        updated_at   = now()
    where id = OLD.owner_id;
  end if;
  return null;
end;
$$;

create trigger trg_profile_storage
  after insert or delete on public.photos
  for each row execute procedure update_profile_storage();

-- Auto-set deleted_at when is_deleted flips to true
create or replace function set_deleted_at()
returns trigger language plpgsql as $$
begin
  if NEW.is_deleted = true and OLD.is_deleted = false then
    NEW.deleted_at = now();
  elsif NEW.is_deleted = false and OLD.is_deleted = true then
    NEW.deleted_at = null;
  end if;
  return NEW;
end;
$$;

create trigger trg_set_deleted_at
  before update on public.photos
  for each row execute procedure set_deleted_at();

-- ============================================================
-- ROW LEVEL SECURITY
-- ============================================================

-- profiles
alter table public.profiles enable row level security;

create policy "Users read own profile"
  on public.profiles for select
  using (auth.uid() = id);

create policy "Admin reads all profiles"
  on public.profiles for select
  using (
    exists (select 1 from public.profiles p where p.id = auth.uid() and p.role = 'admin')
  );

create policy "Users update own profile"
  on public.profiles for update
  using (auth.uid() = id)
  with check (auth.uid() = id and role = (select role from public.profiles where id = auth.uid()));
  -- Prevents users from promoting themselves to admin

create policy "Admin updates any profile"
  on public.profiles for update
  using (
    exists (select 1 from public.profiles p where p.id = auth.uid() and p.role = 'admin')
  );

-- photos
alter table public.photos enable row level security;

create policy "Users read own non-deleted photos"
  on public.photos for select
  using (auth.uid() = owner_id and is_hidden = false);

create policy "Users insert own photos"
  on public.photos for insert
  with check (
    auth.uid() = owner_id
    and exists (select 1 from public.profiles p where p.id = auth.uid() and p.status = 'active')
  );

create policy "Users update own photos"
  on public.photos for update
  using (auth.uid() = owner_id)
  with check (auth.uid() = owner_id);

create policy "Users delete own photos"
  on public.photos for delete
  using (auth.uid() = owner_id);

create policy "Admin reads all photos"
  on public.photos for select
  using (
    exists (select 1 from public.profiles p where p.id = auth.uid() and p.role = 'admin')
  );

-- Public share access (no auth required for shared photos)
create policy "Anyone reads shared photo"
  on public.photos for select
  using (shared_token is not null and is_deleted = false and is_hidden = false);

-- albums
alter table public.albums enable row level security;

create policy "Users manage own albums"
  on public.albums for all
  using (auth.uid() = owner_id)
  with check (auth.uid() = owner_id);

-- album_photos
alter table public.album_photos enable row level security;

create policy "Users manage own album photos"
  on public.album_photos for all
  using (
    exists (select 1 from public.albums a where a.id = album_id and a.owner_id = auth.uid())
  );

-- upload_logs
alter table public.upload_logs enable row level security;

create policy "Users read own logs"
  on public.upload_logs for select
  using (auth.uid() = user_id);

create policy "Admin reads all logs"
  on public.upload_logs for select
  using (
    exists (select 1 from public.profiles p where p.id = auth.uid() and p.role = 'admin')
  );

create policy "Backend inserts logs"
  on public.upload_logs for insert
  with check (true); -- guarded at API layer

-- login_attempts: backend only (service role), no RLS needed
alter table public.login_attempts enable row level security;
create policy "Admin reads login attempts"
  on public.login_attempts for select
  using (
    exists (select 1 from public.profiles p where p.id = auth.uid() and p.role = 'admin')
  );

-- ============================================================
-- TRASH AUTO-PURGE FUNCTION
-- Permanently deletes photos that have been in trash > 30 days
-- Call this via a Supabase Edge Function cron job
-- ============================================================
create or replace function purge_old_trash()
returns setof uuid language sql security definer as $$
  delete from public.photos
  where is_deleted = true
    and deleted_at < now() - interval '30 days'
  returning id;
$$;
```

---

## Security Rules — Database Layer

### Injection prevention
- **Never** use string interpolation to build queries. Always use parameterised Supabase client calls (`.eq()`, `.match()`, `.filter()`).
- The Supabase client escapes all parameters automatically — never bypass it with `.rpc()` raw SQL unless absolutely required, and even then use `$1` placeholders.
- Validate and sanitise all user input at the API layer **before** it reaches any DB call.

### RLS enforcement
- All tables have RLS enabled. The `anon` key can only reach rows explicitly permitted.
- Use the **service role key only** inside API route handlers (server-side). Never expose it to the client.
- The `anon` key is safe to ship in the frontend — it cannot bypass RLS.

### Admin role protection
- The `role` column in `profiles` cannot be set by users — the RLS `with check` clause prevents self-promotion.
- Only the service role (server-side API) can update `role`.
- Implement a separate `POST /api/admin/users/[id]/role` route (admin only, validated server-side) for role changes.

### Brute force protection
- The `login_attempts` table records every login attempt with IP and timestamp.
- If an IP has more than **10 failed attempts in 15 minutes**, block the next attempt at the API layer and return a 429.
- Clean up old login_attempts rows via a daily cron (delete where `attempted_at < now() - interval '1 day'`).

---

## Supabase Project Setup Checklist

```
1. Create project at supabase.com
2. Run migration: supabase db push
3. Authentication → Settings:
   - Disable "Enable email confirmations" (admin approves manually)
   - Set Site URL to your Vercel domain
   - Add redirect URLs: https://yourdomain.com/auth/callback
4. Authentication → Providers: Email only (disable all others)
5. Create first admin user:
   - Register via /register
   - In SQL editor: UPDATE profiles SET role='admin', status='active' WHERE email='your@email.com';
6. Copy Project URL + anon key → .env.local
7. Copy service role key → .env.local (never commit this)
```

---

## Search Query Pattern

```sql
-- Medium search: filename, date, album name
-- Use from API layer only, never raw from client

select p.* from public.photos p
where p.owner_id = $1
  and p.is_deleted = false
  and (
    p.original_name ilike '%' || $2 || '%'
    or to_char(p.taken_at, 'DD Month YYYY') ilike '%' || $2 || '%'
    or exists (
      select 1 from public.album_photos ap
      join public.albums a on a.id = ap.album_id
      where ap.photo_id = p.id
        and a.name ilike '%' || $2 || '%'
    )
  )
order by p.taken_at desc
limit 50;
```
