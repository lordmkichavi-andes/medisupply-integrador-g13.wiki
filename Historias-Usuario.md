# 📋 **HISTORIAS USUARIO**

## 🖥️ **COMPONENTE WEB**

### 📋 **Listado de Historias de Usuario**

| Identificador | Nombre | Descripción | Estimación|Atributo de calidad|Priodidad|Autor |
|---------------|--------|-------------|-------------|-------------|-------------|-------------|
| **[HU01](WEB-01-F01-HU01)** | Registrar proveedor | Como administrador quiero registrar un proveedor con datos y países para activarlo cumpliendo normativa sanitaria. | 5|Seguridad|Alta|Joyce Blanco |
| **[HU02](WEB-01-F01-HU02)** | Carga masiva desde plantilla | Como proveedor quiero cargar múltiples productos desde una plantilla estándar para reducir tiempos. | 5|Escalabilidad|Media|Javier Fajardo |
| **[HU03](WEB-02-F03-HU03)** | Registrar vendedor | Como supervisor quiero crear vendedores con rol y zona para controlar su acceso. | 3|Seguridad|Alta|Joyce Blanco |
| **[HU04](WEB-02-F03-HU04)** | Asignar instituciones a vendedor | Como supervisor quiero asignar instituciones (20–30) a un vendedor para organizar su cartera. | 3|Escalabilidad|Media| Javier Fajardo |
| **[HU05](WEB-02-F03-HU05)** | Reasignación masiva de cartera | Como supervisor quiero reasignar instituciones en lote para balancear carga.|8|Escalabilidad|Baja| Joyce Blanco |
| **[HU06](WEB-02-F03-HU06)** | Consultar cartera asignada | Como vendedor quiero visualizar mis instituciones asignadas para planear visitas.|3|Latencia|Baja| Javier Fajardo |
| **[HU07](WEB-03-F06-HU07)** | Localizar producto en bodega (≤1s) | Como auxiliar logístico quiero ubicar un producto (pasillo/estante/posición) en menos de un segundo para preparar pedidos a tiempo.|8|Latencia|Media| Joyce Blanco |
| **[HU08](WEB-03-F06-HU08)** | Ver lote y vencimiento | Como auxiliar logístico quiero ver lote y fecha de vencimiento para reducir pérdidas por caducidad. |2|Seguridad|Alta| Javier Fajardo |
| **[HU09](WEB-03-F06-HU09)** | Stock multi-bodega en tiempo real (≤2s) | Como vendedor quiero consultar stock por bodega y país en menos de dos segundos para prometer disponibilidad real.|13|Latencia|Media | Joyce Blanco |
| **[HU10](WEB-03-F07-HU10)** | Generar rutas base (≤5s, hasta 3 vehículos) | Como planificador quiero generar rutas para hasta tres vehículos en menos de cinco segundos para validar el cálculo base.|5|Latencia|Media | Javier Fajardo |
| **[HU11](WEB-03-F07-HU11)** | Añadir ventanas de entrega | Como planificador quiero considerar ventanas horarias en la optimización para cumplir compromisos de entrega.|8|Latencia|Media | Joyce Blanco |
| **[HU12](WEB-03-F07-HU12)** | Recalcular ante incidencias | Como planificador quiero recalcular rutas ante retrasos/fallas para mantener la ETA comprometida. |8|Escalabilidad y Latencia|Baja| Javier Fajardo |
| **[HU13](WEB-03-F07-HU13)** | Persistir y exponer rutas por API | Como planificador quiero rutas persistidas y disponibles por API para integrarlas con preparación y seguimiento.|8|Seguridad|Media | Joyce Blanco |
| **[HU14](WEB-01-F01-HU14)** | Editar proveedor | Como administrador quiero editar datos del proveedor (excepto NIT) para mantener información vigente y revalidar cuando aplique.|3|Seguridad|Media | Javier Fajardo |
| **[HU15](WEB-01-F01-HU15)** | Listar proveedores | Como usuario quiero ver la lista de proveedores con filtros y paginación para encontrar registros rápidamente. |2|Seguridad|Media | Joyce Blanco |
| **[HU16](WEB-01-F01-HU16)** | Buscar por NIT/nombre | Como usuario quiero buscar proveedores por NIT o nombre para acceder al registro específico en poco tiempo. |2|Latencia|Alta| Javier Fajardo |
| **[HU17](WEB-01-F01-HU17)** | Ver detalle de proveedor | Como usuario quiero ver el detalle del proveedor para validar estado, certificaciones y países. |2|Seguridad|Alta| Joyce Blanco |
| **[HU18](WEB-01-F01-HU18)** | Activar/desactivar proveedor | Como administrador quiero activar o desactivar un proveedor para controlar su disponibilidad operativa. |2|Seguridad|Alta| Javier Fajardo |
| **[HU19](WEB-02-F03-HU19)** | Editar vendedor | Como supervisor quiero editar datos del vendedor para mantener información actualizada.|3|Seguridad|Alta | Joyce Blanco |
| **[HU20](WEB-02-F03-HU20)** | Desactivar vendedor | Como supervisor quiero desactivar un vendedor para revocar acceso cuando sea necesario.|2|Seguridad|Alta | Javier Fajardo |
| **[HU21](WEB-03-F06-HU21)** | Registrar ingreso de inventario | Como auxiliar quiero registrar ingresos por recepción para actualizar stock y lotes con trazabilidad.|3|Seguridad|Alta | Joyce Blanco |
| **[HU22](WEB-03-F06-HU22)** | Registrar salida/picking | Como auxiliar quiero registrar salidas por pedido para mantener trazabilidad de inventario.|3|Seguridad|Alta | Javier Fajardo |
| **[HU23](WEB-03-F06-HU23)** | Ajuste de inventario | Como supervisor de bodega quiero ajustar diferencias de stock con justificación para auditoría, para mantener datos correctos.|5|Seguridad|Alta | Joyce Blanco |
| **[HU24](WEB-03-F07-HU24)** | Confirmación de entrega (PoD) web | Como coordinador quiero registrar confirmaciones de entrega con firma o foto para cerrar pedidos. |8|Seguridad|Media| Javier Fajardo |
| **[HU25](WEB-03-F07-HU25)** | Devolución y reintegro a inventario | Como coordinador quiero registrar devoluciones y reintegro de stock para mantener existencias correctas.|5|Seguridad|Alta | Joyce Blanco |
| **[HU26](WEB-02-F03-HU26)** | Listar vendedores | Como supervisor quiero listar vendedores para gestionarlos rápidamente.|2|Latencia|Alta | Javier Fajardo |
| **[HU27](WEB-02-F03-HU27)** | Ver detalle de vendedor | Como supervisor quiero ver el detalle de un vendedor para validar su información.|2|Seguridad|Alta | Joyce Blanco |
| **[HU28](WEB-01-F02-HU28)** | Listar productos | Como usuario quiero listar productos para navegar el catálogo cargado.|2|Latencia|Alta | Javier Fajardo |
| **[HU29](WEB-01-F02-HU29)** | Ver detalle de producto | Como usuario quiero ver el detalle de un producto para revisar ficha y condiciones. |2|Seguridad|Alta| Joyce Blanco |
| **[HU30](WEB-01-F02-HU30)** | Buscar productos por SKU/nombre | Como usuario quiero buscar productos por SKU o nombre para encontrarlos rápidamente.|2|Latencia|Alta | Javier Fajardo |
| **[HU31](WEB-03-F07-HU31)** | Listar rutas | Como planificador quiero listar rutas para monitorear la operación.|2|Escalabilidad|Media | Joyce Blanco |
| **[HU32](WEB-03-F07-HU32)** | Ver detalle de ruta | Como planificador quiero ver el detalle de una ruta para validar secuencias y ETA. |3|Seguridad|Alta| Javier Fajardo |
| **[HU33](WEB-01-F02-HU33)** | Crear producto individual | Como proveedor quiero crear un producto de forma individual para publicar un SKU puntual sin esperar una importación masiva.|3|Seguridad|Alta| Joyce Blanco |
| **[HU34](WEB-01-F02-HU34)** | Editar producto | Como proveedor quiero editar los datos de un producto para mantener la información vigente. |3|Seguridad|Alta| Javier Fajardo |
| **[HU35](WEB-01-F02-HU35)** | Desactivar producto | Como administrador quiero desactivar un producto para que no se oferte, preservando su historial. |2|Seguridad|Alta| Joyce Blanco |
| **[HU36](Auth-HU36)** | Invitar/registrar usuario | Como administrador quiero invitar/registrar usuarios (correo y rol) para que puedan acceder al sistema.|5|Seguridad|Alta | Javier Fajardo |
| **[HU37](Auth-HU37)** | Iniciar sesión | Como usuario quiero iniciar sesión con correo y contraseña para acceder a las funciones según mi rol. |3|Seguridad|Alta| Joyce Blanco |
| **[HU38](Auth-HU38)** | Cerrar sesión | Como usuario quiero cerrar sesión para proteger mi cuenta en dispositivos compartidos.|2|Seguridad|Alta | Javier Fajardo |
| **[HU39](WEB-02-F04-HU39)** | Crear plan de venta | Como supervisor quiero crear planes de venta con metas por producto, región y período trimestral para establecer objetivos comerciales.|8|Escalabilidad|Alta  | Joyce Blanco |
| **[HU40](WEB-02-F04-HU40)** | Asignar metas a vendedor | Como supervisor quiero asignar metas específicas a cada vendedor para medir su rendimiento. |3|Escalabilidad|Media | Javier Fajardo |
| **[HU41](WEB-02-F04-HU41)** | Consultar planes de venta | Como supervisor quiero consultar los planes de venta vigentes para hacer seguimiento a los objetivos. |3|Escalabilidad|Alta| Joyce Blanco |
| **[HU42](WEB-02-F05-HU42)** | Generar reporte de ventas por vendedor | Como supervisor quiero generar reportes de ventas por vendedor para evaluar su rendimiento.|8|Seguridad|Alta | Javier Fajardo |
| **[HU43](WEB-02-F05-HU43)** | Reporte de cumplimiento de metas | Como supervisor quiero consultar reportes de cumplimiento de metas por vendedor y período. |5|Escalabilidad|Alta| Joyce Blanco |
| **[HU44](WEB-02-F05-HU44)** | Informe de cartera por vendedor | Como supervisor quiero generar informes de cartera asignada y actividad por vendedor. |5|Escalabilidad|Alta| Javier Fajardo |
| **[HU45](WEB-02-F05-HU45)** | Dashboard de métricas comerciales | Como supervisor quiero visualizar métricas comerciales en tiempo real para tomar decisiones.|8|Escalabilidad|Alta | Joyce Blanco |
| **[HU107](WEB-01-F01-HU107)** | Registro de Usuarios vía CSV |Como administrador de MediSupply, quiero poder registrar usuarios en el sistema mediante la carga de un archivo CSV con su información, para que dichos usuarios puedan iniciar sesión desde cualquier dispositivo sin necesidad de crearlos manualmente uno a uno.|3|Seguridad|Alta | Javier Fajardo |

---

## 📚 **Organización por Épicas**

### 🏪 **ÉPICA WEB-01: Módulo de Compras y Proveedores**

#### **WEB-F01: Registro de proveedores y certificaciones**
- HU01 — Registrar proveedor
- HU14 — Editar proveedor
- HU15 — Listar proveedores
- HU16 — Buscar por NIT/nombre
- HU17 — Ver detalle de proveedor
- HU18 — Activar/desactivar proveedor

#### **WEB-F02: Carga de productos (masiva e individual)**
- HU02 — Carga masiva desde plantilla
- HU28 — Listar productos
- HU29 — Ver detalle de producto
- HU30 — Buscar productos por SKU/nombre
- HU33 — Crear producto individual
- HU34 — Editar producto
- HU35 — Desactivar producto

### 💼 **ÉPICA WEB-02: Módulo de Ventas y Clientes**

#### **WEB-F03: Vendedores y cartera**
- HU03 — Registrar vendedor
- HU04 — Asignar instituciones a vendedor
- HU05 — Reasignación masiva de cartera
- HU06 — Consultar cartera asignada
- HU19 — Editar vendedor
- HU20 — Desactivar vendedor
- HU26 — Listar vendedores
- HU27 — Ver detalle de vendedor

### 🚚 **ÉPICA WEB-03: Logística e Inventarios**

#### **WEB-F06: Consulta y localización de productos en bodega**
- HU07 — Localizar producto en bodega (≤1s)
- HU08 — Ver lote y vencimiento
- HU09 — Stock multi-bodega en tiempo real (≤2s)
- HU21 — Registrar ingreso de inventario
- HU22 — Registrar salida/picking
- HU23 — Ajuste de inventario

#### **WEB-F07: Rutas y asignación automática**
- HU10 — Generar rutas base (≤5s, hasta 3 vehículos)
- HU11 — Añadir ventanas de entrega
- HU12 — Recalcular ante incidencias
- HU13 — Persistir y exponer rutas por API
- HU24 — Confirmación de entrega (PoD) web
- HU25 — Devolución y reintegro a inventario
- HU31 — Listar rutas
- HU32 — Ver detalle de ruta

### 🔐 **Transversal: Autenticación y Acceso**

#### **Auth y sesiones**
- HU36 — Invitar/registrar usuario
- HU37 — Iniciar sesión
- HU38 — Cerrar sesión
