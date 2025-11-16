# Producto Web & App Móvil – Flujo de Trabajo y Estrategia de Versionamiento (Entrega v3.0.0)

[Vídeo](https://voicethread.com/myvoice/thread/31918557)

Este repositorio contiene la documentación del flujo de trabajo, control de versiones y lineamientos para el desarrollo del producto **visual** (Web y App móvil), culminando con la entrega de la **versión 3.0.0**.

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
| **MAJOR** | Cambios mayores o rediseños visuales | `3.0.0` |
| **MINOR** | Nuevas funcionalidades compatibles | `3.1.0` |
| **PATCH** | Correcciones o mejoras menores | `3.1.1` |

**Versión de esta entrega:**
`v3.0.0`

---

---

## 3. Referencias

Este flujo de trabajo está basado en la entrega de la semana 11 [Flujo Versionamiento](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/Flujo-de-Trabajo--del-Producto-y-Estrategia-de-Versionamiento).
