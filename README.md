# Track Rush — Vercel-ready 3D endless runner

A browser-based 3D endless runner starter built with React, Three.js and React Three Fiber. It includes lane switching, jumping, sliding, trains, collectible coins, increasing speed, responsive touch controls and an optional Firebase online leaderboard.

## Run locally

1. Install Node.js 20 or newer.
2. Extract this project and open a terminal in the `track-rush` folder.
3. Run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite.

## Deploy to Vercel

1. Upload this folder to a GitHub repository.
2. In Vercel choose **Add New → Project**, import that repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Deploy. `vercel.json` includes the SPA rewrite.

## Enable the online leaderboard with Firebase

The game is playable without Firebase. To enable online score submission and shared leaderboard:

1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web App and copy its config values.
3. Create a Realtime Database.
4. In your Vercel project open **Settings → Environment Variables** and add the variables listed in `.env.example`:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_DATABASE_URL`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_APP_ID`
5. Redeploy after adding variables.

### Important security note

This starter is a playable prototype. Before public launch, do not leave score writes unrestricted. Add Firebase Authentication (anonymous sign-in is a good starting point), validate score submissions with trusted server-side logic / App Check, and set Realtime Database rules to prevent users overwriting or deleting other players' scores. A client-only game cannot reliably prevent score cheating.

## Controls

- Desktop: Arrow keys or WASD; Space also jumps.
- Mobile: on-screen arrows or swipe gestures (touch swipe can be added/extended).
- Left / Right: change track; Up: jump; Down: slide.

## Project structure

- `src/App.jsx` — game scene, gameplay loop and UI
- `src/firebase.js` — Firebase leaderboard adapter
- `src/style.css` — responsive visual design
- `vercel.json` — Vercel SPA routing
