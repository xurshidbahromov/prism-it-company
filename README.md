<div align="center">

# Prism IT

**Multilingual Corporate Website for a Global IT Company**

[![Live Site](https://img.shields.io/badge/-Live%20Site-F3F4F6?style=for-the-badge&logo=vercel&logoColor=0B0F14&labelColor=3DD68C)](https://prismit.vercel.app)
[![Next.js 16](https://img.shields.io/badge/-Next.js%2016-11161E?style=for-the-badge&logo=nextdotjs&logoColor=C9D1D9&labelColor=21262D)](#tech-stack)
[![TypeScript](https://img.shields.io/badge/-TypeScript-11161E?style=for-the-badge&logo=typescript&logoColor=C9D1D9&labelColor=21262D)](#tech-stack)
[![Tailwind v4](https://img.shields.io/badge/-Tailwind%20v4-11161E?style=for-the-badge&logo=tailwindcss&logoColor=C9D1D9&labelColor=21262D)](#tech-stack)

</div>

---

## Overview

**Prism IT** is a high-performance, trilingual corporate web platform built with **Next.js 16 App Router** and **TypeScript**. Engineered for speed, clean motion, and international reach across **English**, **Russian**, and **Uzbek** audiences.

- **Live Deployment:** [prismit.vercel.app](https://prismit.vercel.app)
- **Internationalization:** Full locale-prefixed routing (`[locale]`) with `next-intl` (`en`, `ru`, `uz`)
- **Theme & Motion:** Smooth Dark/Light mode switching (`next-themes`) paired with Framer Motion transitions
- **SEO & Observability:** Automated `sitemap.ts`, `robots.ts`, OpenGraph metadata, plus Vercel Analytics & Speed Insights

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 16 (App Router), React 19, TypeScript 5 |
| **Styling & UI** | Tailwind CSS v4, Radix UI, CVA, Lucide & React Icons |
| **Animation** | Framer Motion, `canvas-confetti` |
| **i18n & Theming** | `next-intl` (`en`, `ru`, `uz`), `next-themes` |
| **Analytics & Hosting** | Vercel Analytics, Vercel Speed Insights, Vercel Edge |

---

## Project Structure

```text
prism-it-company/
├── messages/              # Translation dictionaries (en.json, ru.json, uz.json)
├── src/
│   ├── app/
│   │   ├── [locale]/      # Localized App Router pages
│   │   ├── robots.ts      # Dynamic crawler rules
│   │   └── sitemap.ts     # Automated multilingual sitemap
│   ├── components/
│   │   ├── layout/        # Navigation, headers & footers
│   │   ├── sections/      # Modular landing & company sections
│   │   ├── providers/     # Theme & localization providers
│   │   └── ui/            # Reusable design primitives
│   ├── i18n/              # next-intl routing & request configuration
│   ├── data/              # Structured company & services content
│   ├── lib/               # Shared helpers
│   └── middleware.ts      # Locale detection & routing middleware
└── public/                # Static brand assets
```

---

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/xurshidbahromov/prism-it-company.git
cd prism-it-company

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev
```

### Production Build & Lint

```bash
npm run build
npm run start
npm run lint
```

---

## Author

**Xurshid Bahromov** — Full-Stack Software & AI/ML Engineer  
[GitHub](https://github.com/xurshidbahromov) · [LinkedIn](https://linkedin.com/in/xurshid-bahromov) · [Portfolio](https://xurshidbahromov.github.io)
