# Diseño de Experimento – Listar Productos 

-----

## Introducción

| Título del experimento | Validación de latencia en la operación de listar productos |
| :--- | :--- |
| **Propósito del experimento** | Validar que la presencia de caché favorece al sistema de catálogo permitiendole responder con una lista de productos en un tiempo de respuesta **≤ 2 segundos** por consulta en condiciones de operación normal o si por el contrario ante la necesidad de actualización en tiempo real su presencia no es necesaria. |
| **Resultados esperados** | Dado a la alta demanda que se espera que tenga el módulo de catálogo, se necesita validar la consistencia eventual de la cache, para así asegurar la actualización en tiempo real de los productos.|
| **Recursos requeridos** | **Hardware**: Microservicio desplegado y aprovisionado en Fargate. **Software**: Python 3.x, Flask, PostgreSQL, Redis, Postman. |
| **Elementos de arquitectura involucrados** | Microservicios: API Gateway, Catálogo (servicio de productos), módulo de pedidos, Base de Datos, Cache. |
| **Esfuerzo estimado** | 24 horas, 6 horas por persona.​ |

-----

## Hipótesis

| Elemento | Descripción |
|---|---|
| **Punto de sensibilidad** | La experiencia de catálogo depende de que cada consulta (con filtros y paginación) tenga **p95 ≤ 2 s**. Riesgos: `OFFSET` profundos, respuestas grandes, saltos de red, caché fría o inactiva, y dependencia directa del rendimiento de la base de datos. |
| **Historia de arquitectura** | Como usuario con rol Vendedor, al solicitar la visualización del catálogo completo de productos en un entorno de producción con 400 usuarios concurrentes, quiero recibir los productos **actualizados en tiempo real** y que la respuesta se visualice **en menos de 2 segundos (p95)**, incluso si hay cambios recientes o alta demanda. |
| **Issue asociado** | [Issue 93](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/93) |
| **Nivel de incertidumbre** | Medio. Aunque se cuenta con caché y optimización de consultas, se desconoce el impacto bajo condiciones de carga concurrente y actualización frecuente. |

-----

## Estilos de Arquitectura

| **Estilos de Arquitectura asociados al experimento** | **Análisis** |
|---|---|
| **Microservicios** | El **Catálogo** como microservicio independiente permite escalar lecturas sin afectar otros dominios (Pedidos, Rutas, Reportes). Aporta modularidad y despliegue autónomo; sin embargo, cada salto de red añade **latencia** y complejidad operativa. |
| **Favorece** | - **Escalabilidad** por servicio (picos de consulta del catálogo).<br>- **Aislamiento de fallos** y evolución independiente del dominio de catálogo.<br>- **Autonomía de equipos** y ciclos de entrega más cortos. |
| **Desfavorece** | - **Latencia adicional** por comunicación entre servicios si la ruta no es corta.<br>- **Complejidad** (observabilidad, tracing, versionado de contratos). |

| **Arquitectura en capas (Layered)** | **Análisis** |
|---|---|
| **Descripción** | **Recorrido claro:** el cliente envía la solicitud, se valida el acceso, el servicio de catálogo procesa la consulta (con apoyo de **caché** cuando procede) y se devuelve la lista. Al reducir pasos, los tiempos son **estables y predecibles**. Las reglas de visibilidad se aplican **antes** del procesamiento. |
| **Favorece** | - **Previsibilidad de latencia** al mantener una **ruta corta**: Gateway → Autenticador/Autorizador → Catálogo → **Caché** → **BD (solo si MISS)**.<br>- **Trazabilidad** y control de responsabilidades por capa (validación, negocio, datos). |
| **Desfavorece** | - **Overhead** si se añaden capas/pasos innecesarios.<br>- Posibles **cuellos de botella** en la capa intermedia si no se escala o cachea adecuadamente. |

-----

## Tácticas de Arquitectura asociadas al experimento

| Táctica                        | Patrón de diseño | Razonamiento (alineado con ASR e historia) |
|--------------------------------|------------------|---------------------------------------------|
| **Reducir sobrecarga**         | **Shared-Data**  | El servicio de **Catálogo** utiliza un **caché** para almacenar los resultados de consultas frecuentes antes de ir a la base de datos **MediSupplyDB**. De esta forma, se evitan accesos repetitivos a la BD y se disminuye la sobrecarga. |
| **Desacoplar tiempo de respuesta** | **Shared-Data** | Al resolver primero las consultas a través de la capa de caché, el tiempo de respuesta al usuario no depende del tiempo de ejecución de la base de datos. Así, se desacopla el rendimiento de la BD. |


-----

## Listado de componentes involucrados en el experimento

| Componente | Propósito | Tecnología asociada |
| :--- | :--- | :--- |
| **API Gateway** | Recibe solicitudes de `/products`, aplica autenticación/autorización y redirige al servicio catálogo. | Python/Flask |
| **Catálogo** | Procesa filtros y paginación, consulta BD, aplica índices y devuelve JSON con resultados. | Python/Flask  |
| **Módulo pedidos** | Procesa los pedidos realizados y actualiza la disponibilidad de los productos. | Python/Flask |
| **Base de Datos**| Almacena productos, permite consultas filtradas y paginadas. | SQLite  |
| **Cache** | Acelera respuestas repetidas de consultas comunes. Para ello se almacenará en caché la primera consulta que se haga del listado de productos en caché, a partir de ahí todas las consultas deberán ser respondidas desde la caché, cada vez que se actualice un producto debe ser actualizada la caché. Adicionalmente, la información debe ser deprecada diariamente. | Redis |
| **Cliente de pruebas** | Ejecuta consultas concurrentes para medir latencia y consistencia. | Postman|

-----

## Listado de conectores involucrados en el experimento

| **Conector** | **Comportamiento deseado en el experimento** | **Tecnología Asociada** |
|--------------|-----------------------------------------------|--------------------------|
| **HTTP/HTTPS** | Se espera que el cliente envíe solicitudes al API Gateway, el cual valida y redirige hacia el servicio Catálogo. Este flujo debe garantizar tiempos predecibles y mantener la seguridad básica en tránsito. | Python/Flask, HTTPS/TLS |
| **SQL** | Permite que el servicio Catálogo consulte la Base de Datos para obtener productos filtrados y paginados. Las consultas deben aprovechar índices para evitar latencia excesiva. | SQLite, SQLAlchemy |
| **Redis protocol** | Si la consulta ya fue realizada, el Catálogo recupera el resultado desde Redis en lugar de la base de datos, reduciendo tiempos de respuesta y aliviando carga. | Redis |

-----

## Tecnologías

| Requisito | Tecnología asociada |
| :--- | :--- |
| **Lenguaje de programación** | Python 3.x |
| **Frameworks de desarrollo** | Flask |
| **Plataforma de despliegue** | Fargate |
| **Bases de datos** | SQLite  |
| **Herramientas de análisis** | Postman, JMeter |
| **Librerías** | `Requests`, `Psycopg2` |

-----

## Distribución de trabajo

### Distribución por Fase

| Fase              | Actividad                          | Total Horas | Personas Asignadas | Horas por Persona | Observaciones |
|------------------|------------------------------------|-------------|---------------------|-------------------|----------------|
| Aprovisionamiento| Base de datos (PostgreSQL)         | 1 h         | 1                   | 1 h               | Incluye esquema para productos y pedidos |
|                  | API Gateway                        | 3 h         | 1                   | 3 h               | Enrutamiento para `/catalogo` y `/pedidos` |
|                  | ElastiCache (Redis)                | 3 h         | 1                   | 3 h               | Caché para catálogo y sugerencias |
|                  | Fargate                            | 4 h         | 1                   | 4 h               | Despliegue de microservicios: catálogo y pedidos |
|                  | Pub/Sub                            | 3 h         | 1                   | 3 h               | Eventos para pedidos y sincronización de catálogo |
| Desarrollo       | Implementación funcional           | 20 h        | 2                   | 10 h c/u          | Lógica de catálogo, caché, pedidos y métricas de latencia |
| Pruebas          | Poblar catálogo y pedidos          | 2 h         | 1                   | 2 h               | Datos simulados para pruebas de consistencia y carga |
|                  | Pruebas de carga concurrente       | 2 h         | 1                   | 2 h               | Validación de latencia con 400 usuarios y operaciones mixtas |

---

### Asignación por Persona

| Persona     | Rol técnico sugerido           | Actividades principales                                     | Total horas |
|-------------|-------------------------------|--------------------------------------------------------------|-------------|
| Andrés Renteria  | Backend / Infraestructura      | BD, API Gateway, Pub/Sub                                     | 6 h         |
| Javier Fajardo  | DevOps / Cloud                 | Fargate, ElastiCache                                         | 6 h         |
| Margarita Villafañe   | Fullstack / Catálogo y Pedidos | Implementación funcional (Catálogo, caché, pedidos)          | 6 h         |
| Joyce Blanco  | QA / Validación                | Poblar datos, pruebas de carga                               | 6 h         |

