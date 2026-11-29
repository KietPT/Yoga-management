# Yoga Studio Manager — Production v1

Production-oriented static web app for one studio owner. Frontend is hosted on Cloudflare Pages; authentication and PostgreSQL are provided by Supabase.

## Included

- Email/password owner login with persistent Supabase Auth session.
- Owner-only authorization enforced by PostgreSQL Row Level Security (RLS).
- Student CRUD (create/update, search, status, contact details).
- Course enrollments (8/12 sessions, custom price, fixed/flexible/both schedule mode, off/preserve metadata).
- Individual class sessions; optional weekly repetition for 8 weeks; max 2 students per date/start-time enforced in the database.
- Attendance states: scheduled, completed, excused absence, unexcused absence, cancelled. Only `completed` consumes a course session; absences preserve remaining sessions.
- Lesson notes and absence reasons.
- Payments per enrollment, including partial payments and outstanding balance calculation.
- JSON export for a manual backup.

## 0. Requirements and security notes

- A Supabase project on the Free plan.
- A Cloudflare account.
- A GitHub repository (recommended for repeatable deploys) or Cloudflare Pages Direct Upload.
- Never put Supabase `service_role` / secret key in `config.js`, HTML, JavaScript, GitHub, or Cloudflare Pages environment variables exposed to the browser. The frontend uses only the project URL and publishable/anon key; RLS protects the data.
- This version provisions one owner. Public signup is not part of the app.
- Free plans have limits and may change. Supabase Free projects can be paused after inactivity and do not include automatic database backups. Export JSON regularly and create database exports before important changes.

## 1. Create Supabase project

1. Create a project at https://supabase.com/dashboard.
2. Save the database password in a password manager. It is not needed by the frontend.
3. In **Project Settings → API** (or **Connect**), copy:
   - Project URL
   - Publishable key (preferred) or legacy `anon` public key
4. Open **SQL Editor → New query**.
5. Paste and run the complete file `supabase/migrations/202611290001_initial_schema.sql`.
6. Confirm the tables `profiles`, `students`, `enrollments`, `class_sessions`, `payments` exist under **Table Editor**.

### Provision the single owner

1. In Supabase **Authentication → Users**, choose **Add user / Create new user**.
2. Enter the owner's email and a strong password. Confirm the email if the dashboard offers that option.
3. Copy the new user's UUID from the Users table.
4. In SQL Editor, run the following statement after replacing the UUID and display name:

```sql
insert into public.profiles (user_id, display_name, role)
values ('PASTE-AUTH-USER-UUID-HERE', 'Yoga Studio Owner', 'owner');
```

5. In **Authentication → Settings → User Signups**, disable public signups / new user registration. Continue creating any future authorized accounts manually in the Supabase dashboard; this app's RLS currently recognizes only users with an owner profile.
6. In **Authentication → URL Configuration**, set the Site URL to your final Cloudflare Pages URL, for example `https://your-yoga-app.pages.dev`. Add the same URL and the preview URLs you actually use to Redirect URLs. This project currently uses email/password sign-in, not OAuth redirects, but correct Site URL configuration is still recommended.

### Verify RLS

The migration enables RLS on all five tables. `profiles` allows an owner to read only their own profile. Studio tables allow CRUD only when `public.is_owner()` confirms the authenticated user has an owner profile. Anonymous users have no table privileges. Do not add broad `anon` policies.

## 2. Configure the frontend

Edit `config.js`:

```js
window.YOGA_CONFIG = {
  SUPABASE_URL: 'https://YOUR-PROJECT-REF.supabase.co',
  SUPABASE_ANON_KEY: 'YOUR_PUBLISHABLE_OR_ANON_KEY'
};
```

The publishable/anon key is designed to be public in browser apps. The security boundary is RLS, not key secrecy. Never use the `service_role` key here.

## 3. Deploy to Cloudflare Pages (Free)

### Recommended: Git integration

1. Create a private GitHub repository and upload the contents of this folder (the files inside `yoga-studio-production`, not the parent folder).
2. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository.
4. Framework preset: **None**.
5. Build command: leave empty (or use `exit 0` if the dashboard requires a command).
6. Build output directory: `/` (repository root).
7. Deploy. Cloudflare will provide a `*.pages.dev` URL.
8. Add the final URL to Supabase Authentication URL Configuration.

### Alternative: Direct Upload

For a quick first deploy, use **Workers & Pages → Create → Pages → Direct Upload** and upload the contents of this folder. To update later, upload a new version or switch to Git integration.

## 4. Smoke test before using real student data

1. Open the Cloudflare URL in a private/incognito window.
2. Confirm the login screen appears and there is no configuration warning.
3. Sign in with the owner account.
4. Create a test student, a test 8-session enrollment with a test price, one class session, mark it completed, and add a payment.
5. Confirm the completed count increments and the outstanding balance decreases.
6. Create a second student at the same date/start time; confirm a third student at that slot is rejected by the database.
7. Sign out and confirm the login screen returns. Try opening the app in another browser and sign in; records should be shared because they live in Supabase.
8. Delete test data from the app/database before entering real records.

## 5. Business rules

- A student can have multiple independent enrollments over time.
- Each enrollment is 8 or 12 sessions and stores its own custom course price.
- Schedule mode can be fixed, flexible, or both. Each real session is stored as a dated row; a fixed weekly plan can be generated for 8 weeks from the create-session dialog. The user can also create individual flexible sessions.
- One class slot is keyed by session date + start time and can contain at most two students. The database trigger enforces the limit even if two users submit at nearly the same time.
- Only `attendance_status = 'completed'` counts as a used session. Excused/unexcused absence does not consume a session. Cancelled sessions are excluded from capacity.
- Payments are linked to one enrollment. Multiple partial payments are supported.
- `off` status and off reason/date fields are stored on the enrollment; student status is separately maintained on the student profile.

## 6. Backup and operational checklist

- Use **Sao lưu JSON** while signed in to download the current app data.
- Keep backups in a secure location; they contain personal contact and payment information.
- Supabase Free does not provide automatic backups. For a production studio, export the database regularly using Supabase tooling/CLI and keep encrypted copies outside the project.
- Use a strong unique owner password and enable MFA on the Supabase account.
- Do not share the owner login. If multiple teachers are added later, implement teacher roles and row-level authorization deliberately before issuing accounts.
- Monitor Supabase usage and Cloudflare Pages limits in their dashboards. Upgrade only if actual usage requires it.

## 7. Project structure

```text
.
├── index.html
├── styles.css
├── config.js
├── app.js
├── _headers
├── README.md
└── supabase/
    └── migrations/
        └── 202611290001_initial_schema.sql
```

## Known v1 limitations

- This is a single-owner studio app; no multi-teacher roles, student portal, automated messaging, calendar sync, or online payments.
- Fixed weekly scheduling creates the next 8 dated sessions; it is not an infinite recurrence engine. You can generate another set when needed.
- The UI supports basic create/update workflows. Deletion is intentionally not exposed to reduce accidental loss; use Supabase dashboard only when you understand foreign-key effects.
- JSON export is a convenience snapshot, not a substitute for a database backup or restore procedure.
