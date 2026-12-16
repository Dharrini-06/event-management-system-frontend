# EventHub frontend (React + Vite)

A responsive Event Management System frontend, structured using the uploaded React/Vite subscription-management project as a reference and adapted to EventHub.

## Features
- Event discovery, search and category filtering
- User registration and login
- Register for events and view/cancel registrations
- Admin event creation, editing and deletion
- Responsive desktop and mobile layout

## Run locally

```bash
npm install
cp .env.example .env
npm run dev
```

On Windows CMD, create `.env` manually if needed and set `VITE_API_URL=http://localhost:5000`.

## Build

```bash
npm run build
npm run preview
```

## Vercel settings
- Framework preset: Vite
- Root directory: `.` (this project root contains `package.json` and `index.html`)
- Build command: `npm run build`
- Output directory: `dist`
- Install command: `npm install`

## Backend integration
The default API origin is `http://localhost:5000`. Set `VITE_API_URL` to your deployed backend origin in Vercel Project Settings → Environment Variables.

The frontend currently calls these endpoints:
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/events`
- `POST /api/events`
- `PATCH /api/events/:id`
- `DELETE /api/events/:id`
- `POST /api/registrations`
- `GET /api/registrations/mine`
- `PATCH /api/registrations/:id/cancel`

Authentication expects a token in the login response (`token` or `accessToken`) and optionally a `user` object. The frontend sends it as a Bearer token. If your backend uses different field names, cookie sessions, or route paths, adjust `src/api/client.js` and the relevant calls in `src/App.jsx` to match your backend.
