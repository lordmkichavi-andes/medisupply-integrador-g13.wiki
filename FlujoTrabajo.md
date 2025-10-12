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
| `release`                        | Preparación de una nueva versión: pruebas finales, ajustes, documentación y **congelación** de features.        |
| `hotfix/rama_por_bug`            | Correcciones urgentes sobre la versión en producción. Se derivan desde `master` y se fusionan a `master` y `develop`. |
| `feature/rama_por_funcionalidad` | Desarrollo de una funcionalidad específica. Se derivan desde `develop` y vuelven a `develop` vía PR.            |

## Flujo de trabajo

1. **Crear una feature**
   - Rama: `feature/<id|tema-corto>`
   - Base: `develop`
   - Al terminar: abrir PR → `develop`
   - Requisitos: cobertura de pruebas, linters y code review aprobados.

2. **Preparar una release**
   - Crear rama `release/x.y.0` desde `develop`.
   - Realizar pruebas, corregir bugs menores, actualizar versión, changelog y docs.
   - Cuando esté estable:
     - Merge `release/x.y.0` → `master` (crear tag `vX.Y.0`)
     - Merge `release/x.y.0` → `develop` (para conservar fixes de la release)

3. **Hotfix en producción**
   - Crear rama `hotfix/x.y.z-nombre` desde `master`.
   - Solucionar el bug, subir versión de **PATCH**, actualizar changelog.
   - Merge `hotfix/...` → `master` (tag `vX.Y.Z`)
   - Merge `hotfix/...` → `develop` (para mantener sincronía)

## Estrategia de versionamiento (SemVer)

- **Tags**: cada liberación en `master` debe crearse con un tag `vX.Y.Z`.
- **Incrementos**:
  - **MAJOR**: eliminación/cambio de APIs públicas o incompatibilidades.
  - **MINOR**: nuevas features manteniendo compatibilidad.
  - **PATCH**: correcciones y mejoras no disruptivas.
- **Changelog**: mantener `CHANGELOG.md` con secciones:
  - Added / Changed / Fixed / Deprecated / Removed / Security

## Convenciones de nombres

- `feature/<ticket|tema-corto>` (ej. `feature/123-busqueda-por-filtro`)
- `release/x.y.0` (ej. `release/1.4.0`)
- `hotfix/x.y.z-descripcion` (ej. `hotfix/1.4.1-csrf-fix`)

## Reglas de protección y calidad

- `master` y `develop` protegidas: **sin** commits directos; sólo PRs.
- Reglas de PR:
  - ✅ CI verde (build, tests, lint).
  - ✅ ≥1 revisor (o 2 para `master`).
  - ✅ Sin conflictos y con descripción clara.
- Politica de merges:
  - `feature` → `develop`: preferir **Squash & Merge** para historia limpia.
  - `release/hotfix` → `master`: **Merge commit** para preservar contexto de release.
  - Siempre replicar merges de `release/hotfix` a `develop`.

## Ejemplos de comandos útiles

```bash
# Crear rama de feature desde develop
git checkout develop
git pull
git checkout -b feature/123-busqueda-por-filtro

# Publicar rama y abrir PR
git push -u origin feature/123-busqueda-por-filtro

# Crear rama de release
git checkout develop
git checkout -b release/1.4.0

# Marcar versión y tag en master (al finalizar release/hotfix)
git checkout master
git merge --no-ff release/1.4.0
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin master --tags
