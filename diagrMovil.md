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
## **Nota**: Diagrama en proceso de definición de interfaces entre componentes.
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
El canal **móvil** exige baja **latencia**, contratos estables y experiencia consistente aun con redes variables. Por eso se introduce un **Backend for Frontend (BFF)** específico que agrega y compone respuestas de múltiples servicios (Customer, Order, Inventory, Tracking) en un solo payload, reduciendo el “chatty client” y el número de viajes desde el dispositivo. Esta decisión eleva la **usabilidad** y disminuye la **latencia** percibida, además de permitir versionado y evolución de endpoints móviles sin forzar cambios en todo el backend.

En **seguridad**, el **AuthService** dentro del BFF gestiona autenticación, renovación de tokens y políticas por rol/tipo de cliente; el **API Gateway** actúa como segunda línea de defensa antes de los microservicios, materializando defensa en profundidad. El **BFF** aplica minimización de datos (entrega solo lo necesario a la app), reforzando **confidencialidad**; y al centralizar validaciones y normalización de peticiones, reduce vectores de ataque y errores de integración en el cliente.

Para **integración y disponibilidad**, el **BFF** usa HTTP hacia el gateway para lecturas/comandos de interacción inmediata y delega tareas costosas o no interactivas por eventos al **Message Broker**, desacoplando el ciclo de vida de la app del procesamiento backend. En degradaciones, el **BFF** puede responder parcialmente (p. ej., catálogo en caché con TTL corto, estado último conocido) y reintentar sin bloquear la UX. La presencia de health checks en BFF y dependencias, más umbrales de rate-limit y back-pressure hacia el móvil, protege al sistema y evita saturación bajo picos.

La **escalabilidad** del canal se resuelve independizando el **BFF** del resto: se añaden réplicas del **BFF** cuando crece el tráfico móvil, mientras los microservicios escalan según su carga. **Cache Aside** en el borde (p. ej., listas de catálogo/estados ligeros) recorta tiempos de respuesta y consumo de datos del cliente. Finalmente, prácticas de observabilidad (trazas end-to-end con correlation-id, métricas de latencia por endpoint móvil, logs de errores de integración) aceleran el diagnóstico de incidencias reales de usuarios y respaldan decisiones de tuning (p. ej., agrupar endpoints, ajustar TTLs, subir réplicas de un servicio puntual). El resultado es una experiencia móvil fluida y segura, con mínimos acoplamientos y preparada para crecer sin sacrificar tiempos de respuesta ni confidencialidad.

---

**Fin del documento**
