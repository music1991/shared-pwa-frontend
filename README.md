# Shared PWA — Frontend

**Installable Progressive Web App** with role-based dashboards and **Web Push notifications**:
admins send notifications to selected users, and users receive them even with the app closed.

**Live demo:** [shared-pwa-frontend.vercel.app](https://shared-pwa-frontend.vercel.app) ·
Backend: [shared-pwa-backend](https://github.com/music1991/shared-pwa-backend)

## Features

- Installable PWA (web manifest, service worker and custom install prompt)
- Push notifications: permission request, subscription and delivery through the service worker
- JWT login with protected routes and **role guards** (admin / employee / user)
- Admin panel to compose notifications and pick recipients
- Notification inbox for each user, with read status
- Responsive layout: sidebar on desktop, bottom navigation on mobile

## Tech stack

React 19, TypeScript, Vite, React Router, Axios, Service Workers, Push API, React Compiler.

## Architecture

Feature-based structure: each feature owns its API calls, services, hooks, components and pages.

```
app/        # layouts, providers and router
features/
├── auth/           # login, auth context, protected route and role guard
├── dashboard/      # header, sidebar, bottom nav, install card
├── notifications/  # push subscription, send form, user selector, inbox
├── panel/
└── users/
shared/     # UI components, axios instance, constants and PWA / push utilities
public/     # manifest.webmanifest and sw.js (service worker)
```

## Getting started

Requirements: Node.js 20+ and the [backend](https://github.com/music1991/shared-pwa-backend) running.

```bash
npm install
echo "VITE_URL_BASE=http://localhost:3000/api" > .env.development.local
npm run dev
```

Push notifications require HTTPS (or `localhost`) and a browser that supports the Push API.
