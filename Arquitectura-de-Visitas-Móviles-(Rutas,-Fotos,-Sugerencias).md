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
  - *Escalabilidad*: Uso de colas y workers para desacoplar procesamiento intensivo.
  - *Reducción de latencia*: Uso de Redis como caché síncrono para productos.
  - *Disponibilidad*: Servicios replicados y asincronía en multimedia y pedidos.

- **Patrones utilizados:**
  - *Pub/Sub*: Comunicación asincrónica entre servicios y colas.
  - *Cache Aside*: Servicio Catálogo con Redis para mejorar tiempos de respuesta.
  - *Worker Pattern*: Procesamiento desacoplado en rutas, pedidos y multimedia.

---

### Diagramas de Secuencia

| Diagrama | Descripción |
|----------|-------------|
| [Registro de visita](Registro-de-Visita) | Flujo funcional para registrar una visita desde la aplicación móvil, incluyendo validación de usuario y persistencia en base de datos. |
| [Consulta de ruta](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/Diagrama-de-Secuencia:-Consulta-de-Ruta) | Este diagrama describe el flujo funcional que se activa cuando un vendedor consulta las reglas de ruta desde la aplicación móvil.|
| [Evidencia multimedia](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/Subida-de-Evidencia-Multimedia) | Este diagrama describe el flujo funcional para subir archivos multimedia desde una aplicación móvil|
| [Sugerencia de Producto](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/Sugerencia-de-Producto) | Este diagrama describe el flujo funcional que se activa cuando un usuario solicita sugerencias de productos desde una aplicación móvil.|


---

### Trazabilidad

Esta vista está alineada con los atributos de calidad definidos en los ASRs del sistema: interoperabilidad, disponibilidad, escalabilidad y latencia. Los componentes están diseñados para ser modulares, auditables y extensibles, con flujos funcionales documentados en sus respectivos diagramas de secuencia.
