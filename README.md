# devquest

An early-stage project scaffold with a Flutter client and an Express (Node.js) server.

**Status:** Initial setup only — the client is the default Flutter starter app, and the server has Express, CORS and dotenv wired up but no routes or logic yet. Active development in progress.

## Stack

- **Client:** Flutter (Dart) — targets Android, iOS, web, and desktop
- **Server:** Node.js, Express, dotenv, CORS; nodemon for local dev

## Getting started

**Server**
```bash
cd server
npm install
cp .env.example .env
npx nodemon src/server.js
```

**Client**
```bash
cd client
flutter pub get
flutter run
```
