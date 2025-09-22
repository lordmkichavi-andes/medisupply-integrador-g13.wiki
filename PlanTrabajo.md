# Plan de Trabajo del Proyecto (3 Sprints)

Este documento detalla el plan de trabajo para los tres sprints iniciales del proyecto, integrando el desarrollo de funcionalidades (Historias de Usuario), la implementación de infraestructura y arquitectura (Habilitadores), y la estrategia de calidad y pruebas.

## Sprint 1: Fundación y Flujo de Valor Mínimo (2 Semanas)

### Objetivo del Sprint:
Establecer la infraestructura base en AWS, configurar el pipeline de CI/CD con GitHub Actions, y desarrollar el flujo de registro y creación de pedidos inicial para validar la arquitectura de extremo a extremo.

### Historias de Usuario (HU) Seleccionadas:

| Identificador | Nombre de la Historia | Puntos | Asignado a ||
|---------------|----------------------|--------|------------|--|
| HU107 | Registro de Usuario | 5 | Joyce |[Ver detalle](WEB-01-F01-HU107)|
| HU076 | Creación Directa de Pedidos con Selección de Productos | 5 | Margarita |[Ver detalle](MOV02-F07-HU76)|
| HU058 | Creación de pedidos en línea | 5 | Andrés |[Ver detalle](MOV01-F04-HU58)|
| HU010 | Generar rutas base (≤5s hasta 3 vehículos) | 5 | Javier |[Ver detalle](WEB-03-F07-HU10)|
| **Total** | | **20** | |

### Plan de Trabajo Detallado - Sprint 1

| Elemento del Backlog (PBI) | Tareas Específicas de Implementación (Desglose) | Responsable Sugerido |
|----------------------------|--------------------------------------------------|---------------------|
| HABILITADOR 1: Infraestructura AWS (IaC) | 1.1. Definir y provisionar la arquitectura de red (VPC, subredes) usando AWS CDK. 1.2. Desplegar RDS PostgreSQL para la base de datos principal. 1.3. Configurar Amazon S3 para almacenamiento inicial de artefactos. 1.4. Configurar CloudFront como CDN para los frontales. 1.5. Desplegar un clúster ECS con Fargate para los microservicios de backend. | Equipo Completo |
| HABILITADOR 2: Autenticación y Seguridad | 2.1. Configurar Amazon Cognito con un User Pool para la gestión de usuarios. 2.2. Configurar AWS Secrets Manager para almacenar credenciales de la BD y APIs. 2.3. Implementar un API Gateway inicial con rutas para registro y login. | Equipo Completo |
| HABILITADOR 3: Pipeline CI/CD | 3.1. Configurar repositorios en GitHub para frontend (Angular, Kotlin) y backend (Python/Flask). 3.2. Crear workflows de GitHub Actions para: build, test (Pytest), y despliegue en ECS. | Equipo Completo |
| HABILITADOR 4: Configuración de Pruebas | 4.1. Configurar el entorno de Pytest para pruebas unitarias del backend. 4.2. Crear una colección base en Postman para pruebas de API. 4.3. Configurar el esqueleto de los proyectos de Cypress (web) y Espresso (móvil) para E2E. | Equipo de Pruebas |
| HU107: Registro de Usuario (Web) | 5.1. Frontend (Angular): Construir el formulario de registro. 5.2. Backend (Flask): Crear el endpoint /register que se integra con Cognito. 5.3. Pruebas: Ejecutar pruebas manuales, de usabilidad y de API (Postman). | Joyce |
| HU076: Creación de Pedidos (Móvil Cliente) | 6.1. Frontend (Kotlin/Compose): Diseñar y construir la interfaz de selección de productos y creación de pedido. 6.2. Backend (Flask): Crear el endpoint /orders (versión inicial). 6.3. Pruebas: Ejecutar pruebas manuales y unitarias. | Margarita |
| ASR-DISP-01: Disponibilidad (Asociada a HU076) | 7.1. Infraestructura: Configurar el servicio ECS de "Pedidos" para ejecutarse con un mínimo de 2 tareas activas. 7.2. Configuración: Establecer Health Checks en el Application Load Balancer para detectar tareas no saludables. 7.3. Pruebas de Caos: Diseñar y ejecutar un script para detener una de las tareas de ECS y medir el tiempo de recuperación del servicio (< 2 min) usando un cliente de prueba. | Equipo Completo |
| HU058: Creación de Pedidos (Móvil Vendedor) | 8.1. Frontend (Kotlin/Compose): Adaptar la interfaz de creación de pedidos para el rol de vendedor. 8.2. Backend (Flask): Asegurar que el endpoint /orders maneje el rol del creador. 8.3. Pruebas: Ejecutar pruebas manuales, de usabilidad y unitarias (Kotlin). | Andrés |
| HU010: Generar rutas base | 9.1. Backend (Flask): Implementar la lógica inicial de generación de rutas. 9.2. Backend (Flask): Crear el endpoint /routes/generate. 9.3. Pruebas: Ejecutar pruebas unitarias (Pytest) y de API (Postman). | Javier |

## Sprint 2: Expansión de Funcionalidades y Gestión (2 Semanas)

### Objetivo del Sprint:
Expandir las funcionalidades de gestión, permitiendo la creación de planes de venta, la visualización de rutas para vendedores y la captura de evidencia multimedia, mientras se robustece el catálogo de productos.

### Historias de Usuario (HU) Seleccionadas:

| Identificador | Nombre de la Historia | Puntos | Asignado a ||
|---------------|----------------------|--------|------------|--|
| HU064 | Captura de fotos y videos | 5 | Margarita |[Ver detalle](MOV01-F05-HU64)|
| HU039 | Crear plan de venta | 8 | Joyce |[Ver detalle](WEB-02-F04-HU39)|
| HU050 | Visualización de ruta diaria (Móvil) | 8 | Andrés |[Ver detalle](MOV01-F02-HU50)|
| HU028 | Listar productos | 3 | Joyce | [Ver detalle](WEB-01-F02-HU28)|
| HU108 | Procesamiento de video | 5 | Margarita |[Ver detalle](MOV01-F05-HU108)|
| HU053 | Registro de detalles de la visita | 3 | Andrés |[Ver detalle](MOV01-F03-HU53)|
| HU002 | Carga masiva desde plantilla | 5 | Javier |[Ver detalle](WEB-01-F01-HU02)|
| **Total** | | **37** | |

### Plan de Trabajo Detallado - Sprint 2

| Elemento del Backlog (PBI) | Tareas Específicas de Implementación (Desglose) | Responsable Sugerido |
|----------------------------|--------------------------------------------------|---------------------|
| HABILITADOR 5: Almacenamiento Multimedia | 1.1. Configurar políticas de S3 para la carga segura de imágenes y videos desde la app móvil. 1.2. Implementar en Fargate el procesamiento básico de video (HU108). | Equipo Completo |
| HABILITADOR 6: Optimización de Pipeline | 2.1. Mejorar el workflow de GitHub Actions para diferenciar builds de frontend y backend. 2.2. Añadir un paso para ejecutar pruebas de rendimiento (JMeter) de forma manual. | Equipo Completo |
| HU039: Crear plan de venta | 3.1. Backend (Flask): Diseñar el modelo de datos y los endpoints para planes de venta. 3.2. Frontend (Angular): Construir la interfaz para la creación y gestión de planes. 3.3. Pruebas: Ejecutar pruebas unitarias, de API, manuales y de usabilidad. | Joyce |
| HU028/HU002: Gestión de Productos | 4.1. Backend (Flask): Implementar la lógica para la carga masiva de productos desde CSV/Excel. 4.2. Frontend (Angular): Desarrollar la vista de listado de productos con filtros. 4.3. Pruebas: Ejecutar pruebas unitarias, manuales y de rendimiento (HU028 con JMeter). | Joyce, Javier |
| ASR-LAT-01: Latencia (Asociada a HU028) | 5.1. Backend: Implementar una estrategia de caché para el catálogo de productos usando ElastiCache (Redis). 5.2. Base de Datos: Optimizar la consulta de listado de productos (asegurar índices correctos). 5.3. Pruebas de Rendimiento: Crear y ejecutar un plan de pruebas en JMeter que simule 400 usuarios concurrentes solicitando el catálogo y validar que la respuesta es < 2 segundos. | Joyce, Javier |
| HU050/HU053: Gestión de Vendedores (Móvil) | 6.1. Backend (Flask): Crear endpoints para obtener rutas y registrar detalles de visitas. 6.2. Frontend (Kotlin/Compose): Implementar la visualización del mapa y el formulario de registro de visita. 6.3. Pruebas: Ejecutar pruebas unitarias y manuales. | Andrés |
| ASR-INT-01: Integración (Asociada a HU50) | 7.1. Backend: Optimizar el endpoint de consulta de rutas para una respuesta rápida. 7.2. Frontend (Móvil): Implementar la lógica de renderizado eficiente del mapa para manejar actualizaciones de datos. 7.3. Pruebas: Desarrollar una prueba automatizada para medir el tiempo de refresco de la UI del mapa tras un cambio de datos en el backend y verificar que sea < 500 ms. | Andrés |
| HU064/HU108: Multimedia (Móvil) | 8.1. Frontend (Kotlin/Compose): Integrar la cámara del dispositivo para capturar y subir fotos/videos a S3. 8.2. Backend (Flask): Crear endpoints para asociar los medios a una visita. 8.3. Pruebas: Ejecutar pruebas de API y manuales para el flujo de carga. | Margarita |

## Sprint 3: Consolidación, Autenticación y Reportería (3 Semanas)

### Objetivo del Sprint:
Consolidar el ciclo de vida del pedido con seguimiento y sugerencias, implementar la autenticación completa (login/logout) y entregar funcionalidades clave de reportería para la supervisión de ventas.

### Historias de Usuario (HU) Seleccionadas:

| Identificador | Nombre de la Historia | Puntos | Asignado a ||
|---------------|----------------------|--------|------------|--|
| HU057 | Recibir Sugerencia de productos | 8 | Margarita |[Ver detalle](MOV01-F03-HU57)|
| HU043 | Reporte de cumplimiento de metas | 5 | Javier |[Ver detalle](WEB-02-F05-HU43)|
| HU042 | Generar reporte de ventas por vendedor (Web) | 8 | Joyce |[ver detalle](WEB-02-F05-HU42)|
| HU037 | Iniciar sesión | 3 | Javier |[Ver detalle](Auth-HU37)|
| HU090 | Realizar seguimiento del Pedido | 5 | Andrés |[Ver detalle](MOV02-F08-HU90)|
| HU106 | Consulta de cliente por parte de los vendedores | 3 | Margarita |[Ver detalle](MOV01-F02-HU106)|
| HU105 | Cierre de sesión móvil | 2 | Andrés |[Ver detalle](MOV01-F01-HU105)|
| HU104 | Inicio de sesión móvil | 3 | Andrés |[Ver detalle](MOV01-F01-HU104)|
| HU038 | Cerrar sesión | 2 | Joyce |[Ver detalle](Auth-HU38)|
| **Total** | | **39** | |

### Plan de Trabajo Detallado - Sprint 3

| Elemento del Backlog (PBI) | Tareas Específicas de Implementación (Desglose) | Responsable Sugerido |
|----------------------------|--------------------------------------------------|---------------------|
| HABILITADOR 7: Monitoreo y Observabilidad | 1.1. Configurar CloudWatch para logs y métricas de los servicios de backend. 1.2. Analizar las trazas con Cloudwatch para los flujos críticos (login, creación de pedido). | Equipo Completo |
| HABILITADOR 8: Automatización E2E en Pipeline | 2.1. Integrar la ejecución de los scripts de Cypress y Espresso en el pipeline de GitHub Actions para los flujos críticos definidos. | Equipo de Pruebas |
| HU037/HU038/HU104/HU105: Autenticación Completa | 3.1. Frontend (Angular/Kotlin): Construir las pantallas de Login y la lógica de manejo de sesión (tokens). 3.2. Backend (Flask): Crear endpoints de login y logout, y proteger las rutas existentes. 3.3. Pruebas: Ejecutar pruebas manuales, de seguridad (HU037) y automatizadas E2E. | Javier, Andrés, Joyce |
| HU042/HU043: Reportería Web | 4.1. Backend (Flask): Desarrollar la lógica de negocio y los endpoints para generar los reportes. 4.2. Frontend (Angular): Crear los componentes visuales para mostrar los reportes. 4.3. Pruebas: Ejecutar pruebas unitarias y manuales. | Javier, Joyce |
| ASR-SEG-01: Seguridad (Asociada a HU042) | 5.1. Backend: Implementar un decorador de autorización en el endpoint del reporte que verifique el rol "supervisor" del token de Cognito. 5.2. Logging: Configurar el endpoint para que, en caso de fallo de autorización, envíe un log estructurado a CloudWatch con el ID del usuario y el intento fallido. 5.3. Pruebas de Seguridad: Crear una prueba en Postman que intente acceder al endpoint con un token de rol "vendedor" y verifique que se recibe un error 403 Forbidden y que el intento fue registrado en CloudWatch. | Joyce |
| HU090/HU057/HU106: Ciclo de Pedido y Venta (Móvil) | 6.1. Backend (Flask): Implementar endpoints para seguimiento de pedidos y sugerencia de productos. 6.2. Frontend (Kotlin/Compose): Desarrollar las interfaces para visualizar el estado del pedido y recibir sugerencias. 6.3. Pruebas: Ejecutar pruebas de API (HU057), manuales, de usabilidad (HU57) y E2E. | Margarita, Andrés |
| ASR-CONF-01: Confidencialidad (Asociada a HU106) | 7.1. Backend: Modificar la consulta a la base de datos del endpoint de clientes para que filtre obligatoriamente por el ID del vendedor extraído del token JWT. 7.2. Pruebas de Aislamiento: Escribir una prueba de integración que autentique como Vendedor A e intente solicitar datos de un cliente del Vendedor B, verificando que no se devuelva ninguna información. | Margarita, Andrés |