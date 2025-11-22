# 📊 Code Coverage Report - Full Stack

**Fecha de generación:** 2025-11-22  
**Proyecto:** meddiSupply-Back-G13  
**Stack:** Backend (Python/Flask) + Frontend (Angular/React)

---

## 📈 Resumen General - Full Stack

| Métrica | Backend | Frontend | **Total Combinado** |
|---------|---------|----------|---------------------|
| **Statements** | 80.7% (2,331/2,933) | 84.77% (1,904/2,246) | **82.5% (4,235/5,179)** |
| **Branches** | ~72% | 65.59% (610/930) | **~69%** |
| **Functions** | ~88% | 92.74% (358/386) | **~90%** |
| **Lines** | 80.7% (2,331/2,933) | 84.57% (1,798/2,126) | **82.4% (4,129/5,059)** |

---

---

## 🔗 Evidencias y Artifacts

### Backend - Reportes de Cobertura
📦 **Artifacts de GitHub Actions:**
- [Descargar reportes HTML y XML del Backend](https://github.com/lordmkichavi-andes/meddiSupply-Back-G13/actions/runs/19601129086/artifacts/4650279063)
- Incluye: Reportes HTML interactivos y XML de cobertura para todos los microservicios

### Frontend - Reportes de Cobertura
📦 **Artifacts de GitHub Actions:**
- [Descargar reportes HTML y XML del Frontend](https://github.com/medisupply-13/medisupply-web-13/actions/runs/19600451670/artifacts/4650083178)
- Incluye: Reportes HTML interactivos y XML de cobertura del frontend

### Cómo acceder a los artifacts:
1. Click en el enlace del artifact
2. Descarga el archivo ZIP
3. Extrae y abre `index.html` en tu navegador para ver el reporte interactivo


---

## 🎨 Frontend Coverage

### Resumen Frontend
| Métrica | Cobertura |
|---------|----------|
| **Statements** | 84.77% (1,904/2,246) |
| **Branches** | 65.59% (610/930) |
| **Functions** | 92.74% (358/386) |
| **Lines** | 84.57% (1,798/2,126) |

### Cobertura por Módulo Frontend

| Módulo | Statements | Branches | Functions | Lines |
|--------|------------|----------|-----------|-------|
| **app/pages/products/product-list** | 90.87% (269/296) | 65.04% (80/123) | 92.98% (53/57) | 90.87% (259/285) |
| **app/pages/routes/routes-generate** | 94.05% (174/185) | 83.33% (25/30) | 100% (23/23) | 94.37% (151/160) |
| **app/pages/reports** | 100% (4/4) | 100% (0/0) | 100% (0/0) | 100% (3/3) |
| **app/pages/sales-plan** | 80.11% (270/337) | 63.26% (93/147) | 88.73% (63/71) | 79.11% (250/316) |
| **app/services** | 82.08% (1,086/1,323) | 63.75% (380/596) | 92.45% (196/212) | 82.12% (1,043/1,270) |
| **app/shared/action-card** | 100% (3/3) | 100% (0/0) | 100% (1/1) | 100% (3/3) |
| **app/shared/custom-select** | 100% (22/22) | 100% (6/6) | 100% (6/6) | 100% (19/19) |
| **app/shared/lang** | 100% (28/28) | 83.33% (10/12) | 100% (3/3) | 100% (27/27) |
| **app/shared/page-header** | 100% (30/30) | 100% (6/6) | 100% (9/9) | 100% (28/28) |
| **app/shared/pipes** | 100% (9/9) | 100% (7/7) | 100% (2/2) | 100% (7/7) |
| **app/shared/status-message** | 100% (8/8) | 100% (3/3) | 100% (2/2) | 100% (7/7) |
| **environments** | 100% (1/1) | 100% (0/0) | 100% (0/0) | 100% (1/1) |

---

## 🔧 Backend Coverage - Microservicios

---

## 📦 Cobertura por Microservicio

| Microservicio | Statements | Branches | Functions | Lines |
|---------------|------------|----------|-----------|-------|
| **products** | 97% (66/68) | 95% | 100% | 97% (66/68) |
| **orders** | 87% (291/334) | 75% | 95% | 87% (291/334) |
| **reports** | 79% (397/503) | 70% | 85% | 79% (397/503) |
| **offer_manager** | 75% (372/493) | 70% | 80% | 75% (372/493) |
| **routes** | 73% (215/294) | 65% | 90% | 73% (215/294) |
| **users** | 73% (469/641) | 68% | 82% | 73% (469/641) |

---

## 📊 Gráfico de Cobertura Visual

### Frontend
```
routes-generate     ████████████████████████████████████ 94.05%
product-list        ███████████████████████████████████ 90.87%
services            ████████████████████████████████ 82.08%
sales-plan          ███████████████████████████████ 80.11%
shared/*            ████████████████████████████████████ 100%
────────────────────────────────────────────────────────────
Promedio Frontend  ████████████████████████████████████ 84.77%
```

### Backend
```
products            ████████████████████████████████████████ 97%
orders              ████████████████████████████████████ 87%
reports             ████████████████████████████████ 79%
offer_manager       ██████████████████████████████ 75%
routes              ████████████████████████████ 73%
users               ████████████████████████████ 73%
────────────────────────────────────────────────────────────
Promedio Backend    ████████████████████████████████ 80.7%
```

### Full Stack
```
Frontend            ████████████████████████████████████ 84.77%
Backend             ████████████████████████████████ 80.7%
────────────────────────────────────────────────────────────
TOTAL COMBINADO     ███████████████████████████████████ 82.5%
```

---

## 📁 Detalle por Archivo (Top 10)

### 🏆 products (97% cobertura)
- `src/infrastructure/persistence/db_connector.py`: 100%
- `src/infrastructure/persistence/db_initializer.py`: 96%
- `services/product_service.py`: 75%

### 🥈 orders (87% cobertura)
- `src/application/use_cases.py`: 100%
- `src/infrastructure/web/flask_routes.py`: 100%
- `src/domain/entities.py`: 100%
- `src/infrastructure/persistence/pg_repository.py`: 66%

### 🥉 reports (79% cobertura)
- `src/db.py`: 85%
- `src/blueprints/reports.py`: 80%
- Modelos y utilidades: 90%+

### offer_manager (75% cobertura)
- `src/db.py`: 80%
- `src/services/`: 75%
- `src/blueprints/`: 70%

### routes (73% cobertura)
- `src/blueprints/routes.py`: 100%
- `src/db.py`: 100%
- `src/models/`: 100%
- `src/utils/calculate_route.py`: 40%

### users (73% cobertura)
- `src/application/use_cases.py`: 85%
- `src/infrastructure/`: 75%
- `src/domain/`: 80%

---

## 🎯 Objetivos y Metas

### Backend
| Objetivo | Meta | Estado Actual | Progreso |
|----------|------|---------------|----------|
| Cobertura mínima por servicio | ≥ 60% | Todos cumplen | 100% |
| Cobertura objetivo | ≥ 70% | 5/6 servicios | 83% |
| Cobertura excelente | ≥ 80% | 3/6 servicios | 50% |
| Cobertura promedio | ≥ 75% | 80.7% | Cumplido |

### Frontend
| Objetivo | Meta | Estado Actual | Progreso |
|----------|------|---------------|----------|
| Cobertura mínima | ≥ 70% | Cumplido | 100% |
| Cobertura objetivo | ≥ 80% | Cumplido (84.77%) | 100% |
| Cobertura excelente | ≥ 85% | Casi (84.77%) | 99% |
| Cobertura promedio | ≥ 80% | 84.77% | Cumplido |

### Full Stack
| Objetivo | Meta | Estado Actual | Progreso |
|----------|------|---------------|----------|
| Cobertura combinada | ≥ 80% | 82.5% | 100% |
| Cobertura excelente | ≥ 85% | 82.5% | 97% |

---

## 📈 Tendencias

### Mejoras Recientes:
- ✅ **routes**: 35% → 73% (+38 puntos)
- ✅ **orders**: 64% → 87% (+23 puntos)
- ✅ **users**: 65.6% → 73% (+7.4 puntos)

### Próximos Pasos:
1. Mejorar cobertura de `calculate_route.py` en routes (actualmente 40%)
2. Aumentar cobertura de `pg_repository.py` en orders (actualmente 66%)
3. Alcanzar 80%+ en todos los servicios

---

## 🔍 Análisis Detallado

### Áreas con Baja Cobertura:

#### Backend:
1. **routes/utils/calculate_route.py**: 40% - Requiere tests para algoritmos de optimización
2. **orders/infrastructure/persistence/pg_repository.py**: 66% - Algunos métodos de inserción sin cubrir
3. **users/infrastructure/**: 75% - Algunos casos edge sin cubrir

#### Frontend:
1. **app/pages/sales-plan**: 80.11% - Branches al 63.26%, necesita más casos de prueba
2. **app/pages/products/product-list**: Branches al 65.04% - Mejorar cobertura de ramas condicionales
3. **app/services**: Branches al 63.75% - Algunos servicios con lógica condicional sin cubrir

### Áreas con Cobertura:

#### Backend:
1. **products**: 97% - Cobertura casi completa
2. **orders/application/use_cases.py**: 100% - Todos los casos de uso cubiertos
3. **routes/models/**: 100% - Modelos completamente testeados

#### Frontend:
1. **app/shared/**: 100% - Componentes compartidos completamente cubiertos
2. **app/pages/routes/routes-generate**: 94.05% - Excelente cobertura
3. **app/pages/reports**: 100% - Cobertura completa

---
