# ☕ Harbour & Bean — QR Ordering System

A full-stack QR code ordering system built for a Melbourne café. Customers scan a QR code on their table, browse the menu, customise their order and submit — no app download required. Orders are instantly pushed to a real-time kitchen display screen.

---

## 📱 Demo

| Menu | Specs | Cart | Kitchen Display |
|------|-------|------|-----------------|
| Browse by category | Choose size, milk & options | Review & confirm | Real-time order board |

---

## ✨ Features

**Customer Side (`coffee.html`)**
- QR code per table — URL encodes table number (`?tableId=4`)
- Full café menu across 6 categories (42 items)
- Per-item customisation: size (S/M/L/J), milk type, flavour, special requests
- Floating cart with live total and GST calculation (10%)
- Two payment modes: Pay at Counter or scan WeChat Pay / Alipay QR
- Clean confirmation and success pages

**Kitchen Display (`kitchen.html`)**
- Real-time WebSocket connection to backend
- New orders appear instantly with sound alert and amber flash
- Shows table number, items, specs and special requests
- One-tap ✓ Done to mark orders complete
- Elapsed time indicator (warns at 5 min, red at 10 min)
- Active / Completed tabs

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Vanilla HTML / CSS / JavaScript |
| Fonts | Google Fonts — Cormorant Garamond, Outfit |
| Backend | Node.js + Express |
| Database | PostgreSQL |
| Real-time | WebSocket (`ws`) |
| Deployment | Cloudflare Pages (frontend) · Azure App Service (backend) |

---

## 🗂 Project Structure

```
harbour-bean-frontend/
├── coffee.html      # Customer ordering page
└── kitchen.html     # Kitchen display screen

harbour-bean-backend/
├── src/
│   ├── app.js           # Express entry point + HTTP/WebSocket server
│   ├── ws.js            # WebSocket service
│   ├── db/
│   │   ├── index.js     # PostgreSQL connection pool
│   │   └── schema.sql   # Tables + seed data
│   └── routes/
│       ├── menu.js      # GET /menu
│       ├── orders.js    # POST /orders, GET /orders, PATCH /orders/:id/status
│       └── payment.js   # POST /payment/notify (WeChat / Alipay webhooks)
└── package.json
```

---

## 🚀 Getting Started (Local)

**Prerequisites:** Node.js 18+, PostgreSQL 14+

```bash
# 1. Clone the backend
git clone https://github.com/yourusername/harbour-bean-backend.git
cd harbour-bean-backend

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp env.example .env
# Edit .env — set DATABASE_URL to your local PostgreSQL

# 4. Create database and run schema
createdb ordering_db
psql ordering_db -f src/db/schema.sql

# 5. Start the server
npm run dev
# → ☕ Harbour & Bean API running on port 3000
# → 🔌 WebSocket server ready at /kitchen
```

```bash
# 6. Open the frontend
# Open coffee.html with Live Server in VS Code
# Open kitchen.html in another tab
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/menu` | Full menu by category |
| `POST` | `/orders` | Create new order |
| `GET` | `/orders/:id` | Get order details |
| `GET` | `/orders?tableCode=4` | List today's orders |
| `PATCH` | `/orders/:id/status` | Update order status |
| `POST` | `/payment/notify/wechat` | WeChat Pay webhook |
| `POST` | `/payment/notify/alipay` | Alipay webhook |
| `GET` | `/payment/status/:orderNumber` | Poll payment status |

---

## 🗺 Roadmap

- [x] Customer ordering flow
- [x] Real-time kitchen display (WebSocket)
- [x] PostgreSQL order persistence
- [ ] Azure deployment
- [ ] WeChat Pay / Alipay integration
- [ ] Admin dashboard (menu management, sales reports)
- [ ] Thermal printer support

---

## 👨‍💻 Author

Built by **Rong Du** — Full Stack Developer based in Melbourne 🇦🇺  
Currently completing a Master of Information Technology at Deakin University.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/yourprofile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/yourusername)
