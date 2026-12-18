# KaimanCorp - Corporate Web Platform 🇬🇧 | Plataforma Web Corporativa 🇪🇸

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL_3.0-blue.svg)](https://www.gnu.org/licenses/agpl-3.0.html)
[![Node.js](https://img.shields.io/badge/Node.js-24+-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.21+-black.svg)](https://expressjs.com/)
[![Three.js](https://img.shields.io/badge/Three.js-0.180+-white.svg)](https://threejs.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-blue.svg)](https://www.docker.com/)

> **Stack:** Node.js + Express | Three.js | Sass | Docker  
> **Architecture:** Clean Architecture by layers | GDPR compliant | Multi-language ready  
> **Core Focus:** **Custom Industrial ERP (KaimanERP)** — Real-time dashboard, OEE, production margin, 90-day documented implementation with 14-month ROI

---

## 🎯 What is it?

KaimanCorp is a modular corporate web platform combining a modern landing page with **KaimanERP** — a custom industrial ERP system featuring real-time dashboard, OEE metrics, production margin control, and documented 90-day implementation with 14-month ROI.

---

## 🏭 KaimanERP — The Core of the Project

### The Industrial Problem

| Industrial Pain Point | Quantified Impact | KaimanERP Solution |
|----------------------|-------------------|---------------------|
| **Manual bureaucracy** | 1h 30min/certificate → **3-5 min** (-95%) | Full quality digitalization |
| **Blind inventory** | 8-15% trapped capital | Real-time stock traceability |
| **Unknown OEE** | €8,000–25,000/year per 1% OEE | Per-line OEE dashboard |
| **Invisible margin** | Decisions on day 15 of following month | Real-time production margin |

### Documented KPIs

| Metric | Value | Source |
|--------|-------|--------|
| **Productivity** | +23% | Pre-implementation audits |
| **Non-quality cost** | -31% | Digital vs paper certificates |
| **ROI** | 14 months | Real implemented cases |
| **Implementation time** | 90 days | Proprietary methodology |

### KaimanERP Dashboard — Real-Time

![KaimanERP Dashboard](docs/screenshots/erp.png)

*Real-time dashboard: OEE Line 1 (87%), Production margin (€34.2k), Active orders (80/100), Quality alerts (2), Sync: 3s ago*

**Key Features:**
- **Per-line OEE** in real-time (not weekly reports)
- **Production margin** updated per order
- **Active orders** with full tracking
- **Automated quality alerts**
- **Sync < 3s** with shop floor

---

## 🏗️ Architecture

### Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | HTML5 + Sass (ESM) + Three.js | Responsive UI + 3D CNC + ERP Dashboard |
| **Backend** | Node.js 24+ + Express | REST API + SSR + ERP Engine |
| **Database** | JSON → Prisma ORM (PostgreSQL ready) | Leads + ERP data persistence |
| **Testing** | Jest | Unit + Integration + E2E |
| **Deployment** | Docker | Full containerization |

### Project Structure

```
kaimancorp/
├── views/pages/              # HTML landing + legal + ERP page
│   ├── index.html            # Main landing
│   ├── desarrollo-software-erp-empresas.html  # 🏭 KEY ERP PAGE
│   ├── desarrollo-cnc-industrial.html         # 3D CNC showcase
│   ├── inteligencia-artificial-empresas.html  # Industrial AI
│   ├── portfolio.html          # Digital portfolio
│   └── sobre-nosotros.html    # About us
├── src/scss/                 # Modular Sass by layers
├── server/                   # Backend by layers (Clean Architecture)
│   ├── routes/               # API + Web routes
│   ├── controllers/          # Controllers
│   ├── services/             # Business logic (ERP engine here)
│   └── repository/           # Data access (Prisma ready)
├── assets/img/               # Images + ERP mockups
├── assets/examples/          # Product demos (CasaManolo, etc.)
├── data/                     # leads.json + ERP demo data
└── docs/                     # Technical documentation
```

---

## ✨ Key Features

### 1. 🏭 **KaimanERP — Custom Industrial ERP** ⭐ *Core Differentiator*
- **Free initial diagnosis** + custom quotation
- **Real-time dashboard:** OEE, margin, orders, alerts
- **90-day implementation** with proprietary methodology
- **14-month ROI** documented in real cases
- **Modules:** Production, Quality, Stock, Purchasing, Maintenance, Cost Control

### 2. **3D CNC Experience**
- Three.js integration for interactive 3D visualization
- Page `/desarrollo-cnc-industrial` with interactive model
- Dynamically loaded models (GLTF/GLB format)
- Modern UI with particle effects

### 3. **Lead Management**
- Complete CRUD API (`POST/GET/PUT/DELETE /api/leads`)
- Data validation and sanitization
- Rate limiting and security (Helmet.js + CORS)
- Structured storage → Prisma migration ready

### 4. **Internationalization (i18n)**
- 10+ languages support (ES, EN, DE, FR, PT, IT, EU, JA, ZH-CN, CA)
- Automatic translation system (machine translation ready)
- Dynamic content per locale + alternative images
- Automatic SEO per language

### 5. **Security & Compliance**
- Helmet.js + CORS + Rate limiting (slow-down)
- GDPR compliant cookie consent banner
- Error tracking with Sentry
- Security headers configured (CSP, HSTS, etc.)

### 6. **Industrial Artificial Intelligence**
- Page `/inteligencia-artificial-empresas` with use cases
- Predictive maintenance, quality, demand forecasting
- Integration with ERP data for ML

---

## 📸 Visual Demo

| View | Desktop | Mobile | Description |
|------|---------|--------|-------------|
| **Main Landing** | ![Home Desktop](docs/screenshots/home-desktop.png) | ![Home Mobile](docs/screenshots/home-mobile.png) | Hero + value props + ERP CTA |
| **🏭 KaimanERP** | ![ERP Dashboard](docs/screenshots/erp.png) | - | Real-time dashboard, KPIs, diagnosis form |
| **3D CNC** | ![CNC 3D](docs/screenshots/cnc-3d.png) | - | Three.js interactive showcase |
| **Industrial AI** | ![IA](docs/screenshots/ia.png) | - | ML use cases + ERP integration |
| **Portfolio** | ![Portfolio](docs/screenshots/portfolio.png) | - | Real projects (CasaManolo, etc.) |
| **About Us** | ![About](docs/screenshots/about.png) | - | Team, methodology, values |

---

## 🚀 Technologies

| Technology | Version | Use |
|------------|---------|-----|
| Express | ^4.21 | Backend framework |
| Prisma | ^6.2 | ORM + ERP migrations ready |
| Three.js | ^0.180 | 3D CNC + ERP dashboard charts |
| Jest | ^30.2 | Testing framework |
| Sass | ^1.93 | Modular CSS preprocessor |
| Sentry | ^10.53 | Error tracking |
| Node.js | 24+ | Runtime (native ESM) |

---

## 🛠️ Scripts

```bash
# Development
npm run dev           # Watch mode server (nodemon)
npm run sass:watch    # Sass watch mode

# Production
npm start             # Production server
npm run sass:build    # Compile minified Sass

# Testing
npm test              # Jest unit + integration
npm run test:e2e      # E2E with Playwright (screenshots)

# ERP Specific
npm run erp:demo      # Load ERP demo data
npm run erp:dashboard # Start ERP dashboard only

# i18n / Internationalization
npm run i18n:mt       # Machine translation (Google/DeepL)
npm run i18n:extract  # Extract strings for translation

# Docker
docker build -t kaimancorp .
docker run -p 3000:3000 --env-file .env kaimancorp
```

---

## 📦 Deployment

### Docker (Recommended)

```dockerfile
# Included Dockerfile - multi-stage build
docker build -t kaimancorp .
docker run -d \
  -p 3000:3000 \
  --env-file .env \
  --name kaimancorp \
  kaimancorp
```

### Environment Variables

```env
# .env (do not commit - use .env.example)
PORT=3000
NODE_ENV=production
DATABASE_URL=postgresql://user:pass@host:5432/kaimancorp_erp
SENTRY_DSN=https://xxx@sentry.io/xxx
I18N_DEFAULT_LOCALE=es
ERP_DEMO_MODE=true
```

---

## 🎯 ERP Use Cases

### Target Industries
- **Discrete manufacturing** (machinery, automotive, electronics)
- **Process manufacturing** (chemical, food, pharmaceutical)
- **Job shops** (machining, cutting, welding)
- **Assembly** (mixed lines, variable configuration)

### KaimanERP Modules

| Module | Main Function | KPI Impacted |
|--------|---------------|--------------|
| **Production** | Orders, routings, work centers | OEE, Throughput |
| **Quality** | Certificates, non-conformances, traceability | Non-quality cost (-31%) |
| **Stock/Warehouse** | Locations, lots, expiry, cycle counting | Trapped capital (-8-15%) |
| **Purchasing** | Requisitions, suppliers, receipts | Lead time, Material cost |
| **Maintenance** | Work orders, preventive, predictive (AI) | Availability, MTTR |
| **Cost Control** | Standard/actual cost, margin per order | Production margin (real-time) |

---

## 📚 Additional Documentation

| Document | Description |
|----------|-------------|
| [ARCHITECTURE.md](./docs/ARCHITECTURE.md) | Clean Architecture, patterns, ERP flows |
| [ERP-SPECIFICATION.md](./docs/ERP-SPECIFICATION.md) | Complete KaimanERP functional specification |
| [API-REFERENCE.md](./docs/API-REFERENCE.md) | REST endpoints + ERP WebSocket |
| [SETUP.md](./docs/SETUP.md) | Local install, Docker, variables |
| [DEPLOYMENT.md](./docs/DEPLOYMENT.md) | CI/CD, staging, production, rollback |
| [CONTRIBUTING.md](./docs/CONTRIBUTING.md) | Contribution guide, code style, PR template |

---

## 🗺️ Roadmap / Future Improvements

### ✅ Completed
- [x] Responsive landing + i18n (10 languages)
- [x] Leads API CRUD + validation + rate limiting
- [x] 3D CNC Experience (Three.js + WebGL)
- [x] ERP page with real KPIs + diagnosis form
- [x] Real-time ERP dashboard (mock data → real ready)
- [x] GDPR cookie consent + Sentry error tracking
- [x] Docker multi-stage + Prisma ERP schema ready
- [x] Real screenshots (7 views) + public documentation

### 🚧 In Progress
- [ ] **JSON → PostgreSQL migration** (Prisma migrate deploy)
- [ ] **JWT Authentication** (roles: admin, plant_manager, operator, viewer)
- [ ] **Real-time WebSocket** (dashboard live sync < 1s)
- [ ] **Digital Quality Module** (certificates, non-conformances, digital signature)

### 📋 Planned Q1-Q2 2025
- [ ] **AI Predictive Maintenance** (vibration, temperature, current → failure)
- [ ] **MRP/Planning** (BOM explosion, purchase suggestions, finite capacity)
- [ ] **Operator Mobile App** (PWA: work reports, quality, maintenance)
- [ ] **OPC-UA/MTConnect Connector** (direct PLC/CNC reading)
- [ ] **Module Marketplace** (plugin architecture for verticals)

### 🔮 Long-term Vision
- [ ] **KaimanOS** — Full platform: ERP + MES + CMMS + LIMS + Light SCADA
- [ ] **Digital Twin** synchronized real-time
- [ ] **Generative AI** for ERP configuration (natural language → workflows)
- [ ] **Partner Ecosystem** (integrators, consultants, vertical ISVs)

---

## 📝 Current Status

| Status | Detail |
|--------|--------|
| **Development** | ✅ Active |
| **Testing** | ⏳ Jest + Playwright structure ready |
| **Documentation** | ✅ Complete (README + 6 technical docs) |
| **Deployment** | 🐳 Docker-ready + Prisma schema |
| **ERP Core** | ✅ Dashboard + KPIs + Diagnosis form |
| **Database** | ⏳ JSON → Prisma/PostgreSQL (migration pending) |
| **Authentication** | ⏳ JWT + RBAC (designed, not implemented) |
| **Real-time** | ⏳ WebSocket (architecture ready) |
| **Publication** | 🔒 **Documentation only public** |

---

## 🤝 Contributing

> **Important:** The ERP source code **is not open source**. This repository contains **only documentation and screenshots** for public presentation.

If you are a partner, customer, or integrator interested in KaimanERP:
1. Request **free diagnosis** at `/desarrollo-software-erp`
2. Access **guided demo** of the dashboard
3. Receive **custom proposal** within 48h

---

## 📄 License

**Documentation:** AGPL-3.0 (this public repository)  
**ERP Source Code:** Proprietary / Private — Not included in this repo

---

## 📞 Contact

- **Web:** [kaimancorp.com](https://www.kaimancorp.com)
- **ERP Demo:** `/desarrollo-software-erp` (free diagnosis)
- **Email:** erp@kaimancorp.com
- **LinkedIn:** [KaimanCorp](https://linkedin.com/company/kaimancorp)

---

## 🌐 Language Selector

| Language | README |
|----------|--------|
| 🇬🇧 **English** | [README.md](./README.md) *(this file)* |
| 🇪🇸 **Español** | [README.es.md](./README.es.md) |

---

> **Legal Notice:** This repository contains **only documentation, screenshots, and public specifications** of the KaimanCorp project. The complete source code, including the ERP engine (KaimanERP), OEE/margin calculation algorithms, database schemas, and proprietary business logic, **is not published** and remains in private organization repositories.