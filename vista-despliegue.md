# Vista de Despliegue - MediSupply

## Documentación de Diagrama

| Campo | Descripción |
|-------|-------------|
| Proyecto |  |
| ID |  |
| Elaboración |  |
| Versión |  |
| Vista |  |
| Modelo |  |
| Diagrama |  |

## Documentación de Tácticas Aplicadas en el Diagrama

| Táctica (atributo de calidad) | Descripción de aplicación en el diagrama |
|-------------------------------|-------------------------------------------|
| Seguridad | Todo ingreso pasa por el API Gateway, que delega en un Autenticador/Autorizador la verificación de credenciales y la aplicación de RBAC con tokens JWT. Solo las peticiones válidas llegan a los servicios de dominio (Pedidos, Ofertas, Catálogo, Rutas, Reportes), todos alojados en subred privada. La BD también está en red privada y solo acepta tráfico interno. Todo acceso externo usa HTTPS/TLS y se registran eventos de acceso para trazabilidad básica. |
| Integración | 🔗 Integración — Tácticas en el despliegue. La interacción síncrona se resuelve con APIs REST (JSON/HTTPS) detrás del Gateway; los contratos se documentan y validan en entrada/salida. Para trabajo no interactivo o de coordinación entre dominios, los servicios publican y consumen eventos a través de un Broker de Mensajes. Las importaciones masivas de catálogo usan Archivos (almacenamiento de objetos) como canal de entrada y luego son procesadas por el servicio de Catálogo.  |
| Confidencialidad | Se fuerza cifrado en tránsito (HTTPS/TLS) para toda comunicación externa y cifrado en reposo para datos de BD y Archivos. El acceso a datos se limita mediante mínimo privilegio: únicamente los servicios internos pueden alcanzar la BD y los buckets, conforme a políticas de red y de acceso.|
| Disponibilidad | ⚙️ Disponibilidad — Tácticas en el despliegue. Se incorporan health checks y monitorización básica en el Gateway y los servicios de dominio para detectar indisponibilidades de forma temprana. La continuidad y los respaldos/recuperación se apoyan en las capacidades nativas del motor de base de datos seleccionado, configurables por operación, sin imponer objetivos de RTO/RPO desde la aplicación. |
| Escalabilidad | 📈 Escalabilidad — Tácticas en el despliegue. Los servicios están diseñados sin estado y pueden replicarse horizontalmente detrás del Gateway. Cuando existe trabajo diferible, se paraleliza mediante múltiples consumidores sobre el Broker de Mensajes. Una Cache en memoria atiende lecturas frecuentes (catálogo, estados), reduciendo presión sobre la BD. |
| Latencia | ⚡ Latencia — Tácticas en el despliegue. El camino de solicitud es corto: Gateway → Autorizador → servicio → Cache y, solo si es necesario, → BD. La Cache en memoria (con TTL acorde a cada consulta) atiende peticiones repetitivas con tiempos muy bajos. Las consultas a BD se optimizan (índices y proyecciones selectivas). Las operaciones pesadas —como importaciones, reportes o el cálculo completo de rutas— se mueven a mensajería o a lotes sobre Archivos, fuera de la ruta interactiva.|

## Patrones de Diseño Aplicados

| Patrón de Diseño | Aplicación en el Sistema | Relación con ASRs |
|------------------|---------------------------|-------------------|
| API Gateway + RBAC + JWT | Cuando una persona entra por web o móvil, el Gateway recibe sus credenciales y el Autorizador valida/emite el token. Según su rol (comercial, cliente institucional, supervisor, administrador) se habilitan funciones como ver catálogo, crear pedidos, registrar proveedores o generar reportes. El acceso queda unificado y trazable. | Acceso seguro por rol; integridad de operación; trazabilidad mínima. |
| Arquitectura Dirigida por Eventos (Broker de Mensajes) | Al crear un pedido, se publica un evento para logística y seguimiento; al importar catálogo por archivo, se dispara el procesamiento sin bloquear la interfaz; los reportes pueden calcularse en segundo plano. También se notifican cambios de estado del pedido para consulta en tiempo real por parte del cliente. | Bajo acoplamiento; interoperabilidad simple; cargas masivas sin bloquear. |
| Servicios sin estado (scale-out) | Los servicios de dominio se replican horizontalmente para absorber picos de demanda (por ejemplo, campañas sanitarias que elevan las transacciones por minuto). | Capacidad de crecer en concurrencia; continuidad en picos; costo controlado. |
| Cache-aside | Las consultas frecuentes del catálogo y la disponibilidad se sirven desde cache para mantener respuestas <2s en operaciones críticas. | Latencia baja y estable; experiencia fluida. |
| Confidencialidad en tránsito y en reposo + mínimo privilegio | La info de clientes y proveedores, así como evidencias (p. ej., fotos de visitas), viaja por HTTPS y se guarda cifrada; solo los servicios internos acceden a BD y archivos. | Protección de datos sensibles; confidencialidad de pedidos/clientes/proveedores. |
| Replicación de datos con failover + health checks | La plataforma se supervisa con verificaciones de salud y la base de datos mantiene réplicas para continuidad. Esto soporta la operación 7x24x365 requerida y reduce tiempos de recuperación. | Operación continua con detección temprana de fallos; recuperación operativa. |
| Ingesta por Archivos (almacenamiento de objetos) | El proveedor puede cargar plantillas para publicar productos a gran escala sin congestionar la UI, y el equipo administrador puede registrar usuarios desde CSV para habilitar accesos rápidamente. | Cargas masivas sin bloquear; trazabilidad mínima. |

## Razonamiento sobre decisiones arquitectónicas

<!-- Escribe aquí el análisis que justifica las decisiones tomadas en el diseño arquitectónico. Puedes incluir aspectos como modularidad, separación de responsabilidades, resiliencia, escalabilidad, cumplimiento de atributos de calidad, y alineación con los objetivos del proyecto. -->