# Diseño de Experimento – HU28: Listar Productos (Latencia)

-----

## Introducción

| Título del experimento | Validación de latencia en la operación de listar productos |
| :--- | :--- |
| **Propósito del experimento** | Validar que el sistema de catálogo responde con una lista de productos (con filtros y paginación) en un tiempo de respuesta **≤ 2 segundos** por consulta en condiciones de operación normal. |
| **Resultados esperados** | \* El sistema debe retornar la lista de productos filtrados y paginados en un tiempo menor o igual a 2 segundos .\* El mecanismo de paginación debe mantener consistencia (sin duplicados o saltos entre páginas). |
| **Recursos requeridos** | **Hardware**: máquina local con al menos 8 GB de RAM. **Software**: Python 3.x, Flask, SQLite, Redis (opcional para caché), Postman. |
| **Elementos de arquitectura involucrados** | Microservicios: API Gateway, Catálogo (servicio de productos), Base de Datos, Cache (opcional). |
| **Esfuerzo estimado** | **24 horas**. |

-----

## Hipótesis

Si se aplican técnicas de **paginación eficiente** (keyset pagination), **índices en campos de filtrado** y **caché de resultados frecuentes**, entonces el sistema podrá entregar la lista de productos en un tiempo de respuesta **≤ 2 segundos** en al menos el **95%** de las consultas bajo condiciones normales.

-----

## Estilos de Arquitectura

### Estilos de Arquitectura asociados

Estilo | Análisis
-- | --
Microservicios | El catálogo como microservicio independiente permite escalar de forma autónoma las consultas. Favorece la modularidad y la escalabilidad. Sin embargo, la comunicación en red puede introducir latencia adicional.
Arquitectura en capas (Layered) | El cliente envía la solicitud, se valida el acceso, el servicio de catálogo procesa la consulta (con apoyo de caché cuando procede) y se devuelve la lista. Al reducir pasos, los tiempos son estables y predecibles. Las reglas de visibilidad se aplican antes del procesamiento.

-----

## Tácticas de Arquitectura asociadas al experimento

  * **Paginación eficiente**: uso de *keyset pagination* para evitar consultas profundas con `OFFSET`.
  * **Índices en BD**: sobre campos filtrables (categoría, estado, precio).
  * **Caching (opcional)**: uso de Redis para resultados repetidos.
  * **Monitoreo de tiempos**: métricas de **p50**, **p95** y **p99** de respuesta.

-----

## Listado de componentes involucrados en el experimento

| Componente | Propósito | Tecnología asociada |
| :--- | :--- | :--- |
| **API Gateway** | Recibe solicitudes de `/products`, aplica autenticación/autorización y redirige al servicio catálogo. | Python/Flask o FastAPI |
| **Catálogo** | Procesa filtros y paginación, consulta BD, aplica índices y devuelve JSON con resultados. | Python/Flask o FastAPI |
| **Base de Datos**| Almacena productos, permite consultas filtradas y paginadas. | SQLite o PostgreSQL |
| **Cache (opcional)** | Acelera respuestas repetidas de consultas comunes (ej. primera página). | Redis |
| **Cliente de pruebas** | Ejecuta consultas concurrentes para medir latencia y consistencia. | Postman/k6 |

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
| **Frameworks de desarrollo** | Flask |
| **Plataforma de despliegue** | Local (Docker Compose recomendado) |
| **Bases de datos** | SQLite  |
| **Herramientas de análisis** | Postman o |
| **Librerías** | `Requests`, `SQLAlchemy`, `redis-py` (opcional) |

-----
