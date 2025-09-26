# Vista de Despliegue - MediSupply

## Documentación de Diagrama

| Campo | Descripción |
|-------|-------------|
| Proyecto | MediSupply |
| ID | VD-001 |
| Elaboración | Equipo 13 |
| Versión | 1.0 |
| Vista | Despliegue |
| Diagrama | Despliegue |

<img width="945" height="620" alt="image" src="https://github.com/user-attachments/assets/ad7e807d-2045-42b5-b8c5-00367f60ff55" />


## Documentación de Tácticas Aplicadas en el Diagrama

| Táctica (atributo de calidad) | Descripción de aplicación en el diagrama |
|-------------------------------|-------------------------------------------|
| Seguridad | Todo ingreso pasa por el API Gateway, que delega en un Autenticador/Autorizador la verificación de credenciales y la aplicación de RBAC con tokens JWT. Solo las peticiones válidas llegan a los servicios de dominio (Pedidos, Ofertas, Catálogo, Rutas, Reportes), todos alojados en subred privada. La BD también está en red privada y solo acepta tráfico interno. Todo acceso externo usa HTTPS/TLS y se registran eventos de acceso para trazabilidad básica. |
| Integración | La interacción síncrona se resuelve con APIs REST (JSON/HTTPS) detrás del Gateway; los contratos se documentan y validan en entrada/salida. Para trabajo no interactivo o de coordinación entre dominios, los servicios publican y consumen eventos a través de un Broker de Mensajes. Las importaciones masivas de catálogo usan Archivos (almacenamiento de objetos) como canal de entrada y luego son procesadas por el servicio de Catálogo.  |
| Confidencialidad | Se fuerza cifrado en tránsito (HTTPS/TLS) para toda comunicación externa y cifrado en reposo para datos de BD y Archivos. El acceso a datos se limita mediante mínimo privilegio: únicamente los servicios internos pueden alcanzar la BD y los buckets, conforme a políticas de red y de acceso.|
| Disponibilidad | Se incorporan health checks y monitorización básica en el Gateway y los servicios de dominio para detectar indisponibilidades de forma temprana. La continuidad y los respaldos/recuperación se apoyan en las capacidades nativas del motor de base de datos seleccionado, configurables por operación, sin imponer objetivos de RTO/RPO desde la aplicación. |
| Escalabilidad | Los servicios están diseñados sin estado y pueden replicarse horizontalmente detrás del Gateway. Cuando existe trabajo diferible, se paraleliza mediante múltiples consumidores sobre el Broker de Mensajes. Una Cache en memoria atiende lecturas frecuentes (catálogo, estados), reduciendo presión sobre la BD. |
| Latencia | El camino de solicitud es corto: Gateway → Autorizador → servicio → Cache y, solo si es necesario, → BD. La Cache en memoria (con TTL acorde a cada consulta) atiende peticiones repetitivas con tiempos muy bajos. Las consultas a BD se optimizan mediante índices. Las operaciones pesadas como importaciones, reportes o el cálculo completo de rutas se mueven a mensajería o a lotes sobre Archivos, fuera de la ruta interactiva.|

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

Se fundamenta en un estilo de microservicios y una arquitectura dirigida por eventos (EDA) para lograr un sistema modular, desacoplado y resiliente, capaz de cumplir con los planteados a nivel de despliegue para MediSupply. La seguridad y la confidencialidad se centralizan a través de un API Gateway que gestiona el acceso basado en roles (RBAC) con tokens JWT, aislando los servicios de dominio y la base de datos en una subred privada y forzando el cifrado de datos en tránsito (HTTPS/TLS) y en reposo. Para la integración, se combinan APIs REST síncronas para interacciones inmediatas con un broker de mensajería asíncrono que procesa tareas pesadas como reportes o importaciones masivas— fuera de la ruta interactiva del usuario, lo cual reduce el acoplamiento y optimiza la latencia. La escalabilidad se logra con servicios sin estado que pueden replicarse horizontalmente, mientras que una caché en memoria (Cache-aside) acelera las consultas frecuentes, permitiendo al sistema absorber picos de demanda y mantener tiempos de respuesta bajos y estables. Finalmente, la alta disponibilidad se soporta con la monitorización activa a través de health checks y se apoya en las capacidades nativas de replicación y failover de la base de datos, asegurando la continuidad operativa del sistema 24/7.