# SRM Student Portal — Starter Code

This file gives you a copy-paste ready starter for a modern, full‑stack SRM Student Portal. It includes a React frontend scaffold, Express backend starter, environment variables, admin controls, feature checklist, and one‑click deployment guides for Vercel (frontend) and Render (backend).

---

## Quick Start

- Requirements: Node.js 18+, npm or pnpm, Git, GitHub account
- Monorepo layout suggestion:
  - /client — React app (Vite + TypeScript)
  - /server — Express API (TypeScript)

Run locally:
- Clone repo: git clone https://github.com/<your-user>/SRM-Student-Portal.git && cd SRM-Student-Portal
- Create folders: mkdir client server
- Paste the scaffolds below into the respective folders
- Install deps and start both apps (instructions below)

---

## Frontend: React + Vite + TypeScript (client)

Create client/package.json:
{
  "name": "srm-student-portal-client",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview --port 5173",
    "lint": "eslint ."
  },
  "dependencies": {
    "axios": "^1.7.2",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.26.0",
    "zustand": "^4.5.2"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "@typescript-eslint/eslint-plugin": "^8.0.1",
    "@typescript-eslint/parser": "^8.0.1",
    "eslint": "^9.12.0",
    "eslint-plugin-react-hooks": "^5.1.0-rc.0",
    "eslint-plugin-react-refresh": "^0.4.12",
    "typescript": "^5.6.2",
    "vite": "^5.4.8"
  }
}

Create client/tsconfig.json:
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "moduleResolution": "Bundler",
    "resolveJsonModule": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true
  },
  "include": ["src"]
}

Create client/vite.config.ts:
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: { port: 5173 },
  preview: { port: 5173 }
})

Create client/index.html:
<!doctype html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>SRM Student Portal</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>

Create client/src/main.tsx:
import React from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App'

createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
)

Create client/src/App.tsx:
import React from 'react'
import { Link, Route, Routes } from 'react-router-dom'

function Home() {
  return (
    <div style={{ padding: 24 }}>
      <h1>SRM Student Portal</h1>
      <p>Welcome! Use the nav to explore.</p>
      <ul>
        <li><Link to="/login">Login</Link></li>
        <li><Link to="/dashboard">Dashboard</Link></li>
      </ul>
    </div>
  )
}

function Login() {
  return (
    <div style={{ padding: 24 }}>
      <h2>Login</h2>
      <form onSubmit={(e) => e.preventDefault()}>
        <input placeholder="SRM Email" />
        <input placeholder="Password" type="password" />
        <button>Sign in</button>
      </form>
    </div>
  )
}

function Dashboard() {
  return (
    <div style={{ padding: 24 }}>
      <h2>Dashboard</h2>
      <div style={{ display: 'grid', gap: 16 }}>
        <div>Marks</div>
        <div>Attendance</div>
        <div>Resources</div>
        <div>AI Assistant</div>
      </div>
    </div>
  )
}

export default function App() {
  return (
    <>
      <nav style={{ padding: 12, borderBottom: '1px solid #eee' }}>
        <Link to="/">Home</Link> | <Link to="/login">Login</Link> |{' '}
        <Link to="/dashboard">Dashboard</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/login" element={<Login />} />
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </>
  )
}

Optional: client/src/store/useAuth.ts:
import { create } from 'zustand'

type AuthState = { token: string | null; setToken: (t: string | null) => void }
export const useAuth = create<AuthState>((set) => ({ token: null, setToken: (t) => set({ token: t }) }))

Install and run frontend:
- cd client
- npm i
- npm run dev

---

## Backend: Express + TypeScript (server)

Create server/package.json:
{
  "name": "srm-student-portal-server",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.21.1",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "tsx": "^4.19.1",
    "typescript": "^5.6.2"
  }
}

Create server/tsconfig.json:
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}

Create server/src/index.ts:
import 'dotenv/config'
import express from 'express'
import cors from 'cors'

const app = express()
app.use(cors())
app.use(express.json())

app.get('/health', (_req, res) => res.json({ ok: true, service: 'srm-portal-api' }))

app.get('/v1/marks', (_req, res) => res.json([{ subject: 'Maths', score: 92 }]))
app.get('/v1/attendance', (_req, res) => res.json({ percentage: 95 }))

const port = process.env.PORT || 3000
app.listen(port, () => console.log(`API running on :${port}`))

Create server/.env.example:
PORT=3000
CORS_ORIGIN=http://localhost:5173
ADMIN_EMAIL=admin@srm.edu
ADMIN_DEFAULT_PASSWORD=change-me

Optional: CORS config in server/src/index.ts:
// app.use(cors({ origin: process.env.CORS_ORIGIN?.split(',') }))

Run backend locally:
- cd server
- npm i
- npm run dev

---

## Admin Controls (Starter)

- Admin user model: email, password hash, role (admin | student)
- On first run, allow bootstrapping an admin using ADMIN_EMAIL and ADMIN_DEFAULT_PASSWORD from env
- Protect routes with simple token (or JWT) middleware; issue token on /auth/login
- Admin dashboard actions:
  - CRUD courses, subjects
  - Upload/update resources (links, PDFs)
  - Post announcements
  - Manage students (import CSV)

Pseudocode for minimal auth route (Express):
// server/src/auth.ts
import { Router } from 'express'
export const auth = Router()
auth.post('/login', (req, res) => {
  const { email, password } = req.body
  if (email === process.env.ADMIN_EMAIL && password === process.env.ADMIN_DEFAULT_PASSWORD) {
    return res.json({ token: 'dev-admin-token' })
  }
  return res.status(401).json({ error: 'Invalid credentials' })
})
// In index.ts: app.use('/auth', auth)

---

## Feature List (Roadmap)

- Authentication: Email/password, student vs admin roles
- Profile: Name, SRM ID, department, semester
- Dashboard: Marks summary, attendance, CGPA trend
- Resources: Course materials, previous papers, timetable
- AI Assistant: Q&A on resources, syllabus lookup
- Integrations: Google Drive links, calendar sync (optional)
- UI/Animations: Framer Motion or CSS animations for transitions
- Notifications: Announcements feed, email/FCM (future)

---

## Deployment

Frontend to Vercel:
1) cd client
2) Ensure "build" script exists and vite outputs to dist
3) Push repo to GitHub
4) On vercel.com, Import Git Repository -> select this repo
5) Framework Preset: Vite; Build Command: npm run build; Output: dist
6) Set environment variables if needed (e.g., VITE_API_URL)

Backend to Render:
1) cd server; ensure start script: node dist/index.js and build script: tsc
2) Push repo to GitHub
3) On render.com, New + -> Web Service -> choose this repo, root: server
4) Runtime: Node 18+; Build Command: npm install && npm run build
5) Start Command: npm start
6) Add Env Vars: PORT, CORS_ORIGIN, ADMIN_EMAIL, ADMIN_DEFAULT_PASSWORD
7) After deploy, note the Render URL, e.g., https://srm-api.onrender.com

Connect client to backend:
- In client, create .env:
VITE_API_URL=https://your-render-service.onrender.com
- Use in code:
import axios from 'axios'
const api = axios.create({ baseURL: import.meta.env.VITE_API_URL })

Example usage in a component:
// axios example
// const { data } = await api.get('/v1/attendance')

---

## Scripts and Workflow

Local dev (two terminals):
- Terminal A: cd server && npm i && npm run dev
- Terminal B: cd client && npm i && npm run dev

Single command using npm workspaces (optional):
- Convert to workspace by moving client/server into workspaces in root package.json

GitHub tips:
- Commit the added folders and files
- Open issues for tasks (auth, dashboard, AI assistant)

---

## Next Steps

- Replace dummy data with real models and DB (Postgres + Prisma recommended)
- Add JWT auth and persist tokens in httpOnly cookies
- Build Admin UI for CRUD and CSV import
- Add role-based route guards in React
- Add tests (Vitest, Supertest)

You’re ready to build and deploy the SRM Student Portal. Copy each block into files and push, then deploy with Vercel (client) and Render (server).
