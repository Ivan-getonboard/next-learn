# Learn Next.js

This repository contains starter templates and final code for [Learn Next.js](https://nextjs.org/learn) courses:

- 🆕 [Learn Next.js App Router, Data Fetching, Databases, and Auth](https://nextjs.org/learn) ([demo](https://next-learn-dashboard.vercel.sh))
- [Learn Basics and TypeScript](https://nextjs.org/learn-pages-router/basics/create-nextjs-app) ([demo](https://next-learn-starter.vercel.app))
- [Learn SEO](https://nextjs.org/learn-pages-router/seo/introduction-to-seo) ([demo](https://next-seo-starter.vercel.app))

## Repository structure

This is a pnpm monorepo that groups the code for each Next.js Learn course into its own top-level directory:

- **`basics/`** — Starter templates and the finished `demo` app for the [Learn Basics and TypeScript](https://nextjs.org/learn-pages-router/basics/create-nextjs-app) course. Each subfolder (e.g. `learn-starter`, `data-fetching-starter`, `dynamic-routes-starter`, `typescript-final`) maps to a lesson so you can pick up from any chapter.
- **`dashboard/`** — Code for the [App Router course](https://nextjs.org/learn) that builds a financial dashboard, split into `starter-example` (boilerplate to build along with the course) and `final-example` (the completed application).
- **`seo/`** — The starter project for the [Learn SEO](https://nextjs.org/learn-pages-router/seo/introduction-to-seo) course, including its `pages`, `components`, and `demo` used in the Web Vitals lessons.

Shared tooling lives at the repository root: `package.json` defines the workspace scripts (lint, prettier, test), with ESLint (`.eslintrc.js`) and Prettier (`prettier.config.js`) configured across all packages, and `pnpm-lock.yaml` pinning dependencies for the workspace.

## Contributions

The code for the example apps you build using Next.js Learn live in this repository and we'd be grateful for your contributions.

The course curriculum is currently not open sourced, but you can [create an issue](https://github.com/vercel/next-learn/issues/new) if you find a mistake.
