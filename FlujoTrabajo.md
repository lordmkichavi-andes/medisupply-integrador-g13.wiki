# Flujo de Trabajo y Estrategia de Versionamiento

Este documento describe el flujo de trabajo basado en ramas y la estrategia de versionamiento del proyecto.

## Convenciones generales

- **Repositorio principal** protegido con revisiones (PRs) y revisores asignados.
- **Commits** atómicos, mensajes en imperativo y claros.
- **Pull Requests (PRs)** con descripción, pruebas y checklist.
- **Integración continua (CI)** ejecuta pruebas y análisis estático en cada PR.
- **Versionamiento Semántico (SemVer)**: `MAJOR.MINOR.PATCH`
  - **MAJOR**: cambios incompatibles.
  - **MINOR**: funcionalidades nuevas compatibles.
  - **PATCH**: corrección de errores y ajustes menores.

## Ramas

| Nombre de la rama                | Propósito                                                                                                       |
|----------------------------------|------------------------------------------------------------------------------------------------------------------|
| `master`                         | Almacena la versión **funcional** más reciente de la app. Aquí se etiquetan (tags) las versiones liberadas.     |
| `develop`                        | Rama de integración de nuevas funcionalidades. Base para ramas `feature/*`.                                     |
| `hotfix/rama_por_bug`            | Correcciones urgentes sobre la versión en producción. Se derivan desde `master` y se fusionan a `master` y `develop`. |
| `feature/rama_por_funcionalidad` | Desarrollo de una funcionalidad específica. Se derivan desde `develop` y vuelven a `develop` vía PR.            |

## Flujo de trabajo

1. **Crear una feature**
   - Rama: `feature/<id|HXX o Tema Corto>`
   - Base: `develop`
   - Al terminar: abrir PR → `develop`
   - Requisitos: cobertura de pruebas, linters y code review aprobados.

2. **Hotfix en producción**
   - Crear rama `hotfix/x.y.z-nombre` desde `master`.
   - Solucionar el bug, subir versión de **PATCH**, actualizar changelog.
   - Merge `hotfix/...` → `master` (tag `vX.Y.Z`)
   - Merge `hotfix/...` → `develop` (para mantener sincronía)

## Estrategia de versionamiento (SemVer)

- La “versión” se identifica por **rama + commit (SHA)** y/o **fecha**.

## Convenciones de nombres

- `feature/<ticket|HUXX o tema-corto>` (ej. `feature/123-busqueda-por-filtro`o`feature/HU021`)
- `hotfix/x.y.z-descripcion` (ej. `hotfix/1.4.1-csrf-fix`)

## Reglas de protección y calidad

- `master` y `develop` protegidas: **sin** commits directos; sólo PRs.
- Reglas de PR:
  - ✅ CI verde (build, tests, lint).
  - ✅ ≥1 revisor (o 2 para `master`).
  - ✅ Sin conflictos y con descripción clara.
- Politica de merges:
  - `feature` → `develop`: preferir **Squash & Merge** para historia limpia.

## Ejemplos de comandos útiles

```bash
# Crear rama de feature desde develop
git checkout develop
git pull
git checkout -b feature/123-busqueda-por-filtro

# Publicar rama y abrir PR
git push -u origin feature/123-busqueda-por-filtro



