# Diagrama de Secuencia: Creación de Paquete y Gestión Multimedia

## Objetivo

Este diagrama describe el flujo completo de interacción entre componentes durante la creación de un paquete en el sistema MediSupply. Incluye validación de formularios, verificación de recursos multimedia, inserción en base de datos y manejo de errores en servicios relacionados.

---

| Diagrama |
|----------|
|<img width="1374" height="1169" alt="componentes-ventas drawio" src="https://github.com/user-attachments/assets/3f50018f-e204-410a-94a2-d553a6f469de" />|


---

## Componentes Involucrados

- **PortalWeb**: Interfaz administrativa que inicia la solicitud de creación de paquete.
- **APIGateway**: Orquestador que enruta la solicitud hacia los servicios backend.
- **ServiciosBackend**: Servicio que valida formularios, verifica recursos y gestiona la lógica de negocio.
- **MedSupplyCDB**: Base de datos que persiste la información del paquete.
- **ServicioSectorOfertas**: Servicio que registra recursos multimedia asociados.
- **PortalOfertas**: Componente que gestiona la visualización y publicación de ofertas.

---

## Flujo Principal

```plaintext
PortalWeb → APIGateway: POST /Materiales/paquete
APIGateway → ServiciosBackend: forward request
ServiciosBackend → ServiciosBackend: validateFormulario()
ServiciosBackend → ServiciosBackend: verVideo()
ServiciosBackend → MedSupplyCDB: insertPaquete()
MedSupplyCDB → ServiciosBackend: OK
ServiciosBackend → APIGateway: 201 Created
APIGateway → PortalWeb: 201 Created
Flujos Alternativos y Manejo de Errores

Validación fallida
plaintext
ServiciosBackend → APIGateway: 403 Forbidden
APIGateway → PortalWeb: 403 Forbidden

Recurso multimedia no encontrado
plaintext

ServiciosBackend → ServicioSectorOfertas: registerMultimediaResourceOmega2021()
ServicioSectorOfertas → ServiciosBackend: 500 Internal Server Error
ServiciosBackend → APIGateway: 500 Error
APIGateway → PortalWeb: 500 Error

Códigos de Error

403 Forbidden: Fallo en validación de formulario.

500 Internal Server Error: Fallo en registro de recurso multimedia.

201 Created: Inserción exitosa del paquete.