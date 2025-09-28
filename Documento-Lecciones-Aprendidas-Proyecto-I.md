# 📄 DOCUMENTO DE LECCIONES APRENDIDAS - PROYECTO I
### MediSupply - Grupo 13

---

## RESUMEN
Se recopila las lecciones aprendidas durante el desarrollo del **Proyecto I de MediSupply**, abarcando aspectos técnicos, de gestión y experiencia de usuario que surgieron durante la implementación de experimentos de arquitectura, prototipado y planificación del proyecto.

---

## 💡 LECCIONES APRENDIDAS

### 1. SOBRE LA EXPERIMENTACIÓN TÉCNICA
**Lección aprendida:** La validación temprana mediante experimentos arquitectónicos reduce significativamente la incertidumbre técnica.

Durante el proyecto realizamos dos experimentos críticos que nos permitieron validar atributos de calidad esenciales:

* **🧪 Experimento de Confidencialidad:** Aprendimos que implementar una arquitectura con validación contextual mediante **AWS Cognito** y **Lambda Autorizador** permite mantener la seguridad sin impactar la lógica de negocio de los microservicios. El desacoplamiento total entre seguridad y lógica de negocio facilita la evolución de políticas sin redeploy.
* **[⚡ Experimento de Latencia:](Resultados-experimento-‐-Consulta-catálogo)** Descubrimos que la estrategia **Cache-Aside con Redis** reduce la latencia P95 a **150ms** en escenarios de solo lectura y **240ms** en lectura/escritura, superando el objetivo de 2 segundos. La propagación de actualizaciones en **10ms** garantiza consistencia sin sacrificar rendimiento.

### 2. SOBRE LA PRIORIZACIÓN Y PLANIFICACIÓN
**Lección aprendida:** Priorizar funcionalidades donde los usuarios pasan el gran parte de su tiempo genera mayor valor desde el primer sprint.

Identificamos errores críticos en nuestra planificación inicial:

* **❌ Error de priorización:** Comenzar con el registro de usuarios no genera valor inmediato. Deberíamos haber iniciado con funcionalidades core como generación de rutas y creación de pedidos.
* **🔁 Duplicación de esfuerzos:** Creamos historias separadas para funcionalidades similares (creación de pedidos directa vs en línea) cuando podríamos haber consolidado en una sola historia reutilizable.

**Nueva priorización aprendida:**
1.  **🗺️ Generación de Rutas** (indispensable para supervisores)
2.  **📦 Creación de Pedidos** (funcionalidad core)
3.  **📊 Reportes de Ventas** (alto valor para supervisores)
4.  **🏢 Localización de Productos en Bodegas** (crítico para logística)

### 3. SOBRE LA EXPERIENCIA DE USUARIO
**Lección aprendida:** La falta de diferenciación visual y feedback claro impacta negativamente la usabilidad, especialmente en sistemas con catálogos extensos.

Problemas críticos identificados durante el prototipado:

* **🔍 Búsqueda y navegación:** En catálogos de 200+ productos, la ausencia de búsqueda eficiente y criterios de ordenamiento claros frustra a los usuarios. Aprendimos que toda lista extensa requiere funcionalidad de búsqueda y filtrado.
* **🎨 Feedback visual inadecuado:** Todos los mensajes (éxito, error, confirmación) tenían el mismo estilo visual (fondo blanco, misma tipografía), haciéndolos pasar desapercibidos. La diferenciación cromática es esencial para la comunicación efectiva con el usuario.
* **👤 Contexto no visible:** La falta de indicadores claros del rol del usuario autenticado genera confusión sobre permisos y capacidades disponibles.

### 4. SOBRE LA ARQUITECTURA DE SEGURIDAD
**Lección aprendida:** Centralizar la autorización en un punto único de control simplifica la gestión de seguridad y mejora la trazabilidad.

Beneficios arquitectónicos comprobados:

* **🛡️ ABAC sin impacto:** La gestión centralizada de atributos en Cognito permite evaluación dinámica de contexto sin modificar microservicios.
* **⚠️ Punto de sensibilidad identificado:** La integración Autorizador Lambda + API Gateway debe validar eficientemente reglas dinámicas sin introducir latencia inaceptable.
* **✅ Framework de pruebas robusto:** Crear perfiles de prueba (admin, high-risk, 24x7, restricted) permite validar lógica compleja sin dependencia de datos productivos.

### 5. SOBRE LA INTERNACIONALIZACIÓN
**Lección aprendida:** La configuración temprana de localización evita retrabajos costosos y mejora la adopción en mercados múltiples. 🌍

Implementamos configuraciones específicas para:

* **🇨🇴 Colombia:** Formato `DD/MM/YYYY`, separador de miles con punto, decimales con coma.
* **🇺🇸 Estados Unidos:** Formato `MM/DD/YYYY`, separador de miles con coma, decimales con punto.

La validación con **UTF-8** y el cambio dinámico de idioma (≥95% de textos) fueron críticos para el éxito.

### 6. SOBRE LA ESTRATEGIA DE CACHÉ
**Lección aprendida:** Cache-Aside con invalidación selectiva ofrece el mejor balance entre rendimiento y consistencia para sistemas de inventario.

Resultados medidos que validan la estrategia:

* **✔️ 100% tasa de aciertos** en solo lectura.
* **✔️ 90.92% tasa de aciertos** en lectura/escritura mixta.
* **✔️ Consistencia del 100%** en todos los escenarios.
* **✔️ TTL gestionado automáticamente** por Redis con políticas LRU/LFU.

---

### 7. Arquitectura de Persistencia

Se implementan dos bases de datos especializadas para mejorar el rendimiento y la estabilidad del sistema, evitando un punto único de falla.

* **MedisupplyCoreDB (Base de Datos Principal):**
    * **Contiene:** Datos de `Usuarios` y `Catálogo` de productos.
    * **Justificación:** Centraliza la información que tiene alta frecuencia pero cambia poco, optimizando las consultas rápidas y protegiendo los datos críticos de la carga transaccional.

* **MedisupplyTransactionalDB (Base de Datos Operacional):**
    * **Contiene:** Datos de `Pedidos`, `Rutas`, `Reportes` y `Gestor de Ofertas`.
    * **Justificación:** Maneja el alto volumen de operaciones diarias (escrituras y actualizaciones), garantizando que procesos intensivos como el registro no ralenticen el resto de la aplicación.

---

## IMPACTO Y RECOMENDACIONES PARA FUTUROS PROYECTOS

### Recomendaciones Técnicas 🛠️
* Realizar experimentos de arquitectura antes de la implementación completa.
* Implementar caché desde el inicio para funcionalidades de consulta frecuente.
* Centralizar la seguridad en un punto único de control.

### Recomendaciones de Proceso 📈
* Comenzar por funcionalidades donde usuarios pasan más tiempo.
* Consolidar historias similares para evitar duplicación.
* Validar que cada historia separada aporte valor único.

### Recomendaciones de UX 🎨
* Implementar búsqueda y filtrado en todas las listas desde el inicio.
* Establecer un sistema de diseño con colorimetría diferenciada para estados.
* Mostrar claramente el contexto del usuario (rol, permisos) en todo momento.

---

## CONCLUSIÓN
> El Proyecto I de MediSupply nos enseñó que la **validación temprana** mediante experimentos, la **priorización basada en valor real** del usuario, y la **atención al feedback visual** son fundamentales para el éxito. Las decisiones de arquitectura, como la seguridad centralizada con Cognito, la estrategia de caché para consultas rápidas y, crucialmente, **la separación de la persistencia en bases de datos Core y Transaccional**, son recomendadas. Estas lecciones y tácticas son la base que recomendamos para construir un producto final robusto y escalable en el Proyecto II.
---

*Documento elaborado por el Grupo 13*
*Maestría en Ingeniería de Software - Universidad de los Andes*
*Proyecto Integrador 1*