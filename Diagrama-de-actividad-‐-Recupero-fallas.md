# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VI-004        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            |  Información |
| **Modelo**                           |      Diagrama de estado|

---
## ASR Asociado

[ASR de disponibilidad](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/ASR-semana-5#asr-disp-01-)

---
## Diagrama
| Diagrama |
|----------|
| <img width="1132" height="271" alt="MediSupply-Disponibilidad drawio" src="https://github.com/user-attachments/assets/697d280e-b6cc-4360-ace1-2e027430496e" /> |



## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Disponibilidad| Detección de fallos: La primera táctica es la detección de una "Falla de Nodo". El sistema debe contar con un mecanismo de monitoreo constante que identifique cuando un componente crítico deja de responder o está inestable.|
| |Failover (Conmutación por error): La transición de "Operación con nodo caído" a "Operación apuntando al nuevo nodo" representa la táctica de failover. Si un nodo primario falla, el sistema conmuta automáticamente a un nodo de respaldo o a una réplica. |
| | Redirección de tráfico: La acción de "Redirección a nuevo nodo" es una táctica específica de failover. En lugar de mostrar un error al usuario, el sistema redirige transparentemente las solicitudes a una instancia de servicio que todavía está en funcionamiento, asegurando la continuidad del servicio.|
| | Recuperación total: El estado final de "Servicio restaurado" indica que el sistema ha vuelto a una operación normal y ha logrado recuperarse completamente, lo que cumple con la métrica del ASR de disponibilidad. |

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| Patrón de Comportamiento: Circuito Cortado (Circuit Breaker)|ste patrón es ideal para la detección de fallos. Un circuit breaker puede envolver las llamadas al servicio de un nodo. Si la llamada falla un número determinado de veces, el circuit breaker "se abre", impidiendo futuras llamadas a ese nodo y enviando las solicitudes a una réplica activa. Esto evita que las llamadas sigan fallando y sature el sistema.| Disponibilidad|
|Patrón Estructural: Balanceador de Carga (Load Balancer)|Aunque no se muestra explícitamente, es un componente crítico. Este patrón distribuye las peticiones entre los diferentes nodos del servicio de productos, asegurando que la carga se maneje de manera eficiente y que ningún servidor se sature. | Disponibilidad|
|Patrón Estructural: Balanceador de Carga (Load Balancer)Este componente es fundamental para la redirección del tráfico. Un balanceador de carga no solo distribuye la carga entre los nodos activos, sino que también detecta fallos. Cuando un nodo falla, el balanceador deja de enviarle tráfico y lo redirige a los nodos saludables. |DisponibilidadDisponibilidad|

---

## Razonamiento sobre decisiones arquitectónicas
Las decisiones arquitectónicas detrás de este flujo están diseñadas para crear un sistema robusto y tolerante a fallos.

* Arquitectura distribuida: El diagrama implica que el sistema no es monolítico, sino que está compuesto por múltiples nodos o instancias. Esto permite que la falla de un solo componente no derribe todo el sistema. Esta es la base para lograr la alta disponibilidad.

* Redundancia: La existencia de un "nuevo nodo" al que se redirige el tráfico implica que se ha implementado la redundancia. Esto significa que existen copias o réplicas del servicio listas para tomar el control en caso de una falla. Sin redundancia, la recuperación no sería posible.

* Monitoreo y Probes de Salud (Health Probes): Para que el failover funcione, la arquitectura debe incluir un servicio de monitoreo que ejecute pruebas de salud periódicas (health probes) en cada nodo. Si una de estas pruebas falla, el sistema desencadena la "Falla de Nodo" y el proceso de recuperación, garantizando que el sistema sea proactivo en su respuesta a las fallas.