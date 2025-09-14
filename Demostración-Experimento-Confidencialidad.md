Se observa la consola de AWS CloudFormation mostrando el estado actual de las pilas (stacks) desplegadas para el experimento de confidencialidad. Se pueden ver dos pilas principales: ExperimentoStackV5 con estado UPDATE_COMPLETE (actualización completada) , y CDKToolkit. La pila ExperimentoStackV5 está seleccionada y representa la infraestructura principal del experimento que incluye los recursos de AWS necesarios como Cognito User Pool, Lambda Authorizer, API Gateway, y ECS Fargate. 

<img width="1703" height="277" alt="image" src="https://github.com/user-attachments/assets/fb80a582-676c-4c2d-b75a-5a4dec44778b" />

Se muestra la consola de AWS Lambda con los detalles de la función ExperimentoStackV5-MediSupplyAuthorizerReal416CD60-tyHmdTxVMolQ, que es el autorizador Lambda implementado para el experimento de confidencialidad. Se observa que la función está conectada a un API Gateway como se muestra en el diagrama de arquitectura, estableciendo la integración entre el autorizador Lambda y el gateway para interceptar y validar todas las solicitudes antes de permitir el acceso a los recursos protegidos. 

<img width="1660" height="515" alt="image" src="https://github.com/user-attachments/assets/004ba309-1e2b-49ec-80e4-25444fba2167" />

prueba 

<img width="1708" height="400" alt="image" src="https://github.com/user-attachments/assets/4737f3a9-9fd0-4b16-9e88-a78ddc2ba9af" />

prueba 2

<img width="1185" height="508" alt="image" src="https://github.com/user-attachments/assets/ef35beb3-1fce-447f-b0ac-90ddfdcc2f86" />


prueba 3 

<img width="1692" height="500" alt="image" src="https://github.com/user-attachments/assets/5130b2b6-7e94-46d2-9392-445936be8171" />

prueba 555

<img width="1698" height="500" alt="image" src="https://github.com/user-attachments/assets/d14b3f9f-fa09-4ca1-bf3b-eaec90e944a2" />

