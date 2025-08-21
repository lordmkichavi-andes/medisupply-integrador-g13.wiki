# 📋 **ESCENARIOS DE CALIDAD DE ARQUITECTURA**

### 📋 **Escenarios de Calidad de Seguridad**

| Identificador | Descripción | 
|---------------|-------------|
| **(SEG-01-ESC01)** | Quiero como representante comercial MediSupply, cuando almaceno los datos de un pedido, dado que el sistema opera normalmente, quiero que sólo las personas autorizadas puedan ver su contenido, para respetar su privacidad. Esto debe suceder 100% de las veces. |
| **(SEG-01-ESC02)** | Quiero como usuario de logistica de MediSupply, cuando modifico los datos de un producto, dado que el sistema opera normalmente, quiero que sólo yo pueda modificar el lote de vencimiento del producto, para para reducir pérdidas por caducidad. Esto debe suceder el 100% de las veces. |

### 📋 **Escenarios de Calidad de Escalabilidad**
| Identificador | Descripción | 
|---------------|-------------|
| **(ESC-01-ESC01)** | **Como** vendedor de MediSupply, **Cuando** consulto el stock multi-bodega mientras múltiples vendedores realizan consultas similares, **Dado que** el sistema opera con alta concurrencia de hasta 400 usuarios, **Quiero** que el sistema responda todas las consultas sin degradación del servicio, **Para** prometer disponibilidad real al cliente, **Esto debe cumplirse** procesando 400 consultas concurrentes con respuesta ≤ 2 segundos cada una. |
| **(ESC-01-ESC02)** | **Como** auxiliar logístico de MediSupply, **Cuando** localizo productos en bodega mientras otros auxiliares realizan consultas similares, **Dado que** el sistema opera con múltiples usuarios concurrentes, **Quiero** que el sistema devuelva la ubicación exacta sin afectar otras operaciones, **Para** preparar pedidos a tiempo, **Esto debe cumplirse** soportando 400 consultas concurrentes con respuesta ≤ 1 segundo cada una. |

### 📋 **Escenarios de Calidad de Disponibilidad**
| Identificador | Descripción | 
|---------------|-------------|
| **(DISP-01-ESC01)** | **Como** usuario de MediSupply (ej. gerente de cuenta, cliente institucional), **Cuando** intento acceder a cualquier módulo del sistema (ya sea el aplicativo web, la aplicación móvil, o al interactuar con la API) en cualquier momento del día o de la noche, cualquier día del año (7x24x365), **Dado que**  el sistema opera bajo condiciones normales, **Quiero** que la solución completa esté siempre accesible y operativa, garantizando una disponibilidad mensual igual o superior al 99.95%, **Para** asegurar la continuidad ininterrumpida de todas las operaciones críticas de la cadena de suministro médico, independientemente de la hora o la fecha, lo cual es fundamental para evitar consecuencias clínicas graves, Esto debe suceder el 100% de las veces. |
| **(DISP-01-ESC02)** | **Como** responsable de operaciones de MediSupply, **Cuando** uno de los servicios críticos de la plataforma (ej. el módulo de creación de pedidos o la base de datos de inventarios) en una de las dos zonas de disponibilidad en un país experimenta un fallo localizado o una interrupción, **Quiero** el sistema demuestre tolerancia a fallos y resiliencia a caídas parciales, redirigiendo automáticamente las operaciones a la zona de disponibilidad activa, de manera que los usuarios en esa región no perciban interrupción en el servicio ni degradación del rendimiento, **Para** minimizar el impacto de interrupciones localizadas y mantener la operatividad continua en todas las ubicaciones, asegurando que el suministro médico no se vea afectado, **Esto debe cumplirse**  Esto debe suceder el 100% de las veces.|