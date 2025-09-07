# Arquitectura de Autenticación y Gestión de Usuarios

## Descripción General

Este sistema distribuye la funcionalidad de autenticación y gestión de usuarios a través de múltiples aplicaciones cliente (web y móviles), un API Gateway centralizado, y servicios especializados como Cognito y Usuarios. El diseño promueve desacoplamiento, trazabilidad funcional y escalabilidad horizontal.

---
| Diagrama |
|----------|
|<img width="649" height="635" alt="componentes-Auth drawio" src="https://github.com/user-attachments/assets/7f747ca6-60c1-4bad-8ee6-b00f239b57a0" />|


---

## Componentes Principales

| Componente / Servicio       | Tipo        | Responsabilidad principal                                                   |
|----------------------------|-------------|------------------------------------------------------------------------------|
| Portal Web Administrativo  | Componente  | Interfaz para gestión de planes de venta y generación de reportes.          |
| Usuarios                   | Servicio    | Autenticación, login, validación de roles y consulta de permisos.           |
| Reportes                   | Servicio    | Generación y consulta de reportes comerciales.                              |
| Gestión Ofertas            | Servicio    | Administración de ofertas comerciales y planes de venta.                    |
| Plan de venta              | Servicio    | Generación y seguimiento de planes de venta.                                |
| MediSupplyDB               | Componente  | Persistencia de usuarios, reportes y planes de venta.                       |

---

##  Razonamiento Arquitectónico

- **Tácticas aplicadas:**
  - *Autenticación centralizada*: Uso de Cognito para consolidar la lógica de login y roles.
  - *Validación de token en gateway*: Reduce carga en servicios internos y mejora seguridad.
  - *Replicación de servicio de usuarios*: Mejora disponibilidad y reduce latencia en consultas frecuentes.

- **Patrones utilizados:**
  - *API Gateway Pattern*: Centraliza control de acceso, enrutamiento y validación.
  - *Service Replication*: Escala horizontalmente el servicio de usuarios.
  - *Token-Based Authentication*: Mejora seguridad y desacopla sesiones del backend.

- **Justificación técnica:**
  - El uso de Cognito permite delegar la autenticación a un proveedor robusto y auditable.
  - El API Gateway actúa como frontera de seguridad, aplicando validaciones antes de exponer servicios internos.
  - La replicación del servicio de usuarios permite escalar sin comprometer consistencia, dado que se trata de datos de lectura.

---

##  Diagramas de Secuencia

|Diagrama|Descripción|
|--------|-----------|
|[Registro y Autenticación](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/Diagrama-de-Secuencia:-Registro-y-Autenticaci%C3%B3n-v%C3%ADa-CSV)|Este diagrama describe el flujo completo de registro de usuario mediante archivo CSV, incluyendo autenticación con JWT, validación de token, persistencia en base de datos y manejo de errores. Es clave para entender cómo se orquesta la interacción entre componentes en el proceso de onboarding tradicional.|

---

## Trazabilidad

Cada componente está alineado con los requisitos arquitectónicos definidos en los ASRs del sistema. Los diagramas de secuencia permiten analizar el cumplimiento de atributos como seguridad, disponibilidad y mantenibilidad.


