# Next.js Boilerplate

Starter project for building web apps with **Next.js 16 (App Router)**, **React 19**, **TypeScript** and **Tailwind CSS 4**.
It is the unmodified `create-next-app` template — a clean base to start new projects from.

โปรเจกต์ตั้งต้นสำหรับเริ่มทำเว็บด้วย Next.js (App Router) + TypeScript + Tailwind CSS ยังไม่มีการแก้ไขหน้าเว็บ ใช้เป็นฐานเริ่มต้นโปรเจกต์ใหม่

## What's included

| | |
|---|---|
| Framework | Next.js 16.1 · App Router · React 19 |
| Language | TypeScript 5 (strict, `@/*` path alias) |
| Styling | Tailwind CSS 4 via `@tailwindcss/postcss` |
| Fonts | [Geist](https://vercel.com/font) and Geist Mono through `next/font` |
| Lint | ESLint 9 with `eslint-config-next` |

## Project structure

```
app/
  layout.tsx      Root layout: fonts, <html>/<body>, page metadata
  page.tsx        Home page (starter content — edit this first)
  globals.css     Tailwind import and global styles
public/           Static assets (served from /)
next.config.ts    Next.js configuration
eslint.config.mjs ESLint configuration
```

## Getting started

Requires Node.js 20.9 or newer.

```bash
npm install
npm run dev      # http://localhost:3000
```

| Script | What it does |
|---|---|
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Create a production build |
| `npm run start` | Run the production build |
| `npm run lint` | Lint the code with ESLint |

Edit `app/page.tsx` and the page updates automatically.

## Deploy

The easiest way is [Vercel](https://vercel.com/new): import the repository and deploy — no configuration needed.
See the [Next.js deployment docs](https://nextjs.org/docs/app/building-your-application/deploying) for other hosts.

## Environment variables

None are required. If you add secrets later, put them in `.env.local` (already ignored by `.gitignore`) and never commit them.
