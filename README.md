<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B14,50:0F2922,100:00D4AA&height=210&section=header&text=CyAuth&fontSize=54&fontColor=FFFFFF&fontAlignY=38&desc=Full-Stack%20Secure%20Authentication%20with%20bcrypt%20%26%20TOTP%202FA&descAlignY=58&descSize=16" width="100%" alt="CyAuth Banner"/>

<p>
  <strong>A full-stack authentication system built with Express 5, SQLite, bcryptjs, Helmet, HttpOnly sessions, and TOTP Two-Factor Authentication with QR code onboarding — paired with a React 19 + Vite frontend.</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19"/>
  <img src="https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express 5"/>
  <img src="https://img.shields.io/badge/SQLite-better--sqlite3-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/2FA-TOTP%20%2B%20QR-00D4AA?style=for-the-badge" alt="TOTP 2FA"/>
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License"/>
</p>

<p>
  <a href="#-overview">Overview</a> &bull;
  <a href="#-key-features">Features</a> &bull;
  <a href="#-architecture">Architecture</a> &bull;
  <a href="#-api-endpoints">API</a> &bull;
  <a href="#-quick-start">Quick Start</a> &bull;
  <a href="#-project-structure">Structure</a>
</p>

</div>

---

## 🎯 Overview

**CyAuth** implements a clean, hardened end-to-end authentication flow with **Zod input validation**, **12-round bcrypt password hashing**, **HttpOnly session cookies**, **Helmet security headers**, and **authenticator-app TOTP 2FA** (`speakeasy` + `qrcode`).

---

## ✨ Key Features

| Feature | Implementation |
| :--- | :--- |
| **Password Hashing** | `bcryptjs` with **12 salt rounds** (never stores plaintext passwords) |
| **Schema Validation** | `zod` validation on username (3–20 chars) &amp; password (min 8 chars) |
| **Session Management** | `express-session` with `httpOnly: true` cookies (24h TTL) &amp; clean cookie clear on logout |
| **TOTP Two-Factor Auth (2FA)** | `speakeasy` secret generation, `qrcode` data-URL onboarding &amp; two-step login verification |
| **Security Hardening** | `helmet()` HTTP headers, credentialed CORS allow-list &amp; parameterized SQLite queries |
| **Modern Frontend** | React 19, Vite 8, `framer-motion` transitions, `lucide-react` icons &amp; `react-hot-toast` |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["React 19 + Vite Frontend (localhost:5173)"] -->|"Credentials + Cookie"| API["Express 5 API (Helmet + CORS + Session)"]
    API --> ZOD["Zod Validation"]
    ZOD --> AUTH["Auth Router (/api/auth/*)"]
    AUTH --> BCRYPT["bcryptjs (12 rounds)"]
    AUTH --> TOTP["Speakeasy TOTP & QRCode"]
    AUTH --> DB[("SQLite (better-sqlite3)")]
```

---

## 🔌 API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Backend health check |
| `POST` | `/api/auth/register` | Register a new user (Zod + bcrypt 12 rounds) |
| `POST` | `/api/auth/login` | Authenticate credentials; returns `{ require2FA: true }` when 2FA is active |
| `GET` | `/api/auth/2fa/setup` | Generate TOTP secret &amp; QR code data URL (auth required) |
| `POST` | `/api/auth/2fa/enable` | Verify TOTP token &amp; enable 2FA on account (auth required) |
| `POST` | `/api/auth/2fa/verify` | Complete 2FA login challenge |
| `GET` | `/api/auth/profile` | Return authenticated user profile &amp; 2FA status |
| `POST` | `/api/auth/logout` | Destroy session &amp; clear `connect.sid` cookie |

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Node.js, Express 5, `express-session`, `helmet`, `cors`, `bcryptjs`, `speakeasy`, `qrcode`, `zod` |
| **Database** | SQLite (`better-sqlite3` — `backend/cyauth.db`) |
| **Frontend** | React 19, Vite 8, Axios, Framer Motion, Lucide React, React Hot Toast, Zod |

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/Vrishinram/CyAuth.git
cd CyAuth

# 2. Start Backend (http://localhost:5000)
cd backend
npm install
node server.js

# 3. In a new terminal, start Frontend (http://localhost:5173)
cd frontend
npm install
npm run dev
```

> [!IMPORTANT]
> Before deploying to production, move the session `secret` in `backend/server.js` into an environment variable and set `cookie.secure: true` behind HTTPS.

---

## 📁 Project Structure

```text
CyAuth/
├── backend/
│   ├── server.js       # Express 5 entry point (Helmet, CORS, sessions)
│   ├── auth.js         # Register, login, logout, profile & TOTP 2FA routes
│   ├── database.js     # SQLite schema & connection (better-sqlite3)
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx     # Auth & 2FA UI flows
│   │   └── main.jsx    # Entry point
│   ├── vite.config.js
│   └── package.json
└── README.md
```

---

## 📄 License

Distributed under the **MIT License**.

---

<div align="center">

<p><strong>Built with 🔑 by Vrishin Ram K</strong></p>

<p>
  <a href="https://github.com/Vrishinram"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://linkedin.com/in/vrishin-ram-k"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://portfolio-vrishinrams-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-00D4AA?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B14,50:0F2922,100:00D4AA&height=90&section=footer" width="100%" alt="Footer Wave"/>

</div>
