# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VI-006        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            |  Información |
| **Modelo**                           |      Diagrama de estado|

---
## ASR Asociado

[ASR de integración](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/ASR-semana-5#asr-int-01-consulta-de-la-ruta)

---
## Diagrama
| Diagrama |
|----------|
| <img width="1131" height="272" alt="MediSupply-Consultar rutas drawio" src="https://github.com/user-attachments/assets/eaf63240-bbfc-4c44-97eb-fbe419d77c78" />|




## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Integración |Feedback claro de errores: El sistema muestra una "pantalla de error al cargar" si no hay datos de geolocalización. Esta es una táctica clave de usabilidad, ya que comunica al usuario el motivo por el cual no se puede completar su solicitud, en lugar de dejar la pantalla en blanco o congelada.|
| |Respuesta en tiempo real: La tasa de refresco de la pantalla para la ubicación del vehículo es una táctica importante. Al actualizar la pantalla con la ubicación de la ruta, el sistema proporciona una experiencia de usuario fluida y en tiempo real, lo que es esencial para el seguimiento. |
||Tolerancia a fallos de servicios externos: La decisión de "No hay datos de geolocalización" es una táctica de tolerancia a fallos. En lugar de detener el proceso si el servicio externo falla o devuelve datos vacíos, el sistema tiene una vía de escape para manejar la situación de forma graciosa.|
| | Uso de servicios externos: El uso de un "servicio de geolocalización" externo es una táctica arquitectónica de escalabilidad. En lugar de desarrollar y mantener un servicio de geolocalización interno (que sería costoso y complejo), la arquitectura delega esta responsabilidad a un proveedor externo. Esto permite que el sistema principal se concentre en su funcionalidad central (la lógica de rutas), mientras se aprovecha la infraestructura optimizada y escalable del proveedor. |

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
|Patrón de Integración: Adaptador (Adapter)| LLa lógica para la "Consulta servicio geolocalización" podría usar el patrón Adapter. Este patrón crea una capa de abstracción para que el sistema principal pueda comunicarse con el servicio externo sin preocuparse por los detalles de su API, formato de datos o protocolo. Si el proveedor de geolocalización cambia, solo se necesita modificar el adaptador.| Integración|
|Patrón de Comportamiento: Observador (Observer)|El proceso de "Consulta movimiento vehículo" y "Actualización pantalla" sugiere el uso del patrón Observer. El cliente podría estar "observando" una fuente de datos de ubicación. Cuando se produce un cambio en los datos (un nuevo movimiento), el observador es notificado y la pantalla se actualiza automáticamente. | Integración|
|Patrón de Creación: Fachada (Facade)|El "Módulo de rutas" podría actuar como un patrón Fachada, simplificando las interacciones complejas con otros subsistemas (como el de autenticación, el de geolocalización y la base de datos de rutas). La interfaz de la fachada es sencilla, pero oculta toda la complejidad interna. | Integración|

---

## Razonamiento sobre decisiones arquitectónicas
Las decisiones arquitectónicas detrás de este flujo están diseñadas para crear un sistema modular, resiliente y eficiente en el manejo de datos dinámicos.

* Arquitectura de Microservicios: El hecho de que se consuma un "servicio de geolocalización" independiente, junto con un "módulo de rutas", apunta a una arquitectura de microservicios. Esta elección permite que cada servicio se desarrolle, despliegue y escale de forma independiente. Si el servicio de rutas tiene un pico de uso, se puede escalar sin afectar al resto del sistema.

* API Gateway: Para gestionar la comunicación con servicios internos y externos (como el de geolocalización), la arquitectura podría utilizar un API Gateway. Este componente actuaría como un punto de entrada central para todas las solicitudes, gestionando la seguridad, el enrutamiento y la transformación de datos, lo que simplifica la interacción del cliente con los diferentes servicios.

* Manejo de estados de la UI: La lógica de "Carga de datos de geolocalización" y la "pantalla de error" sugiere que la interfaz de usuario tiene una gestión de estados. Esta es una decisión clave en el diseño de front-end para manejar diferentes escenarios (cargando, éxito, error), lo que mejora la usabilidad.