# MY TRAVEL MANAGER — Public deployment setup

## Files
- `index.html`: app UI and Supabase Auth integration
- `config.js`: public Supabase project URL + publishable key (no secret key)

## 1. Configure Supabase client
Edit `config.js` and replace the two placeholders:
- `url`: Supabase Project URL
- `publishableKey`: Supabase Publishable key (`sb_publishable_...`)
Never place a `sb_secret_...`, `service_role`, database password, Google client secret, or SMTP password in this file or GitHub. The URL and publishable key are public browser credentials; database access is protected by RLS.

## 2. Supabase Auth URL configuration
In Supabase Dashboard → Authentication → URL Configuration:
- Site URL: `https://bb060818-prog.github.io/my-travel-manager/`
- Add the same URL to Redirect URLs.

## 3. Google login — operator setup once
1. Supabase Dashboard → Authentication → Sign In / Providers → Google: enable Google and copy the callback URL shown there.
2. Google Cloud Console → Google Auth Platform / Clients → create OAuth Client ID → Web application.
3. Authorized JavaScript origin: `https://bb060818-prog.github.io`
4. Authorized redirect URI: the exact Supabase callback URL shown in the Google provider settings (typically `https://<project-ref>.supabase.co/auth/v1/callback`).
5. Copy the Google Client ID and Client Secret into the Supabase Google provider settings only. Do not put the Google Client Secret in GitHub.
6. Save and test Google login.

## 4. Email/password login — operator setup once
Supabase hosted default SMTP is test-only and generally sends only to project team members, with a low hourly limit. For public email signup and password reset, configure a custom SMTP provider once in Supabase Dashboard → Authentication → Emails / SMTP Settings. All app users then use the app's signup form; they do not configure SMTP themselves. Keep email confirmations enabled.

## 5. Database security
The existing `travel_backups` table must have RLS enabled and a policy restricting rows to `auth.uid() = user_id`. The current app uses the signed-in user's JWT and upserts only their row. Do not grant anon access and do not expose service-role keys.

Idempotent policy SQL if you need to reapply it:
```sql
alter table public.travel_backups enable row level security;
drop policy if exists "users manage own travel backup" on public.travel_backups;
create policy "users manage own travel backup" on public.travel_backups
for all to authenticated
using (auth.uid() = user_id)
with check (auth.uid() = user_id);
grant select, insert, update, delete on public.travel_backups to authenticated;
```

## 6. GitHub Pages update
Upload/replace both `index.html` and `config.js` in the repository root and commit. GitHub Pages should redeploy automatically. Hard-refresh the site after deployment.

## Important product limitations
- This is a browser-based public MVP. Users' trip data is stored in their browser and synced to their own `travel_backups` row after login.
- Gmail booking-mail auto-reading is not enabled; current mail import is manual. A Gmail connector/API backend and consent scopes are a separate implementation.
- Background push notifications and PWA install support are not included in this auth upgrade.
- Before public launch, add CAPTCHA/rate limits, privacy policy, terms, account deletion/export, and test RLS with two separate accounts.
