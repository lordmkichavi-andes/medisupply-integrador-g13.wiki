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
| ![MeddySupply Logística & Pedidos](sandbox:/mnt/data/diagramas-javier-MeddySupplyLogPed.drawio.png) |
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
| **Circuit Breaker** *(agregado)*           | Evita cascadas en llamadas HTTP entre servicios ante fallos persistentes.                  | Disponibilidad, latencia. |

---

## Razonamiento sobre decisiones arquitectónicas
El **gateway** concentra controles de seguridad y simplifica contratos de entrada. Con **EDA**, cada servicio avanza sin depender del tiempo de otro, garantizando **continuidad** en picos y fallos parciales. **DLQ** y **reintentos** previenen bloqueos ante mensajes defectuosos, mientras **health checks** elevan la detección temprana de incidentes. Al **consultar al dueño** para lecturas críticas se reducen saltos y **latencia**; el **escalado por consumidores** incrementa throughput solo donde hace falta (p. ej., *OrdenService* en promociones). **Circuit Breaker** protege al sistema de cadenas de timeouts.


