Se observa la consola de AWS CloudFormation mostrando el estado actual de las pilas (stacks) desplegadas para el experimento de confidencialidad. Se pueden ver dos pilas principales: ExperimentoStackV5 con estado UPDATE_COMPLETE (actualización completada) , y CDKToolkit. La pila ExperimentoStackV5 está seleccionada y representa la infraestructura principal del experimento que incluye los recursos de AWS necesarios como Cognito User Pool, Lambda Authorizer, API Gateway, y ECS Fargate. 

<img width="1703" height="250" alt="image" src="https://github.com/user-attachments/assets/fb80a582-676c-4c2d-b75a-5a4dec44778b" />

Se muestra la consola de AWS Lambda con los detalles de la función ExperimentoStackV5-MediSupplyAuthorizerReal416CD60-tyHmdTxVMolQ, que es el autorizador Lambda implementado para el experimento de confidencialidad. Se observa que la función está conectada a un API Gateway como se muestra en el diagrama de arquitectura, estableciendo la integración entre el autorizador Lambda y el gateway para interceptar y validar todas las solicitudes antes de permitir el acceso a los recursos protegidos. 

<img width="1660" height="400" alt="image" src="https://github.com/user-attachments/assets/004ba309-1e2b-49ec-80e4-25444fba2167" />

Se muestra la consola de Amazon Cognito con el User Pool experimento-user-pool-v5 que contiene 4 usuarios creados específicamente para el experimento de confidencialidad. Los usuarios configurados son: remote@medisupply.com, user.ca@medisupply.com, admin@medisupply.com, y user.ny@medisupply.com, todos con estado "Confirmado" y "Habilitado" para poder autenticarse en el sistema. Cada usuario tiene su correo electrónico verificado y muestra identificadores únicos generados por Cognito. Esta configuración permite probar diferentes perfiles de usuario durante las validaciones del experimento, incluyendo usuarios regulares de diferentes regiones (NY, CA), usuarios remotos, y administradores, cada uno con diferentes niveles de acceso y restricciones geográficas según los parámetros definidos en el Lambda Authorizer para validar los controles de confidencialidad del sistema MediSupply.

<img width="1708" height="400" alt="image" src="https://github.com/user-attachments/assets/4737f3a9-9fd0-4b16-9e88-a78ddc2ba9af" />

Se muestra la configuración detallada del cliente de aplicación ExperimentoUserPoolClientA20B261A-hKCVy068BynH para el experimento de confidencialidad. El cliente está establece parámetros para la autenticación: duración de sesión de 3 minutos, vencimiento de tokens de actualización de 30 días, y vencimiento de tokens de acceso e ID de 1 hora cada uno. Los flujos de autenticación habilitados incluyen "Nombre de usuario y contraseña", "Contraseña remota segura (SRP)", "Credenciales administrativas del servidor", y "Obtener tokens de usuario a partir de sesiones autenticadas existentes". 

<img width="1408" height="656" alt="image" src="https://github.com/user-attachments/assets/903e8836-8551-4afe-8583-edbfdb6e8e12" />

En esta imagen del API Gateway se observa la infraestructura de endpoints, mostrando el "Experimento API V5" con una estructura completa de recursos que incluye la ruta raíz / y los endpoints /admin/dashboard, /secure/data, y /test, todos configurados con métodos GET. El el endpoint /test funcionara durante las pruebas exitosas de validación del experimento, demostrando que la integración entre el API Gateway y el Lambda Authorizer está operativa y puede procesar requests, validar tokens de Cognito, y retornar respuestas autorizadas correctamente. La infraestructura base del API Gateway cumplió su función principal de servir como punto de entrada controlado para el sistema de confidencialidad, interceptando todas las solicitudes y enviándolas al autorizador Lambda para su validación antes de permitir el acceso a los recursos protegidos.

<img width="1405" height="654" alt="image" src="https://github.com/user-attachments/assets/66eafe19-58a3-48c3-8693-60d86edc5faa" />

prueba 555

<img width="1698" height="500" alt="image" src="https://github.com/user-attachments/assets/d14b3f9f-fa09-4ca1-bf3b-eaec90e944a2" />

