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
4. Seguridad: El sistema debe implementar un marco de seguridad integral que incluya autenticación multifactor obligatoria para todos los usuarios administrativos y comerciales, cifrado de datos sensibles (productos de uso restringido, información institucional, trazabilidad de medicamentos) tanto en tránsito como en reposo, protección contra ataques comunes (CSRF, XSS, SQL Injection, directory traversal), registro y auditoría completa de todas las operaciones sensibles incluyendo pedidos, devoluciones, modificaciones de inventario y cambios regulatorios, con alertas automáticas en menos de 2 segundos ante operaciones sospechosas como accesos desde ubicaciones no permitidas, duplicación de pedidos o acceso a productos restringidos sin permisos, complementado con backups automatizados y pruebas regulares de recuperación para garantizar disaster recovery en menos de 6 horas, asegurando así el cumplimiento de normativas sanitarias estrictas y la protección de información crítica en una cadena de suministro médico multinacional donde la integridad y confidencialidad de los datos puede impactar directamente la seguridad de los pacientes.

