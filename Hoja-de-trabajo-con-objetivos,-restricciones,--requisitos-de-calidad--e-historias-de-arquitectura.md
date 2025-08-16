## **Hoja de trabajo con objetivos, restricciones,  requisitos de calidad  e historias de arquitectura**

**Plataforma utilizada:** GitHub

**Enlace al proyecto:** [link-al-proyecto]

### Objetivos

1. Incrementar los ingresos anuales en un 10% año a año durante los próximos 4 años.
2. Reducir en un 60% las pérdidas por vencimiento de medicamentos y en un 30% los pedidos rechazados en menos de dos años.

### Restricciones de negocio

1. La presentación de un prototipo funcional deberá realizarse dentro de un plazo máximo de 16 semanas.
2. El equipo de trabajo estará conformado por un máximo de cuatro integrantes, sin posibilidad de ampliación durante las fases de arquitectura y desarrollo.

### Restricciones de tecnología 

1. La solución central debe ser una aplicación Web, que debe proporcionar soporte integral a los procesos de compras, inventarios, ventas y logística.
2. El equipo decide todas las tecnologías pero asume responsabilidad completa.

### Requisitos de calidad

1. **Disponibilidad**: La solución completa (aplicativo web, API, base de datos y aplicación móvil) debe operar bajo una política de alta disponibilidad 7x24x365 con una meta de disponibilidad mensual ≥ 99.95%, garantizando tolerancia a fallos y resiliencia a caídas parciales que permita que una bodega esté fuera de línea sin afectar todo el sistema, con capacidad de realizar mantenimientos sin afectar la operación (zero-downtime deployment) y servicios críticos distribuidos en al menos dos zonas de disponibilidad por país/región para asegurar continuidad operativa en un entorno de suministros médicos donde cualquier interrupción puede tener consecuencias clínicas graves.
2. **Latencia**: El sistema debe garantizar respuestas rápidas en tareas críticas con consultas de inventario en tiempo real ≤ 2 segundos, localización de productos en bodega ≤ 1 segundo, generación de rutas logísticas óptimas para hasta 20 camiones en ≤ 3-5 segundos, actualización de ubicación de camiones en mapas cada 500 milisegundos, y capacidad de procesamiento escalable desde 100 pedidos por minuto en operación normal hasta 400 pedidos por minuto durante una hora en campañas sanitarias o emergencias, asegurando que los tiempos de respuesta cumplan con las expectativas de un entorno médico donde la rapidez en la toma de decisiones es crítica para la atención en salud.
3. **Escalabilidad**: La plataforma debe soportar el crecimiento proyectado para los próximos 5 años con incremento del 100% en volumen de productos activos (de 5,500 a 11,000 referencias) y 300% en volumen de transacciones por expansión regional, manejando 100 usuarios concurrentes por país con picos de 400 usuarios totales en eventos sanitarios, implementando autoescalado horizontal automático para añadir nodos de procesamiento en la nube ante picos de carga y sharding geográfico en la base de datos para balancear la carga por país o centro de distribución, garantizando que la arquitectura pueda evolucionar sin interrupciones para soportar el ambicioso plan de crecimiento de MediSupply en el mercado latinoamericano de suministros médicos.
4. **Seguridad**: El sistema debe implementar un marco de seguridad integral que incluya autenticación multifactor obligatoria para todos los usuarios administrativos y comerciales, cifrado de datos sensibles (productos de uso restringido, información institucional, trazabilidad de medicamentos) tanto en tránsito como en reposo, protección contra ataques comunes (CSRF, XSS, SQL Injection, directory traversal), registro y auditoría completa de todas las operaciones sensibles incluyendo pedidos, devoluciones, modificaciones de inventario y cambios regulatorios, con alertas automáticas en menos de 2 segundos ante operaciones sospechosas como accesos desde ubicaciones no permitidas, duplicación de pedidos o acceso a productos restringidos sin permisos, complementado con backups automatizados y pruebas regulares de recuperación para garantizar disaster recovery en menos de 6 horas, asegurando así el cumplimiento de normativas sanitarias estrictas y la protección de información crítica en una cadena de suministro médico multinacional donde la integridad y confidencialidad de los datos puede impactar directamente la seguridad de los pacientes.

### Backlog de Arquitectura


| Identificador          | Nombre       | Resumen     | 
|------------------------|--------------|-------------|
|[AQ01] | Asegurar Alta Disponibilidad del Sistema Central | Como usuario de MediSupply (administrativo, operativo o cliente), cuando accedo a cualquier módulo del sistema (web o móvil), dado que el sistema opera normalmente, quiero que la solución completa tenga una disponibilidad mensual igual o superior al 99.95% y opere 7x24x365, para garantizar la continuidad ininterrumpida de las operaciones críticas. |    
|[AQ02]|Garantizar Baja Latencia en Consultas Críticas.|Como usuario de MediSupply, cuando realizo una consulta crítica como localizar un producto en bodega o verificar el estado de un pedido, dado que el sistema opera normalmente, quiero que la respuesta se obtenga en menos de 2 segundos (y en menos de 1 segundo para localización de producto en bodega o estado de pedido cliente), para permitir una operación ágil y eficiente.|
|[AQ03]|Soportar Escalabilidad de Pedidos en Picos.|Como sistema de MediSupply, quiero ser capaz de procesar 100 pedidos por minuto en condiciones normales y escalar automáticamente para manejar hasta 400 pedidos por minuto durante una hora en eventos de alta demanda, añadiendo nodos de procesamiento en la nube (autoescalado horizontal), para asegurar que todos los pedidos sean procesados sin demoras.|
|[AQ04]|Proteger Datos Sensibles Mediante Cifrado.|Como arquitecto de seguridad, quiero que toda la información sensible (productos de uso restringido, datos institucionales, trazabilidad de medicamentos) esté cifrada, para garantizar la confidencialidad y proteger contra accesos no autorizados.|
|[AQ05]|Implementar Autenticación y Control de Acceso Robusto.|Como administrador de seguridad, quiero que todos los usuarios administrativos y comerciales utilicen autenticación multifactor, y que el acceso a las funciones del sistema esté regido por un control de acceso basado en roles, para asegurar que solo usuarios autorizados puedan realizar acciones específicas y proteger la integridad del sistema.|
|[AQ06]|Asegurar Trazabilidad Completa de Productos.|Como equipo de control de calidad y auditoría, quiero que el sistema mantenga una trazabilidad completa de cada producto desde su compra hasta su entrega o devolución, con registro detallado de transacciones y alertas automáticas ante operaciones sospechosas en menos de 2 segundos, para cumplir con normativas y detectar fraudes.|
|[AQ07]|Facilitar la Integración con Sistemas Externos.|Como desarrollador de integraciones, quiero que las interfaces para la conectividad con módulos externos como sistemas regulatorios, plataformas bancarias y dispositivos IoT de monitoreo de temperatura, estén documentadas, para facilitar su evolución y asegurar un intercambio de información fluido y eficiente.|
|[AQ08]|Garantizar Tolerancia a Fallos en Módulos Clave.|Como responsable de operaciones, quiero que los módulos de consulta y creación de pedidos demuestren tolerancia a fallos y resiliencia a caídas parciales (por ejemplo, que una bodega pueda estar fuera de línea sin afectar el resto del sistema), para minimizar el impacto de interrupciones localizadas y mantener la operatividad.|
|[AQ09]|Optimizar Mantenibilidad de Algoritmos Estratégicos.|Como equipo de desarrollo, quiero que los algoritmos de optimización (rutas logísticas, compras, recomendaciones) puedan ser actualizados o reemplazados rápidamente, para permitir una adaptación ágil a los cambios del negocio.|
|[AQ10]|Asegurar Recuperación ante Desastres Expedita.|Como equipo de infraestructura, quiero que el sistema cuente con backups automatizados y se realicen pruebas regulares de recuperación que demuestren un disaster recovery en menos de 6 horas, para minimizar el tiempo de inactividad y la pérdida de datos en caso de un evento catastrófico.|
|[AQ04]|||
|[AQ04]|||
|[AQ04]|||
|[AQ04]|||
