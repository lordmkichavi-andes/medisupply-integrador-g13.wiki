# Diagrama de Secuencia: Consulta de Ruta

## Objetivo

Este diagrama describe el flujo funcional que se activa cuando un vendedor consulta las reglas de ruta desde la aplicación móvil. El sistema utiliza una arquitectura orientada a eventos, con procesamiento distribuido y asincrónico mediante colas y workers. El flujo contempla validación de usuario, publicación de reglas, procesamiento en múltiples etapas y respuesta optimizada, incluyendo manejo de errores y reintentos.

---

| Diagrama |
|----------|
|<img width="1447" height="799" alt="componentes-ruta drawio" src="https://github.com/user-attachments/assets/8fc5d243-8802-44ec-b887-945a6b96fe6e" />|


---

## Componentes Involucrados

- **Aplicación móvil vendedores**: Inicia la solicitud de consulta de reglas.
- **API Gateway**: Orquesta la solicitud, valida el estado y responde según el procesamiento.
- **Service Rules**: Consulta y publica reglas asociadas al usuario.
- **Cob Rules**: Consume reglas publicadas y las enruta para procesamiento.
- **Worker Rules**: Procesa reglas, las transforma y publica resultados.
- **WebScrapyDB**: Persistencia de reglas procesadas y optimizadas.

---

## Flujo Principal

```plaintext
Aplicación móvil → API Gateway: GET /rules?usuario=uuid
API Gateway → Service Rules: consultarRules(uuid)
Service Rules → Cob Rules: publishRules(uuid)
Cob Rules → Worker Rules: consumeRules()
Worker Rules → WebScrapyDB: processRules(), publishRules()
API Gateway → Aplicación móvil: 200 OK (rules/optimized)

Flujos Alternativos y Manejo de Errores
plaintext
Si usuario no autorizado:
API Gateway → Aplicación móvil: 401 Forbidden

Si reglas no optimizadas:
API Gateway → Service Rules: F2: Service Rules Title
Service Rules → Cob Rules: publishRules(uuid)
API Gateway → Aplicación móvil: 202 Accepted (add operation)

Códigos de Respuesta
200 OK: Reglas optimizadas disponibles.

202 Accepted: Reglas en proceso de publicación.

401 Forbidden: Usuario no autorizado.