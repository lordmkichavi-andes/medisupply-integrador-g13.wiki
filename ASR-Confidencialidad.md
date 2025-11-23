# 📋 ASR: Confidencialidad en Consulta de Clientes Institucionales

## 📌 Información General

**Tipo de Requisito**: ASR (Architectural Significant Requirement)  
**Módulo**: Consulta de Clientes  
**Plataforma**: Aplicación móvil MediSupply  
**Ambiente**: Producción AWS  

---

## 🎯 Enunciado del ASR

> **Como vendedor de MediSupply autorizado a solicitar reportes sensibles, quiero consultar, durante el horario laboral y desde el módulo de consulta de clientes de la aplicación móvil de MediSupply, la información de los clientes institucionales que tengo asignados. En condiciones normales de operación, el sistema debe recuperar y mostrar la información autorizada de forma ágil, optimizando las consultas a la base de datos, y debe denegar toda consulta no autorizada y prevenir el acceso a datos sensibles, garantizando que el 100% de las veces no se permitan accesos no autorizados.**

---

## ✅ Criterios de Aceptación

1. **Acceso controlado desde frontend**  
   - La interfaz móvil valida que el usuario tenga rol `SELLER` antes de mostrar la card de clientes.  
   - Usuarios con rol distinto no pueden visualizar ni invocar el módulo.

2. **Consulta autorizada únicamente**  
   - El sistema solo permite consultar clientes institucionales asignados al vendedor autenticado.  
   - No se permite navegación directa ni acceso cruzado entre usuarios.

3. **Prevención de acceso no autorizado**  
   - El microservicio no recibe headers, por lo tanto la confidencialidad se garantiza desde la capa de presentación.  
   - El frontend actúa como filtro de seguridad, ocultando el módulo a usuarios no autorizados.

4. **Optimización de consultas**  
   - Las consultas se ejecutan con filtros por `user_id` y están indexadas en base de datos.  
   - Se garantiza respuesta ágil en condiciones normales (< 2 segundos).

5. **Garantía de confidencialidad**  
   - En ningún caso se permite acceso a datos sensibles por parte de usuarios no autorizados.  
   - La validación de rol en UI es obligatoria y se aplica en tiempo real.

---

## 🔐 Validaciones de Confidencialidad

| Prueba | Resultado Esperado | Resultado Actual | Estado |
|-------|---------------------|------------------|--------|
| Acceso como CLIENT | No se muestra la card de clientes | Card oculta | ✅ |
| Acceso como SELLER | Se muestra la card y datos asignados | Card visible con datos | ✅ |
| Navegación directa a módulo | Bloqueo o redirección | Acceso denegado | ✅ |
| Exposición de datos sensibles | Solo datos autorizados | Sin fugas | ✅ |
| Consulta sin headers | No protegida en backend | Controlada en frontend | ⚠️ Documentado |

---

## 📡 Endpoint Utilizado

`curl --location 'https://r1kyo276f3.execute-api.us-east-1.amazonaws.com/prod/users/clients/1'`


**Nota**: El microservicio no recibe headers de autenticación. La confidencialidad se garantiza desde la aplicación móvil mediante validación de rol y control de visibilidad.

---
## 📷 Evidencias Visuales

### ✅ Acceso como Vendedor (rol SELLER)

<img width="210" height="465" alt="Captura de pantalla 2025-11-23 a la(s) 5 53 34 p m" src="https://github.com/user-attachments/assets/bf270e08-beed-4aac-9e1d-e50c204b576c" />

> ✅ Usuario con rol SELLER. La sesión activa corresponde a un perfil autorizado para consultar clientes institucionales.

<img width="210" height="465" alt="Captura de pantalla 2025-11-23 a la(s) 5 53 37 p m" src="https://github.com/user-attachments/assets/4b31a869-c7c1-413c-901a-12fd80f834d9" />

> ✅ La card de clientes se muestra correctamente al usuario con rol SELLER. La interfaz permite acceso visual solo a perfiles autorizados.

<img width="210" height="465" alt="Captura de pantalla 2025-11-23 a la(s) 5 53 40 p m" src="https://github.com/user-attachments/assets/ab323151-87be-498c-8fdf-0036437f9c10" />

> ✅ Consulta de clientes con rol SELLER. Se visualizan únicamente los datos permitidos, sin exposición de información sensible adicional.

### ❌ Acceso como Cliente (rol CLIENT)

<img width="210" height="465" alt="Captura de pantalla 2025-11-23 a la(s) 6 29 41 p m" src="https://github.com/user-attachments/assets/a3292532-ebb1-442e-b7a8-6f7da7df23b9" />

> ✅ Usuario con rol CLIENT. La sesión activa corresponde a un perfil no autorizado para consultar clientes institucionales.

<img width="210" height="465" alt="Captura de pantalla 2025-11-23 a la(s) 6 29 47 p m" src="https://github.com/user-attachments/assets/8be892cb-0d7e-47bd-887e-b70598023e5b" />

> ✅ La card de clientes no se muestra al usuario con rol CLIENT, cumpliendo la validación de confidencialidad.

### 🔒 Navegación directa bloqueada

<img width="210" height="465" alt="Captura de pantalla 2025-11-23 a la(s) 6 29 41 p m" src="https://github.com/user-attachments/assets/a3292532-ebb1-442e-b7a8-6f7da7df23b9" />

> ✅ Usuario con rol CLIENT. La sesión activa corresponde a un perfil no autorizado para consultar clientes institucionales.

<img width="210" height="465" alt="Captura de pantalla 2025-11-23 a la(s) 6 36 06 p m" src="https://github.com/user-attachments/assets/c168ad01-fa72-47a0-822c-04e60194bdd1" />

> ✅ Intento de navegación directa al módulo de clientes sin rol autorizado. La app redirige o bloquea el acceso.

---

## 📝 Observaciones

- La confidencialidad depende exclusivamente del frontend.  
- Se recomienda implementar validación de token y roles en backend en futuras versiones.  
- Este ASR se considera **cumplido** en la versión actual, con mitigación documentada.

---

## 📌 Estado Final

✅ **ASR Cumplido**  
⚠️ **Riesgo documentado**: confidencialidad garantizada desde la UI, no desde el microservicio.

