# Diagrama de Secuencia: Registro de Visita

## Objetivo

Este diagrama describe el flujo funcional para registrar una visita desde la aplicación móvil de vendedores. El proceso incluye la interacción entre la app, el API Gateway, el servicio de pedidos, la cola de procesamiento y el worker encargado de persistir la información en la base de datos. El diseño refleja una arquitectura desacoplada, orientada a eventos, que permite escalar el procesamiento de visitas de forma asíncrona.

---
| Diagrama |
|----------|
|<img width="1340" height="689" alt="componentes-visita drawio" src="https://github.com/user-attachments/assets/0a8d26e6-b7f7-4e6c-904e-6b9630eee681" />|

---

## Componentes Involucrados

- **Aplicación móvil vendedores**: Inicia la solicitud de registro de visita.
- **API Gateway**: Orquesta la solicitud y la enruta hacia el servicio correspondiente.
- **Servicio Pedidos**: Valida y publica la visita en la cola de procesamiento.
- **Cola Pedidos**: Almacena la visita como evento para procesamiento posterior.
- **Worker Pedidos**: Consume la visita desde la cola y la persiste en la base de datos.
- **MedSupplyDB**: Base de datos que almacena la información de la visita.

---

## Flujo Principal

```plaintext
Aplicación móvil → API Gateway: POST /visitas/registrar
API Gateway → Servicio Pedidos: registrarVisita(visita)
Servicio Pedidos → Cola Pedidos: publicar(visita)
Worker Pedidos → Cola Pedidos: consumir(visita)
Worker Pedidos → MedSupplyDB: insert(visita)
MedSupplyDB → Worker Pedidos: OK
Worker Pedidos → Servicio Pedidos: publicar(ValorVisita)
Servicio Pedidos → API Gateway: 202 Accepted
API Gateway → Aplicación móvil: 202 Accepted

Manejo de Errores
400 Bad Request: Datos incompletos o inválidos en la solicitud.

403 Forbidden: Usuario no autorizado para registrar visitas.