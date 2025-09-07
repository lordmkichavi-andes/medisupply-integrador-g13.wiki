## Arquitectura de Visitas Móviles (Rutas, Fotos, Sugerencias)

### Descripción

Esta vista representa los principales componentes del sistema móvil utilizado por vendedores para gestionar productos, rutas, visitas y evidencias multimedia. Los componentes están organizados por dominio funcional y conectados mediante servicios REST, colas Pub/Sub y persistencia distribuida. El diagrama refleja cómo la aplicación móvil interactúa con servicios especializados para autenticación, gestión de catálogo, multimedia y procesamiento de pedidos y rutas.

---
| Diagrama |
|----------|
|<img width="861" height="1037" alt="componentes-V2 de Visitas Móviles drawio" src="https://github.com/user-attachments/assets/e0a84e09-a554-4857-b2da-ad6120927acc" />|

---

### Componentes y Servicios

| Componente / Servicio              | Tipo         | Responsabilidad principal                                                                 |
|-----------------------------------|--------------|--------------------------------------------------------------------------------------------|
| Aplicación móvil vendedores       | Componente   | Interfaz para consultar productos, registrar evidencias, visualizar rutas y registrar visitas. |
| API Gateway                       | Componente   | Orquestador que enruta solicitudes REST hacia los servicios backend.                      |
| Servicio Rutas                    | Servicio     | Generación, consulta y visualización de rutas diarias.                                    |
| Servicio Pedidos                  | Servicio     | Registro de archivos multimedia.                                              |
| Servicio Catálogo                 | Servicio     | Listado, consulta y sugerencia de productos.                                              
| Servicio Usuarios                 | Servicio     | Validación de roles y consulta de clientes.                                               |
| ColaRutas                         | Componente   | Publicación de rutas para procesamiento asincrónico.                                      |
| ColaPedidos                       | Componente   | Publicación de pedidos para procesamiento asincrónico.                                    |
| ColaMultimedia                    | Componente   | Publicación de archivos multimedia para procesamiento asincrónico.                        |
| WorkerRutas                       | Servicio     | Procesamiento y optimización de rutas.                                                    |
| WorkerPedidos                     | Servicio     | Procesamiento de archivos multimedia.                                                                       |
| RutasDB                           | Componente   | Persistencia de rutas procesadas.                                                         |
| PedidosDB                         | Componente   | Persistencia de archivos multimedia.                                                      |                                                 |
| Redis                             | Componente   | Caché síncrono para catálogo de productos.                                                |
| CatalogoDB                        | Componente   | Persistencia de productos del catálogo.                                                   |
| UsuariosDB                        | Componente   | Persistencia de roles y datos de clientes.                                                |

---

### Tácticas y Patrones Arquitectónicos

- **Tácticas aplicadas:**
  - *Escalabilidad horizontal*: Uso de colas y workers para desacoplar procesamiento intensivo.
  - *Reducción de latencia*: Uso de Redis como caché síncrono para productos.
  - *Disponibilidad distribuida*: Servicios replicados y asincronía en multimedia y pedidos.
  - *Interoperabilidad*: Conectores REST estandarizados entre frontend y backend.

- **Patrones utilizados:**
  - *Pub/Sub*: Comunicación asincrónica entre servicios y colas.
  - *Backend for Frontend (BFF)*: API Gateway como mediador entre app móvil y servicios.
  - *Cache Aside*: Servicio Catálogo con Redis para mejorar tiempos de respuesta.
  - *Worker Pattern*: Procesamiento desacoplado en rutas, pedidos y multimedia.

---

### Diagramas de Secuencia

| Diagrama | Descripción |
|----------|-------------|
| [Registro de visita](vendorapp_sequence_register_visit.md) | Flujo funcional para registrar una visita desde la aplicación móvil, incluyendo validación de usuario y persistencia en base de datos. |
| [Creación de pedido](orders_sequence_create_and_queue.md) | Proceso de creación de pedido, publicación en cola y procesamiento asincrónico. |
| [Consulta de catálogo](catalog_sequence_cache_sync.md) | Consulta y actualización del catálogo de productos utilizando caché Redis y base de datos. |
| [Subida de evidencia multimedia](multimedia_sequence_register.md) | Flujo de subida de archivos multimedia, publicación en cola y procesamiento por el worker correspondiente. |

---

### Trazabilidad

Esta vista está alineada con los atributos de calidad definidos en los ASRs del sistema: interoperabilidad, disponibilidad, escalabilidad y latencia. Los componentes están diseñados para ser modulares, auditables y extensibles, con flujos funcionales documentados en sus respectivos diagramas de secuencia.
