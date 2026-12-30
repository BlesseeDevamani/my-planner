# My Planner

A personal planner website with sign up, log in and sync. Built on 30 December 2026.

**Website:** https://blesseedevamani.github.io/my-planner/

## What it uses (free plans)

| Part | Tool |
|---|---|
| Website code | One `index.html` (HTML, CSS, JavaScript) |
| Hosting | GitHub Pages |
| Login and database | Supabase |
| App files | `manifest.json`, `icon-192.png`, `icon-512.png` |

## What we did, start to end

1. Looked at a PDF guide for building a 2027 planner with Claude, and chose a normal website so that Claude Pro isn't needed.
2. Built the pages: Today, Health, Tracker (month and date wise), Calendar, God, Finance (365 days challenge and money saved), Vision Board, Study Tracker.
3. Added sign up, log in, forgot password, log out and a Dashboard using Supabase.
4. Created the Supabase project, added the Project URL and publishable key to `index.html`, and ran the SQL below.
5. Put the files on GitHub, turned on Pages and set the website link in Supabase.
6. Redesigned it: scenery, then a professional layout with sidebar, Settings and Edit page.
7. Added the 2027 Bible reading plan (1 Jan to 29 Jun, one chapter a day) with a checklist on the God page.
8. Renamed it to **My Planner**.
9. Added the app files. Some file names were wrong and were fixed.
10. For sharing with friends: turn off "Confirm email" in Supabase sign-in settings (check that it is off).

**Still to check:** installing as an app. The phone said "This app cannot be installed". Use **Create shortcut** until it works.

## What you can edit on the website

| What | Where |
|---|---|
| Website name, your name, colour, dark mode, banner | Settings |
| Menu names, icons, order, hide or show | Settings → Menu |
| Page and section titles | Edit page |
| Notes and checklists | + Add note / + Add checklist |
| New pages | New page |

## Update the website

1. Open the GitHub repository.
2. Add file → Upload files.
3. Upload the new file with the **same name**.
4. Commit changes, wait a few minutes, refresh.

Saved entries stay in Supabase.

## Install on phone

Open the website in Chrome → ⋮ → Add to Home screen → Install (or Create shortcut).

## Database setup (only needed for a new project)

```sql
create table if not exists public.planner (
  user_id uuid primary key references auth.users on delete cascade,
  data jsonb not null,
  updated_at timestamptz not null
);
alter table public.planner enable row level security;
drop policy if exists "own planner only" on public.planner;
create policy "own planner only" on public.planner
  for all to authenticated
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
grant select, insert, update on public.planner to authenticated;
```

## See who is using it

```sql
select u.email,
       u.created_at at time zone 'Asia/Kolkata' as signed_up,
       u.last_sign_in_at at time zone 'Asia/Kolkata' as last_login,
       p.updated_at at time zone 'Asia/Kolkata' as last_saved
from auth.users u
left join public.planner p on p.user_id = u.id
order by p.updated_at desc nulls last;
```

## Remember

- As the database owner you can read users' entries. Tell your friends.
- Never put the `secret` or `service_role` key in the website.
- Deleting a user also deletes their entries.
- A free Supabase project may pause if unused for about a week.
- Download a backup from Settings now and then.

## All links

### Website
- [My Planner](https://blesseedevamani.github.io/my-planner/)
- [manifest.json](https://blesseedevamani.github.io/my-planner/manifest.json)

### GitHub
- [Repository](https://github.com/BlesseeDevamani/my-planner)
- [Upload files](https://github.com/BlesseeDevamani/my-planner/upload/main)
- [Edit index.html](https://github.com/BlesseeDevamani/my-planner/edit/main/index.html)
- [Pages settings](https://github.com/BlesseeDevamani/my-planner/settings/pages)

### Supabase
- [Project home](https://supabase.com/dashboard/project/tjjifulnfrmcxprhsait)
- [Users list](https://supabase.com/dashboard/project/tjjifulnfrmcxprhsait/auth/users)
- [SQL Editor](https://supabase.com/dashboard/project/tjjifulnfrmcxprhsait/sql/new)
- [Sign-in settings](https://supabase.com/dashboard/project/tjjifulnfrmcxprhsait/auth/providers)
- [URL Configuration](https://supabase.com/dashboard/project/tjjifulnfrmcxprhsait/auth/url-configuration)
- [API Keys](https://supabase.com/dashboard/project/tjjifulnfrmcxprhsait/settings/api-keys)
- [Table Editor](https://supabase.com/dashboard/project/tjjifulnfrmcxprhsait/editor)
