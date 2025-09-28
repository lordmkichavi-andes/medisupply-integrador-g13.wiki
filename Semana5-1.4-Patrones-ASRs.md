# 1.4 Patrones de diseño y relación con ASRs

## Confidencialidad

<img width="926" height="782" alt="image" src="https://github.com/user-attachments/assets/0e1bb3cb-2333-4c99-97da-7fa356559d8b" />

| Táctica                     | Patrón de diseño               | Razonamiento |
|-----------------------------|--------------------------------|---------------------------------------------|
| **Cifrar datos en tránsito** | **Layered Security (Capas)**   | El uso de **HTTPS + TLS** asegura que la comunicación entre clientes móvil, el API Gateway y los microservicios esté cifrada, protegiendo credenciales y datos sensibles contra ataques de intercepción. Forma parte de la estrategia de seguridad por capas en todos los puntos de entrada/salida del sistema. |
| **Cifrar datos en reposo**   | **Repository**                 | La base de datos **MediSupplyDB** aplica cifrado en reposo. El patrón Repository garantiza que todo acceso a datos pase por una capa de abstracción controlada, lo que facilita aplicar políticas uniformes de cifrado y auditoría, reduciendo riesgos de fuga de información en el almacenamiento. |
| **Limitar exposición**       | **Layered Security (Capas)**   | El API Gateway concentra la exposición de servicios, asegurando que los microservicios internos no estén directamente accesibles. Esto minimiza la superficie de ataque y aplica control de accesos de manera centralizada como parte de la defensa en profundidad. |

---

## Disponibilidad

<img width="748" height="742" alt="image" src="https://github.com/user-attachments/assets/6b408cb3-d428-4ab7-824a-4fa0f19039e6" />

| Táctica                 | Patrón de diseño                    | Razonamiento |
|--------------------------|-------------------------------------|---------------------------------------------|
| **Detección de fallas** | **Health Monitoring**               | El **API Gateway** realiza comprobaciones de salud (`/health`) a los servicios de **Pedidos** desplegados en múltiples zonas de disponibilidad (AZ-A y AZ-B). Esto permite detectar fallas rápidamente en una de las instancias y redirigir el tráfico a las que estén activas, reduciendo el impacto en la disponibilidad. |
| **Redundancia**         | **Balanceo de carga (act/act)**     | Los servicios de **Pedidos** están desplegados de manera redundante en dos AZs diferentes y operan en modo activo/activo. Esto asegura que, incluso si una instancia falla, la otra sigue procesando solicitudes sin interrupción del servicio. |
| **Recuperación rápida** | **Multi-AZ con failover**           | La base de datos **MediSupplyDB** se replica entre una primaria (AZ-a) y una secundaria (AZ-b). En caso de falla en la primaria, el sistema realiza un **failover automático** a la réplica, garantizando que el servicio continúe disponible y los datos se mantengan consistentes. |

---

## Escalamiento

<img width="776" height="551" alt="image" src="https://github.com/user-attachments/assets/d26ff670-c472-45ca-943b-affa26791912" />

| Táctica                     | Patrón de diseño      | Razonamiento (alineado con ASR e historia) |
|-----------------------------|-----------------------|---------------------------------------------|
| **Aumentar Recursos**       | **Cliente-Servidor**  | El servicio de **Catálogo** puede escalar para responder a un mayor volumen de peticiones desde el **API Gateway**. La arquitectura cliente-servidor permite separar responsabilidades, asegurando que el cliente solo consume servicios mientras el servidor escala en recursos para mantener tiempos de respuesta adecuados. |
| **Concurrencia**            | **Map-Reduce**        | El procesamiento de datos del **Catálogo** se distribuye mediante workers que consumen mensajes desde la **plataforma de mensajería**. Cada worker procesa en paralelo parte de la carga (reduce), lo que permite manejar múltiples solicitudes concurrentes sin bloquear el servicio principal. |
| **Mantener Múltiples Copias** | **Cliente-Servidor** y **Map-Reduce** | Se despliegan varias instancias del servicio **Catálogo** y de sus workers, lo que asegura que la carga se reparta entre múltiples copias. Esto permite absorber picos de tráfico de manera eficiente. |

---

## Integración

<img width="770" height="727" alt="image" src="https://github.com/user-attachments/assets/b2324e65-e738-4a54-aca1-4c3351165851" />

| Táctica      | Patrón de diseño              | Razonamiento |
|--------------|-------------------------------|---------------------------------------------|
| **Orquestar** | **Publicación–Suscripción (Pub/Sub)** | El **API Gateway** recibe la solicitud del supervisor y la dirige al servicio **Rutas**. Este servicio **orquesta** el flujo: consulta la API de Google Maps para calcular rutas de visitas óptimas y simultáneamente publica eventos de localización de visitas en el sistema de **Mensajería**. Gracias al patrón Pub/Sub, el cliente movil se **suscriben** y reciben actualizaciones en tiempo real. |
| **Adaptar Interfaz** | **Adapter** | El servicio **Rutas** actúa como adaptador entre la **Google Maps API** (proveedor externo) y el **dominio interno**. Normaliza datos de rutas, coordenadas y estados de las visitas en un formato estándar antes de publicarlos en el bus de mensajería. Esto asegura que la aplicación cliente trabaje siempre con una interfaz estable, independientemente de cambios en Google Maps u otros sistemas de geolocalización. |


---

## Latencia

<img width="482" height="399" alt="image" src="https://github.com/user-attachments/assets/542f4849-5240-4009-bdda-988d80fbccad" />

| Táctica                        | Patrón de diseño | Razonamiento (alineado con ASR e historia) |
|--------------------------------|------------------|---------------------------------------------|
| **Reducir sobrecarga**         | **Shared-Data**  | El servicio de **Catálogo** utiliza un **caché** para almacenar los resultados de consultas frecuentes antes de ir a la base de datos **MediSupplyDB**. De esta forma, se evitan accesos repetitivos a la BD y se disminuye la sobrecarga. |
| **Desacoplar tiempo de respuesta** | **Shared-Data** | Al resolver primero las consultas a través de la capa de caché, el tiempo de respuesta al usuario no depende del tiempo de ejecución de la base de datos. Así, se desacopla el rendimiento de la BD. |

---

## Seguridad

<img width="1046" height="729" alt="image" src="https://github.com/user-attachments/assets/a6917b06-7e21-4f7b-ac2e-9562188ba6bf" />

| Táctica              | Patrón de diseño       | Razonamiento |
|----------------------|------------------------|---------------------------------------------|
| **Autenticar**       | **Capas**              | El **API Gateway** valida la identidad de usuarios (web y móviles) aplicando autenticación segura con TLS, tokens. Esto establece la primera línea de defensa dentro de un enfoque por capas. |
| **Autorizar**        | **SOA (Service-Oriented Architecture)** | Cada microservicio aplica reglas de autorización a nivel de dominio (Pedidos, Catálogo, Rutas, etc.). En una arquitectura orientada a servicios, se garantiza que los usuarios solo accedan a recursos y operaciones permitidas. |
| **Auditar**          | **Audit Trail**        | Todas las operaciones críticas (accesos, pedidos, actualizaciones) quedan registradas en el servicio de **Log**. Esto asegura trazabilidad completa para auditorías, cumplimiento normativo y detección de anomalías. |
| **Limitar exposición** | **Capas + SOA**        | Los microservicios internos no son accesibles directamente proporcionando controles de reduciendo la superficie de ataque. |


---

## Referencias
- [ASR-semana-5](ASR-semana-5)
