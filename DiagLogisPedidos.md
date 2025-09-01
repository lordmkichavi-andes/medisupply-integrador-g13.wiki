# 2) Documentación de Diagrama
| Campo           | Descripción |
|----------------|-------------|
| **Proyecto**    | MeddySupply |
| **ID**          | MS-LP-01 |
| **Elaboración** | 2025-08-30 |
| **Versión**     | 1.0 |
| **Vista**       | Funcional (Logística y Pedidos) |
| **Modelo**      | Microservicios + API Gateway + EDA (Broker) |

---
| Diagrama |
|----------|
| <img width="1482" height="1672" alt="diagramas-javier-MeddySupplyLogPed drawio" src="https://github.com/user-attachments/assets/e4af2256-b183-45b9-9af4-c189996fa94a" />  |
---
## **Nota**: Diagrama en proceso de definición de interfaces entre componentes.
---
## Documentación de Tácticas Aplicadas en el Diagrama
| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad                        | **API Gateway** protege *OrdenService*, *InventarioService*, *RutasService* y *DevolucionesService*; control por rol y validaciones de dominio. |
| Integración                      | **Publicación/Suscripción** para ciclo de vida de pedido (creado, confirmado, enviado, devuelto); **HTTP** para consultas puntuales. |
| Confidencialidad                 | **BD por servicio** (OrdersDB, InventarioDB, RutasDB); exposición mínima de datos sensibles a través de APIs del dueño; transporte cifrado. |
| Disponibilidad                   | **Persistencia de mensajes**, **reintentos** y **DLQ** para aislar fallos; servicios siguen operando aunque un consumidor esté caído. |
| Escalabilidad                    | **Consumidores paralelos** por evento (PedidoCreado, RutaAsignada); escalado fino por dominio sin afectar a otros. |
| Latencia                         | **Consultas directas al servicio dueño** (estado de pedido, stock, tracking); procesos largos se realizan asíncronamente. |
---

## Patrones de Diseño Aplicados
| **Patrón de Diseño**                      | **Aplicación en el Sistema**                                                               | **Relación con ASRs** |
|-------------------------------------------|--------------------------------------------------------------------------------------------|------------------------|
| Microservicios                            | *OrdenService*, *InventarioService*, *RutasService*, *DevolucionesService*.               | Escalabilidad, disponibilidad. |
| API Gateway                               | Puerta de entrada para UI web y sistemas externos.                                         | Seguridad, integración. |
| Repository Pattern                         | Acceso a OrdersDB/InventarioDB/RutasDB encapsulado en repositorios del servicio.          | Confidencialidad, mantenibilidad. |
| Event-Driven Architecture                  | Eventos de ciclo de pedido difundidos y consumidos por servicios interesados.              | Disponibilidad, integración. |
| Health Check Pattern                       | Heartbeats/sondeos para disponibilidad de servicios y workers.                             | Disponibilidad, resiliencia. |
| Cache Aside                                | *(Agregado)* Vistas de lectura rápida (p. ej., últimos estados de tracking).               | Latencia. |
| RBAC                                       | Roles de operador/logística con permisos diferenciados.                                    | Seguridad, confidencialidad. |
| **Message Broker** *(agregado)*            | Bus de eventos para Pedidos/Inventario/Rutas/Devoluciones.                                 | Integración, escalabilidad. |
| **Dead Letter Queue (DLQ)** *(agregado)*   | Cola de descarte para mensajes no procesables; permite recuperación sin bloqueo.           | Disponibilidad, resiliencia. |


---

## Razonamiento sobre decisiones arquitectónicas
2) Logística & Pedidos (Web)

Este dominio se centra en consistencia operativa del ciclo de pedido (crear, reservar stock, preparar, despachar, entregar, devolver) y en resiliencia ante picos. La segmentación en **microservicios** (Orden, Inventario, Rutas, Devoluciones) con BDs propias implementa límites claros de responsabilidad y permite escalar selectivamente el eslabón con mayor presión (p. ej., OrdenService en campañas). El **API Gateway** protege operaciones sensibles (creación/cambio de estado de pedido, afectación de stock), aplicando RBAC y controles uniformes de entrada.

La **integración** se resuelve con reintentos, DLQ para aislar errores no recuperables y idempotencia (claves idempotentes en creación/actualización) para evitar duplicados al reintentar.

Para **latencia** de lectura, se emplean consultas directas al dueño del dato (estado de pedido, stock, tracking), y, donde conviene, vistas de lectura o cachés de corto TTL (últimos hitos de tracking). La observabilidad se logra con health checks, métricas por cola/tópico y trazas por correlation-id a nivel de pedido, lo que acelera diagnóstico y disminuye MTTR. En suma, el diseño balancea **disponibilidad** (EDA, DLQ, reintentos) y **seguridad/confidencialidad** (gateway + propiedad de datos), manteniendo tiempos de respuesta competitivos en operaciones críticas.

