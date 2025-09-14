# 1.2 Vista de Despliegue 

<img width="1087" height="782" alt="image" src="https://github.com/user-attachments/assets/91e60f09-aa10-4106-9443-2d1947bde9e3" />

El diagrama describe la arquitectura de microservicios dentro de una VPC: un API Gateway q expone endpoints HTTPS/TLS, registra métricas/errores y delega autenticación a un servicio de Seguridad; desde allí enruta a un cluster que ejecuta los servicios Pedidos, Gestor de Ofertas, Catálogo, Rutas, Reportes y Usuarios. Los servicios se comunican de forma síncrona y mediante una mensajería asíncrona, y acceden a la base de datos MediSupplyDB y a un caché administrado; el sistema se complementa con almacenamiento de objetos y logging centralizado. 

Para mayor detalle, ver el diagrama adjunto.
