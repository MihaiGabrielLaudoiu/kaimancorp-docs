# KaimanCorp - Documentación Técnica Pública / Public Technical Documentation

> **Nota:** Este documento describe el proyecto sin revelar código fuente ni secretos del servidor. El enfoque principal es **KaimanERP** — ERP Industrial a Medida.

---

## 📖 Descripción General / Overview

KaimanCorp es una plataforma web corporativa modular construida con Node.js/Express que sirve contenido estático con backend dinámico. Su **diferenciador principal** es **KaimanERP** — un sistema ERP industrial a medida con dashboard en tiempo real, métricas OEE, control de margen de producción, y implantación documentada en 90 días con ROI a 14 meses.

**Arquitectura:** Clean Architecture por capas (Routes → Controllers → Services → Repository) preparada para escalar a microservicios.

---

## 🏭 KaimanERP — Especificación Funcional / Functional Specification

### Problema que Resuelve / Problem Solved

Las empresas manufactureras operan con **visibilidad cero** en tiempo real:
- **Certificados de calidad** creados a mano: 1h 30min → **3-5 min digital** (-95%)
- **Stock ciego**: 8-15% capital inmovilizado innecesariamente
- **OEE desconocido**: Cada 1% OEE = €8.000–25.000/año perdidos
- **Margen invisible**: Decisiones de precio día 15 del mes siguiente

### Solución KaimanERP / KaimanERP Solution

| Módulo | Funcionalidad Core | KPI Impactado | Valor Cuantificado |
|--------|-------------------|---------------|-------------------|
| **Producción** | Órdenes, rutas, centros trabajo, partes | OEE, Throughput | +23% productividad |
| **Calidad** | Certificados digitales, no conformidades, trazabilidad | Coste no calidad | -31% |
| **Stock/Almacén** | Ubicaciones, lotes, caducidades, inventario cíclico | Capital inmovilizado | -8% a -15% |
| **Compras** | Solicitudes, proveedores, recepciones, lead times | Coste materia, OTIF | Optimización lead time |
| **Mantenimiento** | Órdenes, preventivo, predictivo (IA ready) | Disponibilidad, MTTR | Reducción paradas no planificadas |
| **Costes/Control** | Coste estándar/real, margen por orden/centro | Margen producción | Tiempo real (no día 15) |

### Dashboard Tiempo Real / Real-Time Dashboard

**Métricas visibles < 3s:**
- **OEE por línea** (disponibilidad × rendimiento × calidad)
- **Margen producción** €/orden, €/hora, % por centro
- **Órdenes activas** (en curso / pendientes / completadas)
- **Alertas calidad** (no conformidades abiertas, certificados pendientes)
- **Stock crítico** (bajo mínimo, caducados, cuarentena)
- **Mantenimiento** (próximas preventivas, correctivas abiertas)

### Metodología Implantación / Implementation Methodology

| Fase | Duración | Entregable |
|------|----------|------------|
| **1. Diagnóstico** | 1 semana | Informe gaps + ROI estimado |
| **2. Parametrización** | 3 semanas | Maestros, rutas, centros, usuarios |
| **3. Migración datos** | 2 semanas | Artículos, BOMs, stocks, proveedores |
| **4. Piloto línea** | 2 semanas | 1 línea productiva real |
| **5. Despliegue completo** | 4 semanas | Resto líneas + formación |
| **Total** | **~90 días** | **ERP operativo + ROI tracking** |

**ROI documentado:** 14 meses (casos reales: maquinaria, automoción, alimentación)

---

## 🏗️ Arquitectura Técnica / Technical Architecture

### Stack Completo / Complete Stack

| Categoría | Tecnología | Versión | Justificación |
|-----------|------------|---------|---------------|
| **Runtime** | Node.js | 24+ | ESM nativo, performance, LTS |
| **Framework** | Express | ^4.21 | Maduro, middleware ecosystem |
| **ORM** | Prisma | ^6.2 | Type-safe, migraciones, multi-DB |
| **DB Target** | PostgreSQL | 16+ | JSONB, window functions, fiabilidad |
| **3D/Charts** | Three.js | ^0.180 | WebGL, GPU acceleration, ERP charts |
| **CSS** | Sass | ^1.93 | Modular, variables, mixins, nesting |
| **Testing** | Jest | ^30.2 | Unit/Integration, coverage, snapshots |
| **E2E** | Playwright | ^1.40 | Multi-browser, screenshots, CI ready |
| **Error Tracking** | Sentry | ^10.53 | Real-time, release tracking, breadcrumbs |
| **Security** | Helmet + CORS + Rate-limit | Latest | CSP, HSTS, XSS protection |
| **Container** | Docker | Multi-stage | Build cache, security, size optimization |

### Estructura Clean Architecture / Clean Architecture Structure

```
server/
├── app.js                    # Entry point, middleware, DI container
├── config/                   # Configuración por entorno
│   ├── database.js           # Prisma client singleton
│   ├── sentry.js             # Error tracking config
│   └── i18n.js               # Locales, fallbacks, RTL
├── routes/                   # Capa presentación (HTTP)
│   ├── web/                  # Rutas SSR (vistas HTML)
│   │   ├── index.js          # Landing + páginas estáticas
│   │   ├── erp.js            # 🏭 Rutas ERP (dashboard, diagnosis)
│   │   ├── cnc.js            # 3D CNC showcase
│   │   └── api-docs.js       # Swagger UI
│   └── api/                  # Rutas REST API
│       ├── leads.js          # CRUD leads
│       ├── erp/              # 🏭 API ERP
│       │   ├── dashboard.js  # Métricas tiempo real (WS ready)
│       │   ├── orders.js     # Órdenes producción
│       │   ├── quality.js    # Certificados, no conformidades
│       │   ├── stock.js      # Movimientos, ubicaciones, lotes
│       │   ├── purchases.js  # Solicitudes, recepciones
│       │   ├── maintenance.js# Órdenes, preventivo
│       │   └── costs.js      # Costes, márgenes, análisis
│       └── health.js         # Health checks (k8s ready)
├── controllers/              # Capa control (request/response)
│   ├── web/                  # Controladores vistas
│   └── api/                  # Controladores API (validación, DTOs)
├── services/                 # Capa negocio (lógica pura)
│   ├── erp/                  # 🏭 MOTOR ERP
│   │   ├── oee-calculator.js     # Cálculo OEE tiempo real
│   │   ├── margin-engine.js      # Margen producción por orden
│   │   ├── mrp-engine.js         # Planificación necesidades (futuro)
│   │   ├── quality-engine.js     # Certificados, trazabilidad
│   │   ├── stock-engine.js       # Movimientos, valoración, alertas
│   │   └── predictive-maintenance.js # IA mantenimiento (futuro)
│   ├── leads.service.js      # Lógica leads + scoring
│   ├── i18n.service.js       # Traducciones, fallback, pluralización
│   └── email.service.js      # Notificaciones (nodemailer/SendGrid)
├── repository/               # Capa datos (Prisma)
│   ├── prisma/               # Cliente Prisma + extensiones
│   ├── leads.repository.js   # CRUD leads
│   └── erp/                  # 🏭 Repositorios ERP
│       ├── order.repository.js
│       ├── quality.repository.js
│       ├── stock.repository.js
│       └── ...
├── middleware/               # Middlewares Express
│   ├── auth.js               # JWT + RBAC (diseñado)
│   ├── validation.js         # Zod schemas
│   ├── rate-limit.js         # Slow-down + IP/endpoint
│   ├── i18n.js               # Locale detection (header, cookie, URL)
│   └── error-handler.js      # Centralizado + Sentry
└── utils/                    # Utilidades puras
    ├── date.js               # Formateo, zonas horarias
    ├── number.js             # Redondeo financiero, divisas
    └── crypto.js             # Hash, tokens, firmas
```

### Base de Datos — Esquema ERP / Database — ERP Schema (Prisma)

```prisma
// schema.prisma - Extracto modelo ERP
generator client {
  provider = "prisma-client-js"
  previewFeatures = ["jsonProtocol"]
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ===== MAESTROS =====
model Company {
  id        String   @id @default(cuid())
  name      String
  code      String   @unique
  plants    Plant[]
  users     User[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Plant {
  id        String   @id @default(cuid())
  companyId String
  company   Company  @relation(fields: [companyId], references: [id])
  code      String
  name      String
  workCenters WorkCenter[]
  warehouses Warehouse[]
  @@unique([companyId, code])
}

model WorkCenter {
  id        String   @id @default(cuid())
  plantId   String
  plant     Plant    @relation(fields: [plantId], references: [id])
  code      String
  name      String
  type      WorkCenterType // MACHINE, ASSEMBLY, INSPECTION, etc.
  capacity  Float    // Horas/día
  oeeTarget Float    @default(85)
  @@unique([plantId, code])
}

// ===== PRODUCCIÓN =====
model ProductionOrder {
  id          String   @id @default(cuid())
  plantId     String
  plant       Plant    @relation(fields: [plantId], references: [id])
  workCenterId String
  workCenter  WorkCenter @relation(fields: [workCenterId], references: [id])
  itemId      String
  item        Item     @relation(fields: [itemId], references: [id])
  orderNumber String   @unique
  qtyPlanned  Float
  qtyProduced Float    @default(0)
  qtyScrap    Float    @default(0)
  status      OrderStatus // PLANNED, RELEASED, IN_PROGRESS, COMPLETED, CLOSED
  startDate   DateTime?
  endDate     DateTime?
  actualStart DateTime?
  actualEnd   DateTime?
  // OEE Calculado
  availability  Float? // %
  performance   Float? // %
  quality       Float? // %
  oee           Float? // %
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
}

model OrderOperation {
  id              String   @id @default(cuid())
  orderId         String
  order           ProductionOrder @relation(fields: [orderId], references: [id], onDelete: Cascade)
  sequence        Int
  workCenterId    String
  workCenter      WorkCenter @relation(fields: [workCenterId], references: [id])
  setupTime       Float    // Minutos
  runTimePerUnit  Float    // Minutos/unidad
  qtyCompleted    Float    @default(0)
  startTime       DateTime?
  endTime         DateTime?
}

// ===== CALIDAD =====
model QualityCertificate {
  id          String   @id @default(cuid())
  orderId     String
  order       ProductionOrder @relation(fields: [orderId], references: [id])
  certificateNumber String @unique
  type        CertType // FIRST_ARTICLE, IN_PROCESS, FINAL, SHIPPING
  status      CertStatus // DRAFT, SIGNED, APPROVED, REJECTED
  inspectorId String
  inspector   User     @relation(fields: [inspectorId], references: [id])
  signedAt    DateTime?
  digitalSignature String? // Base64/PKCS#7
  measurements Json    // Valores medidos vs especificación
  createdAt   DateTime @default(now())
}

model NonConformance {
  id          String   @id @default(cuid())
  orderId     String?
  order       ProductionOrder? @relation(fields: [orderId], references: [id])
  ncNumber    String   @unique
  type        NCType // PRODUCT, PROCESS, SUPPLIER, CUSTOMER
  severity    Severity // MINOR, MAJOR, CRITICAL
  description String
  rootCause   String?
  correctiveAction String?
  preventiveAction String?
  status      NCStatus // OPEN, INVESTIGATING, CLOSED, VERIFIED
  costImpact  Float?   // Coste no calidad calculado
  createdAt   DateTime @default(now())
  closedAt    DateTime?
}

// ===== STOCK/ALMACÉN =====
model Warehouse {
  id        String   @id @default(cuid())
  plantId   String
  plant     Plant    @relation(fields: [plantId], references: [id])
  code      String
  name      String
  type      WarehouseType // RAW, WIP, FINISHED, QUARANTINE, CONSIGNMENT
  locations Location[]
  @@unique([plantId, code])
}

model StockLot {
  id          String   @id @default(cuid())
  itemId      String
  item        Item     @relation(fields: [itemId], references: [id])
  warehouseId String
  warehouse   Warehouse @relation(fields: [warehouseId], references: [id])
  locationId  String?
  location    Location? @relation(fields: [locationId], references: [id])
  lotNumber   String
  qtyOnHand   Float    @default(0)
  qtyReserved Float    @default(0)
  qtyAvailable Float   @default(0) // Computed: onHand - reserved
  unitCost    Float    // Coste medio ponderado
  status      LotStatus // AVAILABLE, QUARANTINE, BLOCKED, EXPIRED
  expiryDate  DateTime?
  receivedDate DateTime @default(now())
  @@unique([itemId, lotNumber])
}

model StockMovement {
  id           String   @id @default(cuid())
  lotId        String
  lot          StockLot @relation(fields: [lotId], references: [id])
  type         MovementType // RECEIPT, ISSUE, TRANSFER, ADJUSTMENT, SCRAP, RETURN
  qty          Float
  fromLocation String?
  toLocation   String?
  reference    String? // Order, PO, NC, etc.
  userId       String
  user         User     @relation(fields: [userId], references: [id])
  createdAt    DateTime @default(now())
}

// ===== COMPRAS =====
model PurchaseOrder {
  id          String   @id @default(cuid())
  poNumber    String   @unique
  supplierId  String
  supplier    Supplier @relation(fields: [supplierId], references: [id])
  status      POStatus // DRAFT, SENT, CONFIRMED, PARTIAL_RECEIVED, RECEIVED, CLOSED
  orderDate   DateTime @default(now())
  expectedDate DateTime
  lines       PurchaseOrderLine[]
  totalAmount Float    @default(0)
  currency    String   @default("EUR")
}

model PurchaseOrderLine {
  id           String   @id @default(cuid())
  poId         String
  po           PurchaseOrder @relation(fields: [poId], references: [id], onDelete: Cascade)
  itemId       String
  item         Item     @relation(fields: [itemId], references: [id])
  qtyOrdered   Float
  qtyReceived  Float    @default(0)
  unitPrice    Float
  lineTotal    Float    // qtyOrdered * unitPrice
  expectedDate DateTime
}

// ===== MANTENIMIENTO =====
model MaintenanceOrder {
  id          String   @id @default(cuid())
  workCenterId String
  workCenter  WorkCenter @relation(fields: [workCenterId], references: [id])
  moNumber    String   @unique
  type        MOType // PREVENTIVE, CORRECTIVE, PREDICTIVE, IMPROVEMENT
  priority    Priority // LOW, MEDIUM, HIGH, CRITICAL
  status      MOStatus // PLANNED, ASSIGNED, IN_PROGRESS, WAITING_PARTS, COMPLETED, CLOSED
  description String
  plannedDate DateTime
  startedAt   DateTime?
  completedAt DateTime?
  downtime    Float?   // Minutos parada real
  cost        Float?   // Coste total (repuestos + mano obra + parada)
  createdAt   DateTime @default(now())
}

// ===== COSTES =====
model CostCenter {
  id          String   @id @default(cuid())
  plantId     String
  plant       Plant    @relation(fields: [plantId], references: [id])
  code        String
  name        String
  type        CostCenterType // PRODUCTION, SUPPORT, ADMIN, SALES
  parentId    String?
  parent      CostCenter? @relation("CostCenterHierarchy", fields: [parentId], references: [id])
  children    CostCenter[] @relation("CostCenterHierarchy")
  @@unique([plantId, code])
}

model ProductionCost {
  id           String   @id @default(cuid())
  orderId      String
  order        ProductionOrder @relation(fields: [orderId], references: [id])
  costCenterId String
  costCenter   CostCenter @relation(fields: [costCenterId], references: [id])
  type         CostType // MATERIAL, LABOR, OVERHEAD, SUBCONTRACT, TOOLING
  amount       Float
  qty          Float
  unitCost     Float    // amount / qty
  date         DateTime @default(now())
  // Margen calculado
  revenue      Float?   // Precio venta * qty
  margin       Float?   // revenue - amount
  marginPct    Float?   // margin / revenue * 100
}

// ===== USUARIOS / RBAC =====
model User {
  id           String   @id @default(cuid())
  email        String   @unique
  passwordHash String
  name         String
  role         Role     @default(OPERATOR) // ADMIN, PLANT_MANAGER, SUPERVISOR, OPERATOR, VIEWER
  plantId      String?
  plant        Plant?   @relation(fields: [plantId], references: [id])
  language     String   @default("es")
  isActive     Boolean  @default(true)
  lastLogin    DateTime?
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}

enum Role {
  ADMIN
  PLANT_MANAGER
  SUPERVISOR
  OPERATOR
  VIEWER
}

// ... más enums y modelos en schema completo
```

---

## 🔌 API Endpoints — ERP / ERP API Endpoints

### Dashboard Tiempo Real / Real-Time Dashboard

```http
GET /api/erp/dashboard/metrics
# Response: OEE, margin, orders, alerts, stock (aggregated)
# Query: ?plantId=&workCenterId=&from=&to=
# WebSocket: /api/erp/dashboard/ws (push < 1s)

GET /api/erp/dashboard/oee
# Response: { availability, performance, quality, oee, trend: [] }
# Filtros: line, shift, dateRange

GET /api/erp/dashboard/margin
# Response: { total, byOrder, byWorkCenter, byItem, trend: [] }
```

### Órdenes de Producción / Production Orders

```http
GET    /api/erp/orders                    # Lista con filtros
POST   /api/erp/orders                    # Crear orden
GET    /api/erp/orders/:id                # Detalle + operaciones + OEE
PUT    /api/erp/orders/:id                # Actualizar
POST   /api/erp/orders/:id/release        # Liberar a planta
POST   /api/erp/orders/:id/start          # Iniciar (timestamp real)
POST   /api/erp/orders/:id/complete       # Completar (qty, scrap)
POST   /api/erp/orders/:id/operations/:opId/start
POST   /api/erp/orders/:id/operations/:opId/complete
```

### Calidad / Quality

```http
GET    /api/erp/quality/certificates      # Lista certificados
POST   /api/erp/quality/certificates      # Crear certificado
PUT    /api/erp/quality/certificates/:id/sign  # Firmar digitalmente
GET    /api/erp/quality/non-conformances  # Lista no conformidades
POST   /api/erp/quality/non-conformances  # Crear NC
PUT    /api/erp/quality/non-conformances/:id/close # Cerrar con acciones
```

### Stock / Inventory

```http
GET    /api/erp/stock/lots                # Lotes con disponibilidad
GET    /api/erp/stock/movements           # Historial movimientos
POST   /api/erp/stock/movements           # Registrar movimiento
GET    /api/erp/stock/alerts              # Stock crítico, caducados, cuarentena
GET    /api/erp/stock/valuation           # Valoración stock (FIFO/LIFO/Weighted)
```

### Compras / Purchasing

```http
GET    /api/erp/purchases/orders          # Órdenes compra
POST   /api/erp/purchases/orders          # Crear OC
POST   /api/erp/purchases/orders/:id/receive # Recepción mercancía
GET    /api/erp/purchases/suggestions     # Sugerencias MRP (futuro)
```

### Mantenimiento / Maintenance

```http
GET    /api/erp/maintenance/orders        # Órdenes mantenimiento
POST   /api/erp/maintenance/orders        # Crear OM
POST   /api/erp/maintenance/orders/:id/start
POST   /api/erp/maintenance/orders/:id/complete
GET    /api/erp/maintenance/plan          # Plan preventivo (calendar)
GET    /api/erp/maintenance/kpi           # MTTR, MTBF, disponibilidad
```

### Costes / Cost Control

```http
GET    /api/erp/costs/production          # Costes por orden
GET    /api/erp/costs/margin              # Margen por orden/centro/artículo
GET    /api/erp/costs/analysis            # Desviación estándar vs real
GET    /api/erp/costs/by-center           # Costes por centro de coste
```

---

## 🎨 Frontend — Páginas Clave / Key Pages

### 1. Landing Page (`/`) — Hero + Value Props ERP
- Hero con CTA principal: **"Quiero mi diagnóstico ERP gratis"**
- 4 pilares de valor cuantificados (+23%, -31%, 14m ROI, 90d)
- Testimonios clientes anonimizados
- Logos partners/integradores

### 2. 🏭 Página ERP (`/desarrollo-software-erp`) — **PÁGINA CLAVE**
- **Hero:** "Tu fábrica produce. Sin datos en tiempo real, el margen se escapa."
- **KPIs hero:** +23% productividad, -31% coste no calidad, 14m ROI, 90d implantación
- **Dashboard interactivo** (mock data realista): OEE, Margen, Órdenes, Alertas
- **Coste del caos:** 4 dolores cuantificados con botones "Ver cuánto pierdes"
- **KaimanERP modules:** Grid 6 módulos con descripción + KPI impactado
- **Formulario diagnóstico:** Empresa, planta, líneas, contactos → Lead calificado
- **CTA final:** "Diagnóstico gratuito en 48h"

### 3. 3D CNC (`/desarrollo-cnc-industrial`)
- Three.js scene con modelo máquina CNC interactivo
- Controles: rotar, zoom, explosión, animación ciclo
- Hotspots con info técnica (husillo, magacin, control, mesa)
- Integración ERP: "Esta máquina reporta OEE a KaimanERP"

### 4. IA Industrial (`/inteligencia-artificial-empresas`)
- Casos uso: Mantenimiento predictivo, Calidad visual, Demanda, Optimización
- Arquitectura: ERP → Data Lake → ML Pipeline → Acciones ERP
- Demo: Predicción fallo rodamiento (vibración + temperatura)

### 5. Portfolio (`/portfolio`)
- Proyectos reales anonimizados (CasaManolo, etc.)
- Filtros: Industria, Módulos ERP, Tecnologías
- Caso estudio: "Cómo recuperaron 12% capital en stock"

---

## 🧪 Testing Strategy / Estrategia Testing

| Nivel | Herramienta | Cobertura Objetivo | Qué Testa |
|-------|-------------|-------------------|-----------|
| **Unit** | Jest | 80%+ services/utils | OEE calc, margin engine, stock valuation |
| **Integration** | Jest + Testcontainers | 60%+ repository | Prisma queries, transactions, migrations |
| **API** | Jest + Supertest | 70%+ endpoints | CRUD, validación, auth, rate-limit |
| **E2E** | Playwright | 10 critical paths | Diagnosis flow, dashboard, order lifecycle |
| **Visual** | Playwright + Percy | 7 key pages | Regression visual (screenshots) |

### Tests Críticos ERP / Critical ERP Tests

```javascript
// tests/unit/erp/oee-calculator.test.js
describe('OEE Calculator', () => {
  test('calculates OEE = Availability × Performance × Quality', () => {
    const result = calculateOEE({
      plannedTime: 480,      // min (8h)
      downtime: 60,          // min
      idealCycleTime: 0.5,   // min/unit
      totalUnits: 800,
      goodUnits: 760
    });
    expect(result.availability).toBeCloseTo(87.5);  // (480-60)/480
    expect(result.performance).toBeCloseTo(83.3);   // (800*0.5)/420
    expect(result.quality).toBeCloseTo(95);         // 760/800
    expect(result.oee).toBeCloseTo(69.3);           // 0.875 * 0.833 * 0.95
  });
});

// tests/unit/erp/margin-engine.test.js
describe('Margin Engine', () => {
  test('calculates real-time margin per order', () => {
    const margin = calculateMargin({
      revenue: 50000,
      materialCost: 18000,
      laborCost: 8000,
      overheadCost: 5000,
      subcontractCost: 3000
    });
    expect(margin.totalCost).toBe(34000);
    expect(margin.margin).toBe(16000);
    expect(margin.marginPct).toBe(32);
  });
});
```

---

## 🚀 Deployment & Operations / Despliegue y Operaciones

### Docker Multi-Stage Build

```dockerfile
# Dockerfile
# Stage 1: Build
FROM node:24-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run sass:build
RUN npx prisma generate

# Stage 2: Runtime
FROM node:24-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/views ./views
COPY --from=builder /app/public ./public
USER node
EXPOSE 3000
CMD ["node", "server/app.js"]
```

### Docker Compose (Development + Stack)

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    env_file: .env
    depends_on:
      - postgres
      - redis
    volumes:
      - ./views:/app/views:ro
      - ./public:/app/public:ro

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: kaimancorp_erp
      POSTGRES_USER: kaiman
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  # Opcional: pgAdmin, Mailhog, MinIO (S3 local)

volumes:
  postgres_data:
  redis_data:
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: CI/CD
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: test }
        ports: [5432:5432]
        options: --health-cmd="pg_isready" --health-interval=10s
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '24', cache: 'npm' }
      - run: npm ci
      - run: npx prisma migrate deploy
        env: { DATABASE_URL: postgresql://postgres:test@localhost:5432/test }
      - run: npm test
      - run: npm run test:e2e
        env: { PLAYWRIGHT_BASE_URL: http://localhost:3000 }

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy-staging:
    needs: build
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - run: |
          ssh deploy@staging "docker pull ghcr.io/${{ github.repository }}:${{ github.sha }} &&
          docker tag ghcr.io/${{ github.repository }}:${{ github.sha }} kaimancorp:staging &&
          docker compose -f docker-compose.staging.yml up -d"

  deploy-prod:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: |
          # Blue-green deployment con health checks
          ssh deploy@prod "./deploy-blue-green.sh ${{ github.sha }}"
```

---

## 📊 Monitoring & Observability / Monitorización

### Métricas Clave / Key Metrics

| Métrica | Alerta | Dashboard |
|---------|--------|-----------|
| **API Latency p95** | > 500ms | Grafana |
| **Error Rate** | > 1% | Sentry + Grafana |
| **ERP Dashboard Sync** | > 5s | Custom + Grafana |
| **OEE Calculation Time** | > 100ms | Custom |
| **DB Connections** | > 80% pool | Grafana |
| **Disk Space** | > 80% | Node Exporter |

### Health Checks

```http
GET /health              # Liveness (k8s)
GET /health/ready        # Readiness (DB, Redis, ERP engine)
GET /health/erp          # ERP engine status (calculators, cache)
```

---

## 🔐 Seguridad / Security

### Implementado / Implemented
- ✅ Helmet.js (CSP, HSTS, X-Frame, XSS, Referrer-Policy)
- ✅ CORS configurado (orígenes permitidos)
- ✅ Rate limiting (IP + endpoint, slow-down)
- ✅ Validación Zod en todos los endpoints
- ✅ Sanitización HTML (DOMPurify en frontend)
- ✅ Cookie consent GDPR (categorías: necessary, analytics, marketing)
- ✅ Sentry error tracking (PII filtering)
- ✅ Headers seguridad: `X-Content-Type-Options: nosniff`

### Pendiente / Planned (Auth Module)
- 🔲 JWT Access + Refresh tokens (RS256)
- 🔲 RBAC: ADMIN, PLANT_MANAGER, SUPERVISOR, OPERATOR, VIEWER
- 🔲 Permisos por planta + módulo ERP
- 🔲 2FA (TOTP) para roles admin/manager
- 🔲 Auditoría acciones sensibles (firma certificado, cierre NC, ajuste stock)
- 🔲 Session management (Redis, revocación, device tracking)

---

## 📈 Performance / Rendimiento

### Benchmarks Objetivo / Target Benchmarks

| Operación | Target P95 | Actual (Mock) |
|-----------|------------|---------------|
| Landing page (SSR) | < 200ms | ~120ms |
| ERP Dashboard API | < 300ms | ~180ms |
| OEE Calculation (1000 orders) | < 100ms | ~45ms |
| Margin Calculation (500 orders) | < 150ms | ~65ms |
| Stock Valuation (10k lots) | < 500ms | ~280ms |
| WebSocket Push (dashboard) | < 50ms | ~15ms |

### Optimizaciones Implementadas / Implemented Optimizations
- **Prisma:** `findMany` con `select` preciso, `cursor` pagination
- **Caching:** Redis para dashboard aggregates (TTL 5s)
- **Database:** Índices compuestos en `ProductionOrder(plantId, status, dates)`
- **Frontend:** Code splitting, lazy load Three.js, Service Worker
- **Docker:** Multi-stage, `.dockerignore`, layer caching

---

## 🗂️ Estructura Repositorio Público / Public Repo Structure

```
kaimancorp-docs/                    # ← ESTE REPO (público)
├── README.md                       # English (este archivo base)
├── README.es.md                    # Español
├── LICENSE                         # AGPL-3.0
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── ARCHITECTURE.md             # Clean Architecture + ERP flows
│   ├── ERP-SPECIFICATION.md        # Spec funcional completa KaimanERP
│   ├── API-REFERENCE.md            # Endpoints REST + WebSocket
│   ├── SETUP.md                    # Instalación local + Docker
│   ├── DEPLOYMENT.md               # CI/CD, staging, prod, rollback
│   ├── CONTRIBUTING.md             # Guía contribución
│   ├── SECURITY.md                 # Política seguridad + responsible disclosure
│   └── screenshots/                # 7 capturas reales
│       ├── home-desktop.png
│       ├── home-mobile.png
│       ├── erp.png                 # 🏭 Dashboard ERP
│       ├── cnc-3d.png
│       ├── ia.png
│       ├── portfolio.png
│       └── about.png
└── .gitignore
```

---

## 📝 Changelog / Historial de Cambios

### v1.0.0-docs (2026-12-18) — Documentación Pública Inicial
- ✅ README bilingüe (EN/ES) con selector idioma
- ✅ 7 screenshots reales (incl. dashboard ERP)
- ✅ Especificación funcional KaimanERP completa
- ✅ Schema Prisma ERP (modelos producción, calidad, stock, compras, mantenimiento, costes)
- ✅ API Reference endpoints ERP
- ✅ Arquitectura Clean Architecture documentada
- ✅ Roadmap detallado (Done, In Progress, Q1-Q2 2025, Long-term)
- ✅ Deployment docs (Docker, CI/CD, Monitoring)
- ✅ Licencia AGPL-3.0 (docs) + nota código propietario

---

## 📄 Licencia / License

**Este repositorio (documentación):** AGPL-3.0  
**Código fuente KaimanERP:** Propietario / Private — No incluido

Ver [LICENSE](./LICENSE) para términos completos.

---

## 📞 Contacto Comercial / Business Contact

Para **diagnóstico ERP gratuito**, **demo guiada**, o **propuesta a medida**:

| Canal | Detalle |
|-------|---------|
| **Web Form** | `/desarrollo-software-erp` → "Quiero mi diagnóstico gratis" |
| **Email** | erp@kaimancorp.com |
| **LinkedIn** | [KaimanCorp](https://linkedin.com/company/kaimancorp) |
| **Teléfono** | +34 XXX XXX XXX (horario comercial CET) |

**SLA Comercial:** Respuesta < 4h laborables → Propuesta formal < 48h → Piloto 90 días

---

> **Nota Final:** Esta documentación representa el estado **público y presentable** del proyecto KaimanCorp a diciembre 2026. El desarrollo activo continúa en repositorios privados con sprints quincenales. Para acceso a demo técnico, código de muestra (bajo NDA), o partnership técnico, contactar vía canales arriba.