# 1.2 Vista de Despliegue — Modelos y asignación a nodos

![Vista de despliegue — Semana 5](diagramas-despliegue-semana-5.jpg)

El diagrama describe la arquitectura de microservicios dentro de una VPC: un API Gateway q expone endpoints HTTPS/TLS, registra métricas/errores y delega autenticación a un servicio de Seguridad; desde allí enruta a un cluster que ejecuta los servicios Pedidos, Gestor de Ofertas, Catálogo, Rutas, Reportes y Usuarios. Los servicios se comunican de forma síncrona y mediante una mensajería asíncrona, y acceden por red privada a la base de datos MediSupplyDB y a un caché administrado; el sistema se complementa con almacenamiento de objetos y logging centralizado. 

Para mayor detalle, ver el diagrama adjunto.
