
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
| ![MeddySupply Proveedores & Productos] |(<img width="1466" height="1672" alt="diagramas-javier-MeddySupplyProvProd drawio" src="https://github.com/user-attachments/assets/a067e03c-4aaf-4446-9b49-ffff68775404" />) |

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
| **Coreografía de eventos (Saga ligera)** *(agregado)* | Servicios reaccionan a eventos sin orquestador central.                                      | Integración, disponibilidad. |

---

## Razonamiento sobre decisiones arquitectónicas
La **propiedad de datos por dominio** evita filtraciones y facilita el control fino de acceso. Con **API Gateway** se unifican políticas de autenticación y autorización, reduciendo superficie de ataque. La combinación **HTTP + eventos** permite operaciones inmediatas y sincronizaciones desacopladas: eleva **disponibilidad** (los productores no esperan a los consumidores), facilita **escalabilidad** (réplicas por servicio/consumidor) y mejora **latencia** al resolver lecturas **locales** y delegar cargas pesadas al **Broker**. Los **health checks** sostienen la resiliencia al detectar fallos temprano.


