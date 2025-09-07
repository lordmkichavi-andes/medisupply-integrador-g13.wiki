## Arquitectura de Gestión Comercial y Reportes

### Descripción

Esta vista representa los principales componentes del sistema orientado a la gestión de planes de venta y generación de reportes comerciales. Los componentes están organizados por dominio funcional y conectados mediante servicios replicados que permiten escalabilidad y disponibilidad. El diagrama refleja cómo el Portal Web Administrativo interactúa con servicios especializados para autenticación, generación de reportes y administración de planes de venta.

---
| Diagrama |
|----------|
|<img width="691" height="969" alt="componentes-V2 de Gestión comercial drawio" src="https://github.com/user-attachments/assets/5aa6be8d-88fc-4348-8d37-08eb67f5ef61" />|

---

### Componentes y Servicios

| Componente / Servicio              | Tipo         | Responsabilidad principal                                              |
|-----------------------------------|--------------|------------------------------------------------------------------------|
| Portal Web Administrativo      | Componente   | Interfaz para gestión de planes de venta y generación de reportes.     |
| Usuarios                        | Servicio     | Autenticación, login, validación de roles y consulta de permisos.      |
| Reportes                        | Servicio     | Generación y consulta de reportes comerciales.                         |
| Gestión Ofertas                | Servicio     | Administración de ofertas comerciales y planes de venta.              |
| Plan de venta                   | Servicio     | Generación y seguimiento de planes de venta.                           |
| MediSupplyDB                    | Componente   | Persistencia de usuarios, reportes y planes de venta.                  |


---

### Tácticas y Patrones Arquitectónicos

- **Tácticas aplicadas:**
  - *Disponibilidad*: Replicación de servicios críticos (`Usuarios`, `Reportes`, `Gestión Ofertas`, `Plan de venta`).
  - *Seguridad*: Validación de roles y permisos desde el servicio `Usuarios`.
  - *Separación de responsabilidades*: Cada servicio gestiona un dominio funcional específico.

- **Patrones utilizados:**
  - *Component-Based Architecture*: Cada módulo encapsula lógica y expone interfaces bien definidas.
  - *Service Replication*: Mejora tolerancia a fallos y escalabilidad horizontal.
  - *Layered Access*: El Portal Web actúa como capa de presentación, delegando lógica a servicios backend.

---

### Diagramas de Secuencia

|Diagrama|Descripción|
|--------|-----------|
|[Generación de Reporte](Validación-de-Usuario,-Generación-de-Reporte)|Este diagrama describe tres flujos funcionales clave del sistema MediSupply: validación de usuario, generación de reportes comerciales y cambio de contraseña. Refleja cómo interactúan los componentes principales, cómo se manejan errores y cómo se publica el evento de generación de reporte.|
|[Creación paquete de venta](Creación-de-Paquete-y-Gestión-Multimedia)|Este diagrama describe el flujo completo de interacción entre componentes durante la creación de un paquete en el sistema MediSupply. Incluye validación de formularios, inserción en base de datos y manejo de errores en servicios relacionados.|

---

### Trazabilidad

Esta vista está alineada con los atributos de calidad definidos en los ASRs del sistema: disponibilidad, seguridad, mantenibilidad y escalabilidad. Los componentes están diseñados para ser extensibles y auditables, con flujos funcionales documentados en sus respectivos diagramas de secuencia.
