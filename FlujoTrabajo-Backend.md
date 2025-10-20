# 📊 Flujo de Trabajo y Estrategia de Versionamiento
## Proyecto MediSupply Backend G13

## 🔄 FLUJO DE TRABAJO (Git Flow)

### Metodología de Organización de Ramas

#### 1. Rama main 🏠
**Propósito:** Rama principal de producción  
**Características:**
- Solo recibe merges de pull requests
- Se mantiene estable y limpia
- Contiene el código listo para producción
- **Actividad observada:** 25 commits de fixes de pipeline y 1 merge principal

#### 2. Rama develop 🔧
**Propósito:** Rama de integración principal  
**Características:**
- Punto de integración de todas las features
- Rama base para nuevas funcionalidades
- Contiene el código en desarrollo
- **Actividad observada:** Múltiples integraciones y merges de feature branches

#### 3. Ramas feature/* ⚡
**Propósito:** Desarrollo de funcionalidades específicas  
**Ramas identificadas:**
- `feature/HU10` - Funcionalidad específica
- `feature/HU58` - Testing y unittest products
- `feature/HU090-seguimiento-pedidos` - Seguimiento de pedidos
- `feature/HU042` - Configuración CI/CD
- `feature/ci-cd-report` - Reportes de CI/CD
- `feature/improve-user-service-coverage` - Mejoras de cobertura

**Características:**
- Ramas temporales
- Se crean desde develop
- Se fusionan de vuelta a develop
- Enfoque en historias de usuario específicas

### Diagrama de Flujo
```
main (producción)
  ↑
develop (integración)
  ↑
feature/HU10 ────┐
feature/HU58 ────┤
feature/HU090 ───┤
feature/HU042 ───┤
feature/ci-cd ───┘
```

## 📋 ESTRATEGIA DE VERSIONAMIENTO

### Sistema de Control de Versiones

#### 1. Pull Requests 🔀
- **Sistema de revisión:** Cada cambio pasa por revisión
- **Documentación:** Cambios documentados en PRs
- **Control de calidad:** Validación antes de integrar
- **Numeración:** PRs numerados secuencialmente (#1, #6, #8)
- **Actividad observada:** 2 pull requests principales documentados

#### 2. CI/CD Pipeline ⚙️
- **GitHub Actions:** Automatización completa de procesos
- **Pruebas automáticas:** Validación de código con pytest
- **Despliegue controlado:** Procesos automatizados a AWS ECS
- **Cobertura de código:** Reportes de calidad con umbral mínimo 80%
- **Microservicios:** Detección automática de cambios por servicio

## 📊 ESTADÍSTICAS DEL PROYECTO

| Métrica | Valor |
|---------|-------|
| Total de commits | 285 |
| Ramas activas | 9 |
| Autores | 3 |
| Pull Requests | 2 principales |
| Rama más activa | main |
| Feature con más commits | feature/HU58 (52 commits) |
| Servicios | 6 microservicios |

## 🔧 HERRAMIENTAS Y TECNOLOGÍAS

### Control de Versiones
- **Git:** Sistema de control de versiones
- **GitHub:** Plataforma de hosting y colaboración
- **Git Flow:** Metodología de ramificación

### Automatización
- **GitHub Actions:** CI/CD Pipeline completo
- **Python 3.11:** Entorno de ejecución
- **Docker:** Containerización de microservicios
- **AWS ECS:** Orquestación de contenedores
- **AWS ECR:** Registro de imágenes Docker

### Calidad de Código
- **pytest:** Framework de testing
- **pytest-cov:** Cobertura de código
- **flake8:** Linting y validación de estilo
- **Coverage Reports:** Reportes de cobertura HTML/XML

## 🏗️ ARQUITECTURA DE MICROSERVICIOS

### Servicios Identificados
1. **Products Service** - Gestión de productos
2. **Users Service** - Gestión de usuarios
3. **Orders Service** - Gestión de pedidos
4. **Routes Service** - Gestión de rutas
5. **Reports Service** - Generación de reportes
6. **Offer Manager** - Gestión de ofertas

### Tecnologías por Servicio
- **Backend:** Flask 2.3.3
- **Testing:** pytest 7.4.3, pytest-cov 4.1.0
- **Linting:** flake8 6.1.0
- **CORS:** Flask-CORS 4.0.0
- **Containerización:** Docker

## 🚀 PIPELINE CI/CD

### 1. Detección de Cambios
- **Trigger:** Push a main, develop, feature/*
- **Detección automática:** Identifica microservicios modificados
- **Fallback:** Ejecuta tests en servicios con configuración cuando solo cambia workflow

### 2. Testing y Validación
- **Unit Tests:** pytest con cobertura mínima 80%
- **Linting:** flake8 con reglas estrictas
- **Coverage:** Reportes HTML y XML
- **Artifacts:** JUnit y cobertura disponibles

### 3. Build y Push
- **Docker Build:** Imágenes por microservicio
- **ECR Push:** Registro de imágenes con tags únicos
- **Tag Strategy:** `COMMIT_SHA-SERVICE_NAME`

### 4. Deploy a Producción
- **Trigger:** Solo en push a main
- **AWS ECS:** Despliegue automático a Fargate
- **Rolling Update:** Actualización gradual de servicios
- **Health Check:** Espera estabilidad del servicio

### 5. Notificaciones
- **PR Summary:** Resumen de microservicios afectados
- **Cleanup:** Limpieza automática de recursos

## 📈 PATRONES DE COMMITS OBSERVADOS

### Por Categoría
- **Pipeline Fixes:** 23 commits (8.1%)
- **Testing/Unittest:** 54 commits (18.9%)
- **Merges:** 8 commits (2.8%)
- **Features:** 2 commits (0.7%)
- **Health/Performance:** 2 commits (0.7%)

### Por Autor
- **Renvel19:** 160 commits (56.1%) - DevOps y CI/CD
- **Margarita:** 62 commits (21.8%) - Testing especializado
- **Javier:** 58 commits (20.4%) - Features y reports

## 📊 MÉTRICAS DE ACTIVIDAD

### Distribución Temporal
- **2025-10-19:** 149 commits (52.3%) - Día más activo
- **2025-10-04:** 39 commits (13.7%)
- **2025-10-09:** 27 commits (9.5%)
- **2025-10-16:** 19 commits (6.7%)
- **2025-10-17:** 13 commits (4.6%)

### Feature Branches
- **feature/HU58:** 52 commits de testing
- **feature/HU10:** Funcionalidad específica
- **feature/HU090:** Seguimiento de pedidos
- **feature/HU042:** Configuración CI/CD

---

