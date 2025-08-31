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
| Elementos de arquitectura involucrados​ | Microservicios:  API Gateway, Autorizador, Usuarios, Validador​ |
| | Base de Datos: SQLAlchemy con SQLite para almacenar la información del cliente.​ |
| | Seguridad: tokens JWT para autenticación y autorización, certificados SSL para la seguridad en la transmisión de datos.​ |
| Esfuerzo estimado| 22 horas, 5.5 horas por persona.​ |

---

## Hipótesis
| **Elemento**                  | **Descripción**                                                                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**    | Deseamos analizar el correcto funcionamiento del sistema ante un posible ataque que intercepte el token de seguridad del usuario al modificar datos sensibles. Queremos asegurarnos de que el sistema pueda reaccionar adecuadamente ante un posible caso de suplantación. |
| **Historia de arquitectura** | Como usuario de la aplicación móvil de MediSupply (comercial o cliente institucional), cuando intento iniciar sesión con mis credenciales desde un entorno de producción normal y acceso remoto en distintas redes y ubicaciones, quiero que el sistema valide mis credenciales, aplique autenticación multifactor y asigne permisos según mi rol, para que se garantice que el 100% de las credenciales se transmitan cifradas mediante TLS 1.2 o superior, que la autenticación multifactor sea obligatoria, y que exista una precisión ≥ 99.9% en la asignación de roles y permisos. |
| **Issue asociado**           | [Issue 64](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/64) |                                                                                                                                      
| **Nivel de incertidumbre**   | Bajo  

---

## Estilos de arquitectura
| Estilos de Arquitectura  asociados ​al experimento | Análisis​ |
|---------------------------------------------------|----------|
| Microservicios​ | La adopción de microservicios en MediSuplly, proporciona una estructura modular y flexible que permite gestionar y escalar los servicios de MediSupllyde manera eficiente. Este estilo se caracteriza por dividir la aplicación en servicios pequeños e independientes, cada uno enfocado en una funcionalidad específica, a continuación, se presentan los atributos de calidad que favorece y desfavorece este estilo.​
|Favorece: |  ​* Seguridad: Al tener políticas de control de acceso los microservicios refuerza la seguridad, permitiendo la aplicación de reglas más estrictas según la funcionalidad y sensibilidad de los datos manejados por cada servicio.​|
| | * Escalabilidad: Cada microservicio puede escalarse de forma independiente, lo que permite asignar recursos donde más se necesitan sin desperdiciar capacidad en otras partes del sistema.​|
| |* Disponibilidad: Al estar los servicios desacoplados, un fallo en un microservicio no necesariamente afecta a otros. Esto permite que el sistema en su conjunto mantenga una alta disponibilidad, incluso si partes del sistema fallan.​|
| Desfavorece:​| Latencia: La comunicación entre microservicios a través de la red crea una latencia adicional, lo que puede afectar negativamente al sistema.​|
| | Usabilidad: La integración de funcionalidades distribuidas puede generar inconsistencias en la experiencia de usuario si no se gestionan adecuadamente, ya que cada microservicio puede tener comportamientos y respuestas diferentes.​ |

---

## Tácticas de Arquitectura asociadas al experimento​

| **Táctica**                     | **Descripción de aplicación en el diagrama**                                                                                                                                                                                               | 
|--------------------------------|-----------------------------------------------|
| Control de acceso por roles    | Se hace uso de esta táctica que permite restringir operaciones según el perfil del usuario. Se implementa mediante el componente **Autorizador**, que valida credenciales usando tokens JWT y aplica reglas de acceso. Se complementa con logs de auditoría para trazabilidad. Se implementa para garantizar que solo los usuarios autenticados y autorizados puedan modificar sus propios datos personales. |
| Cifrado en tránsito            | Se hace uso de esta táctica que protege la confidencialidad de los datos transmitidos entre cliente y servidor. Se implementa mediante el uso obligatorio de **HTTPS/TLS** en el login web y móvil. Las contraseñas se almacenan cifradas en la base de datos utilizando hash con salt. Se implementa para evitar que credenciales o tokens sean interceptados durante la transmisión y proteger la información sensible. |
| APIs REST (JSON/HTTPS)         | Se hace uso de esta táctica que permite integrar componentes mediante contratos bien definidos. Se implementa en el componente **Usuarios**, que expone endpoints para login, registro y recuperación de credenciales. El **Validador** verifica estructura y contenido antes de redirigir la solicitud. Se implementa para asegurar que las solicitudes sean válidas, estructuradas correctamente y seguras antes de ser procesadas. |

---

## Listado de componentes  involucrados en el experimento
| Componente | Propósito | Tecnología asociada | 
| ---------- | --------- | ------------------- |
| API Gateway​ | ​Centralizará el control de acceso y redirigirá solicitudes a los microservicios correspondientes. Autentica y autoriza a los usuarios mediante tokens.​ | Python/Flask,SQL​ |
| Autorizador |Emitirá y validará los tokens JWT para controlar el acceso de los usuarios a los recursos, es decir implementará la autenticación de usuarios con JWT para asegurar la emisión y verificación seguras de los tokens.​  | Python/Flask,SQL​ |
| Usuarios |Verifica que el usuario que realiza la solicitud es el propietario de los datos antes de permitir cualquier modificación y garantizará la integridad de los datos a través de pruebas de seguridad.  |Python/Flask,SQL​ | 
| Validador | Tomará los datos suministrados por el usuario y los validará, permitiendo identificar si el rol del usuario suministrado le permite tener acceso a los datos que desea manipular | Python/Flask,SQL​  |

---

## Listado de conectores  involucrados en el experimento​

| **Conector**             | **Comportamiento deseado en el experimento**                                                                                                                                               | **Tecnología Asociada**     |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| Solicitud de ingreso     | Se espera que este conector reciba las credenciales del usuario desde el portal web o aplicación móvil, y las dirija al componente **Autorizador** para iniciar el proceso de autenticación. | Python/Flask, HTTPS/TLS      |
| Validación de datos      | Se espera que este conector verifique la estructura y contenido de las credenciales antes de enviarlas al servicio correspondiente. El componente **Validador** filtra y asegura la integridad de la solicitud. | Python/Flask, JSON           |
| Consulta usuario         | Se espera que este conector permita al **Autorizador** consultar los datos del usuario en la base de datos para validar identidad y permisos antes de emitir el token JWT.                   | Python/Flask, SQLAlchemy     |
| Enrutamiento seguro      | Se espera que este conector dirija la solicitud autenticada hacia el servicio **Usuarios**, garantizando que solo usuarios válidos accedan a operaciones sensibles.                          | Flask, JWT, HTTPS/TLS        |
| Gestión de datos         | Se espera que este conector permita al servicio **Usuarios** modificar los datos personales del cliente autenticado, validando que la operación corresponde al propietario de los datos.     | Python/Flask, SQLAlchemy     |
| Gestión de sesión        | Se espera que este conector permita al componente **Health Monitor** verificar el estado de la sesión activa y activar alertas en caso de inconsistencias o fallos.                          | Python/Flask, JWT            |
| checkStatus              | Se espera que este conector ejecute chequeos periódicos entre **Health Monitor** y el servicio **Usuarios**, asegurando disponibilidad y respuesta ante fallos.                             | Python/Flask, SQLAlchemy     |

---
## Tecnologías
| Requisito | Tecnología asociada |
| --------- | ------------------- |
|Lenguajes  de programación​ | Python |
| Plataforma de despliegue​ | Despliegue local, el experimento se llevará a cabo en un entorno local​ |
| Bases de datos​ | SQLite​ | 
| Herramientas de análisis​ |  Postman | 
| Librerías | OpenSSL, Requests​, PyJWT |
| Frameworks de desarrollo​ | Flask |

---
## Distribución de trabajo

| **Integrante**        | **Tareas a realizar asociadas al experimento**                                                                                                                                                          | **Esfuerzo Estimado** |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| Joyce Blanco          | Configurar la autenticación con JWT, asegurando que los tokens sean emitidos y validados correctamente, y que no puedan ser reutilizados por actores no autorizados.                                   | 5.5 horas              |
| Margarita Villafañe   | Implementar la lógica de modificación de datos personales, garantizando que solo el cliente autenticado pueda acceder y alterar su propia información.                                                  | 5.5 horas              |
| Andrés Rentería       | Desarrollar el API Gateway, gestionando el enrutamiento seguro hacia los microservicios, y asegurar la comunicación cifrada mediante certificados SSL.                                                  | 5.5 horas              |
| Javier Fajardo        | Simular intentos de suplantación mediante tokens interceptados y validar que el sistema rechaza correctamente las solicitudes no autorizadas, preservando la integridad y confidencialidad de los datos. | 5.5 horas              |