-----

# **Diseño de Experimento: Confidencialidad**

## **Introducción**

| Título del Experimento | Validación de Controles de Acceso Contextual para la Confidencialidad de Datos. |
| :--- | :--- |
| **Propósito del Experimento** | Validar la implementacion de forma robusta y eficiente reglas de negocio dinámicas para proteger la confidencialidad de la información, probando si puede denegar el acceso basándose en el **contexto de la solicitud (horario y ubicación geográfica)**. |
| **Resultados Esperados** | \* El sistema debe denegar el acceso si la solicitud se realiza fuera del horario laboral establecido (ej. 9:00 - 17:00). * El sistema debe denegar si la solicitud proviene de una dirección IP no autorizada. * El sistema debe permitir el acceso solo cuando el usuario está autenticado, la solicitud cumple con el contexto permitido y consulta recursos de su propiedad. * Cada intento de acceso debe quedar registrado para fines de auditoría. |
| **Recursos Requeridos** | **Cloud:** AWS CLI, Docker. **Servicios AWS:** * Amazon Cognito * AWS Lambda (como Autorizador) * Amazon API Gateway * Amazon ECS con AWS Fargate * Amazon RDS * Amazon CloudWatch |
| **Elementos de Arquitectura Involucrados** | **Componentes:** API Gateway, Autorizador Lambda, Microservicio de Reportes, Base de Datos RDS, Cognito User Pool. **Artefactos:** `reportes.py`, `auth.py` (lógica del autorizador). **Hardware:** Infraestructura gestionada por AWS (Fargate, Lambda, RDS). |
| **Esfuerzo Estimado** | **36 horas**. |

-----

## **Hipótesis**

| Elemento | Descripción |
| :--- | :--- |
| **Punto de Sensibilidad** | La integración de un **Autorizador Lambda** con el **API Gateway** para validar el contexto de seguridad antes de invocar un microservicio en **ECS Fargate**. Se busca determinar si esta capa de autorización desacoplada puede aplicar reglas dinámicas de manera eficiente sin introducir una latencia inaceptable. |
| **Historia de Arquitectura** | Como vendedor de MediSupply autorizado a solicitar reportes sensibles, quiero consultar, durante el horario laboral y desde el módulo de consulta de clientes de la aplicación móvil de MediSupply, la información de los clientes institucionales que tengo asignados. En condiciones normales de operación, el sistema debe recuperar y mostrar la información autorizada de forma ágil, optimizando las consultas a la base de datos, y debe denegar toda consulta no autorizada y prevenir el acceso a datos sensibles, garantizando que el 100% de las veces no se permitan accesos no autorizados. |
| **Issue asociado** | [Issue 66](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/66) |
| **Nivel de Incertidumbre** | **Medio**. La incertidumbre radica en la **correcta orquestación, configuración de permisos (IAM) y el impacto en el rendimiento** del flujo completo: `API Gateway` -\> `Autorizador Lambda` -\> `VPC Link` -\> `ECS Fargate`. |

-----

## **Estilos de Arquitectura**

| Estilos de Arquitectura | Análisis |
| :--- | :--- |
| **Microservicios** | La arquitectura aísla la lógica de negocio en componentes independientes desplegados en Fargate. Esto permite aplicar políticas de seguridad granulares sin afectar a otros servicios. |
| **Favorece:** | **Seguridad:** El aislamiento del servicio de `Reportes` permite aplicar reglas de autorización estrictas y específicas, reforzando la confidencialidad. **Mantenibilidad:** Las reglas de acceso contextual se centralizan en un componente desacoplado (Autorizador Lambda), facilitando su modificación sin redesplegar el servicio de negocio. |
| **Desfavorece:** | **Latencia:** La comunicación en red entre los componentes introduce una latencia adicional, cuyo impacto es uno de los puntos a medir en el experimento. |

-----

## **Tácticas de Arquitectura**

| Táctica | Descripción de la Aplicación en el Experimento |
| :--- | :--- |
| **Identificar Actores** | Se utiliza **Amazon Cognito** para gestionar las identidades de los usuarios y emitir un token JWT que los identifica de forma única. |
| **Autorizar Acciones** | Se implementa un control de acceso dinámico. El **API Gateway** utiliza un **Autorizador Lambda** para ejecutar lógica personalizada que valida el token, la hora y la IP antes de permitir o denegar el acceso. |
| **Mantener Pista de Auditoría** | Todas las decisiones de acceso se registran en **Amazon CloudWatch Logs**, creando un registro inmutable para auditoría. |

-----

## **Listado de Componentes**

| Componente | Propósito | Tecnología Asociada |
| :--- | :--- | :--- |
| **Amazon API Gateway** | Expone un endpoint seguro de reportes y se integra con el autorizador para proteger el recurso. | AWS API Gateway |
| **AWS Lambda (Autorizador)** | Ejecuta la lógica de autorización personalizada para validar el contexto de la solicitud (token, hora, IP). | AWS Lambda |
| **Amazon Cognito** | Actúa como el proveedor de identidad, gestionando la autenticación de los usuarios y emitiendo los tokens JWT. | AWS Cognito |
| **Microservicio Reportes** | Contiene la lógica para generar el reporte específico, validando la propiedad de los datos contra la base de datos. | Python/Flask, Docker, ECS Fargate |
| **Amazon RDS** | Almacena los datos necesarios para generar el reporte y las relaciones entre usuarios y sus datos. | PostgreSQL |

-----

## **Listado de Conectores**

| Conector | Comportamiento Deseado en el Experimento | Tecnología Asociada |
| :--- | :--- | :--- |
| **Solicitud HTTPS/TLS** | Recibir la solicitud del cliente de forma segura, cifrando el token JWT y los datos en tránsito hacia el API Gateway. | HTTPS/TLS 1.2+ |
| **Invocación del Autorizador** | Pasar de forma síncrona el contexto de la solicitud desde el API Gateway al Autorizador Lambda y recibir una política de IAM (`Allow`/`Deny`). | Integración AWS API Gateway-Lambda |
| **Enrutamiento a Backend** | Una vez autorizado, dirigir de forma segura el tráfico desde el API Gateway hasta el microservicio en una subred privada. | AWS VPC Link |
| **Consulta a Base de Datos** | Permitir al microservicio `Reportes` realizar consultas seguras a la base de datos para obtener la información necesaria. | Conexión TCP/IP (SQL) |

-----

## **Tecnologías**

| Requisito | Tecnología Asociada |
| :--- | :--- |
| **Lenguaje de Programación** | Python |
| **Framework de Desarrollo** | Flask |
| **Plataforma de Despliegue** | Amazon ECS con AWS Fargate |
| **Base de Datos** | Amazon RDS para PostgreSQL |
| **Autenticación/Autorización**| Amazon Cognito, AWS Lambda |
| **Herramientas de Análisis** | Postman, Amazon CloudWatch Logs |

-----

## **Distribución de Trabajo (Esfuerzo Total: 36 Horas)**

Incluye el tiempo de desarrollo de los componentes y la configuracion necesaria para la inherente a la configuración, depuración y las pruebas en el entorno de nube. 

| Integrante | Tareas a Realizar | Esfuerzo Estimado |
| :--- | :--- | :--- |
| **1. Javier Fajardo** | Configuración del proveedor de identidad (Cognito) y desarrollo de la lógica de autorización personalizada en el Autorizador Lambda. | **9 horas** |
| **2. Andres Renteria** | Desarrollo y contenerización (Docker) del microservicio de negocio, incluyendo la lógica de acceso a datos. | **9 horas** |
| **3. Margarita Villafañe**| Aprovisionamiento de la infraestructura, incluyendo la base de datos (RDS) y la plataforma de cómputo para contenedores (ECS Fargate). | **9 horas** |
| **4. Joyce Blancos**| Configuración del API Gateway, integración de todos los componentes y ejecución del plan de pruebas para validar los escenarios. | **9 horas** |