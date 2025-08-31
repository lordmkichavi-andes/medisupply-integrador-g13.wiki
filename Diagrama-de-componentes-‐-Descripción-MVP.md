# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VC001        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            | Funcional   |
| **Modelo**                           |      Componentes       |

---

| Diagrama |
|----------|
| <img width="939" height="1411" alt="componentes-MVP drawio (2)" src="https://github.com/user-attachments/assets/4af44124-b534-4082-9617-33b3f48814e7" />|


## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad | Se hace uso de la táctica de control de acceso por roles (RBAC) mediante el componente **Autorizador**, ubicado en la capa de API Gateway. Este componente valida credenciales usando tokens JWT y determina el nivel de acceso de cada usuario. Se complementa con auditoría básica de accesos a través de logs generados por los gestores de negocio. |
| Integración | Se hace uso de la táctica de integración por APIs REST, representada en los componentes de la **capa lógica de negocio**, donde cada gestor expone endpoints JSON/HTTPS. El **Validador** en el API Gateway verifica la estructura de los datos y los contratos están documentados mediante OpenAPI. |
| Confidencialidad | Se hace uso de la táctica de cifrado en tránsito mediante el uso obligatorio de **HTTPS/TLS** en todos los servicios. Las contraseñas se almacenan cifradas en **MedisupplyDB** usando hash con salt. Esta táctica protege datos sensibles de clientes, proveedores y pedidos. |
| Disponibilidad | Se hace uso de la táctica de despliegue redundante con instancias duplicadas por componente. Cada módulo incluye un **Health Monitor** que ejecuta chequeos periódicos (checkHealth). En caso de falla, se activa el reinicio automático. Redis actúa como buffer para recuperación rápida. |
| Escalabilidad | Se hace uso de la táctica de escalado horizontal mediante la separación de microservicios críticos como **Gestor de pedidos** y **Gestor de rutas**. El sistema está preparado para autoescalado en la nube y utiliza colas asincrónicas para manejar picos de carga. |
| Latencia | Se hace uso de la táctica de cache en memoria mediante el componente **Redis**, ubicado en la capa de datos. Este componente almacena resultados de consultas frecuentes como catálogos y estados de pedidos, permitiendo respuestas en menos de 2 segundos. Las consultas SQL están optimizadas con índices. |

---

## 🧩 Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| Microservicios | Cada gestor funcional (usuarios, catálogo, reportes, rutas) está desacoplado como un microservicio independiente, con su propia lógica, base de datos y monitoreo. | Escalabilidad, mantenibilidad, disponibilidad, latencia |
| API Gateway | El componente central de entrada gestiona autenticación, validación y enrutamiento hacia los microservicios. | Seguridad, integración, confidencialidad |
| Repository Pattern | Aplicado en los gestores para separar la lógica de negocio del acceso a datos, facilitando pruebas y mantenibilidad. | Mantenibilidad, escalabilidad |
| Event-Driven Architecture | Uso de colas para desacoplar procesos como generación de rutas y procesamiento de pedidos. | Escalabilidad, latencia, disponibilidad |
| Health Check Pattern | Cada componente incluye un monitor de salud que verifica disponibilidad y genera alertas. | Disponibilidad, recuperación ante fallos |
| Cache Aside | Redis se utiliza como cache en memoria para acelerar consultas frecuentes sin comprometer consistencia. | Latencia, rendimiento |
| Role-Based Access Control (RBAC) | Control de acceso por roles implementado en el Autorizador, con tokens JWT y validación por perfil. | Seguridad, confidencialidad |

---

## Razonamiento sobre decisiones arquitectónicas

La arquitectura propuesta para MediSupply se basa en principios de modularidad, escalabilidad y resiliencia, alineados con los objetivos estratégicos del proyecto. La separación por capas permite una clara asignación de responsabilidades: la capa de presentación gestiona la interacción con distintos perfiles de usuario; el API Gateway centraliza la seguridad y validación; la lógica de negocio se distribuye en microservicios especializados; y la capa de datos optimiza el acceso y rendimiento.

Cada componente crítico incluye un **Health Monitor**, lo que permite detectar fallos localizados sin comprometer la operación global. Aunque se representa **MedisupplyDB** como un componente central, cada microservicio mantiene su propia base de datos, siguiendo el principio de separación por contexto para evitar acoplamiento.

El uso de **Redis** como cache mejora la latencia en consultas frecuentes, mientras que las colas asincrónicas permiten desacoplar procesos intensivos como generación de rutas y procesamiento de pedidos. Las tácticas de seguridad, confidencialidad y disponibilidad están integradas transversalmente en toda la arquitectura, garantizando cumplimiento normativo y continuidad operativa.

Esta arquitectura no solo responde a los requisitos funcionales del prototipo, sino que también está diseñada para escalar y evolucionar conforme crezcan las necesidades del negocio.



