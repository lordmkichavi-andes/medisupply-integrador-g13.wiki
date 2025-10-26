# 📊 Flujo de Trabajo y Estrategia de Versionamiento
## Proyecto MediSupply Web Application

---

## 🔄 **FLUJO DE TRABAJO (Git Flow)**

### **Metodología de Organización de Ramas**

#### **1. Rama `master`** 🏠
- **Propósito**: Rama principal de producción
- **Características**:
  - Solo recibe merges de pull requests
  - Se mantiene estable y limpia
  - Contiene el código listo para producción
- **Actividad observada**: 6 pull requests mergeados

#### **2. Rama `develop`** 🔧
- **Propósito**: Rama de integración principal
- **Características**:
  - Punto de integración de todas las features
  - Rama base para nuevas funcionalidades
  - Contiene el código en desarrollo
- **Actividad observada**: Múltiples integraciones y merges

#### **3. Ramas `feature/*`** ⚡
- **Propósito**: Desarrollo de funcionalidades específicas
- **Ramas identificadas**:
  - `feature/HU002` - Carga masiva desde plantilla 
  - `feature/HU028` - Consulta de localización de productos 
  - `feature/HU039` - Crear plan de venta
- **Características**:
  - Ramas temporales
  - Se crean desde `develop`
  - Se fusionan de vuelta a `develop`

### **Diagrama de Flujo**
```mermaid
graph TD
    A[master] --> B[develop]
    B --> C[feature/HU002]
    B --> D[feature/HU028]
    B --> E[feature/HU039]
    C --> B
    D --> B
    E --> B
    B --> A
```

---

## 📋 **ESTRATEGIA DE VERSIONAMIENTO**

### **Sistema de Control de Versiones**

#### **1. Pull Requests** 🔀
- **Sistema de revisión**: Cada cambio pasa por revisión
- **Documentación**: Cambios documentados en PRs
- **Control de calidad**: Validación antes de integrar
- **Numeración**: PRs numerados secuencialmente (#1-#6)

#### **2. Commits Semánticos** 📝
- **`feat:`** - Nuevas funcionalidades
- **`fix:`** - Correcciones de bugs
- **`Merge:`** - Integraciones de ramas
- **`trigger:`** - Activaciones de workflows
- **`optimize:`** - Optimizaciones de rendimiento

#### **3. CI/CD Pipeline** ⚙️
- **GitHub Actions**: Automatización de procesos
- **Pruebas automáticas**: Validación de código
- **Despliegue controlado**: Procesos automatizados
- **Cobertura de código**: Reportes de calidad

---

## 📊 **ESTADÍSTICAS DEL PROYECTO**

| Métrica | Valor |
|---------|-------|
| **Total de commits** | 21 |
| **Ramas activas** | 5 |
| **Autores** | 2 |
| **Pull Requests** | 6 |
| **Rama más activa** | develop |
| **Feature con más commits** | feature/HU002 (6+ commits) |

---

## 🔧 **HERRAMIENTAS Y TECNOLOGÍAS**

### **Control de Versiones**
- **Git**: Sistema de control de versiones
- **GitHub**: Plataforma de hosting y colaboración
- **Git Flow**: Metodología de ramificación

### **Automatización**
- **GitHub Actions**: CI/CD Pipeline
- **Angular 13+**: Framework de desarrollo
- **Node.js**: Entorno de ejecución

### **Calidad de Código**
- **Linting**: Validación de estilo de código
- **Unit Tests**: Pruebas automatizadas
- **Coverage Reports**: Reportes de cobertura

---
