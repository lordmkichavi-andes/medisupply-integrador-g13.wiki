# Documentación de Diagrama

| Campo | Descripción |
|-------|-------------|
| **Proyecto** | MediSupply |
| **ID** | DC-PED-001 |
| **Elaboración** | Equipo 13 |
| **Versión** | 1.0 |
| **Vista** | Funcional |
| **Modelo** | Diagrama Componente |

---
## ASR Asociado

**ASR relacionado con escalabilidad, confiabilidad y seguimiento en tiempo real de pedidos**

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario con rol de administrador/vendedor |
| **Estímulo** | Creación de pedidos y seguimiento de estados en tiempo real |
| **Artefacto** | Módulo de Pedidos |
| **Ambiente** | Entorno de producción con múltiples usuarios concurrentes |
| **Respuesta** | El sistema debe procesar pedidos de manera confiable y proporcionar seguimiento en tiempo real |
| **Medida de la Respuesta** | Procesamiento confiable de pedidos con notificaciones de estado inmediatas |

---
## Diagramas

### Diagrama de Componentes
El **Diagrama de Componentes** (Imagen 3) organiza el Módulo de Pedidos en capas arquitectónicas que incluyen Presentación (Portal Móvil y Web), Intermediación (API Gateway), Lógica de Negocio (Servicio Pedidos, Máquina de Estado, Publicación de Eventos), Procesamiento Asíncrono (Colas y Workers) y Persistencia/Infraestructura.

<img width="811" height="962" alt="DiagComponentePedidos" src="https://github.com/user-attachments/assets/a657adc6-dd8c-4d48-953a-10651a7b2e68" />

### Diagrama de Secuencia - Creación de Pedidos
El **Diagrama de Secuencia de Creación** (Imagen 2) muestra el flujo sincrónico de creación de pedidos desde la solicitud POST hasta la persistencia en BD y el registro en Outbox, seguido del procesamiento asíncrono de eventos.



### Diagrama de Secuencia - Seguimiento de Pedidos  
El **Diagrama de Secuencia de Seguimiento** (Imagen 1) ilustra el flujo de seguimiento en tiempo real utilizando SSE/WebSocket para mantener conexiones abiertas y enviar actualizaciones de estado inmediatas al usuario.

<img width="1451" height="619" alt="DiagDespliegueCreaPedido" src="https://github.com/user-attachments/assets/d9bf82cb-3520-4d26-955a-ff010f1f05ad" />

<img width="1623" height="559" alt="DiagDespliegueSeguiPedido" src="https://github.com/user-attachments/assets/68acbe56-e878-45ab-9fd8-627097096fa8" />



---
## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| **Escalabilidad** | **Desacoplamiento asíncrono**: La creación de pedidos es sincrónica hasta persistir en MediSupplyDB y Outbox, mientras que la publicación a Pedidos Topic/Cola y el procesamiento por Workers ocurren fuera del camino crítico, aplanando picos de carga. |
| | **Back-pressure y buffering**: Pedidos Queue/Topic actúa como buffer absorbiendo ráfagas de peticiones, mientras que Pedidos Workers escalan horizontalmente para aumentar throughput sin impactar la API sincrónica. |
| **Confiabilidad** | **Patrón Outbox**: El subcomponente Publicación de Eventos escribe en Outbox dentro de la misma transacción que la orden, evitando pérdidas o duplicidades por fallos intermedios mediante un proceso que publica eventos después del commit. |
| | **Máquina de estados**: Valida transiciones de estado del pedido (Creado → Despachado → EnTránsito → Entregado), previniendo estados inválidos y concentrando reglas de negocio. |
| **Disponibilidad** | **Resiliencia**: Implementa reintentos con backoff en Workers, DLQ para mensajes que superan reintentos, y timeouts con circuit breakers hacia servicios externos como Rutas. |
| | **Observabilidad**: Trazas de extremo a extremo y métricas de latencia p50/p95/p99, tiempo de publicación desde outbox, lag de cola y reintentos/DLQ. |
| **Tiempo Real** | **Streaming de seguimiento**: SSE/WebSocket en GET /pedidos/{id}/stream mantiene conexiones abiertas para push de eventos de estado, reduciendo polling y latencia de notificación. |

---
## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| **GoF - State** | Implementado por la Máquina de Estado para gestionar el ciclo de vida del pedido con transiciones válidas entre estados. | Confiabilidad |
| **GoF - Observer/Publisher-Subscriber** | El Servicio/Outbox publica eventos mientras que Workers y Rutas se suscriben al Pedidos Topic/Cola para procesamiento desacoplado. | Escalabilidad |
| **GoF - Command** | La operación createOrder(cmd) encapsula datos de creación como comando coherente con validación consistente. | Confiabilidad |
| **GRASP - Controller** | El Servicio Pedidos orquesta casos de uso y coordina subcomponentes (estado, publicación), proporcionando punto único de entrada y trazabilidad. | Escalabilidad |
| **GRASP - Information Expert** | La Máquina de Estado y Repositorio poseen la información necesaria para decidir transiciones y persistir datos de manera coherente. | Confiabilidad |
| **GRASP - Low Coupling/Indirection** | Outbox y Queue introducen indirección entre transacción y publicación, reduciendo dependencia temporal y aumentando resiliencia. | Disponibilidad |
| **SOLID - SRP** | Cada componente (Servicio, Máquina de Estado, Publicación, Worker) tiene una única responsabilidad claramente definida. | Disponibilidad |
| **SOLID - OCP** | Nuevos estados o eventos se agregan extendiendo tablas/handlers sin modificar el núcleo del sistema. | Escalabilidad |
| **SOLID - DIP** | El Servicio depende de interfaces (repositorio, publicador) en lugar de implementaciones concretas, permitiendo sustituibilidad. | Disponibilidad |

---
## Razonamiento sobre decisiones arquitectónicas

**Procesamiento Híbrido Sincrónico-Asíncrono**: La arquitectura implementa un camino sincrónico mínimo donde POST /pedidos persiste la orden e ítems y registra eventos en Outbox dentro de una transacción atómica. La respuesta 201 se envía rápidamente al usuario, mientras que la publicación a la cola ocurre posteriormente, garantizando consistencia sin bloquear la experiencia del usuario.

**Gestión Explícita del Ciclo de Vida**: La Máquina de Estado centraliza las reglas de negocio sobre cómo evoluciona un pedido, asegurando que solo se apliquen transiciones válidas. Esto simplifica la auditoría y el mantenimiento del sistema, concentrando la lógica crítica en un componente especializado.

**Arquitectura Orientada a Eventos**: El uso del patrón Outbox combinado con colas de mensajería permite que Pedidos Workers procesen eventos (PedidoCreado, PedidoEstadoCambiado) y ejecuten tareas costosas fuera del request sincrónico. Esta separación permite agregar nuevos consumidores sin modificar el Servicio principal.

**Comunicación en Tiempo Real**: El seguimiento utiliza SSE/WebSocket para "empujar" cambios de estado al cliente, eliminando la necesidad de polling constante. Esto reduce significativamente el tráfico de red y mejora la latencia de notificación para una experiencia de usuario más fluida.

**Escalabilidad Horizontal y Resiliencia**: El buffer de Pedidos Queue absorbe ráfagas de peticiones mientras que los Workers pueden escalar horizontalmente según la demanda. La implementación de reintentos, DLQ y circuit breakers aísla fallos de consumidores sin afectar la entrada de nuevos pedidos, manteniendo la robustez operativa.

**Observabilidad Integral**: El sistema implementa trazas distribuidas y métricas por cada componente (Gateway, Servicio, BD, Outbox, Cola, Worker), permitiendo detectar cuellos de botella proactivamente. Si el lag de cola crece o el publish desde Outbox se retrasa, se pueden ajustar dinámicamente el número de workers o las políticas de reintentos.