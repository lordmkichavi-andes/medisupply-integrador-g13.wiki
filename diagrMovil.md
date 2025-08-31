# 3) Documentación de Diagrama
| Campo           | Descripción |
|----------------|-------------|
| **Proyecto**    | MeddySupply |
| **ID**          | MS-MOV-01 |
| **Elaboración** | 2025-08-30 |
| **Versión**     | 1.0 |
| **Vista**       | Funcional (Clientes Móvil – BFF) |
| **Modelo**      | BFF + API Gateway + Microservicios + EDA (Broker) |

---
| Diagrama |
|----------|
| <img width="1328" height="2152" alt="diagramas-javier-MeddySupplyMovil drawio" src="https://github.com/user-attachments/assets/e504a80a-efa9-462d-9795-b458c65fcb34" />  |
---

## Documentación de Tácticas Aplicadas en el Diagrama
| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad                        | **Auth en BFF** (gestiona identidad/sesión del cliente) + **API Gateway** como segunda barrera antes del dominio. |
| Integración                      | **BFF agrega/compone** respuestas desde varios servicios; backend mezcla **HTTP** y **eventos** para procesos. |
| Confidencialidad                 | **Fachada específica**: el BFF expone solo lo requerido por la app; datos siempre provienen del servicio dueño. |
| Disponibilidad                   | **Desacoplamiento** vía eventos; el BFF puede **degradar** respuestas si algún servicio está lento/caído. |
| Escalabilidad                    | **Escala independiente del BFF** para picos móviles y **escalado por dominio** en backend según demanda. |
| Latencia                         | **Menos round-trips** (una llamada móvil ↔ varias internas del BFF) y **caché de lectura corta** para catálogo. |
---

## Patrones de Diseño Aplicados
| **Patrón de Diseño**                      | **Aplicación en el Sistema**                                                      | **Relación con ASRs** |
|-------------------------------------------|-----------------------------------------------------------------------------------|------------------------|
| Microservicios                            | *CustomerService*, *OrderService*, *InventoryService*, *TrackingService*.         | Escalabilidad, disponibilidad. |
| API Gateway                               | Entrada al backend tras el BFF.                                                   | Seguridad, integración. |
| Repository Pattern                         | Acceso a *CustomersDB*/*OrdersDB* encapsulado en cada servicio.                   | Confidencialidad, mantenibilidad. |
| Event-Driven Architecture                  | El BFF y servicios reaccionan a eventos para tareas no interactivas.              | Disponibilidad, integración. |
| Health Check Pattern                       | Verificación de estado del BFF y servicios dependientes.                          | Disponibilidad, resiliencia. |
| Cache Aside                                | **Caché en BFF** para catálogo/listas frecuentes y expiración corta.              | Latencia. |
| RBAC                                       | Reglas por rol/tipo de cliente aplicadas en BFF y validadas en Gateway/servicios. | Seguridad, confidencialidad. |
| **Backend for Frontend (BFF)** *(agregado)*| Fachada dedicada a móvil; agrega/comprime respuestas para la app.                 | Latencia, integración, seguridad. |
| **Message Broker** *(agregado)*            | Intermediario para flujos asíncronos disparados desde el BFF.                     | Disponibilidad, escalabilidad. |

---

## Razonamiento sobre decisiones arquitectónicas
El **BFF** reduce llamadas desde el móvil, baja **latencia** y concentra políticas de **seguridad** cerca del usuario. La **defensa en profundidad** (BFF + Gateway) filtra solicitudes antes del dominio. La mezcla **HTTP + eventos** entrega rapidez en lo interactivo y resiliencia en lo diferido. El **escalado independiente** del BFF absorbe picos del canal móvil, mientras los microservicios escalan según su carga específica. **Cache Aside** en el borde mejora tiempos de respuesta para datos de alta lectura y baja volatilidad.

---

**Fin del documento**
