# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VI-003        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            |  Información |
| **Modelo**                           |      Diagrama de estado|

---
## ASR Asociado

[ASR de escalabilidad](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/ASR-semana-5#asr-esc-01-)

---
## Diagrama
| Diagrama |
|----------|
| <img width="1132" height="271" alt="MediSupply-Escalabilidad drawio" src="https://github.com/user-attachments/assets/38658dbb-3777-434e-93dd-3a5a1ec24c03" />  |


## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Escalabilidad| Clonación de servicios: La táctica principal es la clonación de instancias de servicio. El diagrama muestra que al detectar un "Aumento de solicitudes," el sistema pasa a un estado de "Procesamiento de carga alta" y, posteriormente, a "Escalamiento servicio". Esto implica que se están creando o aprovisionando nuevas instancias del servicio para distribuir la carga y manejar el aumento de tráfico.|
| |PDistribución de carga: Se utiliza un balanceador de carga que distribuye las solicitudes entrantes entre las instancias disponibles. Este componente es esencial para que la clonación de servicios sea efectiva, ya que dirige el tráfico de manera equitativa a través de todos los nodos activos.. |
---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| Patrón de Comportamiento: Observador (Observer)|El sistema podría utilizar este patrón para monitorear el tráfico. Un "observador" podría estar escuchando el número de solicitudes por segundo. Cuando se detecta un aumento (el evento observado), se activa un "manejador" que inicia el proceso de escalamiento. | Escalabilidad|
|Patrón Estructural: Balanceador de Carga (Load Balancer)|Aunque no se muestra explícitamente, es un componente crítico. Este patrón distribuye las peticiones entre los diferentes nodos del servicio de productos, asegurando que la carga se maneje de manera eficiente y que ningún servidor se sature. | Escalabilidad|
|Patrón de Despliegue: Escalado Automático (Autoscaling) |Este patrón es la base del flujo. La transición de "Procesamiento de carga alta" a "Escalamiento servicio" representa un sistema que puede agregar o remover recursos de forma automática para satisfacer la demanda, sin intervención manual. |Escalabilidad |

---

## Razonamiento sobre decisiones arquitectónicas
La arquitectura detrás de este flujo está diseñada para ser elástica y resiliente ante fluctuaciones de la demanda.

* Arquitectura de Microservicios: El hecho de que se pueda escalar un "módulo de productos" de forma independiente sugiere una arquitectura de microservicios. Cada microservicio puede tener su propio ciclo de vida y escalabilidad, lo que permite que el sistema responda de manera granular a las necesidades de carga de cada componente. Si solo aumenta la carga en el módulo de productos, no es necesario escalar todo el sistema, lo que optimiza el uso de recursos.

* Cómputo sin estado (Stateless Computing): Para que el escalamiento sea sencillo, los servidores que atienden las solicitudes deben ser sin estado (stateless). Esto significa que no almacenan información de la sesión del usuario. De esta manera, cualquier instancia puede procesar cualquier solicitud, y el balanceador de carga no tiene que preocuparse por dirigir a un usuario a una instancia específica.

* Infraestructura como código (IaC): Para que el "Escalamiento servicio" sea automático y rápido, la arquitectura probablemente se basa en la Infraestructura como Código (IaC). Esto permite definir la infraestructura con scripts, lo que facilita el aprovisionamiento de nuevas máquinas virtuales o contenedores de manera programática, en respuesta a la carga de trabajo.