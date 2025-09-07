# 1.4 Patrones de diseño y relación con ASRs

## ASR Confidencialidad

![ASR Confidencialidad](diagramas-javier-ASR%20Confidencialidad.jpg)

| Táctica | Patrón de Diseño Detallado | Razonamiento |
|---------|----------------------------|--------------|
|         |                            |              |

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

| Táctica      | Patrón de diseño              | Razonamiento (alineado con ASR e historia) |
|--------------|-------------------------------|---------------------------------------------|
| **Orquestar** | **Publicación–Suscripción (Pub/Sub)** | El **API Gateway** recibe la solicitud del supervisor y la dirige al servicio **Rutas**. Este servicio **orquesta** el flujo: consulta la API de Google Maps para calcular rutas óptimas y simultáneamente publica eventos de localización de camiones en el sistema de **Mensajería**. Gracias al patrón Pub/Sub, el cliente movil se **suscriben** y reciben actualizaciones en tiempo real sin depender de llamadas síncronas ni *polling*. Esto permite que el mapa se actualice con la ubicación de cada camión en **menos de 500 ms**, cumpliendo el ASR. |
| **Adaptar Interfaz** | **Adapter (Anti-Corruption Layer)** | El servicio **Rutas** actúa como adaptador entre la **Google Maps API** (proveedor externo) y el **dominio interno**. Normaliza datos de rutas, coordenadas y estados de los camiones en un formato estándar (`PosicionCamion`) antes de publicarlos en el bus de mensajería. Esto asegura que la aplicación cliente trabaje siempre con una interfaz estable, independientemente de cambios en Google Maps u otros sistemas de geolocalización. Así se garantiza confiabilidad, se reduce acoplamiento y se mantiene la actualización rápida del mapa conforme al ASR. |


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
