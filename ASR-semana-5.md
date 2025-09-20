## SEGURIDAD
### **ASR-SEG-01: Generación de reporte de ventas por vendedor**
| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario supervisor |
| **Estímulo** | Generar un reporte de ventas por vendedor |
| **Artefacto** | Módulo de reportes |
| **Ambiente** | Ejecución del sistema bajo condiciones normales de operación|
| **Respuesta** | El sistema debe denegar a un usuario no autorizado la solicitud de generación de reportes de ventas por vendedor y documentar el intento en logs de auditoría para trazabilidad.|
| **Medida de la Respuesta** | El 100% de los intentos de generación de reporte de ventas por vendedor realizados por usuarios sin rol supervisor deben ser bloqueados y registrados en la bitácora de auditoría, sin excepciones. |

---------
## INTEGRACIÓN

### **ASR-INT-01: Consulta de la ruta de visitas**
| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario Gerente de cuenta |
| **Estímulo** | Visualizar la ruta de visitas diarias disponibles en tiempo real en un mapa |
| **Artefacto** | Módulo de rutas |
| **Ambiente** | Ejecución del sistema bajo condiciones normales de operación|
| **Respuesta** | El sistema genera las ruta de visitas diarias de forma óptima y muestra en un mapa los puntos de visita y la ruta optimizada tiempo real |
| **Medida de la Respuesta** | La actualización del mapa y de la posición de cada visita debe refrescarse en menos de 500 milisegundos.|

---------
## CONFIDENCIALIDAD

### **ASR-CONF-01: consultar en horario laboral los Clientes por vendedor**
| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario vendedor |
| **Estímulo** |  Consultar, durante el horario laboral y desde el módulo de consulta de clientes de la aplicación móvil de MediSupply, la información de los clientes institucionales que tengo asignados.  |
| **Artefacto** | Módulo Reportes |
| **Ambiente** | Ejecución del sistema bajo condiciones normales de operación|
| **Respuesta** | El sistema debe recuperar y mostrar la información autorizada de forma ágil, optimizando las consultas a la base de datos y debe denegar toda consulta no autorizada y prevenir el acceso a datos sensibles. |
| **Medida de la Respuesta** | Garantizando que el 100% de las veces no se permitan accesos no autorizados|

---------
## DISPONIBILIDAD

### **ASR-DISP-01: Creación de Pedido **
| Elemento | Descripción |
|---|---|
| **Fuente** | Cliente institucional |
| **Estímulo** | Caída de un nodo del servicio de Pedidos mientras clientes crean y consultan pedidos |
| **Artefacto** | Módulo de pedidos |
| **Ambiente** | Operación normal con múltiples transacciones|
| **Respuesta** | El sistema redirige solicitudes al nodo activo y mantiene el servicio sin interrupción |
| **Medida de la Respuesta** | El sistema se recuperará en menos de 2 minutos|

---------
## ESCALABILIDAD

### **ASR-ESC-01: Consulta de Productos**
| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario |
| **Estímulo** | Aumento de consultas de productos de 10 a 30 solicitudes por segundo en 10 minutos |
| **Artefacto** | Módulo de productos |
| **Ambiente** | Operación normal|
| **Respuesta** | El sistema atiende todas las solicitudes, mantiene los listados correctos y muestra resultados sin interrupciones |
| **Medida de la Respuesta** |Operación normal|

---------
## LATENCIA
### **ASR-LAT-01: Listar Productos**

| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario con rol Vendedor |
| **Estímulo** | Solicitud de visualización del listado completo de productos |
| **Artefacto** | Módulo de catálogo |
| **Ambiente** | Entorno de producción con 400 usuarios concurrentes |
| **Respuesta** | El sistema debe entregar el catálogo actualizado en tiempo real, reflejando los cambios más recientes|
| **Medida de la Respuesta** | El catálogo se debe visualizar en menos de 2 segundos |

