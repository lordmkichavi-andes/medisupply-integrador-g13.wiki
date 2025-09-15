# Diseño de Experimento – Consultar catálogo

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
| **Gestionar recursos - Caché (Mecanismo y Estrategias)** | Implementaremos una estrategia de "Cache-Aside" (o Lazy Loading). El servicio de Catálogo es responsable de la lógica de caché. <br>- Al leer (GET): Si la consulta está en caché, se sirve desde ahí. Si no, se consulta la base de datos y se guarda el resultado en la caché para futuras solicitudes. <br>- Al escribir (UPDATE/PUT): Cuando el stock de un producto cambia (ej. una venta), el servicio debe invalidar la entrada en la caché (cache.delete(key)), garantizando que la próxima lectura irá a la base de datos y obtendrá el valor actualizado. | La caché es vital para cumplir la meta de p95 ≤ 2 segundos. Resuelve el cuello de botella de la base de datos al servir peticiones repetidas desde una memoria rápida. La clave es la invalidación de caché, que borra datos obsoletos (ej. cambios de stock), garantizando que el catálogo esté siempre actualizado en tiempo real.|
| **Reducir sobrecarga**         | **Shared-Data**  | El servicio de **Catálogo** utiliza un **caché** para almacenar los resultados de consultas frecuentes antes de ir a la base de datos **MediSupplyDB**. De esta forma, se evitan accesos repetitivos a la BD y se disminuye la sobrecarga. |
| **Desacoplar tiempo de respuesta** | **Shared-Data** | Al resolver primero las consultas a través de la capa de caché, el tiempo de respuesta al usuario no depende del tiempo de ejecución de la base de datos. Así, se desacopla el rendimiento de la BD. |
| **Gestionar recursos - Monitorizar** | Mediremos los tiempos de respuesta del servicio de Catálogo para: 1. Consultas que golpean la base de datos ("cache miss") y 2. Consultas que se responden desde caché ("cache hit"). Esto nos permite validar la eficacia de la caché | El monitoreo es la forma de validar que la estrategia de caché funciona. Al medir la latencia y la tasa de aciertos de caché |


-----

## Listado de componentes involucrados en el experimento

| Componente | Propósito | Tecnología asociada |
| :--- | :--- | :--- |
| **Catálogo** | Procesa filtros y paginación, consulta BD, aplica índices y devuelve JSON con resultados. | Python/Flask  |
| **Módulo pedidos** | Procesa los pedidos realizados y actualiza la disponibilidad de los productos. | Python/Flask |
| **Base de Datos**| Almacena productos, permite consultas filtradas y paginadas. | PosgreSQL  |
| **Cache** | Acelera respuestas repetidas de consultas comunes. Para ello se almacenará en caché la primera consulta que se haga del listado de productos en caché, a partir de ahí todas las consultas deberán ser respondidas desde la caché, cada vez que se actualice un producto debe ser actualizada la caché. Adicionalmente, la información debe ser deprecada diariamente. | Redis |
| **Cliente de pruebas** | Ejecuta consultas concurrentes para medir latencia y consistencia. | Postman|

-----

## Listado de conectores involucrados en el experimento

| **Conector** | **Comportamiento deseado en el experimento** | **Tecnología Asociada** |
|--------------|-----------------------------------------------|--------------------------|
| **HTTP/HTTPS** | Se espera que el cliente envíe solicitudes al API Gateway, el cual valida y redirige hacia el servicio Catálogo. Este flujo debe garantizar tiempos predecibles y mantener la seguridad básica en tránsito. | Python/Flask, HTTPS/TLS |
| **SQL** | Permite que el servicio Catálogo consulte la Base de Datos para obtener productos filtrados y paginados. Las consultas deben aprovechar índices para evitar latencia excesiva. | PostgreSQL |
| **Redis protocol** | Si la consulta ya fue realizada, el Catálogo recupera el resultado desde Redis en lugar de la base de datos, reduciendo tiempos de respuesta y aliviando carga. | Redis |

-----

## Tecnologías

| Requisito | Tecnología asociada |
| :--- | :--- |
| **Lenguaje de programación** | Python 3.x |
| **Frameworks de desarrollo** | Flask |
| **Plataforma de despliegue** | Fargate |
| **Bases de datos** | PosgresSQL  |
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

---

# Estrategia de Gestión de Caché
La clave es ir más allá del "deprecado diario". La solución no es actualizar la caché cada vez que hay un cambio, sino invalidarla.

Táctica a implementar: Cache-Aside (o Lazy Loading). El servicio de Catálogo es el único que gestiona la caché.

Lectura (GET): Si una consulta está en la caché, se sirve desde ahí. Si no, se va a la base de datos, se obtiene el resultado, se guarda en caché y se devuelve al cliente.

Escritura (PUT/UPDATE): Cuando el stock o el precio de un producto cambia (ej. por un pedido), el servicio de Catálogo invalida (elimina) la entrada de la caché. La próxima vez que se solicite el producto, se generará un cache miss y se hará una nueva lectura a la base de datos, obteniendo el valor actualizado. Este mecanismo garantiza consistencia en tiempo real.

Capacidad de la caché: No se necesita una estrategia manual de "deprecado diario". Redis gestiona esto automáticamente con una política de desalojo (eviction policy), como LRU (Least Recently Used) o LFU (Least Frequently Used), eliminando las entradas menos relevantes si la memoria se llena.

# Alcance del Experimento
Para enfocarse solo en el punto de sensibilidad, el API Gateway y el Módulo de Pedidos se consideran fuera del alcance de este experimento de latencia. Esto elimina la latencia de red adicional y las variables operativas, permitiendo que las pruebas se centren en la interacción directa entre tu servicio de Catálogo, la caché y la base de datos.

# Estrategía de pruebas
Para validar la efectividad de la estrategia de caché, se reformulan los criterios de prueba con un enfoque primordial en la latencia. Se busca determinar si el sistema es capaz de servir las peticiones de manera rápida y consistente, especialmente bajo alta carga.
 ---
## Escenario 1: Pruebas de Carga en Búsqueda y Navegación
Se simularán 400 usuarios concurrentes realizando búsquedas y navegando por el catálogo de productos. La medición principal será la latencia de las peticiones, con el objetivo de confirmar que la caché reduce significativamente los tiempos de respuesta.

### Criterios de Aceptación
* Latencia (P95): La latencia para el 95% de las peticiones (P95) debe ser inferior a 200 milisegundos. Este valor es considerablemente bajo, lo que indica que la gran mayoría de las peticiones se están sirviendo desde la caché y no desde la base de datos.
* Tasa de Aciertos de Caché (Cache Hit Rate): El porcentaje de peticiones que son servidas directamente desde la caché debe ser igual o superior al 95%. Esto confirma que la configuración y la estrategia de invalidación de la caché son eficientes.
* Latencia Promedio: La latencia promedio general no debe exceder los 150 milisegundos.

### Criterios de Fallo
* Latencia (P95): Si la latencia P95 excede los 200 milisegundos, lo que sugiere que las peticiones se están yendo a la base de datos o que hay un cuello de botella en el sistema.
* Tasa de Aciertos de Caché: Si la tasa de aciertos de caché es inferior al 95%, indica que la caché no está siendo utilizada de manera efectiva. Esto puede deberse a una mala configuración, una alta tasa de invalidación de caché o una estrategia de caché incorrecta.
* Inestabilidad: Cualquier interrupción del servicio o aumento descontrolado de los tiempos de respuesta durante la prueba.
--- 

## Escenario 2: Pruebas de Carga en Actualizaciones de Catálogo en Tiempo Real
Se realizarán pruebas de carga para evaluar el rendimiento y la latencia de las actualizaciones en tiempo real del catálogo de productos. El objetivo es determinar si las actualizaciones se reflejan de forma inmediata para los usuarios, validando que el mecanismo de invalidación de caché es eficiente y no genera latencias significativas.

### Casos de Uso del Flujo de Actualización del Catálogo:
1. Actualización de Precio y/o Stock: Se simulará la actualización masiva de precios o stock de un grupo de productos en el sistema de administración.
2. Verificación de Latencia: Se medirá el tiempo que tarda la actualización en reflejarse en las peticiones de los usuarios.

### Criterios de Aceptación
* Latencia de Propagación: El tiempo promedio de propagación de la actualización (desde que se realiza el cambio en la base de datos hasta que el usuario ve el nuevo valor) debe ser inferior a 200 milisegundos.
* Consistencia de Datos: El nuevo valor del producto (precio, stock, etc.) debe ser el mismo tanto en la base de datos como en lo que se sirve al usuario después de la actualización.
* Tasa de Errores: La tasa de errores durante el proceso de actualización de caché y datos debe ser inferior al 1%.

### Criterios de Fallo
* Latencia de Propagación: Si el tiempo de propagación excede los 200 milisegundos, lo que indica que el mecanismo de invalidación de caché no es eficiente.
* Consistencia de Datos: Si los usuarios siguen viendo datos desactualizados (del caché antiguo) más allá de los 200 ms.
* Tasa de Errores: Si la tasa de errores en el proceso de actualización es superior al 1%.
