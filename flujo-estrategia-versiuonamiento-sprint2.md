# Producto Web & App Móvil – Flujo de Trabajo y Estrategia de Versionamiento (Entrega v2.0.0)

Este repositorio contiene la documentación del flujo de trabajo, control de versiones y lineamientos para el desarrollo del producto **visual** (Web y App móvil), culminando con la entrega de la **versión 2.0.0**.

---

## 1. Flujo de Trabajo

El proyecto utiliza un flujo basado en **Git Flow**, manteniendo tres ramas principales:

| Rama | Propósito | Características |
| --- | --- | --- |
| **master** | Rama de producción | Contiene la versión estable y publicada del producto. Solo se actualiza al hacer un *release*. |
| **develop** | Rama de integración | Recibe las nuevas funcionalidades provenientes de las ramas *feature*. |
| **feature/** | Ramas de desarrollo | Se crean a partir de `develop` para implementar historias de usuario o mejoras específicas. |

**Diagrama de flujo general:**

```
feature/HUxx ───▶ develop ───▶ master
```

---

## 2. Estrategia de Versionamiento

El producto utiliza **Versionamiento Semántico (SemVer)** para mantener orden y coherencia entre *builds*:

**MAJOR.MINOR.PATCH**

| Campo | Descripción | Ejemplo |
| --- | --- | --- |
| **MAJOR** | Cambios mayores o rediseños visuales | `2.0.0` |
| **MINOR** | Nuevas funcionalidades compatibles | `2.1.0` |
| **PATCH** | Correcciones o mejoras menores | `2.1.1` |

**Versión de esta entrega:**
`v2.0.0`

---

## 3. Asignación Manual de Versiones

Como el proceso es manual, cada versión debe actualizarse directamente en los archivos de configuración correspondientes:

### En Web
Archivo `.env` o similar:
```bash
APP_VERSION=2.0.0
```

### En App Móvil (Android)
Archivo `build.gradle`:
```bash
versionName "2.0.0"
```

---

## 7. Visualización de la Versión en la Interfaz

La versión debe mostrarse en el footer del módulo de Configuración Regional tanto en Web como en la App Móvil.

### Web App
```bash
Versión Web: v2.0.0
``
<img width="821" height="503" alt="image" src="https://github.com/user-attachments/assets/4d368d0b-aa2d-4028-9041-df5666e3df6a" />


---

## 9. Flujo de Publicación Manual (Checklist)

1. **Desarrollo**: Crear rama `feature/<nombre>` desde `develop`.
2. **Integración**: Fusionar cambios en `develop` mediante Pull Request.
3. **Pruebas**: Validar visual y funcionalmente en el entorno de `develop`.
4. **Publicación**: Fusionar `develop` ➔ `master`.
5. **Actualizar versión**: Modificar los archivos (`version.yml`, `.env`, `build.gradle`) con la nueva versión (2.0.0).
6. **Crear etiqueta**: Ejecutar `git tag -a v2.0.0` en `master` y hacer push del tag.
7. **Generar builds**: Crear los artefactos `webapp-v2.0.0.zip` y `app-v2.0.0.apk`.
8. **Registrar cambios**: Documentar las novedades en `CHANGELOG.md`.
9. **Distribuir**: Entregar manualmente los artefactos a los entornos correspondientes.

---

