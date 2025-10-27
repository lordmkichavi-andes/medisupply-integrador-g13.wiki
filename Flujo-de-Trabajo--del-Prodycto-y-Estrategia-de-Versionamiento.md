# Producto Web & App Móvil – Flujo de Trabajo y Estrategia de Versionamiento

Este repositorio contiene la documentación del flujo de trabajo, control de versiones y lineamientos para el desarrollo del producto **visual** (Web y App móvil).  

---

## 1. Flujo de Trabajo (Git Flow Simplificado)

El proyecto utiliza un flujo basado en **Git Flow**, manteniendo tres ramas principales:

| Rama | Propósito | Características |
|-------|------------|-----------------|
| **master** | Rama de producción | Contiene la versión estable y publicada del producto. Solo se actualiza al hacer un release. |
| **develop** | Rama de integración | Recibe las nuevas funcionalidades provenientes de las ramas feature. |
| **feature/** | Ramas de desarrollo | Se crean a partir de `develop` para implementar historias de usuario o mejoras específicas. |

📈 **Diagrama de flujo general:**
feature/HUxx ───▶ develop ───▶ master
---

## 2. Estrategia de Versionamiento

El producto utiliza **versionamiento semántico (SemVer)** para mantener orden y coherencia entre builds:

MAJOR.MINOR.PATCH

| Campo | Descripción | Ejemplo |
|--------|--------------|----------|
| **MAJOR** | Cambios mayores o rediseños visuales | `2.0.0` |
| **MINOR** | Nuevas funcionalidades compatibles | `2.3.0` |
| **PATCH** | Correcciones o mejoras menores | `2.3.1` |

**Ejemplo de versión:**  
`v2.3.1`

---

## 3. Asignación Manual de Versiones

Como el proceso es manual, cada versión debe actualizarse directamente en los archivos de configuración correspondientes:

### En Web (Angular)
Archivo `.env` o `env.local`:
```bash
REACT_APP_VERSION=2.3.1
```

En App Móvil (Android / Flutter)
Archivo build.gradle:

```bash
versionName "2.3.1"
versionCode 2030100
```

## 4. Archivo de Control de Versión
El archivo version.yml (en la raíz del repositorio) mantiene la información oficial de versión:

```bash
version: 2.3.1
products:
  web: 2.3.1
  mobile: 2.3.1
release_date: 2025-10-26
notes: "Ajustes de configuración regional y corrección de estilos visuales."
```

## 5. Etiquetado Manual en Git
Cada vez que se publica una nueva versión en master, se crea manualmente una etiqueta (tag) para mantener trazabilidad:

```bash
git checkout master
git pull origin master
git tag -a v2.3.1 -m "Release v2.3.1 - ajustes visuales y configuración regional"
git push origin v2.3.1
```

Esto permite identificar fácilmente qué commit corresponde a cada versión.

## 6. Naming de Builds y Artefactos

Elemento	Formato	Ejemplo
Tag Git	vMAJOR.MINOR.PATCH	v2.3.1
Web Build	webapp-v<version>.zip	webapp-v2.3.1.zip
APK Build	app-v<version>.apk	app-v2.3.1.apk

## 7. Visualización de la Versión en la Interfaz

La versión debe mostrarse en el footer del módulo de Configuración Regional tanto en Web como en la App Móvil.

* App Móvil

```bash
Versión: v2.3.1 (build 2030100)
Última actualización: 26/10/2025
```

* Web App
```bash
Versión Web: v2.3.1 
```

## 8. Documentación de Cambios
Cada versión debe documentarse en el archivo CHANGELOG.md con el siguiente formato:

### [v2.3.1] - 2025-10-26
#### Cambios
- Mejora en el selector de idioma.
- Ajuste en footer para mostrar versión.

Esto facilita la trazabilidad entre commits, versiones y cambios visibles.

## 9. Flujo de Publicación Manual
Desarrollo: crear rama feature/<nombre> desde develop.

Integración: fusionar cambios en develop mediante Pull Request.
Pruebas: validar visualmente y funcionalmente.
Publicación: fusionar develop → master.
Actualizar versión: en version.yml, .env, build.gradle.
Crear etiqueta: git tag -a vX.Y.Z.
Generar builds: webapp-vX.Y.Z.zip y app-vX.Y.Z.apk.
Registrar cambios: en CHANGELOG.md.
Distribuir: entregar manualmente los artefactos a los entornos correspondientes.

## 10. Beneficios del Flujo Actual
* Control y trazabilidad en releases manuales.
* Flujo simple y entendible para todo el equipo.
* Sincronía entre Web y App Móvil.
* Estandarización en nomenclaturas y registros.
* Preparado para futura automatización (CI/CD).
* Versión visible al usuario en la interfaz.> 1. * ````