-----

# **Diseño de Experimento: Confidencialidad**

## **Introducción**

| Título del Experimento | Validación de Controles de Acceso Contextual para la Confidencialidad de Datos. |
| :--- | :--- |
| **Propósito del Experimento** | Validar que la arquitectura puede aplicar de forma robusta y eficiente reglas de negocio dinámicas para proteger la confidencialidad de la información, probando si el sistema puede denegar el acceso basándose en el **contexto de la solicitud (horario y ubicación geográfica)**. Esto aborda una incertidumbre de implementación real y cumple con el ASR-CONF-01. |
| **Resultados Esperados** | \* El sistema debe denegar (**403 Forbidden**) el acceso si la solicitud se realiza fuera del horario laboral establecido (ej. 9:00 - 17:00).\<br\> \* El sistema debe denegar (**403 Forbidden**) si la solicitud proviene de una dirección IP no autorizada.\<br\> \* El sistema debe permitir (**200 OK**) el acceso solo cuando el usuario está autenticado, la solicitud cumple con el contexto permitido y consulta recursos de su propiedad.\<br\> \* Cada intento de acceso debe quedar registrado en **Amazon CloudWatch** para fines de auditoría. |
| **Recursos Requeridos** | **Cloud:** AWS CLI, Docker.\<br\>**Servicios AWS:**\<br\> \* Amazon Cognito\<br\> \* AWS Lambda (como Autorizador)\<br\> \* Amazon API Gateway\<br\> \* Amazon ECS con AWS Fargate\<br\> \* Amazon RDS (PostgreSQL)\<br\> \* Amazon CloudWatch |
| **Elementos de Arquitectura Involucrados** | **Componentes:** API Gateway, Autorizador Lambda, Microservicio de Reportes, Base de Datos RDS, Cognito User Pool. \<br\> **Artefactos:** `reportes.py`, `auth.py` (lógica del autorizador). \<br\> **Hardware:** Infraestructura gestionada por AWS (Fargate, Lambda, RDS). |
| **Esfuerzo Estimado** | **24 horas** (6 horas por cada uno de los 4 integrantes del equipo). |

-----

## **Hipótesis**

| Elemento | Descripción |
| :--- | :--- |
| **Punto de Sensibilidad** | La integración de un **Autorizador Lambda** con el **API Gateway** para validar el contexto de seguridad antes de invocar un microservicio en **ECS Fargate**. Se busca determinar si esta capa de autorización desacoplada puede aplicar reglas dinámicas de manera eficiente sin introducir una latencia inaceptable. |
| **Historia de Arquitectura** | Como arquitecto de MediSupply, cuando un usuario solicita un reporte sensible, quiero que el sistema aplique una cadena de validación: primero, verificando la identidad con **Cognito**, y segundo, validando el contexto (hora y IP) con un **Autorizador Lambda**, para asegurar la protección de datos mediante una defensa en profundidad. |
| **Nivel de Incertidumbre** | **Medio**. La incertidumbre radica en la **correcta orquestación, configuración de permisos (IAM) y el impacto en el rendimiento** del flujo completo: `API Gateway` -\> `Autorizador Lambda` -\> `VPC Link` -\> `ECS Fargate`, un escenario de integración complejo que justifica la experimentación. |

-----

## **Estilos de Arquitectura**

| Estilos de Arquitectura | Análisis |
| :--- | :--- |
| **Microservicios** | La arquitectura aísla la lógica de negocio en componentes independientes desplegados en Fargate. Esto permite aplicar políticas de seguridad granulares sin afectar a otros servicios. |
| **Favorece:** | \<li\>**Seguridad:** El aislamiento del servicio de `Reportes` permite aplicar reglas de autorización estrictas y específicas, reforzando la confidencialidad.\</li\>\<li\>**Mantenibilidad:** Las reglas de acceso contextual se centralizan en un componente desacoplado (Autorizador Lambda), facilitando su modificación sin redesplegar el servicio de negocio.\</li\> |
| **Desfavorece:** | \<li\>**Complejidad Operativa:** Requiere una configuración cuidadosa de la integración y los permisos (IAM) entre varios servicios de AWS.\</li\>\<li\>**Latencia:** La comunicación en red entre los componentes introduce una latencia adicional, cuyo impacto es uno de los puntos a medir en el experimento.\</li\> |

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
| **Amazon API Gateway** | Expone un endpoint seguro (`/reportes/sensible`) y se integra con el autorizador para proteger el recurso. | AWS API Gateway |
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

## **Distribución de Trabajo (Esfuerzo Total: 24 Horas)**

| Integrante | Tareas a Realizar | Esfuerzo Estimado |
| :--- | :--- | :--- |
| **1. Especialista en Identidad y Seguridad** | \<li\>Configurar Cognito: Crear User Pool y 2 usuarios de prueba.\</li\>\<li\>Desarrollar el Autorizador Lambda: Escribir el código Python que valida JWT, horario y una lista blanca de IPs.\</li\> | **6 horas** |
| **2. Desarrollador de Backend** | \<li\>Desarrollar Microservicio Reportes: Crear la aplicación Flask con el endpoint y la lógica de consulta a la BD.\</li\>\<li\>Dockerizar la Aplicación y publicarla en Amazon ECR.\</li\> | **6 horas** |
| **3. Ingeniero de Infraestructura (DevOps)**| \<li\>Configurar RDS: Desplegar PostgreSQL, crear tablas e insertar datos de prueba.\</li\>\<li\>Desplegar ECS Fargate: Crear el clúster, la definición de tarea y el servicio para ejecutar el contenedor.\</li\> | **6 horas** |
| **4. Ingeniero de Integración y Pruebas** | \<li\>Configurar API Gateway: Crear la API, el endpoint, integrarlo con Fargate (vía VPC Link) y asociar el Autorizador Lambda.\</li\>\<li\>Ejecutar Pruebas y Validar: Usar Postman para simular todos los escenarios. Documentar resultados y latencias.\</li\> | **6 horas** |