# 1.4 Patrones de diseño y relación con ASRs

## ASR Confidencialidad

![ASR Confidencialidad](diagramas-javier-ASR%20Confidencialidad.jpg)

## CONFIDENCIALIDAD – ASR-CONF-01: Protección de datos sensibles

| Táctica                     | Patrón de diseño               | Razonamiento (alineado con ASR e historia) |
|-----------------------------|--------------------------------|---------------------------------------------|
| **Cifrar datos en tránsito** | **Layered Security (Capas)**   | El uso de **HTTPS + TLS** asegura que la comunicación entre clientes móvil, el API Gateway y los microservicios esté cifrada, protegiendo credenciales y datos sensibles contra ataques de intercepción. Forma parte de la estrategia de seguridad por capas en todos los puntos de entrada/salida del sistema. |
| **Cifrar datos en reposo**   | **Repository**                 | La base de datos **MediSupplyDB** aplica cifrado en reposo. El patrón Repository garantiza que todo acceso a datos pase por una capa de abstracción controlada, lo que facilita aplicar políticas uniformes de cifrado y auditoría, reduciendo riesgos de fuga de información en el almacenamiento. |
| **Limitar exposición**       | **Layered Security (Capas)**   | El API Gateway concentra la exposición de servicios, asegurando que los microservicios internos no estén directamente accesibles. Esto minimiza la superficie de ataque y aplica control de accesos de manera centralizada como parte de la defensa en profundidad. |


---

## ASR Disponibilidad

![ASR Disponibilidad](diagramas-javier-ASR%20Disponibilidad.jpg)

| Táctica | Patrón de Diseño Detallado | Razonamiento |
|---------|----------------------------|--------------|
|         |                            |              |

---

## ASR Escalamiento

![ASR Escalamiento](diagramas-javier-ASR%20Escalamiento.jpg)

| Táctica | Patrón de Diseño Detallado | Razonamiento |
|---------|----------------------------|--------------|
|         |                            |              |

---

## ASR Integración

![ASR Integración](diagramas-javier-ASR%20Integracion.jpg)

## INTEGRACIÓN – ASR-INT-01: Consulta de la ruta

| Táctica      | Patrón de diseño              | Razonamiento |
|--------------|-------------------------------|---------------------------------------------|
| **Orquestar** | **Publicación–Suscripción (Pub/Sub)** | El **API Gateway** recibe la solicitud del supervisor y la dirige al servicio **Rutas**. Este servicio **orquesta** el flujo: consulta la API de Google Maps para calcular rutas óptimas y simultáneamente publica eventos de localización de camiones en el sistema de **Mensajería**. Gracias al patrón Pub/Sub, el cliente movil se **suscriben** y reciben actualizaciones en tiempo real. |
| **Adaptar Interfaz** | **Adapter** | El servicio **Rutas** actúa como adaptador entre la **Google Maps API** (proveedor externo) y el **dominio interno**. Normaliza datos de rutas, coordenadas y estados de los camiones en un formato estándar antes de publicarlos en el bus de mensajería. Esto asegura que la aplicación cliente trabaje siempre con una interfaz estable, independientemente de cambios en Google Maps u otros sistemas de geolocalización. |


---

## ASR Latencia

![ASR Latencia](diagramas-javier-ASR%20Latencia.jpg)

| Táctica | Patrón de Diseño Detallado | Razonamiento |
|---------|----------------------------|--------------|
|         |                            |              |

---

## ASR Seguridad

![ASR Seguridad](diagramas-javier-ASR%20Seguridad.jpg)

| Táctica | Patrón de Diseño Detallado | Razonamiento |
|---------|----------------------------|--------------|
|         |                            |              |

---

## Referencias
- [ASR-semana-5](ASR-semana-5)
