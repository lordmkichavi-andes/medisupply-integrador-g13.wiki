# Diagrama de Secuencia: Sugerencia de Producto

## Objetivo

Este diagrama describe el flujo funcional que se activa cuando un usuario solicita sugerencias de productos desde una aplicación móvil. El sistema utiliza una arquitectura con caché síncrono para mejorar la latencia y reducir la carga sobre la base de datos. El flujo contempla verificación en Redis, recuperación desde base de datos en caso de fallo de caché y manejo de errores por inactividad del sistema.

---
| Diagrama |
|----------|
|<img width="1261" height="1036" alt="componentes-sugerencia drawio" src="https://github.com/user-attachments/assets/35fbdeae-0b3c-4705-8a66-9ccdaddf1856" />|

---

## Componentes Involucrados

- **Aplicación móvil/web/desktop**: Inicia la solicitud de sugerencia de productos.
- **API Gateway**: Orquesta la solicitud y la enruta hacia el servicio de catálogo.
- **Service Catalog**: Gestiona la lógica de sugerencia y recuperación de productos.
- **Redis**: Caché síncrono para mejorar tiempos de respuesta.
- **MediaSupplyDB**: Base de datos que almacena los productos del catálogo.

---

## Flujo Principal

```plaintext
Aplicación → API Gateway: GET 
API Gateway → Service Catalog
Service Catalog → Redis: getCatalogoCache(clienteId)
Redis → Service Catalog: catálogo en caché
Service Catalog → API Gateway: respuesta productos
API Gateway → Aplicación: 200 OK (productos sugeridos)

Flujos Alternativos y Manejo de Errores

plaintext
Si Redis devuelve [Cache miss]:
Service Catalog → MediaSupplyDB: SELECT productos
MediaSupplyDB → Service Catalog: respuesta productos
Service Catalog → API Gateway: respuesta productos
API Gateway → Aplicación: 200 OK (productos sugeridos)

Si Redis está inactivo:
Service Catalog → MediaSupplyDB: SELECT productos
MediaSupplyDB → Service Catalog: respuesta productos
Service Catalog → API Gateway: respuesta productos
API Gateway → Aplicación: 200 OK (productos sugeridos)

Códigos de Respuesta
200 OK: Productos sugeridos recuperados correctamente desde caché o base de datos.