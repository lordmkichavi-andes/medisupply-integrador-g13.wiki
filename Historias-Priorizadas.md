# 📋 **HISTORIAS USUARIO Priorizadas**

## 🖥️ **COMPONENTE WEB**

| Identificador | Nombre | Descripción | Estimación | Atributo de calidad | Priodidad | Autor | # de Sprint |
|---------------|--------|-------------|------------|---------------------|-----------|-------|-------------|
| **[HU02](WEB-01-F01-HU02)** | Carga masiva desde plantilla | Como proveedor quiero cargar múltiples productos desde una plantilla estándar para reducir tiempos. | 5 | Escalabilidad | Medio | Javier Fajardo | Sprint 2 |
| **[HU10](WEB-03-F07-HU10)** | Generar rutas base (≤5s, hasta 3 vehículos) | Como planificador quiero generar rutas para hasta tres vehículos en menos de cinco segundos para validar el cálculo base. | 5 | Latencia | Alta | Javier Fajardo | Sprint 1 |
| **[HU28](WEB-01-F02-HU28)** | Consulta de localización de productos en bodega | Como usuario quiero consultar el inventario en tiempo real por producto, lote, bodega y país, para saber la ubicación de productos en bodega. | 2 | Latencia [ASR-LAT-01](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/45) | Medio | Joyce Blanco | Sprint 2 |
| **[HU37](Auth-HU37)** | Iniciar sesión | Como usuario quiero iniciar sesión con correo y contraseña para acceder a las funciones según mi rol. | 3 | Seguridad | Medio | Javier Fajardo | Sprint 3 |
| **[HU38](Auth-HU38)** | Cerrar sesión | Como usuario quiero cerrar sesión para proteger mi cuenta en dispositivos compartidos. | 2 | Seguridad | Baja | Joyce Blanco | Sprint 3 |
| **[HU39](WEB-02-F04-HU39)** | Crear plan de venta | Como supervisor quiero crear planes de venta con metas por producto, región y período trimestral para establecer objetivos comerciales. | 8 | Escalabilidad | Alta | Joyce Blanco | Sprint 2 |
| **[HU42](WEB-02-F05-HU42)** | Generar reporte de ventas por vendedor | Como supervisor, quiero generar reportes de ventas por vendedor para evaluar su rendimiento. | 8 | Seguridad [ASR-SEG-01](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/43) | Medio | Joyce Blanco | Sprint 1 |
| **[HU43](WEB-02-F05-HU43)** | Reporte de cumplimiento de metas | Como supervisor quiero consultar reportes de cumplimiento de metas por vendedor y período. | 5 | Escalabilidad | Medio | Javier Fajardo | Sprint 3 |
| **[HU107](WEB-01-F01-HU107)** | Registro de Usuarios vía CSV | Como administrador de MediSupply, quiero poder registrar usuarios en el sistema mediante la carga de un archivo CSV con su información, para que dichos usuarios puedan iniciar sesión desde cualquier dispositivo sin necesidad de crearlos manualmente uno a uno. | 5 | Seguridad | Alta | Joyce Blanco | Sprint 3 |

## 📱 **COMPONENTE MÓVIL**

| Identificador | Nombre | Descripción | Estimación | Atributo de calidad | Priodidad | Autor | # de Sprint |
|---------------|--------|-------------|------------|---------------------|-----------|-------|-------------|
| **[HU50](MOV01-F02-HU50)** | Visualización de ruta diaria | Como gerente de cuenta, quiero visualizar mi ruta de visitas diaria en un mapa, para tener una referencia visual clara de mi jornada. | 8 | Integración [ASR-INT-01](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/49) | Media | Andrés Rentería | Sprint 2 |
| **[HU53](MOV01-F03-HU53)** | Registro de detalles de la visita | Como gerente de cuenta, quiero registrar los detalles de cada visita a un cliente, para mantener un historial de cada interacción. | 3 | Escalabilidad | Alta | Andrés Rentería | Sprint 2 |
| **[HU57](MOV01-F03-HU57)** | Recibir Sugerencia de productos | Como gerente de cuenta, quiero sugerir productos durante el registro de la visita, para documentar mis recomendaciones en el historial del cliente. | 8 | Escalabilidad | Alta | Margarita Villafañe | Sprint 3 |
| **[HU58](MOV01-F04-HU58)** | Creación de pedidos en línea | Como gerente de cuenta, quiero crear pedidos en línea, para registrar las solicitudes de mis clientes. | 5 | Escalabilidad | Alta | Andrés Rentería | Sprint 3 |
| **[HU64](MOV01-F05-HU64)** | Captura de fotos y videos | Como gerente de cuenta, quiero capturar fotos y videos durante mis visitas, para tener un registro visual de equipos y productos. | 5 | Escalabilidad | Alta | Margarita Villafañe | Sprint 2 |
| **[HU108](MOV01-F05-HU108)** | Procesar Multimedia | Como vendedor quiero que los videos capturados de instalación/uso se procesen automáticamente para obtener etiquetas (equipo, serie, cumplimiento básico) y disparar recomendaciones. | 5 | Escalabilidad | Alta | Margarita Villafañe | Sprint 2 |
| **[HU76](MOV02-F07-HU76)** | Creación Directa de Pedidos con Selección de Productos | Como cliente institucional autorizado, quiero poder crear nuevos pedidos directamente, seleccionando productos del catálogo de MediSupply, para adquirir los insumos que necesito. | 5 | Disponibilidad [ASR-DISP-01](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/110) | Alta | Margarita Villafañe | Sprint 3 |
| **[HU90](MOV02-F08-HU90)** | Realizar seguimiento del Pedido | Como cliente institucional, quiero ver si mi pedido en los estados definidos por el negocio por MediSupply, para hacerle seguimiento a mi pedido en el sistema correctamente. | 5 | Escalabilidad | Alta | Andrés Rentería | Sprint 1 |
| **[HU104](MOV01-F01-HU104)** | Inicio de sesión móvil | Como usuario de la aplicación móvil, quiero iniciar sesión con mis credenciales para acceder a las funcionalidades según mi rol (comercial o cliente institucional). | 3 | Seguridad | Medio | Andrés Rentería | Sprint 3 |
| **[HU105](MOV01-F01-HU105)** | Cierre de sesión móvil | Como usuario de la aplicación móvil, quiero cerrar mi sesión de forma segura para proteger mi información cuando use dispositivos compartidos o termine mi jornada laboral. | 2 | Seguridad | Bajo | Andrés Rentería | Sprint 3 |
| **[HU106](MOV01-F02-HU106)** | Consulta de Cliente por Parte de los Vendedores | Como vendedor de MediSupply, quiero poder consultar la información de los clientes institucionales (datos de contacto, historial de pedidos, estado de cuentas), para brindar un mejor servicio comercial y responder de forma ágil a sus solicitudes. | 3 | Confidencialidad [ASR-CONF-01](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/issues/66) | Medio | Margarita Villafañe | Sprint 3 |
| **[HU108](MOV01-F02-HU108)** | Registro de Clientes | Como Cliente de MediSupply, quiero poder realizar un registro en la aplicación móvil donde ingrese la información (datos de contacto, rol), para poder realizar pedidos y realizar un mejor seguimiento de estos desde la aplicación web. | 2 | No Aplica  | Bajo | Joyce Blanco | Sprint 3 |
| **[HU109](MOV01-F02-HU109)** | Consulta de entregas programadas | Como vendedor de MediSupply, quiero poder consultar la entrega de pedidos que tengo programadas para visualizar el detalle de la entrega para realizar la respectiva entrega  | 3 | No apica | Medio | Margarita Villafañe | Sprint 3 |

### #Total de historias: 22
### #Total de puntos de historia: 101
