# Posthex

**Write a post once, then schedule or publish it to 9 social platforms from one dashboard.** Live at [posthex.com](https://posthex.com).

> The source code is private because this is a running product. This page explains what it does and how it is built. I'm happy to walk through the code in an interview.

![Posthex dashboard](docs/dashboard.webp)

## What it does

- Publishes to Instagram, X, LinkedIn, Facebook, TikTok, YouTube, Threads, Bluesky and Pinterest
- Checks each platform's own limits and required settings before a post can go out
- Monthly calendar with drag-and-drop rescheduling
- Teams, with optional approval before a member's post is published
- Hashtag and description suggestions with AI
- Link-in-bio pages and analytics
- English and Turkish interface
- Free and paid plans, with subscriptions handled by Paddle

## Screens

**Write once, preview per platform, then schedule**

![New post screen with account selection, preview and scheduling](docs/composer.webp)

**See the whole month and drag posts to another day**

![Monthly calendar with scheduled and published posts](docs/calendar.webp)

<sub>Screenshots show the real interface with sample data.</sub>

## Built with

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Supabase (Postgres, Auth, Storage) · Paddle · Groq · Resend · Post for Me · Vitest

## How it works

```mermaid
flowchart LR
  A[User schedules a post] --> B[(Postgres)]
  C[Scheduled publish job] --> B
  C -->|claims one row per platform| D[Publishing API]
  D -->|webhook with the result| E[Webhook handler]
  E --> B
  E --> F[Notification to the user]
```

## Problems worth solving

**The same post must not go out twice.** Two runs of the publish job can overlap. Each platform row is claimed with a conditional update that only succeeds while the row is still `pending`, so only one run can publish it.

**Plan limits must hold under parallel requests.** Reading a counter and then writing it back lets two requests pass the same limit. The check and the increment happen in one Postgres function that locks the row, and the unit is given back if publishing fails.

**One customer must never see another's data.** Row Level Security is enabled on every table.

**A payment must reach the right account.** Paddle webhooks are signature-checked, and the paying customer's email is compared with the account before a plan changes.

## Tests

41 unit tests with Vitest cover plan limits, platform requirements, date grouping and group colours.

## My role

I designed, built and run Posthex on my own, working with AI coding agents.
