# 💰 A2DV Boys Fund Manager — Full Stack App

A real backend + database app so **all 4 members can see live data** from their own phones.

---

## 🚀 QUICKSTART (3 steps)

### Step 1 — Install dependencies
```bash
npm install
```

### Step 2 — Start the server
```bash
npm start
```

### Step 3 — Open in browser
```
http://localhost:3000
```

**Login:** `admin` / `a2dv2024`

---

## 🌐 DEPLOY ONLINE (Everyone can access)

### Option A — Railway (Recommended, Free)
1. Go to **https://railway.app** → Sign up with GitHub
2. Click **"New Project"** → **"Deploy from GitHub repo"**
3. Upload this folder to GitHub first:
   ```bash
   git init
   git add .
   git commit -m "A2DV Fund Manager"
   # Create a repo on github.com, then:
   git remote add origin https://github.com/YOUR_USERNAME/a2dv-fund.git
   git push -u origin main
   ```
4. In Railway, select your repo → it auto-detects Node.js
5. Add environment variable: `JWT_SECRET` = any long random string
6. Railway gives you a URL like `https://a2dv-fund.up.railway.app`
7. **Share that URL with all 4 members!**

### Option B — Render (Also Free)
1. Go to **https://render.com** → New Web Service
2. Connect GitHub repo
3. Build Command: `npm install`
4. Start Command: `node server/index.js`
5. Add env var: `JWT_SECRET` = random string
6. Done! Get your URL and share it

### Option C — Run on your PC (local network)
If you want everyone on the same WiFi to access it:
```bash
npm start
```
Then find your PC's IP address:
- Windows: `ipconfig` → look for IPv4 Address
- Mac/Linux: `ifconfig` → look for inet address

Share: `http://YOUR_IP:3000` — works on same WiFi!

---

## 📱 HOW MEMBERS USE IT

1. Admin visits the URL and logs in with `admin` / `a2dv2024`
2. Other members just visit the URL and click **"View Only"** — no password needed
3. **All data is shared in real-time** — everyone sees the same fund balance!

---

## 🔐 SECURITY

Change these before deploying publicly:
1. **Admin password** — Edit `server/index.js`, find `a2dv2024` in the seedData function and change it
2. **JWT Secret** — Set `JWT_SECRET` environment variable to a random string

---

## 📁 FILE STRUCTURE

```
a2dv-fund-manager/
├── server/
│   ├── index.js      ← Backend API + Database
│   └── fund.db       ← SQLite database (auto-created)
├── public/
│   └── index.html    ← Frontend (served by Express)
├── package.json
└── README.md
```

---

## 🛠 API ENDPOINTS

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/login | Admin login |
| POST | /api/auth/viewer | Viewer token |
| GET | /api/dashboard | Full dashboard data |
| GET | /api/members | List all members |
| POST | /api/members | Add member (admin) |
| PUT | /api/members/:id | Edit member (admin) |
| DELETE | /api/members/:id | Remove member (admin) |
| GET | /api/contributions | All contributions |
| POST | /api/contributions/toggle | Toggle paid status (admin) |
| GET | /api/expenses | All expenses |
| POST | /api/expenses | Add expense (admin) |
| DELETE | /api/expenses/:id | Delete expense (admin) |
| GET | /api/settings | Get settings |
| PUT | /api/settings | Update settings (admin) |
| GET | /api/export | Export all data (admin) |
| POST | /api/reset | Reset data (admin) |

---

## 💡 FEATURES

- ✅ Real database (SQLite) — data persists across restarts
- ✅ JWT authentication — admin vs viewer roles
- ✅ All 4 members see live data from their phones
- ✅ Admin marks contributions paid/unpaid
- ✅ Expense tracking with categories
- ✅ Full transaction history with running balance
- ✅ Milestone/savings goals tracker
- ✅ Monthly bar charts
- ✅ Dark/light mode
- ✅ Mobile-friendly
- ✅ Data export/backup
- ✅ Auto-refresh every 30 seconds

---

*Built with Node.js + Express + SQLite + Vanilla JS*
