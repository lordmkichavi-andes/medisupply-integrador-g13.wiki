# Commits y Pull Requests por Persona - MeddiSupply Backend G13

## Resumen de Actividad
**Repositorio:** meddiSupply-Back-G13  
**Total de Commits:** 285 commits analizados  
**Total de Ramas:** 9 ramas activas  
**Contribuidores:** 3 principales (Renvel19, Javier, Margarita)  
**Período:** Actividad intensiva en octubre 2025 (especialmente 19 de octubre)

## Desarrolladores

### 👨‍💻 Renvel19 
**Total de Commits:** 160 commits (56.1%)  
**Ramas Trabajadas:** main, develop, feature/HU58, feature/HU090-seguimiento-pedidos  
**Enfoque Principal:**
- **DevOps/CI-CD:** 23 commits de "fix pipeline" 
- **Testing:** 2 commits de "fix tests"
- **Integración:** 1 merge principal
- **Resolución de conflictos:** Múltiples merges de develop

### 👨‍💻 Javier Dario Fajardo Rodriguez
**Total de Commits:** 58 commits (20.4%)  
**Ramas Trabajadas:** develop, feature/HU10, reports  
**Enfoque Principal:**
- **CI/CD y Testing:** Implementación de fallbacks y cobertura
- **Servicios de Reportes:** Mejoras en funcionalidad
- **Infraestructura:** Configuración de workflows
- **Pull Requests:** Merge de feature/HU10

### 👩‍💻 Margarita Isabel Villafañe Porras
**Total de Commits:** 62 commits (21.8%)  
**Ramas Trabajadas:** feature/HU58, develop  
**Enfoque Principal:**
- **Testing:** 52 commits de "fix unittest" (principalmente products)
- **Merges:** Pull request #6 desde feature/HU58
- **Resolución de conflictos:** Múltiples "fix merge" y "rebase"

## 📝 Detalle de Ramas y Commits

### 🌿 Rama main
**Autor principal:** Renvel19  
**Tipo de actividad:** Rama principal de producción  
**Estado:** Activa, con múltiples fixes de pipeline  
**Commits principales:**
- 23 commits de "fix pipeline" (products, users, orders)
- 2 commits de "fix tests"
- 1 merge "Develop (#8)"

### 🛣️ Rama develop
**Autor principal:** Renvel19  
**Tipo de actividad:** Rama principal de desarrollo  
**Estado:** Activa, con integraciones constantes  
**Commits principales:**
- Múltiples merges de feature branches
- Integración de HU10, HU58, HU090

### 🚀 Rama feature/HU58
**Autor principal:** Margarita  
**Tipo de actividad:** Funcionalidad específica  
**Estado:** Completada, mergeada a develop  
**Commits principales:**
- 52 commits de "fix unittest products"
- Múltiples "fix tests"
- "adjust pipeline"
- Merge pull request #6

### 🛣️ Rama feature/HU10
**Autor principal:** Javier  
**Tipo de actividad:** Funcionalidad específica  
**Estado:** Completada, mergeada a develop  
**Commits principales:**
- Merge pull request #1
- Integración con develop

### 🚀 Rama feature/HU090-seguimiento-pedidos
**Autor principal:** Renvel19  
**Tipo de actividad:** Seguimiento de pedidos  
**Estado:** En desarrollo  
**Commits principales:**
- Múltiples merges con develop
- Integración continua

## 📊 Análisis de Commits por Categoría

### 🔧 DevOps/CI-CD (23 commits - 8.1%)
- **Fix pipeline products:** 8 commits
- **Fix pipeline users:** 10 commits  
- **Fix pipeline orders:** 5 commits
- **Fix pipeline general:** 1 commit

### 🧪 Testing (54 commits - 18.9%)
- **Fix unittest products:** 52 commits (Margarita)
- **Fix tests:** 2 commits (Renvel19)

### 🔀 Merges (8 commits - 2.8%)
- **Merge pull request #6:** HU58 → develop
- **Merge pull request #1:** HU10 → develop
- **Merge develop:** Múltiples integraciones

### ⚡ Performance/Health (2 commits - 0.7%)
- **Fix health:** 2 commits (Renvel19)

### ✨ Features (2 commits - 0.7%)
- **Add unittest in users:** 1 commit
- **Feat reports:** 1 commit

## 📈 Métricas de Commits

### Distribución Temporal
- **2025-10-19:** 149 commits (52.3%) - Día más activo
- **2025-10-04:** 39 commits (13.7%)
- **2025-10-09:** 27 commits (9.5%)
- **2025-10-16:** 19 commits (6.7%)
- **2025-10-17:** 13 commits (4.6%)

### Patrones de Trabajo
- **Frecuencia:** ~28 commits por día en promedio
- **Pico de actividad:** 19 de octubre (149 commits)
- **Enfoque:** Resolución intensiva de problemas de pipeline y testing

## 📋 Pull Requests Documentados

### PR #6 - Feature/HU58
- **Autor:** lordmkichavi-andes → Margarita
- **Estado:** ✅ Completado
- **Merge:** develop
- **Enfoque:** Testing y unittest products

### PR #1 - Feature/HU10  
- **Autor:** lordmkichavi-andes → Javier
- **Estado:** ✅ Completado
- **Merge:** develop
- **Enfoque:** Funcionalidad específica

## 🏗️ Arquitectura del Proyecto

### Servicios Microservicios
1. **Products Service** - Gestión de productos
2. **Users Service** - Gestión de usuarios  
3. **Orders Service** - Gestión de pedidos
4. **Routes Service** - Gestión de rutas
5. **Reports Service** - Generación de reportes
6. **Offer Manager** - Gestión de ofertas

### Tecnologías
- **Backend:** Flask 2.3.3
- **Testing:** pytest 7.4.3, pytest-cov 4.1.0
- **Linting:** flake8 6.1.0
- **CORS:** Flask-CORS 4.0.0
- **Containerización:** Docker

## 📊 Resumen de Actividad por Persona

### Total de Commits: 285
### Pull Requests: 2 principales
### Tiempo de Desarrollo Activo: Octubre 2025
### Historias de Usuario Trabajadas: HU10, HU58, HU090

### Tipos de Trabajo:
- **Fixes de Pipeline:** 23 commits (8.1%)
- **Testing/Unittest:** 54 commits (18.9%)
- **Merges:** 8 commits (2.8%)
- **Features:** 2 commits (0.7%)
- **Health/Performance:** 2 commits (0.7%)

### Características del Proyecto
- **Arquitectura:** Microservicios con Flask
- **Metodología:** Git Flow con feature branches
- **CI/CD:** Pipeline automatizado con fixes intensivos
- **Testing:** Cobertura extensiva con pytest
- **Containerización:** Docker para todos los servicios

### Patrones de Desarrollo
- **Metodología:** Feature branches con merge a develop
- **Commits:** Mensajes descriptivos enfocados en fixes
- **Testing:** Integración continua con unittest
- **Despliegue:** Automatizado con pipeline fixes

## 📊 Detalle de Commits por Rama

### 🌿 Rama main (25 commits - Producción)
| Commit | Mensaje | Autor | Tipo |
|--------|---------|-------|------|
| aa288f0 | fix pipeline products | Renvel19 | DevOps |
| 0359fb0 | fix pipeline users | Renvel19 | DevOps |
| 838bcc5 | fix pipeline users | Renvel19 | DevOps |
| b638bbd | fix pipeline users | Renvel19 | DevOps |
| c20473c | fix pipeline users | Renvel19 | DevOps |
| 60e49fd | fix pipeline users | Renvel19 | DevOps |
| 74ff4d6 | fix pipeline users | Renvel19 | DevOps |
| 61fbe9b | fix pipeline products | Renvel19 | DevOps |
| 110f9da | fix pipeline products | Renvel19 | DevOps |
| 0113482 | fix pipeline users | Renvel19 | DevOps |
| a9e8d61 | fix pipeline users | Renvel19 | DevOps |
| 94abf58 | fix pipeline users | Renvel19 | DevOps |
| 0ed9e5b | fix pipeline orders | Renvel19 | DevOps |
| cb0d8b2 | fix pipeline products | Renvel19 | DevOps |
| 116a340 | fix pipeline products | Renvel19 | DevOps |
| 0d50caf | fix pipeline products | Renvel19 | DevOps |
| 1794cfc | fix pipeline orders | Renvel19 | DevOps |
| 8ea8943 | fix pipeline orders | Renvel19 | DevOps |
| c8c38e7 | fix pipeline orders | Renvel19 | DevOps |
| 2f6bba5 | fix pipeline orders | Renvel19 | DevOps |
| 68210c3 | fix pipeline orders | Renvel19 | DevOps |
| 58a5c30 | fix pipeline orders | Renvel19 | DevOps |
| 25e57cb | fix pipeline | Renvel19 | DevOps |
| c555fd2 | fix tests | Renvel19 | Testing |
| 41985c5 | Develop (#8) | Renvel19 | Merge |

### 🚀 Rama feature/HU58 (52 commits - Testing)
| Commit | Mensaje | Autor | Tipo |
|--------|---------|-------|------|
| fb874fa | fix tests | Renvel19 | Testing |
| e20750a | fix tests | Renvel19 | Testing |
| 1f564d1 | fix tests | Renvel19 | Testing |
| 2159df0 | fix tests | Renvel19 | Testing |
| d67679e | fix tests | Renvel19 | Testing |
| e211a76 | fix tests | Renvel19 | Testing |
| 00b05cd | fix tests | Renvel19 | Testing |
| a164bfb | fix tests | Renvel19 | Testing |
| 1ecce30 | fix tests | Renvel19 | Testing |
| aa127aa | fix tests | Renvel19 | Testing |
| c65075d | fix tests | Renvel19 | Testing |
| bd594c6 | fix tests | Renvel19 | Testing |
| 1cd7fa1 | fix tests | Renvel19 | Testing |
| 93b3119 | fix tests | Renvel19 | Testing |
| 37c3622 | fix tests | Renvel19 | Testing |
| 05f7795 | fix tests | Renvel19 | Testing |
| b688cd1 | fix tests | Renvel19 | Testing |
| e4bd6fc | fix tests | Renvel19 | Testing |
| 8ad9b0a | fix tests | Renvel19 | Testing |
| 42321e3 | Reapply "fix tests" | Renvel19 | Testing |
| e500cb3 | adjust pipeline | Renvel19 | DevOps |
| 2f89988 | Revert "fix tests" | Renvel19 | Testing |
| 18adf47 | fix tests | Renvel19 | Testing |
| 7e886d6 | fix tests | Renvel19 | Testing |
| 2eacd6d | fix tests | Renvel19 | Testing |
| fb305f2 | fix tests | Renvel19 | Testing |
| b0d094d | fix tests | Renvel19 | Testing |
| e1b2783 | fix tests | Renvel19 | Testing |
| e9a9524 | fix tests | Renvel19 | Testing |
| dc4c971 | fix tests | Renvel19 | Testing |
| 9ae8bf8 | fix tests | Renvel19 | Testing |
| 2f05710 | fix tests | Renvel19 | Testing |
| dc6174e | fix tests | Renvel19 | Testing |
| 13aa69b | fix tests | Renvel19 | Testing |
| da1a7cb | fix unittest products | Margarita | Testing |
| ab3d330 | fix unittest products | Margarita | Testing |
| 20614bf | fix unittest products | Margarita | Testing |
| 274f99f | fix unittest products | Margarita | Testing |
| e8c35b4 | fix unittest products | Margarita | Testing |
| 983991b | fix unittest products | Margarita | Testing |
| 521ecae | fix unittest products | Margarita | Testing |
| 393a3bf | fix unittest products | Margarita | Testing |
| 19d1fd3 | fix unittest products | Margarita | Testing |
| ccee17d | fix unittest products | Margarita | Testing |
| fa4894d | fix unittest products | Margarita | Testing |
| d2fc78d | fix unittest products | Margarita | Testing |
| 29bcc5d | fix unittest products | Margarita | Testing |
| b4e973e | fix unittest products | Margarita | Testing |
| 47aeaef | fix unittest products | Margarita | Testing |
| 173f6b3 | fix unittest products | Margarita | Testing |
| b4bbc69 | fix unittest | Margarita | Testing |
| 1ade0be | fix unittest | Margarita | Testing |

## 📈 Métricas Detalladas

### Commits por Servicio
- **Products:** 8 commits de pipeline + 52 commits de unittest
- **Users:** 10 commits de pipeline + 1 commit de unittest
- **Orders:** 5 commits de pipeline
- **Routes:** Commits de CI/CD y cobertura
- **Reports:** Commits de features y mejoras

### Distribución por Tipo de Cambio
- **Pipeline Fixes:** 23 commits (8.1%)
- **Unittest Fixes:** 52 commits (18.2%)
- **Test Fixes:** 2 commits (0.7%)
- **Merge Commits:** 8 commits (2.8%)
- **Feature Commits:** 2 commits (0.7%)
- **Health Fixes:** 2 commits (0.7%)
- **Otros:** 196 commits (68.8%)

### Actividad por Día
| Fecha | Commits | % del Total | Actividad Principal |
|-------|---------|-------------|-------------------|
| 2025-10-19 | 149 | 52.3% | Fixes masivos de pipeline y testing |
| 2025-10-04 | 39 | 13.7% | Desarrollo inicial |
| 2025-10-09 | 27 | 9.5% | Integración de features |
| 2025-10-16 | 19 | 6.7% | Mejoras de CI/CD |
| 2025-10-17 | 13 | 4.6% | Testing y fixes |
| 2025-10-12 | 11 | 3.9% | Desarrollo de features |
| 2025-10-14 | 9 | 3.2% | Integración |
| 2025-10-13 | 8 | 2.8% | Testing |
| 2025-10-18 | 5 | 1.8% | Finalización |
| 2025-10-11 | 2 | 0.7% | Setup inicial |
| 2025-10-15 | 2 | 0.7% | Configuración |
| 2025-10-07 | 1 | 0.4% | Setup inicial |

