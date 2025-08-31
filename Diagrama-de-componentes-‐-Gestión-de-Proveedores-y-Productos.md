# 📄 Documentación de Diagrama

| Campo           | Descripción |
|----------------|-------------|
| **Proyecto**    | MediSupply |
| **ID**          | VC-003 |
| **Elaboración** | Equipo 13 |
| **Versión**     | 1.0 |
| **Vista**       | Funcional |
| **Modelo**      | Componentes |

---

| Diagrama |
|----------|
|<img width="672" height="1382" alt="componentes-Gestión comercial drawio (1)" src="https://github.com/user-attachments/assets/41238b91-db00-4f20-86e7-a189401b489f" /> |

---

## Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad | Se hace uso de la táctica de control de acceso por roles (RBAC) mediante el componente **Autorizador**, que restringe el acceso a funcionalidades de gestión de proveedores y productos según perfil. |
| Integración | Se hace uso de la táctica de integración por APIs REST entre los componentes de negocio (Usuarios, Gestor Ofertas, Reportes) y el API Gateway, con contratos documentados y validación de datos por el **Validador**. |
| Confidencialidad | Se hace uso de la táctica de cifrado en tránsito mediante **HTTPS/TLS** en todas las comunicaciones entre capas. Redis no se emplea en autenticación ni autorización para preservar confidencialidad. |
| Disponibilidad | Se hace uso de la táctica de monitoreo activo mediante el componente **Health Monitor**, que chequea el estado de los servicios y permite recuperación automática ante fallos. |
| Escalabilidad | Se hace uso de la táctica de separación de servicios críticos (Gestor Ofertas, Reportes) y uso de **Redis** para cachear reportes y optimizaciones, permitiendo escalar horizontalmente. |
| Latencia | Se hace uso de la táctica de cache en memoria mediante **Redis**, que almacena resultados de reportes y optimizaciones frecuentes, mejorando tiempos de respuesta. |

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| Microservicios | Los componentes **Usuarios**, **Gestor Ofertas** y **Reportes** están desacoplados como servicios independientes. | Escalabilidad, disponibilidad |
| API Gateway | El **Autorizador** y el **Validador** gestionan autenticación, validación y enrutamiento hacia los servicios. | Seguridad, integración |
| Repository Pattern | Aplicado en **Gestor Ofertas** y **Reportes** para separar lógica de negocio del acceso a datos. | Mantenibilidad, escalabilidad |
| Cache Aside | El componente **Redis** cachea reportes y optimizaciones frecuentes para mejorar tiempos de respuesta. | Latencia, rendimiento |
| Health Check Pattern | El componente **Health Monitor** verifica disponibilidad y genera alertas ante fallos. | Disponibilidad|
| Role-Based Access Control (RBAC) | Control de acceso por perfil administrativo o técnico. | Seguridad, confidencialidad |

---

## Razonamiento sobre decisiones arquitectónicas

El diseño del módulo de Gestión de Proveedores y Productos responde a la necesidad de ofrecer funcionalidades robustas para la administración de ofertas, reportes y herramientas de optimización. La arquitectura se organiza en capas que permiten separar responsabilidades, facilitar el mantenimiento y escalar componentes de forma independiente.

El uso de **microservicios** para los componentes de **Usuarios**, **Gestor Ofertas** y **Reportes** permite que cada uno evolucione de forma autónoma, respondiendo a los atributos de escalabilidad y mantenibilidad. El **API Gateway** centraliza la autenticación y validación, asegurando que solo usuarios autorizados accedan a información sensible.

El componente **Redis** actúa como cache para reportes y optimizaciones frecuentes, mejorando la latencia y reduciendo la carga sobre la base de datos. La separación entre gestión de ofertas y generación de reportes permite optimizar cada flujo por separado. Además, el **Health Monitor** garantiza la disponibilidad continua de los servicios, activando mecanismos de recuperación ante fallos.

Esta arquitectura está alineada con los objetivos estratégicos de MediSupply, permitiendo una gestión comercial eficiente, segura y escalable, preparada para soportar picos de carga durante campañas o eventos regionales.
