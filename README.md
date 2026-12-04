<div align="center">

<img src="docs/images/banner.png" alt="WealthNest: an inclusive finance super-wallet. 1st Place, UAE Innovation Hackathon 2025" width="100%">

<br>

[![1st Place](https://img.shields.io/badge/%F0%9F%8F%86_1st_Place-UAE_Innovation_Hackathon_2025-D4AF37?style=for-the-badge&labelColor=1B4332)](#-the-hackathon)
[![800+ registrants](https://img.shields.io/badge/out_of-800%2B_registrants-D4AF37?style=for-the-badge&labelColor=1B4332)](#-the-hackathon)

[![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)](https://tailwindcss.com)
[![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?style=flat-square&logo=supabase&logoColor=3ECF8E)](https://supabase.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-D4AF37?style=flat-square)](LICENSE)

**Save a little every day, protect against emergencies and grow a pension, all from a phone.**

[Features](#-features) · [Screenshots](#-screenshots) · [How it works](#-how-it-works) · [Run it yourself](#-run-it-yourself) · [Docs](#-documentation)

</div>

---

## 🌍 Why WealthNest

Hundreds of millions of people, many of them migrant and informal workers, earn money but have no bank account to keep it in. Without one there's no easy way to save, no buffer for emergencies and no pension. WealthNest is a mobile-first **super-wallet** built for them: one simple app that turns small, irregular amounts into three habits that build long-term security.

<div align="center">
  <img src="docs/images/showcase.png" alt="WealthNest screens: splash, dashboard, Pension Nest, Smart Goals and WealthAI" width="100%">
</div>

## ✨ Features

<table>
<tr>
<td width="33%" valign="top">

### 💰 Micro-Savings Vault
The everyday wallet. Top up through money exchange partners or a wallet top-up, a little at a time, and use it to fund everything else.

</td>
<td width="33%" valign="top">

### 🛡️ Emergency Vault
A safety net. A small 0.5% withdrawal fee nudges people to leave it alone, and a 0.25% annual **parking incentive** rewards keeping money there. Includes a micro-insurance toggle (a UI concept).

</td>
<td width="33%" valign="top">

### 🏦 Pension Nest
Time-locked retirement savings. Pick a target year at least 10 years out; deposits lock for a year, vest over time, and a full withdrawal after 10 vested years and the target year earns a **2% bonus**.

</td>
</tr>
<tr>
<td valign="top">

### 💸 One-Click Transfers
Send money to anyone on WealthNest with their **6-digit WealthNest ID** or email, with self-transfer and balance checks.

</td>
<td valign="top">

### 🎯 Smart Goals
Name a goal (school fees, a sewing machine), set a target and allocate savings to it, with progress bars and completion badges.

</td>
<td valign="top">

### 🤖 WealthAI
A chat assistant that answers balance questions from live vault data and gives quick guidance. For the hackathon it is keyword-based, the starting point for a real AI advisor.

</td>
</tr>
</table>

Every money movement between vaults, users and goals runs as a single **atomic PostgreSQL function**, so a balance can never be debited without the matching credit and transaction record.

## 📱 Screenshots

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/screenshots/dashboard.png" width="230" alt="Dashboard"><br><sub><b>Dashboard</b>: total balance and all three vaults</sub></td>
<td align="center"><img src="docs/screenshots/transfer.png" width="230" alt="Transfer money"><br><sub><b>Transfers</b>: by WealthNest ID or email</sub></td>
<td align="center"><img src="docs/screenshots/emergency.png" width="230" alt="Emergency Vault"><br><sub><b>Emergency Vault</b>: insurance and incentive</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/pension.png" width="230" alt="Pension Nest"><br><sub><b>Pension Nest</b>: target year, lock and vesting</sub></td>
<td align="center"><img src="docs/screenshots/goals.png" width="230" alt="Smart Goals"><br><sub><b>Smart Goals</b>: progress and allocation</sub></td>
<td align="center"><img src="docs/screenshots/wealthai.png" width="230" alt="WealthAI"><br><sub><b>WealthAI</b>: balance answers in chat</sub></td>
</tr>
</table>
<sub>Screens captured from a local build with sample data.</sub>
</div>

## 🧠 How it works

```mermaid
flowchart LR
    U(["📱 User"]) --> APP["React 19 + Vite<br/>mobile-first UI"]
    APP -->|"sign up / log in"| AUTH["Supabase Auth"]
    APP -->|"reads"| DB[("PostgreSQL<br/>profiles · vaults<br/>transactions · goals")]
    APP -->|"money moves via RPC"| FN["Atomic SQL functions<br/>transfers · goals · incentives"]
    AUTH -->|"on sign-up trigger"| DB
    FN --> DB
    RLS{{"Row-level security:<br/>users only see their own rows"}} -.-> DB
```

- **Sign-up does the setup.** A database trigger creates the user's profile, a unique 6-digit WealthNest ID and their three empty vaults.
- **Row-level security everywhere.** Every table is locked so each user can read and change only their own rows; the browser only ever holds the public anon key.
- **Atomic money movement.** Peer-to-peer transfers, vault-to-vault transfers, goal allocation and the parking incentive are PostgreSQL functions that validate balances and write every side of the transaction in one step.

### Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, React Router 7, Vite 7 |
| Styling | Tailwind CSS with a custom forest-green and gold theme |
| Backend | Supabase: Auth, PostgreSQL, row-level security, RPC functions |
| Tooling | ESLint, PostCSS, Autoprefixer |

## 🚀 Run it yourself

You'll need Node.js 20+ and a free [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/parthbtw/WealthNest-Hackathon.git
cd WealthNest-Hackathon
npm install
cp .env.example .env   # add your Supabase URL and anon key
npm run dev            # http://localhost:5000
```

Then run [`supabase_schema.sql`](supabase_schema.sql) once in your Supabase SQL Editor to create the tables, policies and functions. The full walkthrough, with troubleshooting, is in **[docs/QUICK_START.md](docs/QUICK_START.md)**.

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server on port 5000 |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Lint the code with ESLint |

## 📂 Project structure

```
WealthNest-Hackathon/
├── src/
│   ├── pages/                  # Splash, Login, Signup, Dashboard, vault pages, Goals, WealthAI
│   ├── components/             # BalanceCard, ProtectedRoute
│   ├── contexts/AuthContext.jsx
│   ├── lib/supabaseClient.js   # reads VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
│   └── App.jsx                 # routes
├── supabase_schema.sql         # tables, RLS policies, triggers and RPC functions
├── docs/                       # setup guide, feature notes, images
└── public/favicon.svg
```

## 📚 Documentation

| Guide | What's inside |
| --- | --- |
| [Quick start](docs/QUICK_START.md) | Supabase setup, environment variables and troubleshooting |
| [Database setup](docs/DATABASE_SETUP.md) | Creating and checking the schema |
| [Micro-Savings deposits](docs/MICRO_SAVINGS_MODAL.md) | The deposit modal and payment-method options |
| [Deposits](docs/DEPOSIT_FEATURE.md) | How deposits update balances and transactions |
| [Withdrawals](docs/WITHDRAWAL_FEATURE.md) | Withdrawal rules and fees |
| [Pension Nest](docs/PENSION_VAULT_FEATURES.md) | Target year, lock, vesting and bonus rules |
| [Smart Goals](docs/GOALS_TABLE_SETUP.md) | The goals table and fund allocation |

## 🏆 The hackathon

WealthNest won **1st Place at the UAE Innovation Hackathon 2025**, out of more than 800 registrants. It was built solo by [Parth Kotak](https://github.com/parthbtw) in October 2025, covering the product, the React app and the Supabase database.

## 🛣️ What's next

- An installable, offline-ready PWA for low-connectivity areas
- Real deposit and cash-out rails with money exchange partners
- A genuine AI financial coach in place of the keyword-based WealthAI
- Multilingual support for the communities it is built for

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">
<br>
<sub>Built with 💚 and 🪙 for financial inclusion.</sub>
</div>
