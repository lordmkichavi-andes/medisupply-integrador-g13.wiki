Claro, aquí tienes el diseño del experimento en formato Markdown.

# Diseño de Experimento – Listar Productos 

-----

## Introducción

| Título del experimento | Validación de latencia en la operación de listar productos |
| :--- | :--- |
| **Propósito del experimento** | Validar que el sistema de catálogo responde con una lista de productos (con filtros y paginación) en un tiempo de respuesta **≤ 2 segundos** por consulta |
| **Resultados esperados** | * El sistema debe retornar la lista de productos filtrados y paginados en un tiempo menor o igual a 2 segundos. * El mecanismo de paginación debe mantener consistencia (sin duplicados o saltos entre páginas). |
| **Recursos requeridos** | **Hardware**: máquina local con al menos 8 GB de RAM. \<br\> **Software**: Python 3.x, Flask, SQLite, Redis (opcional para caché), Postman. |
| **Elementos de arquitectura involucrados** | Microservicios: API Gateway, Catálogo (servicio de productos), Base de Datos, Cache (opcional). |
| **Esfuerzo estimado** | **24 horas** (8 horas persona de diseño, 16 horas de ejecución y análisis). |

-----

## Hipótesis

Si se aplican técnicas de **paginación eficiente** **índices en campos de filtrado** y **caché de resultados frecuentes**, entonces el sistema podrá entregar la lista de productos en un tiempo de respuesta **≤ 2 segundos** en al menos el **95%** de las consultas bajo condiciones normales.

-----

## Estilos de Arquitectura

### Estilos de Arquitectura asociados

Estilo | Análisis
-- | --
Microservicios | El catálogo como microservicio independiente permite escalar de forma autónoma las consultas. Favorece la modularidad y la escalabilidad. Sin embargo, la comunicación en red puede introducir latencia adicional.
Arquitectura en capas (Layered) | El cliente envía la solicitud, se valida el acceso, el servicio de catálogo procesa la consulta (con apoyo de caché cuando procede) y se devuelve la lista. Al reducir pasos, los tiempos son estables. 

</body></html>

-----

## Tácticas de Arquitectura asociadas al experimento

  * **Paginación eficiente**: uso de paginación para evitar consultas profundas con `OFFSET`.
  * **Índices en BD**: sobre campos filtrables (categoría, estado, precio).
  * **Optimización de payload**: limitar atributos en respuesta y paginar entre 24–50 productos.
  * **Caching (opcional)**: uso de Redis para resultados repetidos.
  * **Monitoreo de tiempos**: métricas de **p50**, **p95** y **p99** de respuesta.

-----

## Listado de componentes involucrados en el experimento

| Componente | Propósito | Tecnología asociada |
| :--- | :--- | :--- |
| **API Gateway** | Recibe solicitudes de `/products`, aplica autenticación/autorización y redirige al servicio catálogo. | Python/Flask |
| **Catálogo** | Procesa filtros y paginación, consulta BD, aplica índices y devuelve JSON con resultados. |Flask |
| **Base de Datos**| Almacena productos, permite consultas filtradas y paginadas. | SQLite |
| **Cache (opcional)** | Acelera respuestas repetidas de consultas comunes (ej. primera página). | Redis |
| **Cliente de pruebas** | Ejecuta consultas concurrentes para medir latencia y consistencia. | Postman|

-----

## Listado de conectores involucrados en el experimento

  * **HTTP/HTTPS**: Cliente ↔ API Gateway ↔ Catálogo
  * **SQL**: Catálogo ↔ Base de Datos
  * **Redis protocol (opcional)**: Catálogo ↔ Redis

-----

## Tecnologías

| Requisito | Tecnología asociada |
| :--- | :--- |
| **Lenguaje de programación** | Python 3.x |
| **Frameworks de desarrollo** | Flask  |
| **Plataforma de despliegue** | Local (Docker Compose recomendado) |
| **Bases de datos** | SQLite (rápido de levantar) |
| **Herramientas de análisis** | Postman |
| **Librerías** | `Requests`, `SQLAlchemy`, `redis-py` (opcional) |

-----

## Distribución de trabajo

| Rol | Tareas | Esfuerzo |
| :--- | :--- | :--- |
| **Arquitectura** | Definición de endpoints, índices y paginación | 4 h |
| **Backend** | Implementación del endpoint `/products`, integración BD/Redis | 10 h |
| **Pruebas** | Construcción de colecciones Postman/k6, ejecución y análisis de resultados | 6 h |

-----