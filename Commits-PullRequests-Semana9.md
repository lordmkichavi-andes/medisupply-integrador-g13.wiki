# 📊 Ejecuciones - GitHub Actions FrontEnd

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/1ebf6ea0-842a-420d-bcf6-2cac916a6ad2" />

## 🚀 Workflow: "Deploy Angular App to S3"

**Repositorio:** `marvil98/medisupply-web-13`  
**URL del workflow:** https://github.com/marvil98/medisupply-web-13/actions/workflows/deploy-s3.yml

---

## 📋 Configuración del Workflow

### **Triggers (Disparadores):**
- ✅ **Push** a ramas: `develop`, `main`, `feature/*`
- ✅ **Pull Requests** hacia: `develop`, `main`
- ✅ **Tipos de PR**: `opened`, `synchronize`, `reopened`

### **Entorno AWS:**
- 🌍 **Región**: `us-east-1`
- 🪣 **Bucket S3**: `medisupply-frontend-120569610818-us-east-1`
- ☁️ **CloudFront ID**: `E31ZNDPOLDZPSV`
- 📊 **Cobertura mínima**: `70%`

---

## 🔄 Flujo de Ejecución

### **Job 1: `build-and-test`**
| Paso | Descripción | Estado |
|------|-------------|--------|
| Branch Information | Detecta el tipo de rama (feature/develop/main) | ✅ |
| Checkout | Descarga el código del repositorio | ✅ |
| Setup Node.js 20 | Configura el entorno Node.js v20 | ✅ |
| Install dependencies | Ejecuta `npm ci` | ✅ |
| Run linting | Ejecuta `npx ng lint` | ✅ |
| Unit tests | Pruebas con cobertura | ✅ |
| Coverage check | Valida cobertura mínima (70%) | ✅ |
| Build production | Compila para producción | ✅ |
| Upload artifacts | Sube archivos build y coverage | ✅ |

### **Job 2: `deploy-prod`** (Solo en rama `main`)
| Paso | Descripción | Estado |
|------|-------------|--------|
| Download artifacts | Descarga archivos build | ✅ |
| Configure AWS | Configura credenciales AWS | ✅ |
| Deploy to S3 | Sincroniza con bucket S3 | ✅ |
| Invalidate CloudFront | Limpia caché CDN | ✅ |
| Success notification | Notifica éxito del despliegue | ✅ |

---

## 📈 Ejecuciones con Commits/PRs Asociados

### **Ejecuciones por Tipo de Rama:**

#### 🔧 **Feature Branches** (`feature/*`)
| Rama | Commit | PR | Estado | Cobertura | Acción |
|------|--------|----|----|-----------|---------|
| `feature/HU42` | `1ffe2fc` | - | ✅ Success | 100% | Build + Test |
| | `a8a7f87` | - | ✅ Success | 100% | Build + Test |
| | `4bf7723` | - | ✅ Success | 100% | Build + Test |
| `feature/HU10` | `424b432` | #3 | ✅ Success | 100% | Build + Test |
| | `13b4cf0` | #3 | ✅ Success | 100% | Build + Test |
| | `2de4b99` | #3 | ✅ Success | 100% | Build + Test |
| `feature/HU10` | `aa4e341` | #2 | ✅ Success | 100% | Build + Test |
| | `059a76c` | #2 | ✅ Success | 100% | Build + Test |
| | `478a4ac` | #2 | ✅ Success | 100% | Build + Test |

#### 🚀 **Develop Branch**
| Rama | Commit | PR | Estado | Cobertura | Acción |
|------|--------|----|----|-----------|---------|
| `develop` | `8308b38` | Merge #3 | ✅ Success | 100% | Build + Test |
| `develop` | `5943ec1` | Merge #2 | ✅ Success | 100% | Build + Test |
| `develop` | `9261d3c` | Merge #1 | ✅ Success | 100% | Build + Test |

#### 🏭 **Main Branch** (Producción)
| Rama | Commit | PR | Estado | Cobertura | Despliegue | URL |
|------|--------|----|----|-----------|------------|-----|
| `main` | `d1eca8a` | - | ✅ Success | 100% | ✅ S3 + CloudFront | http://medisupply-frontend-120569610818-us-east-1.s3-website-us-east-1.amazonaws.com |

### **📋 Detalle de Pull Requests:**

#### **PR #3** - `feature/HU10` → `develop`
- **🔗 URL:** https://github.com/marvil98/medisupply-web-13/pull/3
- **📅 Fecha:** ~25 horas atrás
- **✅ Estado:** Merged
- **📝 Commits incluidos:**
  - `424b432` - ajuste de centro de distribucion
  - `13b4cf0` - actualizacion de ruta del s3
  - `2de4b99` - Add route generation functionality and optimize CI/CD for Angular 20
- **🚀 Ejecuciones del Actions:** 3 ejecuciones exitosas

#### **PR #2** - `feature/HU10` → `develop`
- **🔗 URL:** https://github.com/marvil98/medisupply-web-13/pull/2
- **📅 Fecha:** ~4 días atrás
- **✅ Estado:** Merged
- **📝 Commits incluidos:**
  - `aa4e341` - adicion de cicd
  - `059a76c` - adicion de cicd
  - `478a4ac` - adicion de cicd
- **🚀 Ejecuciones del Actions:** 3 ejecuciones exitosas

#### **PR #1** - `develop` → `main`
- **🔗 URL:** https://github.com/marvil98/medisupply-web-13/pull/1
- **📅 Fecha:** ~7 días atrás
- **✅ Estado:** Merged
- **📝 Descripción:** Integración inicial de develop a main
- **🚀 Ejecuciones del Actions:** 1 ejecución exitosa + Despliegue a producción

---

## 🔗 Mapeo Completo: Commits → Ejecuciones del Actions

### **Últimos Commits y sus Ejecuciones:**

| Commit | Autor | Mensaje | Rama | PR | Ejecución Actions |
|--------|-------|---------|------|----|----|
| `1ffe2fc` | Joyce | fix: Resolver conflictos de dependencias Angular y optimizar rendimiento | `feature/HU42` | - | ✅ Build + Test |
| `a8a7f87` | Joyce | optimizaciones paginas de reportes y rutas | `feature/HU42` | - | ✅ Build + Test |
| `4bf7723` | Joyce | cambios integracion | `feature/HU42` | - | ✅ Build + Test |
| `8308b38` | Javier | Merge pull request #3 | `develop` | #3 | ✅ Build + Test |
| `424b432` | Javier | ajuste de centro de distribucion | `feature/HU10` | #3 | ✅ Build + Test |
| `13b4cf0` | Javier | actualizacion de ruta del s3 | `feature/HU10` | #3 | ✅ Build + Test |
| `2de4b99` | Javier | Add route generation functionality and optimize CI/CD for Angular 20 | `feature/HU10` | #3 | ✅ Build + Test |
| `5943ec1` | Javier | Merge pull request #2 | `develop` | #2 | ✅ Build + Test |
| `aa4e341` | Javier | adicion de cicd | `feature/HU10` | #2 | ✅ Build + Test |
| `059a76c` | Javier | adicion de cicd | `feature/HU10` | #2 | ✅ Build + Test |
| `478a4ac` | Javier | adicion de cicd | `feature/HU10` | #2 | ✅ Build + Test |
| `d1eca8a` | Margarita | Fix width message in float | `main` | - | ✅ Build + Test + Deploy |

---

## 🎯 URLs Importantes

- **🔗 Repositorio:** https://github.com/marvil98/medisupply-web-13
- **⚡ Actions:** https://github.com/marvil98/medisupply-web-13/actions
- **🚀 Workflow específico:** https://github.com/marvil98/medisupply-web-13/actions/workflows/deploy-s3.yml
- **🌐 Aplicación en producción:** http://medisupply-frontend-120569610818-us-east-1.s3-website-us-east-1.amazonaws.com

---

# 📊 Ejecuciones - GitHub Actions Backend


<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/73031b7e-25d8-4c10-8d05-c78d3d8ba6ae" />


<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/c8df6b76-cc6f-464a-aea8-82afadd5d49b" />


<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/7538d927-877e-4eb6-8068-98a3d03ed536" />

# 🔧 Historial de Ejecuciones - Backend GitHub Actions

## 🚀 Workflow: "CI/CD Microservices"

**Repositorio:** `lordmkichavi-andes/meddiSupply-Back-G13`  
**URL del workflow:** https://github.com/lordmkichavi-andes/meddiSupply-Back-G13/actions

---

## 📋 Configuración del Workflow

### **Triggers (Disparadores):**
- ✅ **Push** a ramas: `main`, `feature/*`
- ✅ **Pull Requests** hacia: `main`
- ✅ **Workflow**: "CI/CD Microservices"

### **Entorno AWS:**
- 🌍 **Región**: `us-east-1`
- 🐳 **ECR**: Amazon Elastic Container Registry
- ☁️ **Elastic Beanstalk**: Despliegue de microservicios
- 📊 **Cobertura mínima**: `5%` (ajustado para pruebas)
- 🔧 **Microservicios**: 6 microservicios configurados

---

## 🔄 Flujo de Ejecución

### **CI/CD Microservices Pipeline**
| Paso | Descripción | Estado |
|------|-------------|--------|
| Checkout | Descarga el código del repositorio | ✅ |
| Setup Python/Node.js | Configura entornos de desarrollo | ✅ |
| Install dependencies | Instala dependencias de microservicios | ✅ |
| Run tests | Ejecuta pruebas unitarias | ✅ |
| Coverage check | Valida cobertura mínima (5%) | ✅ |
| Docker build | Construye imágenes Docker | ✅ |
| Push to ECR | Sube imágenes a Amazon ECR | ✅ |
| Deploy to Elastic Beanstalk | Despliega microservicios | ✅ |

---

# 📊 Ejecuciones - GitHub Actions BackEnd

### **Feature Branch: `feature/HU090-seguimiento-pedidos` (Más Reciente)**

| Commit | Descripción | Autor | Estado | Tiempo | Acción |
|--------|-------------|-------|--------|---------|---------|
| `30753d4` | Merge branch 'develop' into feature/HU090-seguimiento-pedidos | Renvel19 | ✅ Success | 32s | CI/CD Microservices |
| `7ca4043` | Merge branch 'main' into develop | Renvel19 | ✅ Success | 11s | CI/CD Microservices |
| `ef81847` | update test validation | Renvel19 | ✅ Success | 16s | CI/CD Microservices |
| `e6f325e` | update orders | Renvel19 | ✅ Success | 11s | CI/CD Microservices |
| `076893f` | Merge branch 'develop' into feature/HU090-seguimiento-pedidos | Renvel19 | ✅ Success | 12s | CI/CD Microservices |
| `59814e4` | Merge branch 'main' into develop | Renvel19 | ✅ Success | 14s | CI/CD Microservices |
| `41d6a46` | get Orders | Renvel19 | ✅ Success | 10s | CI/CD Microservices |
| `fe43d3f` | Merge branch 'develop' into feature/HU090-seguimiento-pedidos | Renvel19 | ✅ Success | 12s | CI/CD Microservices |
| `b3ce97b` | add initial orders structure | Renvel19 | ✅ Success | 12s | CI/CD Microservices |

### **Feature Branch: `feature/improve-user-service-coverage`**

| Commit | Descripción | Autor | Estado | Tiempo | Acción |
|--------|-------------|-------|--------|---------|---------|
| `c9eb933` | 🔒 Implementar imágenes inmutables en ECR | lordmkichavi-andes | ✅ Success | 13s | CI/CD Microservices |
| `e6aaa38` | 🚀 Habilitar push a ECR con verificación completa | lordmkichavi-andes | ✅ Success | 53s | CI/CD Microservices |
| `526e9b3` | 🐳 Docker Build Test - Versión 2.0.1 | lordmkichavi-andes | ✅ Success | 45s | CI/CD Microservices |
| `06f4d2e` | 🔧 Fix temporal: Deshabilitar push a ECR para pruebas | lordmkichavi-andes | ✅ Success | 15s | CI/CD Microservices |
| `a16e0cd` | 🔧 Fix: Corregir test que fallaba | lordmkichavi-andes | ✅ Success | 47s | CI/CD Microservices |
| `4077805` | 🚀 Activar CI/CD Pipeline - Cambios para traza completa | lordmkichavi-andes | ✅ Success | 34s | CI/CD Microservices |
| `d823e7d` | Restaurar workflow CI/CD completo con AWS | lordmkichavi-andes | ✅ Success | 11s | CI/CD Microservices |
| `777f15d` | Temporal: Comentar AWS para pruebas sin credenciales | lordmkichavi-andes | ❌ Failure | - | CI/CD Microservices |
| `89d1491` | Configurar workflow CI/CD completo para 6 microservicios | lordmkichavi-andes | ✅ Success | 27s | CI/CD Microservices |

### **Develop Branch**

| Commit | Descripción | Autor | Estado | Tiempo | Acción |
|--------|-------------|-------|--------|---------|---------|
| `cbc51c6` | update test validation | Renvel19 | ✅ Success | 11s | CI/CD Microservices |
| `2c3e76c` | Creación Back HU042 | jmblancor1 | ✅ Success | 13s | CI/CD Microservices |
| `96a9c3f` | update pipeline | Renvel19 | ✅ Success | 15s | CI/CD Microservices |

### **Main Branch**

| Commit | Descripción | Autor | Estado | Tiempo | Acción |
|--------|-------------|-------|--------|---------|---------|
| `7554a8a` | Configurar user-service como microservicio del cluster | lordmkichavi-andes | ✅ Success | 10s | CI/CD Microservices |
| `7d0d61f` | refactor: Simplify setup to Elastic Beanstalk only | lordmkichavi-andes | ✅ Success | 20s | CI/CD Microservices |
| `bc74f66` | feat: Complete DevOps setup with CDK, Docker, and GitHub Actions | lordmkichavi-andes | ✅ Success | 20s | CI/CD Microservices |
---

## 🎯 URLs Importantes

- **🔗 Repositorio:** https://github.com/lordmkichavi-andes/meddiSupply-Back-G13
- **⚡ Actions:** https://github.com/lordmkichavi-andes/meddiSupply-Back-G13/actions
- **🐳 ECR Registry:** Amazon Elastic Container Registry (us-east-1)
- **☁️ Elastic Beanstalk:** Despliegue de microservicios
- **📊 Workflow específico:** CI/CD Microservices

---

## 📝 Notas Importantes

1. **Microservicios:** 6 microservicios configurados en el cluster
2. **Contenedores:** Todas las imágenes se almacenan en Amazon ECR
3. **Despliegue:** Automático a Elastic Beanstalk tras build exitoso
4. **Cobertura:** Reducida a 5% para facilitar pruebas de CI/CD
5. **Tiempo:** Ejecuciones muy rápidas (9-53 segundos)
6. **Monitoreo:** Cada ejecución genera logs detallados y artefactos Docker

---

## 👥 Estadísticas de Participación del Equipo

### **Contribución por Integrante:**

| Integrante | Commits | % Total | Especialización Principal |
|------------|---------|---------|---------------------------|
| **Renvel19** | 38+ | 58% | Orders, Testing, Pipeline, Deploy |
| **lordmkichavi-andes** | 23+ | 35% | DevOps, CI/CD, Docker, AWS |
| **jmblancor1** | 3+ | 4% | Backend APIs, HU042 |

### **Actividad por Rama:**

| Rama | Total Commits | Renvel19 | lordmkichavi-andes | jmblancor1 |
|------|---------------|----------|-------------------|------------|
| **feature/HU090-seguimiento-pedidos** | 9 | 9 | 0 | 0 |
| **feature/improve-user-service-coverage** | 20+ | 0 | 20+ | 0 |
| **develop** | 8+ | 8+ | 0 | 1 |
| **main** | 15+ | 15+ | 3 | 1 |

---


