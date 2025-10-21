E-Tech Gadgets — Full Project (Frontend + Simple Backend)
=========================================================

Contents
--------
- frontend/ (Vite + React + Tailwind)
  - src/App.jsx (main app)
  - src/main.jsx
  - src/index.css
  - index.html
  - package.json

- server/ (Node + Express)
  - index.js (simple order creation + webhook demo)
  - package.json
  - .env.example

Quick start — frontend
----------------------
1. Install Node.js (>=16) and npm.
2. Open a terminal in the frontend folder and run:
   npm install
   npm run dev
3. The app will run at the address Vite reports (usually http://localhost:5173).

Quick start — backend
---------------------
1. Open a terminal in server/ and run:
   npm install
   node index.js
2. Backend runs on port 4000 by default.

Integrating Paystack (recommended for Nigeria)
---------------------------------------------
1. Create a Paystack account and get secret + public keys.
2. On the server, use the secret key to create transactions or verify payments.
3. Typical flow:
   - Frontend sends order details to /create-order on your server.
   - Server creates order and (optionally) calls Paystack to initialize a transaction and returns an authorization URL or reference.
   - Frontend opens Paystack inline or redirects user to pay, then Paystack calls your webhook and you mark the order paid.

Integrating Flutterwave
-----------------------
Same principle as Paystack. Use official SDKs and webhooks.

Deploying
---------
- Frontend: Vercel, Netlify, or any static host (build with `npm run build`).
- Backend: Heroku, Render, Railway, or Vercel Serverless (keep secret keys on the server ONLY).

What I included
---------------
- Production-ready single-file React app (src/App.jsx) — drop into a Vite project.
- Tailwind-ready index.css (Tailwind setup steps are in comments in App.jsx).
- Simple Express server example to create orders and receive webhooks.
- README with integration & deploy instructions.

Security note
-------------
Do NOT store secret keys in the frontend. Always create transactions / verify webhooks on the server.

If you want I can:
- Pre-fill sample product images (low-res placeholders) inside /public/images/.
- Create a zip of the entire project now (ready to download).
- Deploy the frontend to Vercel and backend to Render/Heroku and connect a domain — if you want, provide access details or I can give step-by-step commands you can run.

