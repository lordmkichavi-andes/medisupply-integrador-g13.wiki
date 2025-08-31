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
| <img width="581" height="1243" alt="componentes-Autenticación de usuarios drawio (1)" src="https://github.com/user-attachments/assets/76957548-fbdf-4543-9b4d-f78c6327e808" />|

---

## Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad | Se hace uso de la táctica de control de acceso por roles (RBAC) mediante el componente **Autorizador**, que valida credenciales usando tokens JWT. Se complementa con logs de auditoría. |
| Confidencialidad | Se hace uso de la táctica de cifrado en tránsito mediante el uso obligatorio de **HTTPS/TLS** en el login web y móvil. Las contraseñas se almacenan cifradas en la base de datos utilizando hash. |
| Integración | Se hace uso de la táctica de integración por APIs REST, donde el componente **Usuarios** expone endpoints para login, registro y recuperación de credenciales. El **Validador** en el API Gateway. |
| Disponibilidad | Se hace uso de la táctica de integración por APIs REST, donde el componente **Usuarios** expone endpoints para login, registro y recuperación de credenciales. El **Validador** en el API Gateway. |
| Escalabilidad | Se hace uso de la táctica de integración por APIs REST, donde el componente **Usuarios** expone endpoints para login, registro y recuperación de credenciales. El **Validador** en el API Gateway. |
| Disponibilidad | El servicio de **Usuarios** se despliega con instancias replicadas y health checks que activan reinicio automático en caso de fallos.|
| Escalabilidad | El servicio puede **escalar horizontalmente** en la nube gracias a su separación como microservicio independiente. Se apoya en **Repository Pattern** para desacoplar lógica y acceso a datos.|

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| API Gateway | El componente **Autorizador** centraliza la autenticación y el control de acceso, gestionando tokens y validaciones, y el **Validador** verifica datos antes de enviar al servicio Usuarios. | Seguridad, integración, confidencialidad |
| Role-Based Access Control (RBAC) | Implementado en el servicio **Usuarios**, asignando permisos según perfil y restringiendo operaciones por rol. | Seguridad, confidencialidad |
| Repository Pattern | Aplicado en **Usuarios** para separar la lógica de autenticación del acceso a datos (credenciales, perfiles). | Escalabilidad |
|Health Check Pattern|El servicio Usuarios incluye monitoreo periódico (checkStatus) que asegura resiliencia y disponibilidad.|Disponibilidad|
---

## Razonamiento sobre decisiones arquitectónicas

El diseño del módulo de Autenticación y Usuarios responde directamente a los atributos de calidad definidos en el enunciado del proyecto, priorizando la seguridad y la confidencialidad. La arquitectura se organiza en capas bien definidas que permiten separar responsabilidades, facilitar el mantenimiento y escalar componentes de forma independiente.

El uso de un **API Gateway** con componentes especializados como el **Autorizador** y el **Validador** centraliza la autenticación y la validación de datos, garantizando un control de acceso robusto (RBAC) y sesiones seguras mediante tokens JWT. Esta decisión está alineada con las tácticas de seguridad y confidencialidad exigidas por el proyecto.

La separación entre **Autenticación** y **Usuarios** mejora la escalabilidad y la mantenibilidad, evitando acoplamientos innecesarios. Además, el almacenamiento de credenciales en UsuariosDB se realiza de forma cifrada, reforzando la protección de información sensible.

A diferencia de otros módulos del sistema (catálogo, reportes o rutas), en autenticación no se emplea cache (Redis), ya que se privilegia la integridad y confidencialidad de los datos por encima de la latencia. Esto reduce la superficie de riesgo y garantiza que credenciales y sesiones se gestionen únicamente desde la base de datos persistente.

Finalmente, la capacidad de replicar instancias del servicio y aplicar health checks periódicos asegura alta disponibilidad y resiliencia ante fallos, garantizando continuidad en un módulo crítico para la operación.