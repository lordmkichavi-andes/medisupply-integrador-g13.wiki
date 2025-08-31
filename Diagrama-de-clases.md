# Documentación de Diagrama

| Campo                                | Descripción |
|--------------------------------------|-------------|
| **Proyecto**                         |       MediSupply     |
| **ID**                               |     VI-001        |
| **Elaboración**                      |      Equipo 13       |
| **Versión**                          |       1.0      |
| **Vista**                            |  Información |
| **Modelo**                           |      Diagrama de clases|

---
| Diagrama |
|----------|
| ![MediSupply](https://github.com/user-attachments/assets/00bc24f5-1c36-4137-ac0f-048797104f7c) |


## Documentación de Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad | El diagrama muestra una jerarquía de roles de usuario (Admin, Supervisor, Seller, Client) que hereda de una clase base User. |
| | Autenticación y Autorización: La jerarquía de roles indica que se aplicarán controles de acceso basados en roles (RBAC). Esto es una táctica clave para la seguridad. Los métodos como _create_sales_plan, _add_product, y _get_report_by_seller_id en las clases de usuario con roles específicos sugieren que solo ciertos roles tienen permiso para realizar estas acciones. Por ejemplo, solo un Admin puede crear usuarios (_create_users_file), y un Supervisor puede crear un plan de ventas (_create_sales_plan). |
| | Encapsulamiento de Datos: La mayoría de los atributos de las clases son privados o protegidos, lo cual es una práctica estándar para proteger la integridad de los datos. |
| Integración |La integración se maneja principalmente a través de las relaciones entre las clases. |
| | Acoplamiento Flexible: El diagrama presenta un acoplamiento razonable. Por ejemplo, SalePlan tiene una referencia al User (el vendedor), y Visit tiene una referencia a SaleRoute. Esto significa que los componentes se comunican entre sí, pero la dependencia no parece ser excesivamente rígida, lo que facilita la modificación de un componente sin afectar drásticamente a otros.|
| |Identificadores Únicos: El uso de atributos como _provider_id, _product_id, _client_id, y _visit_id asegura la identificación unívoca de las entidades. Esto es fundamental para que diferentes partes del sistema se refieran a los mismos datos sin ambigüedad.|
| Confidencialidad |La confidencialidad está intrínsecamente ligada a la seguridad. |
| |Control de Acceso: Las mismas tácticas de seguridad (RBAC) mencionadas anteriormente también aseguran la confidencialidad. Un Client no tiene acceso a la información de los productos de un Provider, y un Seller no puede ver los datos de los planes de venta de otros vendedores a menos que un Admin o Supervisor lo permita. |
| |Separación de Responsabilidades: Las clases están diseñadas para manejar diferentes tipos de datos. Por ejemplo, la clase VisualEvidence está separada de Visit, lo que sugiere que la información delicada (como imágenes de evidencia) puede ser gestionada de forma distinta, posiblemente con un nivel de acceso más estricto. |
| Escalabilidad | División de Responsabilidades: El diagrama está bien compartimentado. Clases como SalePlan, Visit, y DeliveryRoute gestionan flujos de trabajo específicos. Esta separación de responsabilidades  es una táctica clave para la escalabilidad. Si una parte del sistema (por ejemplo, DeliveryRoute) se vuelve un cuello de botella, puede ser optimizada o escalada de forma independiente. |

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| Patrón de Creación: Fábrica (Factory)| La presencia de métodos como _create_users_file en la clase Admin y _create_sales_plan en la clase Supervisor sugiere que se podría estar utilizando un patrón de Fábrica para la creación de objetos complejos. En lugar de instanciar directamente los objetos User o SalePlan, se delega la creación a una clase especializada o un método. | Seguridad |
|Patrón Estructural: Adaptador (Adapter) |La clase Vehicle está relacionada con DeliveryRoute a través de asociaciones, pero no hay herencia directa. Esto podría indicar que Vehicle es una clase que encapsula la lógica para manejar diferentes tipos de vehículos, actuando como un Adaptador entre la ruta de entrega y los detalles específicos del vehículo. | Escalabilidad |
| Patrón de Comportamiento: Estrategia (Strategy) |La clase Product tiene una relación con una enumeración Category. Esto nos permite implementar  el patrón de Estrategia, donde el comportamiento de la sugerencia de un producto podría variar según su categoría (MEDICATION, SURGICAL_SUPPLIES, etc.). Cada categoría podría representar una estrategia diferente. | Mantenibilidad, escalabilidad |

---

## Razonamiento sobre decisiones arquitectónicas

La arquitectura propuesta para MediSupply tiene un diseño orientado en los conceptos del negocio de MediSupply. Las clases reflejan directamente las entidades y procesos del mundo real, por lo cual se propone seguir con la arquitectura orientada al dominio (Domain Driven Design), para así asegurar la mayor fidelidad posible con las necesidades del cliente, por ello se hace uso de:
* **Entidades**: Clases como Product, Client, Provider, Visit, y OrderLine son entidades con atributos únicos y un ciclo de vida definido.
* **Agregados**: Se pueden identificar agregados, grupos de entidades que se tratan como una unidad. Por ejemplo, Visit podría ser un agregado que incluye VisualEvidence y Findings. Esto asegura la integridad de los datos dentro de un contexto coherente.
* **Servicios de Dominio:** Métodos como _get_seller_products en la clase Client sugieren la existencia de servicios de dominio que coordinan la lógica entre múltiples entidades, reflejando las interacciones del negocio.

Adicionalmente, a arquitectura incluye un modelo de roles bien definido para la gestión de usuarios, lo que es una decisión crucial para la seguridad y la funcionalidad.

* **Patrón de Composición/Herencia**: La herencia de la clase base User a roles como Admin, Supervisor, y Seller es una decisión de diseño para evitar la duplicación de código y establecer una jerarquía clara. Esto simplifica la gestión de permisos y el acceso a funcionalidades específicas.
* **Separación de Responsabilidades**: Cada rol tiene métodos y atributos que le son propios, lo que asegura que las responsabilidades de los usuarios estén bien separadas. Por ejemplo, Admin tiene la responsabilidad de la creación de usuarios, mientras que Supervisor se enfoca en la gestión de ventas y reportes.

Esta arquitectura no solo responde a los requisitos funcionales del prototipo, sino que también está diseñada para escalar y evolucionar conforme crezcan las necesidades del negocio.

