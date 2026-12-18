# KaimanCorp - Plataforma Web Corporativa 🇪🇸 | Corporate Web Platform 🇬🇧

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL_3.0-blue.svg)](https://www.gnu.org/licenses/agpl-3.0.html)
[![Node.js](https://img.shields.io/badge/Node.js-24+-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.21+-black.svg)](https://expressjs.com/)
[![Three.js](https://img.shields.io/badge/Three.js-0.180+-white.svg)](https://threejs.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-blue.svg)](https://www.docker.com/)

> **Stack:** Node.js + Express | Three.js | Sass | Docker  
> **Arquitectura:** Clean Architecture por capas | GDPR compliant | Multi-language ready  
> **Enfoque principal:** **ERP Industrial a Medida (KaimanERP)** — Dashboard en tiempo real, OEE, margen, implantación en 90 días

---

## 🎯 ¿Qué es? / What is it?

**ES:** KaimanCorp es una plataforma web corporativa modular que combina una landing page moderna con **KaimanERP** — un sistema ERP industrial a medida con dashboard en tiempo real, métricas OEE, control de margen de producción, y implantación documentada en 90 días con ROI a 14 meses.

**EN:** KaimanCorp is a modular corporate web platform combining a modern landing page with **KaimanERP** — a custom industrial ERP system featuring real-time dashboard, OEE metrics, production margin control, and documented 90-day implementation with 14-month ROI.

---

## 🏭 KaimanERP — El Corazón del Proyecto / The Core of the Project

### El Problema Industrial / The Industrial Problem

| Dolor Industrial | Impacto Cuantificado | Solución KaimanERP |
|------------------|----------------------|---------------------|
| **Burocracia manual** | 1h 30min/certificado → **3-5 min** (-95%) | Digitalización completa de calidad |
| **Inventario ciego** | 8-15% capital inmovilizado | Trazabilidad stock tiempo real |
| **OEE desconocido** | €8.000–25.000/año por 1% OEE | Dashboard OEE línea a línea |
| **Margen invisible** | Decisiones día 15 mes siguiente | Margen producción tiempo real |

### KPIs Documentados / Documented KPIs

| Métrica | Valor | Fuente |
|---------|-------|--------|
| **Productividad** | +23% | Auditorías pre-implatación |
| **Coste no calidad** | -31% | Certificados digitales vs papel |
| **ROI** | 14 meses | Casos reales implantados |
| **Tiempo implantación** | 90 días | Metodología propia |

### Dashboard KaimanERP — Tiempo Real / Real-Time Dashboard

![KaimanERP Dashboard](docs/screenshots/erp.png)

*Dashboard en tiempo real: OEE Línea 1 (87%), Margen producción (€34.2k), Órdenes activas (80/100), Alertas calidad (2), Sync: hace 3s*

**Características clave:**
- **OEE por línea** en tiempo real (no informes semanales)
- **Margen de producción** actualizado cada orden
- **Órdenes activas** con tracking completo
- **Alertas de calidad** automáticas
- **Sincronización < 3s** con planta

---

## 🏗️ Arquitectura / Architecture

### Stack Tecnológico / Tech Stack

| Capa / Layer | Tecnología / Technology | Propósito / Purpose |
|--------------|-------------------------|---------------------|
| **Frontend** | HTML5 + Sass (ESM) + Three.js | UI responsiva + 3D CNC + ERP Dashboard |
| **Backend** | Node.js 24+ + Express | API REST + SSR + ERP Engine |
| **Base de Datos** | JSON → Prisma ORM (PostgreSQL ready) | Leads + ERP data persistence |
| **Testing** | Jest | Unit + Integration + E2E |
| **Deployment** | Docker | Containerización completa |

### Estructura del Proyecto / Project Structure

```
kaimancorp/
├── views/pages/              # HTML landing + legal + ERP page
│   ├── index.html            # Landing principal
│   ├── desarrollo-software-erp-empresas.html  # 🏭 PÁGINA ERP CLAVE
│   ├── desarrollo-cnc-industrial.html         # 3D CNC showcase
│   ├── inteligencia-artificial-empresas.html  # IA industrial
│   ├── portfolio.html          # Portfolio digital
│   └── sobre-nosotros.html    # About us
├── src/scss/                 # Sass modular por capas
├── server/                   # Backend por capas (Clean Architecture)
│   ├── routes/               # Rutas API + Web
│   ├── controllers/          # Controladores
│   ├── services/             # Lógica negocio (ERP engine aquí)
│   └── repository/           # Acceso datos (Prisma ready)
├── assets/img/               # Imágenes + mockups ERP
├── assets/examples/          # Demos productos (CasaManolo, etc.)
├── data/                     # leads.json + ERP demo data
└── docs/                     # Documentación técnica
```

---

## ✨ Características Principales / Key Features

### 1. 🏭 **KaimanERP — ERP Industrial a Medida** ⭐ *Core Differentiator*
- **Diagnóstico inicial gratuito** + presupuesto a medida
- **Dashboard tiempo real:** OEE, margen, órdenes, alertas
- **Implantación 90 días** con metodología propia
- **ROI 14 meses** documentado en casos reales
- **Módulos:** Producción, Calidad, Stock, Compras, Mantenimiento, Costes

### 2. **Experiencia 3D CNC / 3D CNC Experience**
- Integración Three.js para visualización 3D interactiva
- Página `/desarrollo-cnc-industrial` con modelo interactivo
- Modelos cargados dinámicamente (formato GLTF/GLB)
- UI moderna con efectos de partículas

### 3. **Gestión de Leads / Lead Management**
- API CRUD completa (`POST/GET/PUT/DELETE /api/leads`)
- Validación y sanitización de datos
- Rate limiting y seguridad (Helmet.js + CORS)
- Almacenamiento estructurado → migración Prisma lista

### 4. **Internacionalización / Internationalization (i18n)**
- Soporte 10+ idiomas (ES, EN, DE, FR, PT, IT, EU, JA, ZH-CN, CA)
- Sistema automático de traducción (machine translation ready)
- Contenido dinámico por locale + imágenes alternativas
- SEO automático por idioma

### 5. **Seguridad & Compliance / Security & Compliance**
- Helmet.js + CORS + Rate limiting (slow-down)
- Cookie consent banner GDPR compliant
- Error tracking con Sentry
- Headers de seguridad configurados (CSP, HSTS, etc.)

### 6. **Inteligencia Artificial Industrial / Industrial AI**
- Página `/inteligencia-artificial-empresas` con casos de uso
- Predicción de mantenimiento, calidad, demanda
- Integración con datos ERP para ML

---

## 📸 Demostración Visual / Visual Demo

| Vista / View | Desktop | Mobile | Descripción / Description |
|--------------|---------|--------|---------------------------|
| **Landing Principal** | ![Home Desktop](docs/screenshots/home-desktop.png) | ![Home Mobile](docs/screenshots/home-mobile.png) | Hero + value props + CTA ERP |
| **🏭 KaimanERP** | ![ERP Dashboard](docs/screenshots/erp.png) | - | Dashboard tiempo real, KPIs, formulario diagnóstico |
| **3D CNC** | ![CNC 3D](docs/screenshots/cnc-3d.png) | - | Three.js interactive showcase |
| **IA Industrial** | ![IA](docs/screenshots/ia.png) | - | Casos uso ML + integración ERP |
| **Portfolio** | ![Portfolio](docs/screenshots/portfolio.png) | - | Proyectos reales (CasaManolo, etc.) |
| **Sobre Nosotros** | ![About](docs/screenshots/about.png) | - | Equipo, metodología, valores |

---

## 🚀 Tecnologías / Technologies

| Tecnología | Versión | Uso / Use |
|------------|---------|-----------|
| Express | ^4.21 | Framework backend |
| Prisma | ^6.2 | ORM + migraciones ERP ready |
| Three.js | ^0.180 | 3D CNC + ERP dashboard charts |
| Jest | ^30.2 | Testing framework |
| Sass | ^1.93 | CSS preprocesador modular |
| Sentry | ^10.53 | Error tracking |
| Node.js | 24+ | Runtime (ESM native) |

---

## 🛠️ Scripts / Scripts

```bash
# Desarrollo / Development
npm run dev           # Servidor watch mode (nodemon)
npm run sass:watch    # Sass watch mode

# Producción / Production
npm start             # Servidor producción
npm run sass:build    # Compilar Sass minificado

# Testing / Testing
npm test              # Jest unit + integration
npm run test:e2e      # E2E con Playwright (screenshots)

# ERP / ERP Specific
npm run erp:demo      # Cargar datos demo ERP
npm run erp:dashboard # Iniciar solo dashboard ERP

# i18n / Internationalization
npm run i18n:mt       # Machine translation (Google/DeepL)
npm run i18n:extract  # Extraer strings para traducción

# Docker
docker build -t kaimancorp .
docker run -p 3000:3000 --env-file .env kaimancorp
```

---

## 📦 Deployment / Deployment

### Docker (Recomendado / Recommended)

```dockerfile
# Dockerfile incluido - multi-stage build
docker build -t kaimancorp .
docker run -d \
  -p 3000:3000 \
  --env-file .env \
  --name kaimancorp \
  kaimancorp
```

### Variables de Entorno / Environment Variables

```env
# .env (no commitear - usar .env.example)
PORT=3000
NODE_ENV=production
DATABASE_URL=postgresql://user:pass@host:5432/kaimancorp_erp
SENTRY_DSN=https://xxx@sentry.io/xxx
I18N_DEFAULT_LOCALE=es
ERP_DEMO_MODE=true
```

---

## 🎯 Casos de Uso ERP / ERP Use Cases

### Industrias Objetivo / Target Industries
- **Fabricación discreta** (maquinaria, automoción, electrónica)
- **Proceso continuo** (química, alimentación, farmacéutica)
- **Job shop / Talleres** (mecanizado, corte, soldadura)
- **Ensamblaje** (líneas mixtas, configuración variable)

### Módulos KaimanERP / KaimanERP Modules

| Módulo | Función Principal | KPI Impactado |
|--------|-------------------|---------------|
| **Producción** | Órdenes, rutas, centros trabajo | OEE, Throughput |
| **Calidad** | Certificados, no conformidades, trazabilidad | Coste no calidad (-31%) |
| **Stock/Almacén** | Ubicaciones, lotes, caducidades, inventario cíclico | Capital inmovilizado (-8-15%) |
| **Compras** | Solicitudes, proveedores, recepciones | Lead time, Coste materia |
| **Mantenimiento** | Órdenes, preventivo, predictivo (IA) | Disponibilidad, MTTR |
| **Costes/Control** | Coste estándar/real, margen por orden | Margen producción (tiempo real) |

---

## 📚 Documentación Adicional / Additional Documentation

| Documento | Descripción |
|-----------|-------------|
| [ARQUITECTURA.md](./docs/ARQUITECTURA.md) | Clean Architecture, patrones, flujos ERP |
| [ERP-ESPECIFICACION.md](./docs/ERP-ESPECIFICACION.md) | Especificación funcional completa KaimanERP |
| [API-REFERENCE.md](./docs/API-REFERENCE.md) | Endpoints REST + WebSocket ERP |
| [SETUP.md](./docs/SETUP.md) | Instalación local, Docker, variables |
| [DEPLOYMENT.md](./docs/DEPLOYMENT.md) | CI/CD, staging, producción, rollback |
| [CONTRIBUTING.md](./docs/CONTRIBUTING.md) | Guía contribución, code style, PR template |

---

## 🗺️ Roadmap / Futuras Mejoras / Future Improvements

### ✅ Completado / Done
- [x] Landing page responsive + i18n (10 idiomas)
- [x] API Leads CRUD + validación + rate limiting
- [x] Experiencia 3D CNC (Three.js + WebGL)
- [x] Página ERP con KPIs reales + formulario diagnóstico
- [x] Dashboard ERP tiempo real (mock data → real ready)
- [x] Cookie consent GDPR + Sentry error tracking
- [x] Docker multi-stage + Prisma schema ERP ready
- [x] Screenshots reales (7 vistas) + documentación pública

### 🚧 En Progreso / In Progress
- [ ] **Migración JSON → PostgreSQL** (Prisma migrate deploy)
- [ ] **Autenticación JWT** (roles: admin, plant_manager, operator, viewer)
- [ ] **WebSocket tiempo real** (dashboard live sync < 1s)
- [ ] **Módulo Calidad digital** (certificados, no conformidades, firma digital)

### 📋 Planificado Q1-Q2 2025 / Planned
- [ ] **Mantenimiento Predictivo IA** (vibración, temperatura, corriente → fallo)
- [ ] **MRP/Planificación** (explosión BOM, sugerencias compra, capacidad finita)
- [ ] **App móvil operarios** (PWA: partes trabajo, calidad, mantenimiento)
- [ ] **Connector OPC-UA/MTConnect** (lectura directa PLC/CNC)
- [ ] **Marketplace módulos** (plugin architecture para verticales)

### 🔮 Visión Larga / Long-term Vision
- [ ] **KaimanOS** — Plataforma completa: ERP + MES + CMMS + LIMS + SCADA ligero
- [ ] **Gemelo Digital** (Digital Twin) sincronizado tiempo real
- [ ] **IA Generativa** para configuración ERP (natural language → workflows)
- [ ] **Ecosistema partners** (integradores, consultores, ISVs verticales)

---

## 📝 Estado Actual / Current Status

| Estado / Status | Detalle / Detail |
|-----------------|------------------|
| **Desarrollo / Development** | ✅ Activo / Active |
| **Testing** | ⏳ Estructura Jest + Playwright lista |
| **Documentación / Documentation** | ✅ Completa (README + 6 docs técnicos) |
| **Deployment** | 🐳 Docker-ready + Prisma schema |
| **ERP Core** | ✅ Dashboard + KPIs + Formulario diagnóstico |
| **Base de Datos** | ⏳ JSON → Prisma/PostgreSQL (migración pendiente) |
| **Autenticación** | ⏳ JWT + RBAC (diseñado, no implementado) |
| **Tiempo Real** | ⏳ WebSocket (arquitectura lista) |
| **Publicación / Publication** | 🔒 **Solo documentación pública** / **Docs only public** |

---

## 🤝 Contribuir / Contributing

> **Importante:** El código fuente del ERP **no es open source**. Este repositorio contiene **solo documentación y capturas** para presentación pública.

Si eres partner, cliente o integrador interesado en KaimanERP:
1. Solicita **diagnóstico gratuito** en `/desarrollo-software-erp`
2. Accede a **demo guiada** del dashboard
3. Recibe **propuesta a medida** en 48h

---

## 📄 Licencia / License

**Documentación:** AGPL-3.0 (este repositorio público)  
**Código fuente ERP:** Propietario / Private — No incluido en este repo

---

## 📞 Contacto / Contact

- **Web:** [kaimancorp.com](https://www.kaimancorp.com)
- **ERP Demo:** `/desarrollo-software-erp` (diagnóstico gratis)
- **Email:** erp@kaimancorp.com
- **LinkedIn:** [KaimanCorp](https://linkedin.com/company/kaimancorp)

---

## 🌐 Selector de Idioma / Language Selector

| Idioma | README |
|--------|--------|
| 🇪🇸 **Español** | [README.es.md](./README.es.md) *(este archivo)* |
| 🇬🇧 **English** | [README.md](./README.md) |

---

> **Nota Legal:** Este repositorio contiene **únicamente documentación, capturas de pantalla y especificaciones públicas** del proyecto KaimanCorp. El código fuente completo, incluyendo el motor ERP (KaimanERP), algoritmos de cálculo OEE/margen, esquemas de base de datos, y lógica de negocio propietaria, **no se publica** y permanece en repositorios privados de la organización.