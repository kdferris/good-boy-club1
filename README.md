# good-
boy-club1

# Good Boy Club 🐾

A pink-and-black shared points app for two club members, with separate logins, admin controls, reward goals, and live point history.

## Important architecture note
GitHub stores the code. Supabase provides accounts, permissions, shared online data, and realtime updates. Deploy the frontend on Vercel (or Netlify); GitHub Pages alone cannot securely provide the database/auth features.

## Setup
1. Create a free project at https://supabase.com.
2. In Supabase, open **SQL Editor**, paste all of `supabase/schema.sql`, and run it.
3. In Supabase **Project Settings → API**, copy the Project URL and anon/public key.
4. Copy `.env.example` to `.env` and fill in those two values. Never put a service-role key in the frontend.
5. In Supabase **Authentication → Providers → Email**, decide whether to require email confirmation. For easiest first test, you can disable confirmation temporarily.
6. Run locally:
   ```bash
   npm install
   npm run dev
   ```
7. Create the first account (Bella) and the second account (you). Both start as regular members.
8. In Supabase **Table Editor → profiles**, change Bella's `role` to `admin`. Leave your role as `member`.
9. Push this project to the GitHub repository `kdferris/good-boy-club`.
10. Import that GitHub repository into Vercel. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as Environment Variables, then deploy. Share the resulting Vercel URL with Bella.

## GitHub upload
Extract the ZIP, open the folder in a terminal, then:
```bash
git init
git add .
git commit -m "Build Good Boy Club"
git branch -M main
git remote add origin https://github.com/kdferris/good-boy-club.git
git push -u origin main
```
If the repo already contains a README or other files, clone the repo first and copy these project files into that cloned folder instead of running `git init`.

## Roles and safeguards
- Both users have separate email/password logins.
- Only the account whose profile role is `admin` can add/deduct points or create rewards.
- Every point change requires a reason and records the acting account and timestamp.
- Deducting points asks for confirmation.
- Reward redemption deducts points and records the reward name in history.
- The public anon key is intended for frontend use; database row-level security is what protects admin actions. Never expose the Supabase service-role key.
