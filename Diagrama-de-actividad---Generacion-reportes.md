# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VI-007        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            |  Información |
| **Modelo**                           |      Diagrama de estado|

---
## ASR Asociado

[ASR de Seguridad](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/ASR-semana-5#asr-seg-01-generaci%C3%B3n-de-reportes)

---
## Diagrama
| Diagrama |
|----------|
| <img width="1355" height="271" alt="MediSupply-Generación de reportes drawio" src="https://github.com/user-attachments/assets/c2a51bc9-78c1-4be2-ace9-76be7d8f8f1d" /> |





## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Integración |Autenticación y Autorización: El proceso comienza con la autenticación del usuario, que valida su identidad. La decisión "Usuario no supervisor" y la subsecuente "Denegación acceso a la generación de reportes" es una táctica de autorización. Solo los usuarios con el rol de "supervisor" tienen permiso para generar reportes, lo que protege la información confidencial.|
| |Registro de Auditoría: La acción de "Registro de auditoría" es una táctica crucial para la auditabilidad. Independientemente de si el reporte se genera o el acceso es denegado, el sistema registra la actividad. Esto crea un rastro de eventos que puede ser utilizado para investigar incidentes de seguridad, rastrear el uso del sistema y cumplir con normativas. |

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
|Patrón de Comportamiento: Estrategia (Strategy)| La lógica de autorización podría estar implementada usando el patrón Strategy. El sistema podría tener diferentes estrategias de acceso (ej., AccessStrategyForSupervisor, AccessStrategyForGeneralUser). El sistema selecciona la estrategia correcta basándose en el rol del usuario, lo que hace el código flexible y fácil de extender para nuevos roles o permisos.| Seguridad |
|Patrón de Creación: Fachada (Facade)|El "Módulo de reportes" probablemente actúa como un patrón Fachada. Este patrón proporciona una interfaz simplificada a un subsistema de reportes más complejo, que podría incluir la consulta de múltiples bases de datos, el procesamiento de datos y la generación de formatos de archivo. La fachada oculta toda esta complejidad al usuario. | Seguridad|

---

## Razonamiento sobre decisiones arquitectónicas
LLas decisiones arquitectónicas detrás de este flujo están orientadas a la seguridad, la modularidad y el control de acceso.

* Arquitectura Orientada a Servicios (SOA) o Microservicios: El hecho de que la funcionalidad esté encapsulada en un "módulo de reportes" sugiere que el sistema sigue una arquitectura orientada a servicios o microservicios. Esto permite que el servicio de reportes sea desarrollado, desplegado y gestionado de manera independiente, lo que facilita la aplicación de políticas de seguridad estrictas en un componente específico.

* Implementación de Lógica de Negocio Centralizada: La decisión "Usuario no supervisor" implica que la lógica de negocio de seguridad no reside en la interfaz de usuario (front-end), sino en el servidor (back-end). Esta es una decisión arquitectónica fundamental para la seguridad, ya que la validación en el servidor es ineludible y no puede ser manipulada por el usuario.

* Registro y Monitoreo (Logging & Monitoring): El "Registro de auditoría" indica que la arquitectura incluye un sistema de logging y monitoreo centralizado. Este sistema recibe los eventos de seguridad desde diferentes módulos y los almacena en un lugar seguro y accesible, lo cual es vital para la observabilidad y la seguridad del sistema.