# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VI-005        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            |  Información |
| **Modelo**                           |      Diagrama de estado|

---
## ASR Asociado

[ASR de confidencialidad](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/ASR-semana-5#asr-conf-01-)

---
## Diagrama
| Diagrama |
|----------|
| <img width="1132" height="271" alt="MediSupply-Consulta información clientes drawio" src="https://github.com/user-attachments/assets/b016eb67-43ef-45b4-881f-7c491ea96205" /> |




## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Confidencialidad |Autenticación: El paso de "Usuario autenticado" es un mecanismo de seguridad esencial. Garantiza que solo los usuarios cuya identidad ha sido verificada puedan acceder al sistema, protegiéndolo de accesos no autorizados.|
| |Autorización: La decisión "Cliente está asignado al vendedor" es una táctica de autorización. Esta regla de negocio limita el acceso a la información de los clientes, asegurando que un vendedor solo pueda consultar los datos de los clientes que le han sido asignados. Si la asignación no existe, el acceso es denegado, lo que refuerza la privacidad y seguridad. |
| | Feedback de Denegación: La "Denegación acceso a la consulta del cliente" es una táctica de usabilidad. En lugar de simplemente fallar, el sistema informa al usuario la razón por la que no puede acceder a la información, lo que evita la frustración y proporciona claridad sobre las reglas del sistema.|

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
|Patrón de Comportamiento: Estrategia (Strategy)| La lógica de acceso podría estar implementada usando el patrón Strategy. Podría haber diferentes "estrategias" para la consulta de clientes basadas en el rol del usuario (ej., vendedor, gerente, administrador), y el sistema elegiría la estrategia apropiada para aplicar las reglas de autorización. Esto hace que el código sea más flexible y fácil de modificar si las reglas de acceso cambian en el futuro.| Confidencialidad|
|Patrón Estructural: Fachada (Facade) |El "Módulo de clientes" probablemente utiliza el patrón Facade para simplificar el acceso a un subsistema complejo. El usuario o la interfaz de usuario no interactúa directamente con las tablas de la base de datos o la lógica de negocio, sino a través de una interfaz simplificada que se encarga de las operaciones internas de seguridad y acceso. | Confidencialidad|


---

## Razonamiento sobre decisiones arquitectónicas
Las decisiones arquitectónicas detrás de este flujo están fuertemente orientadas a la modularidad, la seguridad y el cumplimiento de las reglas de negocio.

* Arquitectura de Capas: El diseño sigue un modelo de arquitectura en capas. La lógica del diagrama separa claramente la capa de presentación (la interfaz de usuario), la capa de negocio (la lógica de la asignación de clientes) y la capa de datos (el almacenamiento de la información). Esta separación es crucial para la seguridad, ya que las reglas de negocio (autorización) se ejecutan en una capa protegida, lejos de la interfaz de usuario.

* Modelo de Roles y Permisos: La lógica de "asignación al vendedor" sugiere que la arquitectura utiliza un modelo de roles y permisos. Esto significa que existe una base de datos o un servicio que define qué roles existen (ej., "Vendedor"), qué permisos tiene cada rol (ej., "Consultar clientes asignados"), y a qué clientes está asignado cada vendedor. Esta es una decisión arquitectónica clave para garantizar un control de acceso granular y escalable.

* Single Source of Truth: El proceso de "se carga la información del cliente" implica que la información del cliente se obtiene de una única fuente de verdad (probablemente una base de datos centralizada). Esto evita la duplicación de datos y asegura que todos los módulos y usuarios trabajen con información consistente y actualizada.