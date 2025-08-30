# Diseño experimento

## Introducción
| Titulo del experimento | Validación de integridad y confidencialidad en el acceso a los datos.|
|------------------------|----------------------------------------------------------------------|
| Propósito del experimento​ | Validar que el sistema garantiza la integridad y confidencialidad a los diferentes tipos de datos presentes en el sistema, asegurando que solo el cliente autenticado y con el rol necesario pueda manipularos, incluso en caso de intento de intercepción de tokens JWT. ​ |
| Resultados esperados​ | * El sistema debe rechazar cualquier intento de manipulación de datos a los cuales no se debería tener acceso utilizando tokens JWT interceptados.​ |
| | *  El sistema debe permitir únicamente al cliente autenticado manipular los datos a la que tiene acceso con su rol, preservando la confidencialidad y seguridad de la información. |
| Recursos requeridos​ | Hardware: máquina local con al menos 8 GB de RAM.​|
| | Software: Python 3.x, Flask, SQLAlchemy con SQLite, OpenSSL, Requests.​|
| |Certificados SSL: Generados con OpenSSL para las conexiones HTTPS. |
| Elementos de arquitectura involucrados​ | Microservicios:  API Gateway, Autorizador, Gestor de Usuarios.​ |
| | Base de Datos: SQLAlchemy con SQLite para almacenar la información del cliente.​ |
| | Seguridad: tokens JWT para autenticación y autorización, certificados SSL para la seguridad en la transmisión de datos.​ |
| |Esfuerzo estimado​| 48 horas, 12 horas persona.​ |


## Hipótesis
<!-- Acá va la hipótesis -->

## Estilos de arquitectura
| Estilos de Arquitectura  asociados ​al experimento | Análisis​ |
|---------------------------------------------------|----------|
| Microservicios​ | |

