# Quick start

This guide takes you from a fresh clone to a running WealthNest with your own Supabase backend in about ten minutes.

## Prerequisites

- Node.js 20 or newer
- A free [Supabase](https://supabase.com) account

## 1. Create the Supabase project

1. In Supabase, click **New project**, give it a name (for example `wealthnest`), set a database password and choose the nearest region.
2. Wait a minute or two for the project to be ready.

## 2. Create the database

1. Open **SQL Editor** and click **New query**.
2. Paste the whole of [`supabase_schema.sql`](../supabase_schema.sql) and click **Run**.
3. You should see `Success. No rows returned`.

The script is safe to run again. It creates the `profiles`, `vaults`, `transactions` and `goals` tables with row-level security, a sign-up trigger that gives every new user a profile, a unique 6-digit WealthNest ID and three empty vaults, and the atomic PostgreSQL functions behind peer-to-peer transfers, vault-to-vault transfers, goal allocation and the parking incentive.

## 3. Connect the app

1. In Supabase, open **Project Settings > API** and copy the **Project URL** and the **anon public** key.
2. In the project folder:

   ```bash
   cp .env.example .env
   ```

3. Fill in `.env`:

   ```bash
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-public-key
   ```

The anon key is designed to be public; row-level security in the database is what protects each user's data. Never put the `service_role` key in the frontend.

## 4. Run it

```bash
npm install
npm run dev
```

Open http://localhost:5000, choose **Sign Up**, and after logging in you'll land on the dashboard with three vaults at $0.00.

## 5. Try the features

- Open the **Micro-Savings Vault** and deposit an amount.
- Move money into the **Emergency Vault** or **Pension Nest** with their transfer buttons.
- Send money to another user with **Transfer Money**, using their 6-digit WealthNest ID or email.
- Create a goal on **Smart Goals** and allocate funds to it.
- Ask **WealthAI** for your balance.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| "Unable to load your vaults" after sign-up | The schema hasn't been run. Run `supabase_schema.sql` in the SQL Editor. |
| "Could not find the table" | Same as above. |
| Sign-up works but you can't log in | Email confirmation is on. Confirm the email, or turn off **Authentication > Providers > Email > Confirm email** while testing. |
| A blank page or a Supabase URL error | `.env` is missing or misnamed. Restart `npm run dev` after editing it. |
| Port 5000 is already in use | Stop the other process, or change `server.port` in `vite.config.js`. |

See [DATABASE_SETUP.md](DATABASE_SETUP.md) for more detail on the database, and the feature notes in this folder for how each vault works.
