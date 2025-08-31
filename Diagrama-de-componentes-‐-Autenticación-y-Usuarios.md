# Documentación de Diagrama 

| Campo           | Descripción |
|----------------|-------------|
| **Proyecto**    | MediSupply |
| **ID**          | VC-002 |
| **Elaboración** | Equipo 13 |
| **Versión**     | 1.0 |
| **Vista**       | Funcional |
| **Modelo**      | Componentes |

---

| Diagrama |
|----------|
| <img width="581" height="1122" alt="componentes-Autenticación de usuarios drawio" src="https://github.com/user-attachments/assets/5196d39f-2a88-4350-a32e-59c37bf37632" />|

---

## Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad | Se hace uso de la táctica de control de acceso por roles (RBAC) mediante el componente **Autorizador**, que valida credenciales usando tokens JWT y determina el nivel de acceso de cada usuario. Se complementa con auditoría básica de accesos a través de logs generados. |
| Confidencialidad | Se hace uso de la táctica de cifrado en tránsito mediante el uso obligatorio de **HTTPS/TLS** en el login web y móvil. Las contraseñas se almacenan cifradas en la base de datos utilizando hash. |
| Integración | Se hace uso de la táctica de integración por APIs REST, donde el componente **Usuarios** expone endpoints para login, registro y recuperación de credenciales. Los contratos están documentados y validados por el **Validador** en el API Gateway. |

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| API Gateway | El componente **Autorizador** centraliza la autenticación y el control de acceso, gestionando tokens y validaciones. | Seguridad, integración, confidencialidad |
| Role-Based Access Control (RBAC) | Implementado en el **Gestor de Usuarios**, asignando permisos según perfil y restringiendo operaciones por rol. | Seguridad, confidencialidad |
| Repository Pattern | Aplicado en **Usuarios** para separar la lógica de autenticación del acceso a datos (credenciales, perfiles). | Escalabilidad |

---

## Razonamiento sobre decisiones arquitectónicas

El diseño del módulo de Autenticación y Usuarios responde directamente a los atributos de calidad definidos en el enunciado del proyecto, priorizando la seguridad, la disponibilidad y la confidencialidad. La arquitectura se organiza en capas bien definidas que permiten separar responsabilidades, facilitar el mantenimiento y escalar componentes de forma independiente.

El uso de un **API Gateway** con componentes especializados como el **Autorizador** y el **Validador** permite centralizar la autenticación y la validación de datos, garantizando un control de acceso robusto (RBAC) y sesiones seguras mediante tokens JWT. Esta decisión está alineada con las tácticas de seguridad y confidencialidad exigidas por el proyecto.

La separación entre **Autenticación** y **Usuarios** permite desacoplar la lógica de login y validación de sesiones de la gestión de perfiles y roles, lo que mejora la escalabilidad y la mantenibilidad del sistema. 

Finalmente, el almacenamiento de credenciales cifradas en **UsuariosDB** refuerza la protección de datos sensibles, cumpliendo con las tácticas de confidencialidad definidas en el proyecto. Esta arquitectura modular, segura y extensible está preparada para evolucionar conforme crezcan las necesidades de MediSupply, sin comprometer la integridad ni la experiencia del usuario.