# Cemiloo

**Point-of-sale and bookkeeping PWA for snack businesses.**

![Next.js](https://img.shields.io/badge/Next.js-1D4ED8?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-2563EB?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3B82F6?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1E3A8A?style=for-the-badge&logo=supabase&logoColor=white)

<p align="center">
  <img src="assets/preview.png" alt="Cemiloo preview" width="280" />
</p>

## ✨ Key Features

- **Dashboard** with sales, expenses, and net profit for today, the last 7 days, or this month
- **Fast POS** with a multi-product cart, cash and QRIS payments, and printable receipts
- **Product management** with categories and automatic margin calculation
- **Expense tracking** with quick amount buttons
- **Reports** with date filters and CSV or Excel export
- **Transaction history** that restores stock when a sale is cancelled

## 🛠 Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Styling:** Tailwind CSS
- **Backend:** Supabase (PostgreSQL with triggers, and Auth)
- **PWA:** Web App Manifest and service worker, installable and offline-ready

## 🚀 Getting Started

**Prerequisites:** Node.js 18.18 or newer, and a Supabase project.

```bash
git clone https://github.com/byluckyy17/Cemiloo.git
cd Cemiloo
npm install
```

1. Copy the environment template and fill in your Supabase credentials:

   ```bash
   cp .env.local.example .env.local
   ```

2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. Start the dev server and open [http://localhost:3000](http://localhost:3000):

   ```bash
   npm run dev
   ```

## 🔗 Links

- **Repository:** [github.com/byluckyy17/Cemiloo](https://github.com/byluckyy17/Cemiloo)
- **Related projects:** [SakuSales](https://github.com/byluckyy17/SakuSales) · [Patungin](https://github.com/byluckyy17/Patungin) · [Fintrack](https://github.com/byluckyy17/Fintrack)
