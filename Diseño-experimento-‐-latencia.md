# Diseño de Experimento – Listar Productos 

-----

## Introducción

| Título del experimento | Validación de latencia en la operación de listar productos |
| :--- | :--- |
| **Propósito del experimento** | Validar que el sistema de catálogo responde con una lista de productos (con filtros y paginación) en un tiempo de respuesta **≤ 2 segundos** por consulta en condiciones de operación normal. |
| **Resultados esperados** | p95 ≤ 2 s para listados con y sin filtros.<br>Paginación consistente (sin duplicados ni saltos entre páginas). |
| **Recursos requeridos** | **Hardware**: máquina local con al menos 8 GB de RAM. **Software**: Python 3.x, Flask, SQLite, Redis (opcional para caché), Postman. |
| **Elementos de arquitectura involucrados** | Microservicios: API Gateway, Catálogo (servicio de productos), Base de Datos, Cache (opcional). |
| **Esfuerzo estimado** | 24 horas, 6 horas por persona.​ |

-----

## Hipótesis

| Elemento | Descripción |
|---|---|
| **Punto de sensibilidad** | La experiencia de catálogo depende de que cada consulta (con filtros y paginación) tenga **p95 ≤ 2 s**. Riesgos: `OFFSET` profundos, respuestas grandes, saltos de red y caché fría. |
| **Historia de arquitectura** | Como usuario de MediSupply, al listar productos en operación normal, quiero recibir la página **en ≤ 2 s (p95)** y sin duplicados ni saltos. |
| **Supuestos/condiciones** | Ruta corta: Gateway → Autenticador/Autorizador → Catálogo → **Caché (solamente si es necesario)** → BD |
| **Issue asociado** | HU28 – Listar productos (ASR-LAT-28). |
| **Nivel de incertidumbre** | Medio. |

-----

## Estilos de Arquitectura

### Estilos de Arquitectura asociados

Estilo | Análisis
-- | --
Microservicios | El catálogo como microservicio independiente permite escalar de forma autónoma las consultas. Favorece la modularidad y la escalabilidad. Sin embargo, la comunicación en red puede introducir latencia adicional.
Arquitectura en capas (Layered) | El cliente envía la solicitud, se valida el acceso, el servicio de catálogo procesa la consulta (con apoyo de caché cuando procede) y se devuelve la lista. Al reducir pasos, los tiempos son estables y predecibles. Las reglas de visibilidad se aplican antes del procesamiento.

-----

## Tácticas de Arquitectura asociadas al experimento

  * **Controlar la demanda de recursos**: uso de *keyset pagination* para evitar consultas profundas con `OFFSET`.
  * **Aumentar la eficiencia de los recursos**: sobre campos filtrables (categoría, estado, precio).
  * **Gestionar recursos (opcional)**: uso de Redis para resultados repetidos.
  * **Gestionar recursos**: métricas de **p50**, **p95** y **p99** de respuesta.

-----

## Listado de componentes involucrados en el experimento

| Componente | Propósito | Tecnología asociada |
| :--- | :--- | :--- |
| **API Gateway** | Recibe solicitudes de `/products`, aplica autenticación/autorización y redirige al servicio catálogo. | Python/Flask |
| **Catálogo** | Procesa filtros y paginación, consulta BD, aplica índices y devuelve JSON con resultados. | Python/Flask  |
| **Base de Datos**| Almacena productos, permite consultas filtradas y paginadas. | SQLite  |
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
| **Frameworks de desarrollo** | Flask |
| **Plataforma de despliegue** | Local - Docker |
| **Bases de datos** | SQLite  |
| **Herramientas de análisis** | Postman |
| **Librerías** | `Requests`, `SQLAlchemy`, `redis-py` (opcional) |

-----
