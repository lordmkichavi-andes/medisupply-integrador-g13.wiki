
# 1) Documentación de Diagrama
| Campo           | Descripción |
|----------------|-------------|
| **Proyecto**    | MeddySupply |
| **ID**          | MS-PP-01 |
| **Elaboración** | 2025-08-30 |
| **Versión**     | 1.0 |
| **Vista**       | Funcional (Gestión de Proveedores y Productos) |
| **Modelo**      | Microservicios + API Gateway + EDA (Broker) |

---
| Diagrama |
|----------|
| <img width="1466" height="1672" alt="diagramas-javier-MeddySupplyProvProd drawio" src="https://github.com/user-attachments/assets/a067e03c-4aaf-4446-9b49-ffff68775404" /> |


---

## Documentación de Tácticas Aplicadas en el Diagrama
| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad                        | **API Gateway** como punto único de entrada para autenticar y autorizar solicitudes hacia *ProveedoresService* y *CatálogoService*. Separación por servicio limita la exposición. |
| Integración                      | **HTTP** para comandos/consultas simples vía Gateway y **eventos** en el **Message Broker** para alta/actualización de proveedor o producto. |
| Confidencialidad                 | **Propiedad de datos por dominio** (ProveedoresDB, CatálogoDB). Acceso solo mediante APIs del servicio dueño; transporte cifrado (HTTPS/TLS). |
| Disponibilidad                   | **Desacoplamiento** productor–consumidor vía Broker; los mensajes persisten ante caídas y se procesan al restaurar el servicio. |
| Escalabilidad                    | **Escalado independiente** de *ProveedoresService/CatálogoService* y **consumidores paralelos** del tópico de sincronización de catálogo. |
| Latencia                         | **Consultas locales** a la BD del servicio dueño; para cargas pesadas (carga masiva) se delega por eventos evitando bloqueos. |
---

## Patrones de Diseño Aplicados
| **Patrón de Diseño**                      | **Aplicación en el Sistema**                                                                 | **Relación con ASRs** |
|-------------------------------------------|----------------------------------------------------------------------------------------------|------------------------|
| Microservicios                            | *ProveedoresService*, *CatálogoService* con BDs propias.                                     | Escalabilidad, disponibilidad, confidencialidad. |
| API Gateway                               | Entrada unificada para las APIs web y de terceros.                                           | Seguridad, integración, latencia (rutas cortas). |
| Repository Pattern                         | Cada servicio accede a su **BD propia** mediante repositorios internos.                      | Confidencialidad, mantenibilidad. |
| Event-Driven Architecture                  | Publicación de **Producto/Proveedor Actualizado** y consumo por otros dominios.              | Disponibilidad, escalabilidad, integración. |
| Health Check Pattern                       | Sondeos/heartbeat para detectar fallos de servicios.                                         | Disponibilidad, resiliencia. |
| Cache Aside                                | *(Agregado)* Caché de lectura de catálogo en servicio/edge para respuestas rápidas.          | Latencia. |
| Role-Based Access Control (RBAC)           | Roles diferenciados (gestor/proveedor) aplicados en Gateway y servicios.                     | Seguridad, confidencialidad. |
| **Message Broker** *(agregado)*            | Intermediario de eventos entre dominios (p. ej., catálogo ↔ inventario).                     | Integración, disponibilidad, escalabilidad. |


---

## Razonamiento sobre decisiones arquitectónicas

El diseño de este dominio prioriza integridad de catálogo, aislamiento por responsabilidad y bajo acoplamiento entre componentes. La separación por microservicios (ProveedoresService, CatálogoService) con propiedad de datos por dominio (cada uno con su BD) evita el **acceso directo** a datos ajenos y limita la superficie de exposición. Esto se alinea con **confidencialidad** (datos sensibles de proveedores, costos) y con mantenibilidad al encapsular reglas de negocio por contexto.

La elección de **API Gateway** como punto único de entrada centraliza la autenticación y autorización (RBAC) y normaliza políticas transversales (validaciones, rate-limit básico, trazabilidad). En términos de **seguridad**, esta táctica reduce la superficie de ataque y simplifica el cumplimiento de lineamientos (p. ej., obligatoriedad de token/rol por operación). También contribuye a **latencia** al ofrecer rutas cortas y uniformes hacia los servicios.

Para integración y resiliencia, se combinan HTTP para comandos/consultas inmediatas con arquitectura dirigida por eventos (EDA) para la difusión de cambios de proveedores y productos. Así, altas/actualizaciones publican eventos que otros dominios pueden suscribir sin dependencias directas: esto mejora la disponibilidad (si un consumidor está caído, procesa luego) y la escalabilidad (se agregan consumidores paralelos solo en el flujo que crece). La presencia de DLQ y reintentos evita bloqueos por mensajes defectuosos, mientras una Saga ligera/coreografía mantiene consistencia eventual sin orquestador central.

En **rendimiento**, se favorece Cache Aside (lecturas frecuentes del catálogo) y consultas locales a la BD del servicio dueño. Esta combinación recorta saltos de red, reduce la latencia percibida y evita “cascadas” de llamadas. El Repository pattern dentro de cada servicio preserva la cohesión, facilita testeo y cambios de tecnología de persistencia. Finalmente, health checks/heartbeats y métricas de consumo de colas sostienen observabilidad y operabilidad, detectando pronto degradaciones y habilitando decisiones de escalado por demanda.

