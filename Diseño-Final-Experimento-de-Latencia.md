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
| **Punto de sensibilidad** | La experiencia de catálogo depende de que cada consulta (con filtros y paginación) tenga **p95 ≤ 2 s**. Riesgos: `OFFSET` profundos, respuestas grandes, saltos de red y caché fría. |
| **Historia de arquitectura** | Como usuario de MediSupply, al listar productos en operación normal, quiero recibir la página **en ≤ 2 s (p95)** y sin duplicados ni saltos. |
| **Issue asociado** | [Issue 28](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/45) |
| **Nivel de incertidumbre** | Medio. |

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

| **Táctica** | **Descripción de aplicación en el diagrama** |
|---|---|
| **Controlar la demanda de recursos (paginación estable)** | Mostramos **solo lo necesario** en cada página del listado. El Gateway mantiene un tamaño de página razonable y ordena los filtros. Resultado: respuestas **predecibles y rápidas**. Ruta: Cliente → Gateway/Autorizador → **Catálogo** → **Caché** o **BD**. |
| **Aumentar la eficiencia de los recursos (preparar la base de datos)** | La base de datos está **organizada para los filtros más usados** (categoría, estado, precio), y el servicio de Catálogo **devuelve solo los campos** que la pantalla necesita. Así se reduce trabajo y tiempo de consulta. |
| **Gestionar recursos — caché** | Si una consulta **ya se hizo recientemente**, respondemos **desde memoria** sin ir a la base de datos. Si no existe, consultamos la BD y **guardamos el resultado** para futuras solicitudes. |
| **Gestionar recursos — monitorizar** | **Medimos continuamente** los tiempos del listado (p50, p95, p99) y verificamos que la mayoría llegue **antes de 2 segundos**. Si se elevan, se ve en las métricas del Gateway y del servicio para corregir. |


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
|---|---|---|
| **HTTP/HTTPS** | Se espera que el cliente envíe solicitudes al **API Gateway**, el cual valida y redirige hacia el servicio **Catálogo**. Este flujo debe garantizar tiempos predecibles y mantener la seguridad básica en tránsito. | Python/Flask, HTTPS/TLS |
| **SQL** | Permite que el servicio **Catálogo** consulte la **Base de Datos** para obtener productos filtrados y paginados. Las consultas deben aprovechar índices para evitar latencia excesiva. | SQLite, SQLAlchemy |
| **Redis protocol (opcional)** | Si la consulta ya fue realizada, el **Catálogo** recupera el resultado desde **Redis** en lugar de la base de datos, reduciendo tiempos de respuesta y aliviando carga. | Redis |

-----

## Tecnologías

| Requisito | Tecnología asociada |
| :--- | :--- |
| **Lenguaje de programación** | Python 3.x |
| **Frameworks de desarrollo** | Flask |
| **Plataforma de despliegue** | Fargate |
| **Bases de datos** | SQLite  |
| **Herramientas de análisis** | Postman |
| **Librerías** | `Requests`, `SQLAlchemy`, `redis-py` |

-----

## Distribución de trabajo

| Integrante | Tareas a realizar asociadas al experimento | Esfuerzo Estimado |
|------------|---------------------------------------------|-------------------|
| Joyce Blanco | Diseñar cómo se mostrará la lista de productos de manera ordenada y fluida para el usuario, asegurando que siempre avance de forma clara entre páginas. | 6 horas |
| Margarita Villafañe | Revisar que la información de productos pueda buscarse y filtrarse fácilmente (por categoría, estado o precio), manteniendo la rapidez de respuesta. | 6 horas |
| Andrés Rentería | Incorporar un mecanismo que permita responder más rápido cuando se repite una búsqueda común, evitando sobrecargar al sistema. | 6 horas |
| Javier Fajardo | Probar el sistema con diferentes volúmenes de consultas, midiendo los tiempos de respuesta y verificando que se cumpla el objetivo de mostrar resultados en menos de 2 segundos. | 6 horas |

