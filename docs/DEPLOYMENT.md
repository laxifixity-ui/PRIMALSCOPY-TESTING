# Deployment (Vercel Hobby)

The site is host-neutral; these are the steps for Vercel's free Hobby plan.

## 1. Import the project
1. Vercel → **Add New… → Project** → import the GitHub repository.
2. **Root Directory:** `apps/web` (Vercel detects Next.js and the pnpm workspace).
3. Leave build and install commands on their defaults.
4. Functions run in **Dublin (`dub1`)** (`apps/web/vercel.json`), next to the Supabase database (eu-west-1).
5. **Production branch:** the repository's default branch. Make sure it contains the latest work.

## 2. Environment variables
Vercel → Project → **Settings → Environment Variables**, for *Production* (and *Preview* if previews should work).
Values marked SECRET are typed into Vercel only — never into chat, email or the repository.

| Variable | Where the value comes from |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | `https://<your domain>` (until then, the `*.vercel.app` address Vercel gives you) |
| `NEXT_PUBLIC_PUBLIC_MEDIA_URL` | `https://pub-e0a4fa9f991b4553a71e25a849f640e2.r2.dev` (later: a custom media domain) |
| `NEXT_PUBLIC_SUPABASE_URL` | `https://jwjbwkhpbikqgiryctgp.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase → Project Settings → API Keys → **publishable** key |
| `DATABASE_URL` (SECRET) | Supabase → **Connect** → *Transaction pooler* connection string, with the database password filled in |
| `R2_ACCOUNT_ID` | `15fd1d91e6b5331e271512a4ab588e90` |
| `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` (SECRET) | Cloudflare → R2 → **Manage API tokens** → *Create Account API token* → permission **Object Read & Write**, limited to bucket `oed-private` |
| `R2_PRIVATE_BUCKET` | `oed-private` |
| `CREDENTIAL_PEPPER` (SECRET) | 32+ random characters (e.g. from a password manager's generator). Set once, never change: changing it invalidates every gallery password and PIN |
| `RESEND_API_KEY` (SECRET) | Resend → API Keys → *Sending access* (after the domain is verified) |
| `EMAIL_FROM` | e.g. `OED CONCEPT <studio@your-domain>` (domain verified in Resend) |
| `EMAIL_REPLY_TO`, `ADMIN_NOTIFICATION_EMAIL` | the studio inbox |

Never set `OED_ADMIN_DEV_BYPASS`, `OED_ENABLE_ADMIN_PREVIEW` or `OED_ENABLE_DESIGN_SYSTEM` on Vercel.

## 3. After the first deploy
- R2 CORS on `oed-private`: allow `PUT` from the production origin (admin uploads).
- Supabase → Authentication → URL Configuration: set the Site URL to the production address.
- Sign in at `/admin`, set up the authenticator app, then run a full gallery test (upload, publish, unlock, download, revoke) and a large "Download all".
- Database migrations are applied separately (`pnpm db:migrate`), not by the Vercel build. All current migrations (0001–0003) are already applied.
