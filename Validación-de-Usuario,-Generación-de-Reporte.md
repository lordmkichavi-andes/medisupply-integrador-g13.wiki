# Diagrama de Secuencia: Validación de Usuario, Generación de Reporte

## Objetivo

Este diagrama describe tres flujos funcionales clave del sistema MediSupply: validación de usuario, generación de reportes comerciales y cambio de contraseña. Refleja cómo interactúan los componentes principales, cómo se manejan errores y cómo se publica el evento de generación de reporte.

---
| Diagrama |
|----------|
|<img width="1543" height="1073" alt="componentes-reportes drawio" src="https://github.com/user-attachments/assets/df9dac5b-995b-415a-8ee9-4f2d39617bc3" />|


---

## Componentes Involucrados

- **PortalWeb**: Interfaz administrativa que inicia solicitudes de reporte y cambio de clave.
- **APIGateway**: Orquestador que valida usuarios, enruta peticiones y gestiona respuestas.
- **Usuarios**: Servicio replicado que autentica y valida roles.
- **Reportes**: Servicio que genera reportes a partir de datos consultados.
- **MedSecurityDB**: Base de datos que almacena información de seguridad y reportes.
- **Broker**: Componente que publica eventos relacionados con la generación de reportes.

---

## Flujo Principal

### Generación de Reporte

```plaintext
PortalWeb → APIGateway: POST /usuarios/generarReporte
APIGateway → Usuarios: validarUsuario()
Usuarios → APIGateway: true
APIGateway → Reportes: generarReporte()
Reportes → MedSecurityDB: datosReporte()
MedSecurityDB → Reportes: datos
Reportes → APIGateway: reporte generado
APIGateway → PortalWeb: 200 OK / JSON
**Validación Fallida**
plaintext
Usuarios → APIGateway: false
APIGateway → PortalWeb: 403 Forbidden
**Cambio de Clave**
plaintext
PortalWeb → APIGateway: POST /usuarios/cambiarClave
APIGateway → Usuarios: registrarUsuarioClaveNueva()
Usuarios → APIGateway: 503 Request Failed
APIGateway → PortalWeb: Timeout
**Publicación de Evento**
plaintext
Reportes → Broker: publicarGenerarReporte()

Manejo de Errores
403 Forbidden: Usuario no autorizado.

503 Request Failed: Fallo en el servicio de usuarios.

Timeout: Fallo en la comunicación con Usuarios.

**Relación con Componentes**

Este diagrama está vinculado a los componentes PortalWeb, Usuarios, Reportes y MedSecurityDB, y complementa la vista de componentes documentada en el sistema MediSupply. Refuerza las tácticas de validación centralizada, manejo explícito de errores y publicación de eventos.