# 🧩 Framework de Pruebas 

## 1. Cobertura según Atributo de Calidad

### 🔐 Seguridad

Historias: HU01, HU03, HU33, HU37, HU38, HU42, HU67, HU104, HU105, HU107

* **Unitarias/Integración (Pytest/Postman)**: **60%** → reforzar validación de credenciales, creación de entidades y manejo de roles.
* **E2E (Cypress/Espresso)**: **30%** → validar inicio/cierre de sesión, creación de proveedores/usuarios.
* **Exploratorias**: sí, para validar escenarios normativos.
* **Seguridad No Funcional**: pruebas obligatorias de autenticación, autorización y protección de datos sensibles.

---

### ⚡ Latencia

Historias: HU10, HU28, HU76, HU106

* **Unitarias/Integración**: **60%** → verificar lógica de cálculo (rutas, pedidos, consultas).
* **E2E**: **30%** → validar que el flujo completo cumpla tiempos esperados.
* **Rendimiento (JMeter)**: escenarios puntuales → creación simultánea de pedidos y consultas concurrentes de estado.
* **Exploratorias**: sí, para validar experiencia real.

---

### 📈 Escalabilidad

Historias: HU02, HU39, HU42, HU43, HU50, HU53, HU57, HU58, HU64, HU90

* **Unitarias/Integración**: **40%** → validación básica en funciones críticas.
* **E2E**: limitado (30%) → aplicado solo en pedidos o consultas clave.
* **Exploratorias**: **50–60%** → cubrir la variabilidad de datos (carga masiva, reportes, multimedia).
* **No funcionales**: validaciones mínimas de consistencia bajo aumento de datos.

---

## 2. Cobertura Funcional E2E

* **Web (Cypress, POM)**: **30% de funcionalidades clave** → login, creación de pedidos, listado de productos.
* **Móvil (Espresso)**: **30% de flujos esenciales** → login, creación de pedidos, consulta de clientes.

---

## 3. Exploratorias Manuales

* **50–60% de funcionalidades** → enfocadas en módulos secundarios: reportes, carga masiva, multimedia.
* Validan regresiones rápidas y casos no cubiertos por automatización.

---

## 4. No Funcionales

* **Rendimiento (JMeter)**:

  * Escenario 1: Creación simultánea de pedidos → pedidos válidos se registran sin fallas.
  * Escenario 2: Consulta concurrente de estado de pedidos → respuestas consistentes y correctas.
* **Seguridad**: validación de login, cierre de sesión y manejo de datos sensibles.
* **Usabilidad**: revisión de flujos más usados (inicio sesión, creación de pedidos).
* **Internacionalización**: validación en pantallas principales en ES/EN (sin errores de formato ni textos cortados).

---

## 5. Herramientas

* **CI/CD**: AWS CodePipeline + Serverless Framework.
* **QA Tooling**: Pytest, Postman, Cypress, Espresso, JMeter.
* **Monitoreo**: AWS CloudWatch + X-Ray.
* **Gestión de hallazgos**: GitHub Issues.

---

## 6. Distribución de Esfuerzo

* Exploratorias manuales: **35%** → cubren mayor parte de escalabilidad y módulos secundarios.
* Unitarias/Integración: **25%** → foco en seguridad y latencia.
* Automáticas Web/Móvil: **20%** → cobertura mínima viable en flujos críticos.
* Rendimiento: **5%** → escenarios puntuales en pedidos/consultas.
* Usabilidad/Seguridad/Internacionalización: **15%** → revisiones complementarias.

---