# Documentación de Diagrama de Componentes de Catálogo

| Campo | Descripción |
|-------|-------------|
| **Proyecto** | MediSupply |
| **ID** | DC-002 |
| **Elaboración** | Equipo 13 |
| **Versión** | 1.0 |
| **Vista** | Funcional |
| **Modelo** | Diagrama Componente |

---
## ASR Asociado

**ASR-LAT-01: Consulta de catálogo**

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario con rol Vendedor |
| **Estímulo** | Solicitud de visualización del catálogo completo de productos |
| **Artefacto** | Módulo de catálogo |
| **Ambiente** | Entorno de producción con 400 usuarios concurrentes |
| **Respuesta** | El sistema debe entregar el catálogo actualizado en tiempo real, reflejando los cambios más recientes |
| **Medida de la Respuesta** | El catálogo se debe visualizar en menos de 2 segundos |

---
## Diagramas

### Diagrama de Componentes
El **Diagrama de Componentes** organiza el módulo de catálogo en cuatro capas arquitectónicas (Presentación, Intermediación, Lógica de Negocio y Persistencia/Infraestructura) con interfaces y conectores optimizados para minimizar la latencia en las consultas de catálogo.

| Diagrama |
|----------|
|<img width="666" height="824" alt="DiagComponenteCatalogo" src="https://github.com/user-attachments/assets/cf511a58-c658-4ec7-872b-9c41dbf08904" /> |

### Diagrama de Secuencia  
El **Diagrama de Secuencia** ilustra dos flujos críticos: la consulta paginada con estrategia cache-aside para lecturas optimizadas, y el proceso de actualización con invalidación selectiva de caché para mantener datos actualizados en tiempo real.

| Diagrama |
|----------|
|<img width="1364" height="876" alt="DiagDespliegueCatalogo" src="https://github.com/user-attachments/assets/b8095b9c-eb9f-4aed-b76d-70ff9fdbcf0c" />|

---
## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| **Latencia** | **Procesamiento de E/S eficiente**: El API Gateway y Servicio Catálogo intercambian DTO livianos con compresión HTTP, mientras que las consultas a BD utilizan índices y proyección de columnas para reducir bytes transferidos y tiempo de procesamiento. |
| | **Cache-aside (read-through)**: El Servicio utiliza Redis como caché intermedio con claves estructuradas por categoría/página/búsqueda y TTL de 2-5 minutos, elevando el hit-rate y evitando consultas costosas a la base de datos en la ruta crítica. |
| | **Priorización de recursos**: El API Gateway implementa rate limiting y cuotas por ruta, priorizando el endpoint `/v1/catalog/products` y dimensionando pools de conexiones hacia Redis y BD para evitar contención bajo carga. |
| | **Manejo de concurrencia**: El Servicio Catálogo es stateless con capacidad de autoscaling, implementa timeouts (200-500ms) y circuit breakers hacia Redis/BD para estabilizar el p95 bajo 400 usuarios concurrentes. |
| **Disponibilidad** | **Observabilidad**: Se implementan trazas distribuidas desde Gateway hasta Redis/BD y métricas de p95/p99 y hit-rate para detectar regresiones y permitir ajustes proactivos de configuración. |
| | **Pre-carga de caché**: Warm-up automático de páginas más consultadas durante despliegues para reducir cold start y mantener tiempos de respuesta estables. |

---
## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| **GoF - Proxy** | El API Gateway actúa como proxy de seguridad/limitación/logging, mientras Redis funciona como proxy de lectura rápida hacia los datos persistentes. | Reduce latencia de red y protege el endpoint de listados crítico |
| **GoF - Strategy** | Estrategias de búsqueda y ordenamiento seleccionables en el Servicio Catálogo (por precio, nombre, categoría) que optimizan la ejecución sin cambios estructurales. | Latencia |
| **GRASP - Controller** | El Servicio Catálogo actúa como controlador centralizando los casos de uso expuestos por ICatalogoPublicAPI e ICatalogoAdminAPI. | Proporciona ruta de control clara para medir y optimizar p95 |
| **GRASP - Information Expert** | El Servicio/Repositorio conoce cómo paginar y proyectar datos de productos de manera eficiente, minimizando viajes a la base de datos. | Latencia |
| **SOLID - SRP** | Cada componente (Gateway, Servicio, Redis, BD) tiene una responsabilidad única y bien definida, facilitando optimizaciones puntuales. | Latencia |
| **SOLID - DIP** | El Servicio depende de interfaces abstractas (ICacheStore, IRepoCatalogo) permitiendo sustituir o escalar infraestructura sin impactar la ruta crítica. | Latencia |

---
## Razonamiento sobre decisiones arquitectónicas

**Arquitectura en Capas con Separación de Responsabilidades**: La descomposición del sistema en cuatro capas claramente definidas (Presentación, Intermediación, Lógica de Negocio, Persistencia) permite optimizar cada nivel independientemente. Esta modularidad facilita el escalado y mantenimiento del módulo de catálogo sin afectar otras funcionalidades del sistema.

**Estrategia de Caché Cache-Aside**: La implementación de Redis como caché intermedio con patrón cache-aside optimiza significativamente las lecturas. El sistema consulta primero la caché y solo accede a la base de datos en caso de miss, reduciendo drásticamente los tiempos de respuesta para consultas frecuentes del catálogo.

**Ruta Crítica Optimizada**: El camino Cliente → Gateway → Servicio → Redis prioriza el acceso rápido a datos cacheados. La base de datos solo se utiliza en casos de cache miss o para actualizaciones, manteniendo la latencia bajo control incluso con 400 usuarios concurrentes.

**Invalidación Inteligente de Caché**: Tras cada actualización mediante ICatalogoAdminAPI, el sistema invalida selectivamente las claves de caché relacionadas y utiliza TTL cortos (2-5 min) para garantizar convergencia rápida. Esto asegura que los vendedores vean cambios recientes sin sacrificar el rendimiento de lectura.

**Gestión de Concurrencia Stateless**: El Servicio Catálogo sin estado permite autoscaling horizontal, mientras que los timeouts, circuit breakers y bulkheads previenen colas y tail latency bajo alta carga, estabilizando el rendimiento del sistema.

**Monitoreo y Observabilidad Continua**: Las métricas de API Latency p95/p99, IntegrationLatency y hit-rate de Redis permiten mantener el SLA de 2 segundos y detectar regresiones de manera proactiva, facilitando ajustes de configuración basados en datos reales.