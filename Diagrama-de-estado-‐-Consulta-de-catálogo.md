# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VI-002        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            |  Información |
| **Modelo**                           |      Diagrama de estado|

---
## ASR Asociado

[ASR de latencia](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/ASR-semana-5#asr-lat-01-consulta-de-cat%C3%A1logo)

---
## Diagrama
| Diagrama |
|----------|
|  <img width="1132" height="273" alt="MediSupply-Latencia drawio" src="https://github.com/user-attachments/assets/b8236342-573c-4bdb-9d7a-684bc040ac57" /> |


## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Latencia| Procesamiento de E/S eficiente: La secuencia de "acceso módulo" y "despliegue" sugiere que se están optimizando las operaciones de entrada/salida para obtener y mostrar la información del catálogo rápidamente. |
| |Priorización de recursos: La arquitectura podría priorizar la consulta del catálogo sobre otras tareas menos críticas para asegurar que se cumpla el tiempo de respuesta de menos de 2 segundos. |
| |Manejo de la Concurrencia: El diagrama muestra una sola secuencia de flujo, pero el ASR de Latencia indica que hay 400 usuarios concurrentes. Esto implica que, a nivel de diseño, se debe haber implementado un mecanismo para manejar múltiples solicitudes al mismo tiempo de manera eficiente, lo cual es una táctica clave para reducir la latencia en entornos de alta carga. |
| Disponibilidad|Detección de fallos: Aunque el diagrama no lo muestra explícitamente, para garantizar que el sistema esté siempre disponible, debe haber mecanismos de monitoreo que detecten si algún componente falla y se encarguen de la recuperación.|
| |Recuperación de fallos: Si el módulo de catálogo falla, se deberían implementar tácticas como la reintentos de operaciones o el uso de réplicas de componentes para asegurar que la consulta se complete exitosamente.|

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| Patrón de Creación: Fábrica (Factory)| La acción de "Despliegue módulo de catálogo" podría implicar el uso de un patrón de fábrica para crear o instanciar la vista del catálogo dinámicamente, según el usuario o los datos a mostrar. Esto abstrae la lógica de creación y hace el sistema más flexible y fácil de mantener. | Disponibilidad|
|Patrón de Comportamiento: Cadena de Responsabilidad (Chain of Responsibility) |El flujo secuencial de "Inicio de sesión" -> "Usuario autenticado" -> "Acceso módulo" sugiere que cada paso es una responsabilidad diferente. Si un paso falla, la ejecución podría detenerse o pasarse a un manejador de errores. Cada paso es una unidad de procesamiento que sabe qué hacer a continuación. | Latencia|

---

## Razonamiento sobre decisiones arquitectónicas
El diseño arquitectónico detrás de este flujo está fuertemente enfocado en la experiencia del usuario y el cumplimiento del SLO de latencia (menos de 2 segundos).

* Descomposición en Módulos (Modularidad): La arquitectura probablemente sigue un enfoque de microservicios o una arquitectura en capas. El diagrama muestra claramente que la funcionalidad está dividida en módulos distintos ("Módulo de catálogo"), lo que facilita el desarrollo, las pruebas y el escalado de componentes de forma independiente. Esta modularidad es clave para aislar la funcionalidad de consulta del catálogo y optimizarla sin afectar otras partes del sistema.

 * Persistencia de Datos: Para cumplir con el requisito de que el catálogo esté actualizado en tiempo real, se requiere una decisión arquitectónica sobre la base de datos. Se podría optar por una base de datos de baja latencia o una caché en memoria (In-Memory Cache) que almacene una copia del catálogo. Cada vez que haya una actualización en el catálogo, se podría invalidar la caché para garantizar la frescura de los datos, lo que permite que el despliegue del catálogo sea muy rápido.

* Estrategia de Carga (Loading Strategy): La arquitectura probablemente implementa un enfoque de carga diferida (Lazy Loading) o precarga (Eager Loading). La decisión sobre cuál usar depende de la cantidad de datos en el catálogo. Si el catálogo es muy grande, se podría cargar solo una parte (paginación), lo que reduciría la latencia. Si el catálogo es de un tamaño manejable, la precarga podría ser una opción para tener la información disponible de inmediato.

