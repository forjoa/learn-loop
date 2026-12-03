# Learn Loop — web

[![CI](https://github.com/forjoa/learn-loop/actions/workflows/ci.yml/badge.svg)](https://github.com/forjoa/learn-loop/actions/workflows/ci.yml)

The web frontend of **Learn Loop**, a platform where people share material by topic, join topics with an invite
link, chat in real time and practise with AI-generated exams.

Related repos: [mobile app (Expo / React Native)](https://github.com/forjoa/learn-loop-app) · [backend (Express, Prisma, Socket.IO)](https://github.com/forjoa/learn-loop-backend)

## Features

- Landing page, sign up and login (JWT)
- Dashboard with your topics, topic detail with posts and a live chat (Socket.IO)
- Create topics and posts
- Notifications, including enrollment requests to accept or reject
- Public join page (`/join/:topicId`) so invitees can join from a shared link without installing the app

## Stack

React 19 · Vite · TypeScript · React Router 7 · TanStack Query · Tailwind CSS 4 · Socket.IO client · Vitest

## Getting started

```bash
npm install
echo "VITE_API_URL=http://localhost:3000" > .env   # the Learn Loop backend
npm run dev
```

## Routes

| Path | Screen |
| --- | --- |
| `/` | Landing |
| `/signup`, `/login` | Auth |
| `/dashboard` | Your topics |
| `/dashboard/topics/:id` | Topic detail: posts and chat |
| `/dashboard/send` | Create a topic or post |
| `/dashboard/notifications` | Notifications and enrollment requests |
| `/join/:topicId` | Public invite page |

## Project structure

```
src/
  components/   landing, login, signup, dashboard, join, layouts, ui
  contexts/     dashboard chat state
  lib/          TanStack Query client, shared types
  utils/        HTTP client, token handling, API calls grouped by verb (get/, post/, delete/)
```

## Scripts

| Command | |
| --- | --- |
| `npm run dev` | Dev server |
| `npm run build` | Type-check and production build |
| `npm run lint` | ESLint |
| `npm test` | Vitest + Testing Library |

CI runs lint, tests and the production build on every push.
