# Diagrama de Secuencia: Registro y Autenticación vía CSV

## Objetivo

Este diagrama describe el flujo completo de registro de usuario mediante archivo CSV, incluyendo autenticación con JWT, validación de token, persistencia en base de datos y manejo de errores. Es clave para entender cómo se orquesta la interacción entre componentes en el proceso de onboarding tradicional.

---

| Diagrama |
|----------|
|<img width="1331" height="1238" alt="componentes-secuencia-auth drawio" src="https://github.com/user-attachments/assets/296abf79-03f6-45e4-ae05-b8a4fe7d1053" />|

---

## Componentes Involucrados

- **Clients**: Aplicaciones cliente que inician el proceso de registro.
- **API Gateway**: Punto de entrada que coordina la autenticación y delega acciones.
- **Cognito**: Servicio de autenticación que valida tokens y gestiona credenciales.
- **UsersInfo**: Servicio que gestiona el registro de usuarios.
- **UsersInfoDB**: Base de datos que persiste la información del usuario.

---

## Flujo Principal

```plaintext
Clients → API Gateway: POST /auth/signup
API Gateway → Clients: 200 OK

Clients → API Gateway: POST /auth/login
API Gateway → Clients: 200 OK + JWT (idToken, accessToken)

Clients → API Gateway: POST /users/registerCSVFile (con JWT)
API Gateway → Cognito: validateToken()
Cognito → UsersInfo: insertUsers()
UsersInfo → UsersInfoDB: insertUsers()
UsersInfoDB → UsersInfo: OK
UsersInfo → API Gateway: 201 Created
API Gateway → Clients: 201 Created

## Manejo de Errores

401 Unauthorized: Token inválido
422 Unprocessable Entity: Token mal formado
403 Forbidden: Usuario autenticado pero no autorizado
503 Service Unavailable: Cognito no disponible