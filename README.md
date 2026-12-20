# Crystal of Atlan — Player Hub & Dashboard

Aplikasi web untuk mengelola profil karakter, daftar karakter alternatif, dan ringkasan dashboard pemain *Crystal of Atlan*. Frontend dibangun dengan **React + Vite**, sementara backend menggunakan **Express** dengan penyimpanan file JSON lokal (`db.json`).

## Features

- **Dashboard, Profile, & Characters tabs** (`DashboardTab`, `ProfileTab`, `CharactersTab`, `Sidebar`).
- **Manajemen karakter & gear** lewat modal: `EditProfileModal`, `AddCharacterModal`, `EditDungeonModal`.
- **Login admin berbasis token sesi in-memory** (`LoginModal`) untuk melindungi endpoint perubahan data.
- **REST API sederhana** di `server.js`:
  - `POST /api/auth` — login admin
  - `POST /api/auth/logout` — logout admin
  - `GET /api/state` — ambil data state saat ini
  - `POST /api/state` — simpan perubahan state *(admin)*
  - `POST /api/reset` — reset state ke nilai default *(admin)*

## Tech Stack

- **Frontend:** React 19, Vite 8, CSS, ESLint
- **Backend:** Node.js, Express 5, CORS
- **Storage:** JSON file (`db.json`)

## Getting Started

### Prerequisites
- Node.js (v18+ disarankan) & npm

### Install
```bash
npm install
```

### Configure Environment
Salin `.env.example` ke `.env`, lalu isi `ADMIN_PIN` (wajib diisi agar backend bisa berjalan):
```bash
# Windows PowerShell
Copy-Item .env.example .env

# Linux / macOS / Git Bash
cp .env.example .env
```

### Run Locally (Development)
Buka dua terminal (pastikan `ADMIN_PIN` sudah diset di environment atau jalankan dengan `node --env-file=.env server.js` pada Node.js 20.6+):

```bash
# Terminal 1 — Backend API (default port 3001)
npm run server

# Terminal 2 — Frontend Vite (default port 5173)
npm run dev
```

Buka di browser: `http://localhost:5173`

### Production Build
```bash
# Build frontend saja
npm run build

# Build lalu jalankan Express server
npm run build:start
```

### Environment Variables
Variabel yang dibaca kode:
- `PORT` — port server Express (opsional, default `3001`)
- `ADMIN_PIN` — PIN autentikasi admin untuk endpoint terlindungi *(atur lewat environment variable, jangan simpan nilai asli di repo)*
- `VITE_API_URL` — base URL API untuk frontend saat build produksi

## Project Structure

```text
crystal-of-atlan/
├── public/                 # Aset statis (avatar, background, icons)
├── src/
│   ├── assets/             # Aset frontend
│   ├── components/         # Tabs, Sidebar, dan Modals
│   ├── App.jsx             # Root component & tab navigation
│   └── main.jsx            # Entry point React
├── db.json                 # Data state lokal (JSON)
├── server.js               # Backend Express API
├── start_dev.bat           # Helper menjalankan dev server (Windows)
├── deploy.bat              # Helper deployment (Windows)
├── vite.config.js          # Konfigurasi Vite
└── package.json            # Dependencies & scripts
```

## Screenshots

<!-- TODO: tambahkan screenshot tampilan Dashboard, Profile, dan Characters -->
_TODO: screenshot belum ditambahkan._

## Status & Notes

- Status: proyek web fungsional dengan penyimpanan file JSON lokal.
- Sesi admin disimpan di memori (`ADMIN_SESSIONS`), sehingga akan ter-reset setiap kali server di-restart.
- Pastikan nilai `ADMIN_PIN` diatur lewat environment variable saat deployment.
