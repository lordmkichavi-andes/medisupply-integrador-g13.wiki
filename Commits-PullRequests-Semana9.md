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
