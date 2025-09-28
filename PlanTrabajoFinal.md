# Plan de Trabajo por Sprints

## Sprint 1: Fundación, Flujo de Pedido y Reportería Inicial (2 Semanas)

**Objetivo del Sprint:** Establecer la infraestructura base en AWS y el pipeline de CI/CD. Desarrollar un flujo de valor mínimo que permita a los usuarios generar reportes, crear pedidos y realizar su seguimiento, validando la arquitectura y cumpliendo con los requisitos de seguridad iniciales.

### Historias de Usuario (HU) Seleccionadas

| Identificador | Nombre de la Historia | Puntos | Asignado a | Atributo de Calidad Asociado |
|---|---|---|---|---|
| HU042 | Generar reporte de ventas por vendedor | 8 | Joyce | Seguridad (ASR-SEG-01) |
| HU090 | Realizar seguimiento del Pedido | 5 | Andrés | N/A |
| HU058 | Creación de pedidos en línea | 5 | Andrés | N/A |
| HU010 | Generar rutas base (≤5s hasta 3 vehículos) | 5 | Javier | Latencia |
| **Total** | | **23** | | |

### Plan de Trabajo Detallado - Sprint 1

| Elemento del Backlog (PBI) | Tareas Específicas de Implementación (Desglose) | Responsable Sugerido |
|---|---|---|
| HABILITADOR 1: Infraestructura AWS (IaC) | 1.1. Definir y provisionar la arquitectura de red (VPC, subredes) con AWS CDK. 1.2. Desplegar una instancia de RDS PostgreSQL para la base de datos. 1.3. Configurar un clúster ECS con Fargate para los microservicios de backend. 1.4. Desplegar un API Gateway inicial con rutas para las HUs del sprint. | Equipo Completo |
| HABILITADOR 2: Pipeline CI/CD | 2.1. Configurar repositorios en GitHub para frontend (Angular, Kotlin) y backend (Python/Flask). 2.2. Crear workflows de GitHub Actions para build, test y despliegue automatizado en ECS. | Equipo Completo |
| HABILITADOR 3: Autenticación y Seguridad Base | 3.1. Configurar Amazon Cognito con un User Pool para la gestión inicial de usuarios. 3.2. Configurar AWS Secrets Manager para el almacenamiento seguro de credenciales. | Equipo Completo |
| HU042: Generar reporte de ventas por vendedor (Web) | 4.1. Backend (Flask): Desarrollar la lógica de negocio y el endpoint para generar el reporte. 4.2. Frontend (Angular): Construir la interfaz para visualizar el reporte de ventas. 4.3. Pruebas: Ejecutar pruebas unitarias, manuales (funcionales) y de internacionalización. | Joyce |
| ASR-SEG-01: Seguridad (Asociada a HU042) | 5.1. Backend: Implementar un decorador de autorización en el endpoint del reporte que verifique el rol "supervisor" del token de Cognito. 5.2. Logging: Configurar el endpoint para que, en caso de fallo de autorización, envíe un log estructurado a CloudWatch con el ID del usuario y el intento fallido. 5.3. Pruebas de Seguridad: Crear una prueba en Postman que intente acceder al endpoint con un token de rol "vendedor" y verifique que se recibe un error 403 Forbidden y que el intento fue registrado en CloudWatch. | Joyce |
| HU090: Realizar seguimiento del Pedido (Móvil) | 6.1. Backend (Flask): Implementar el endpoint para consultar los estados de un pedido. 6.2. Frontend (Kotlin/Compose): Desarrollar la interfaz móvil que muestra los estados definidos por el negocio. 6.3. Pruebas: Ejecutar pruebas unitarias y manuales (funcionales). | Andrés |
| HU058: Creación de pedidos en línea (Móvil) | 7.1. Backend (Flask): Crear el endpoint /orders para registrar nuevos pedidos. 7.2. Frontend (Kotlin/Compose): Diseñar y construir la interfaz de selección de productos y creación de pedidos. 7.3. Pruebas: Ejecutar pruebas unitarias, de usabilidad y de internacionalización. | Andrés |
| HU010: Generar rutas base (Web) | 8.1. Backend (Flask): Implementar la lógica inicial para la generación de rutas. 8.2. Backend (Flask): Crear el endpoint /routes/generate y asegurar que responda en menos de 5 segundos. 8.3. Pruebas: Ejecutar pruebas unitarias, de API y manuales (funcionales). | Javier |

---

## Sprint 2: Expansión de Funcionalidades y Gestión (2 Semanas)

**Objetivo del Sprint:** Ampliar las capacidades de gestión con la creación de planes de venta, la visualización de rutas y la captura multimedia. Se robustecerá el catálogo de productos, garantizando la latencia y la correcta integración de los servicios.

### Historias de Usuario (HU) Seleccionadas

| Identificador | Nombre de la Historia | Puntos | Asignado a | Atributo de Calidad Asociado |
|---|---|---|---|---|
| HU064 | Captura de fotos y videos | 5 | Margarita | Escalabilidad |
| HU039 | Crear plan de venta | 8 | Joyce | Escalabilidad |
| HU050 | Visualización de ruta diaria (Móvil) | 8 | Andrés | Integración (ASR-INT-01) |
| HU028 | Consulta de localización de productos | 3 | Joyce | Latencia (ASR-LAT-01) |
| HU108 | Procesar Multimedia | 5 | Margarita | Escalabilidad |
| HU053 | Registro de detalles de la visita | 3 | Andrés | Escalabilidad |
| HU002 | Carga masiva desde plantilla | 5 | Javier | Escalabilidad |
| **Total** | | **37** | | |

### Plan de Trabajo Detallado - Sprint 2

| Elemento del Backlog (PBI) | Tareas Específicas de Implementación (Desglose) | Responsable Sugerido |
|---|---|---|
| HABILITADOR 4: Almacenamiento y Procesamiento Multimedia | 1.1. Configurar un bucket en Amazon S3 con políticas de carga segura para imágenes/videos. 1.2. Implementar un servicio en Fargate para el procesamiento básico de video (etiquetado automático). | Equipo Completo |
| HABILITADOR 5: Optimización de Rendimiento | 2.1. Configurar ElastiCache (Redis) para implementar una estrategia de caché. 2.2. Añadir un paso opcional en GitHub Actions para ejecutar pruebas de rendimiento con JMeter. | Equipo Completo |
| HU039: Crear plan de venta (Web) | 3.1. Backend (Flask): Diseñar el modelo de datos y los endpoints para planes de venta. 3.2. Frontend (Angular): Construir la interfaz para la creación y gestión de planes. 3.3. Pruebas: Ejecutar pruebas unitarias, de API, manuales, de usabilidad y de internacionalización. | Joyce |
| HU028 / HU002: Gestión de Productos (Web) | 4.1. Backend (Flask): Implementar la lógica para carga masiva y el endpoint de consulta. 4.2. Frontend (Angular): Desarrollar la vista de listado de productos con filtros. 4.3. Pruebas (HU028): Ejecutar pruebas unitarias, manuales, de rendimiento y de internacionalización. | Joyce, Javier |
| ASR-LAT-01: Latencia (Asociada a HU028) | 5.1. Backend: Implementar una estrategia de caché para el catálogo de productos usando ElastiCache (Redis). 5.2. Base de Datos: Optimizar la consulta de listado de productos (asegurar índices correctos). 5.3. Pruebas de Rendimiento: Crear y ejecutar un plan en JMeter que simule 400 usuarios concurrentes solicitando el catálogo y validar que la respuesta sea < 2 segundos. | Joyce, Javier |
| HU050 / HU053: Gestión de Vendedores (Móvil) | 6.1. Backend (Flask): Crear endpoints para obtener rutas y registrar detalles de visitas. 6.2. Frontend (Kotlin/Compose): Implementar visualización de mapa y formulario de registro. 6.3. Pruebas: Ejecutar pruebas unitarias (HU050, HU053) y de internacionalización (HU053). | Andrés |
| ASR-INT-01: Integración (Asociada a HU50) | 7.1. Backend: Optimizar el endpoint de consulta de rutas para una respuesta rápida. 7.2. Frontend (Móvil): Implementar la lógica de renderizado eficiente del mapa para manejar actualizaciones de datos. 7.3. Pruebas: Desarrollar una prueba automatizada para medir el tiempo de refresco de la UI del mapa tras un cambio de datos y verificar que sea < 500 ms. | Andrés |
| HU064 / HU108: Multimedia (Móvil) | 8.1. Backend (Flask): Crear endpoints para asociar los medios subidos a S3 con una visita. 8.2. Frontend (Kotlin/Compose): Integrar la cámara del dispositivo para capturar y subir archivos a S3. 8.3. Pruebas: Ejecutar pruebas de API y manuales (funcionales). | Margarita |

---

## Sprint 3: Consolidación, Autenticación y Reportería Avanzada (3 Semanas)

**Objetivo del Sprint:** Completar el ciclo de autenticación, consolidar el flujo de venta garantizando la disponibilidad y confidencialidad de los datos, y entregar reportes clave para la supervisión comercial.

### Historias de Usuario (HU) Seleccionadas

| Identificador | Nombre de la Historia | Puntos | Asignado a | Atributo de Calidad Asociado |
|---|---|---|---|---|
| HU057 | Recibir Sugerencia de productos | 8 | Margarita | Escalabilidad |
| HU043 | Reporte de cumplimiento de metas | 5 | Javier | Escalabilidad |
| HU108 (Móvil) | Registro de Clientes | 2 | Joyce | N/A |
| HU037 | Iniciar sesión | 3 | Javier | Seguridad |
| HU107 | Registro de Usuarios vía CSV | 5 | Joyce | Seguridad |
| HU076 | Creación Directa de Pedidos (Cliente) | 5 | Margarita | Disponibilidad (ASR-DISP-01) |
| HU106 | Consulta de cliente por parte de los vendedores | 3 | Margarita | Confidencialidad (ASR-CONF-01) |
| HU105 | Cierre de sesión móvil | 2 | Andrés | Seguridad |
| HU104 | Inicio de sesión móvil | 3 | Andrés | Seguridad |
| HU038 | Cerrar sesión | 2 | Joyce | Seguridad |
| HU109 | Consulta de entregas programadas | 3 | Javier | N/A |
| **Total** | | **41** | | |

### Plan de Trabajo Detallado - Sprint 3

| Elemento del Backlog (PBI) | Tareas Específicas de Implementación (Desglose) | Responsable Sugerido |
|---|---|---|
| HABILITADOR 6: Monitoreo y Pruebas E2E | 1.1. Configurar CloudWatch para logs y métricas de los servicios. 1.2. Integrar la ejecución de scripts de Cypress (Web) y Espresso (Móvil) en el pipeline de GitHub Actions para los flujos críticos (HU037→HU042 y HU104→HU090). | Equipo Completo |
| HU037/HU038/HU104/HU105: Autenticación Completa | 2.1. Backend (Flask): Crear endpoints de login/logout y proteger las rutas existentes con tokens JWT. 2.2. Frontend (Angular/Kotlin): Construir las pantallas de Login y la lógica de gestión de sesión. 2.3. Pruebas: Ejecutar pruebas manuales (HU037, HU104), de seguridad (HU037) y de internacionalización (HU037, HU105). | Javier, Joyce, Andrés |
| HU107: Registro de Usuarios vía CSV (Web) | 3.1. Backend (Flask): Desarrollar el endpoint para procesar CSV e integrarlo con Cognito. 3.2. Pruebas: Ejecutar pruebas de API y de internacionalización. | Joyce |
| HU043: Reporte de cumplimiento de metas (Web) | 4.1. Backend (Flask): Desarrollar la lógica de negocio y el endpoint para generar el reporte. 4.2. Frontend (Angular): Crear el componente visual para mostrar el reporte. 4.3. Pruebas: Ejecutar pruebas unitarias y de internacionalización. | Javier |
| HU057: Recibir Sugerencia de productos (Móvil) | 5.1. Backend (Flask): Implementar endpoint para la sugerencia de productos. 5.2. Frontend (Kotlin/Compose): Desarrollar la interfaz para mostrar las sugerencias. 5.3. Pruebas: Ejecutar pruebas unitarias, de API, manuales y de usabilidad. | Margarita |
| HU106: Consulta de cliente (Móvil) | 6.1. Backend (Flask): Desarrollar endpoint para consulta de clientes. 6.2. Pruebas: Ejecutar pruebas de confidencialidad y de internacionalización. | Margarita |
| ASR-CONF-01: Confidencialidad (Asociada a HU106) | 7.1. Backend: Modificar la consulta a la base de datos del endpoint de clientes para que filtre obligatoriamente por el ID del vendedor extraído del token JWT. 7.2. Pruebas de Aislamiento: Escribir una prueba de integración que autentique como Vendedor A e intente solicitar datos de un cliente del Vendedor B, verificando que no se devuelva ninguna información. | Margarita |
| HU076: Creación Directa de Pedidos (Cliente Móvil) | 8.1. Frontend (Kotlin/Compose): Desarrollar la interfaz para que el cliente institucional cree pedidos. | Margarita |
| ASR-DISP-01: Disponibilidad (Asociada a HU076) | 9.1. Infraestructura: Configurar el servicio ECS de "Pedidos" para ejecutarse con un mínimo de 2 tareas activas. 9.2. Configuración: Establecer Health Checks en el Application Load Balancer para detectar tareas no saludables. 9.3. Pruebas de Caos: Diseñar y ejecutar un script para detener una de las tareas de ECS y medir el tiempo de recuperación del servicio (< 2 min) usando un cliente de prueba. | Equipo Completo |
| HU108 / HU109 (Móvil) | 10.1. Desarrollar las funcionalidades para registro de clientes y consulta de entregas. 10.2. Pruebas (HU108 y HU109): Ejecutar pruebas de internacionalización. | Joyce, Javier |
