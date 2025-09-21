Se observa la consola de AWS CloudFormation mostrando el estado actual de las pilas (stacks) desplegadas para el experimento de confidencialidad. Se pueden ver dos pilas principales: ExperimentoStackV5 con estado UPDATE_COMPLETE (actualización completada) , y CDKToolkit. La pila ExperimentoStackV5 está seleccionada y representa la infraestructura principal del experimento que incluye los recursos de AWS necesarios como Cognito User Pool, Lambda Authorizer, API Gateway, y ECS Fargate. 

<img width="1703" height="250" alt="image" src="https://github.com/user-attachments/assets/fb80a582-676c-4c2d-b75a-5a4dec44778b" />

Se muestra la consola de AWS Lambda con los detalles de la función, que es el autorizador Lambda implementado para el experimento de confidencialidad. Se observa que la función está conectada a un API Gateway como se muestra en el diagrama de arquitectura, estableciendo la integración entre el autorizador Lambda y el gateway para interceptar y validar todas las solicitudes antes de permitir el acceso a los recursos protegidos. 

<img width="1660" height="400" alt="image" src="https://github.com/user-attachments/assets/004ba309-1e2b-49ec-80e4-25444fba2167" />

Se muestra la consola de Amazon Cognito con el User Pool experimento-user-pool-v5 que contiene 4 usuarios creados específicamente para el experimento de confidencialidad. Los usuarios configurados son: remote@medisupply.com, user.ca@medisupply.com, admin@medisupply.com, y user.ny@medisupply.com, todos con estado "Confirmado" y "Habilitado" para poder autenticarse en el sistema. Cada usuario tiene su correo electrónico verificado y muestra identificadores únicos generados por Cognito. Esta configuración permite probar diferentes perfiles de usuario durante las validaciones del experimento, incluyendo usuarios regulares de diferentes regiones (NY, CA), usuarios remotos, y administradores, cada uno con diferentes niveles de acceso y restricciones geográficas según los parámetros definidos en el Lambda Authorizer para validar los controles de confidencialidad del sistema MediSupply.

<img width="1708" height="400" alt="image" src="https://github.com/user-attachments/assets/4737f3a9-9fd0-4b16-9e88-a78ddc2ba9af" />

En esta imagen del API Gateway se observa la infraestructura de endpoints, mostrando el "Experimento API V5" con una estructura completa de recursos que incluye la ruta raíz / y los endpoints /admin/dashboard, /secure/data, y /test, todos configurados con métodos GET. El el endpoint /test funcionara durante las pruebas exitosas de validación del experimento, demostrando que la integración entre el API Gateway y el Lambda Authorizer está operativa y puede procesar requests, validar tokens de Cognito, y retornar respuestas autorizadas correctamente. La infraestructura base del API Gateway cumplió su función principal de servir como punto de entrada controlado para el sistema de confidencialidad, interceptando todas las solicitudes y enviándolas al autorizador Lambda para su validación antes de permitir el acceso a los recursos protegidos.

<img width="1405" height="500" alt="image" src="https://github.com/user-attachments/assets/66eafe19-58a3-48c3-8693-60d86edc5faa" />

Se observa el registro detallado y exitoso de todas las ejecuciones del Lambda Authorizer durante el experimento de confidencialidad. Los logs muestran múltiples eventos procesados correctamente, incluyendo la detección de tokens, la validación de perfiles de usuario, y las decisiones de autorización con resultados "allow". Se pueden observar los REQUEST IDs únicos para cada transacción, duraciones de ejecución entre 1.59ms y 3.00ms, y el uso eficiente de memoria (512 MB asignados, 80 MB utilizados), confirmando que el Lambda Authorizer está procesando exitosamente todas las solicitudes de validación sin errores, generando logs de auditoría completos para cada decisión de acceso, y manteniendo la trazabilidad requerida para el cumplimiento de los requisitos de confidencialidad del sistema MediSupply.

<img width="1698" height="500" alt="image" src="https://github.com/user-attachments/assets/d14b3f9f-fa09-4ca1-bf3b-eaec90e944a2" />

Datos de Reportes del Sistema MediSupply
La tabla muestra registros de reportes generados en el sistema consultados, con información detallada de clientes. Cada reporte incluye un identificador único, datos del cliente (ID, nombre, región), el usuario propietario (con emails como user.la@medisupply.com, user.ny@medisupply.com, admin@medisupply.com), timestamp de creación, entre otros. Estos reflejan la estructura de datos que el experimento de confidencialidad está protegiendo a través del endpoint /reports/query.

<img width="1027" height="339" alt="image" src="https://github.com/user-attachments/assets/69bff15a-dd1c-475b-809e-00c88d1ddf1b" />

Validación del Sistema de Confidencialidad
Se demuestra la validación exitosa del sistema de control de acceso en el experimento de confidencialidad. Demuestra que la arquitectura de autorización contextual está operativa, permitiendo el acceso a datos sensibles de reportes mediante autenticación basada en tokens JWT. El sistema valida la identidad del usuario (demo.24x7.user.jwt) y autoriza la consulta de información, confirmando que los controles de confidencialidad están funcionando segun los fines del experimento. Esta prueba conceptual valida que el endpoint protegido puede ser accedido de manera segura cuando se cumplen los criterios de autorización establecidos, representando un caso de uso exitoso del experimento de confidencialidad en un escenario de consulta de datos.

<img width="1306" height="913" alt="image" src="https://github.com/user-attachments/assets/a0aef7a4-a1d6-4369-8855-708f24165d5d" />


