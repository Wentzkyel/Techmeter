# TechMeter

TechMeter is a free beta web app for technicians who want a private productivity cockpit. It is built for browser use on a shop computer, with mobile support for quick checks.

Tagline: Control your time. Own your day.

## What Is Included

- Next.js app with TypeScript
- Supabase email/password login
- Signup protected by `BETA_ACCESS_CODE`
- Private per-user profiles, jobs, work days, and feedback
- Supabase Row Level Security policies
- Simple cockpit dashboard: Active Job, Clocked, Paid, Jobs, Efficiency, optional Earnings
- Quick Start with dropdowns and optional advanced details
- Job history with edit and delete
- Settings for Flat Rate, Hourly, and Salary pay setup
- Feedback form
- End of Day Review

## Local Setup

1. Install Node.js.

2. Enable pnpm:

```bash
corepack enable
```

3. Install dependencies:

```bash
pnpm install
```

If pnpm asks about approving dependency build scripts, approve the listed packages, then run `pnpm install` again.

4. Create your local environment file:

```bash
copy .env.example .env.local
```

5. Fill in `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
BETA_ACCESS_CODE=OWNYOURDAY
```

6. Start the app:

```bash
pnpm dev
```

7. Open:

```text
http://localhost:3000
```

## Supabase Setup

1. Create a new Supabase project.

2. Go to Project Settings, then API.

3. Copy:

- Project URL into `NEXT_PUBLIC_SUPABASE_URL`
- anon public key into `NEXT_PUBLIC_SUPABASE_ANON_KEY`

4. Go to SQL Editor.

5. Open `supabase/schema.sql`.

6. Run the full SQL script.

7. In Authentication, enable email/password signups.

8. For easiest beta testing, you can temporarily turn off email confirmation. If email confirmation stays on, users may need to confirm by email before logging in.

## GitHub Setup

1. Create a new GitHub repo.

2. In this project folder, run:

```bash
git init
git add .
git commit -m "Initial TechMeter beta app"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

## Vercel Deployment

1. Push the project to GitHub.

2. In Vercel, choose New Project.

3. Import the GitHub repo.

4. Add Environment Variables:

```text
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
BETA_ACCESS_CODE
```

5. Set `BETA_ACCESS_CODE` to the code you want beta users to enter.

6. Deploy.

7. After deploy, create a test account using the beta code.

## Notes

- There is no Stripe or payment flow yet.
- Deleted jobs are soft-deleted with `deleted_at` and hidden from normal views, reports, and dashboard stats.
- Earnings are hidden by default. Techs can enable earnings in Settings.
- Salary mode does not estimate per-job dollars yet; it shows "Salary mode" when earnings are enabled.
