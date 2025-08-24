# 📋 **ESCENARIOS DE CALIDAD DE ARQUITECTURA (ASR)**

## 🔐 **SEGURIDAD**

### **ASR-SEG-01: Autenticación y Control de Acceso**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Seguridad |
| **Fuente** | Usuario del sistema MediSupply |
| **Estímulo** | Intento de acceso a funcionalidades restringidas |
| **Artefacto** | Sistema de autenticación MediSupply |
| **Ambiente** | Entorno de producción normal |
| **Respuesta** | El sistema debe validar credenciales y asignar permisos según rol |
| **Medida de la Respuesta** | Autenticación en < 2 segundos con 99.9% de precisión |

### **ASR-SEG-02: Gestión Segura de Proveedores**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Seguridad |
| **Fuente** | Administrador MediSupply |
| **Estímulo** | Registro y edición de datos de proveedores |
| **Artefacto** | Módulo de gestión de proveedores |
| **Ambiente** | Operación normal administrativa |
| **Respuesta** | El sistema debe validar NIT único y mantener trazabilidad de cambios |
| **Medida de la Respuesta** | Validación de NIT en < 1 segundo con auditoría completa |

### **ASR-SEG-03: Trazabilidad de Inventario**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Seguridad |
| **Fuente** | Auxiliar logístico MediSupply |
| **Estímulo** | Registro de movimientos de inventario |
| **Artefacto** | Sistema de inventario y lotes |
| **Ambiente** | Bodega operativa normal |
| **Respuesta** | El sistema debe registrar trazabilidad de lotes y fechas de vencimiento |
| **Medida de la Respuesta** | 100% de trazabilidad de movimientos con auditoría |

### **ASR-SEG-01: Registrar proveedor**
| Elemento | Descripción |
|---|---|
| **Fuente** | Administrador |
| **Estímulo** | Registrar un proveedor con datos y países |
| **Artefacto** | Módulo de proveedores |
| **Ambiente** | Operación normal |
| **Respuesta** | Validar permisos y registrar proveedor |
| **Medida de la Respuesta** | 100% de registros creados únicamente por administradores autorizados y registrados en bitácora |

### **ASR-SEG-03: Registrar vendedor**
| Elemento | Descripción |
|---|---|
| **Fuente** | Supervisor |
| **Estímulo** | Crear vendedor con rol y zona |
| **Artefacto** | Módulo de vendedores |
| **Ambiente** | Operación normal |
| **Respuesta** | Asignar rol y restringir accesos |
| **Medida de la Respuesta** | 100% de vendedores deben quedar asociados a un rol válido y la acción registrada en auditoría |

### **ASR-SEG-33: Crear producto individual**
| Elemento | Descripción |
|---|---|
| **Fuente** | Proveedor |
| **Estímulo** | Crear un SKU puntual |
| **Artefacto** | Módulo de productos |
| **Ambiente** | Operación normal |
| **Respuesta** | Validar permisos y registrar SKU |
| **Medida de la Respuesta** | 100% de creaciones efectuadas por usuarios con permiso de proveedor, con traza de auditoría |

### **ASR-SEG-37: Iniciar sesión**
| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario |
| **Estímulo** | Ingresar correo y contraseña |
| **Artefacto** | Módulo de autenticación |
| **Ambiente** | Inicio de sesión normal |
| **Respuesta** | Validar credenciales y aplicar rol |
| **Medida de la Respuesta** | 100% de accesos otorgados solo tras validación de credenciales válidas |

### **ASR-SEG-38: Cerrar sesión**
| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario |
| **Estímulo** | Cerrar sesión |
| **Artefacto** | Módulo de autenticación |
| **Ambiente** | Dispositivo compartido o personal |
| **Respuesta** | Invalidar sesión y tokens |
| **Medida de la Respuesta** | 100% de tokens de sesión revocados tras el cierre de sesión |

### **ASR-SEG-42: Generar reporte de ventas por vendedor**
| Elemento | Descripción |
|---|---|
| **Fuente** | Supervisor |
| **Estímulo** | Generar reporte por vendedor |
| **Artefacto** | Módulo de reportes |
| **Ambiente** | Operación normal |
| **Respuesta** | Controlar acceso al reporte |
| **Medida de la Respuesta** | 100% de reportes visibles solo para usuarios con rol Supervisor |

## ⚡ **LATENCIA**

### **ASR-LAT-01: Localización Rápida de Productos**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Latencia |
| **Fuente** | Auxiliar logístico MediSupply |
| **Estímulo** | Consulta de ubicación de producto en bodega |
| **Artefacto** | Sistema de localización de productos |
| **Ambiente** | Bodega operativa normal |
| **Respuesta** | El sistema debe devolver ubicación exacta del producto |
| **Medida de la Respuesta** | Respuesta en < 1 segundo para 95% de las consultas |

### **ASR-LAT-02: Consulta de Stock Multi-bodega**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Latencia |
| **Fuente** | Vendedor MediSupply |
| **Estímulo** | Consulta de stock por bodega y país |
| **Artefacto** | Sistema de inventario distribuido |
| **Ambiente** | Entorno de ventas normal |
| **Respuesta** | El sistema debe mostrar stock disponible en tiempo real |
| **Medida de la Respuesta** | Respuesta en < 2 segundos para consultas multi-bodega |

### **ASR-LAT-03: Búsqueda Eficiente de Productos**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Latencia |
| **Fuente** | Usuario MediSupply |
| **Estímulo** | Búsqueda por SKU o nombre de producto |
| **Artefacto** | Catálogo de productos |
| **Ambiente** | Interfaz de usuario normal |
| **Respuesta** | El sistema debe devolver resultados de búsqueda |
| **Medida de la Respuesta** | Búsqueda en < 1 segundo para 90% de consultas |

### **ASR-LAT-10: Generar rutas base**
| Elemento | Descripción |
|---|---|
| **Fuente** | Planificador |
| **Estímulo** | Generar rutas para hasta tres vehículos |
| **Artefacto** | Motor de cálculo de rutas |
| **Ambiente** | Operación normal |
| **Respuesta** | Calcular y mostrar rutas base |
| **Medida de la Respuesta** | Tiempo de cálculo ≤ 5 s por solicitud |

### **ASR-LAT-28: Listar productos**
| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario |
| **Estímulo** | Listar productos para navegar el catálogo |
| **Artefacto** | Catálogo / API de productos |
| **Ambiente** | Operación normal |
| **Respuesta** | Retornar lista con filtros/paginación |
| **Medida de la Respuesta** | Tiempo de respuesta ≤ 2 s por consulta |

## 📈 **ESCALABILIDAD**

### **ASR-ESC-01: Carga Masiva de Productos**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Escalabilidad |
| **Fuente** | Proveedor MediSupply |
| **Estímulo** | Carga de múltiples productos desde plantilla |
| **Artefacto** | Sistema de importación masiva |
| **Ambiente** | Operación normal de proveedores |
| **Respuesta** | El sistema debe procesar lotes de productos manteniendo rendimiento |
| **Medida de la Respuesta** | Procesamiento de 1000 productos en < 30 segundos |

### **ASR-ESC-02: Gestión de Cartera de Vendedores**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Escalabilidad |
| **Fuente** | Supervisor MediSupply |
| **Estímulo** | Asignación de 20-30 instituciones por vendedor |
| **Artefacto** | Sistema de gestión de cartera |
| **Ambiente** | Operación normal de supervisión |
| **Respuesta** | El sistema debe manejar asignaciones masivas de instituciones |
| **Medida de la Respuesta** | Asignación de 30 instituciones en < 5 segundos |

### **ASR-ESC-03: Reasignación Masiva de Cartera**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Escalabilidad |
| **Fuente** | Supervisor MediSupply |
| **Estímulo** | Reasignación en lote de instituciones entre vendedores |
| **Artefacto** | Sistema de reasignación masiva |
| **Ambiente** | Operación normal de supervisión |
| **Respuesta** | El sistema debe reasignar múltiples instituciones manteniendo integridad |
| **Medida de la Respuesta** | Reasignación de 100 instituciones en < 10 segundos |

### **ASR-ESC-02: Carga masiva desde plantilla**
| Elemento | Descripción |
|---|---|
| **Fuente** | Proveedor |
| **Estímulo** | Cargar múltiples productos desde plantilla estándar |
| **Artefacto** | Módulo de productos / importador |
| **Ambiente** | Operación normal con cargas en lote |
| **Respuesta** | Procesar carga masiva completa |
| **Medida de la Respuesta** | Procesar ≥5.000 filas en un solo lote sin fallos de consistencia |

### **ASR-ESC-39: Crear plan de venta**
| Elemento | Descripción |
|---|---|
| **Fuente** | Supervisor |
| **Estímulo** | Crear planes con metas por producto, región y trimestre |
| **Artefacto** | Módulo de planes de venta |
| **Ambiente** | Múltiples planes activos |
| **Respuesta** | Guardar y habilitar consulta de planes |
| **Medida de la Respuesta** | Mantener ≥100 planes activos sin degradación funcional |

### **ASR-ESC-43: Reporte de cumplimiento de metas**
| Elemento | Descripción |
|---|---|
| **Fuente** | Supervisor |
| **Estímulo** | Consultar reportes de cumplimiento de metas por vendedor y período |
| **Artefacto** | Módulo de reportes |
| **Ambiente** | Múltiples vendedores y períodos |
| **Respuesta** | Generar y mostrar reporte agregado |
| **Medida de la Respuesta** | Generar reporte con ≥10.000 registros sin errores por volumen |

## 🔄 **ESCALABILIDAD Y LATENCIA**

### **ASR-ESC-LAT-01: Optimización Dinámica de Rutas**

| Elemento | Descripción |
|---|---|
| **Atributo de Calidad** | Escalabilidad y Latencia |
| **Fuente** | Planificador MediSupply |
| **Estímulo** | Recalculo de rutas ante incidencias o retrasos |
| **Artefacto** | Sistema de optimización dinámica de rutas |
| **Ambiente** | Operación normal de planificación |
| **Respuesta** | El sistema debe recalcular rutas manteniendo ETA comprometida |
| **Medida de la Respuesta** | Recalculo en < 3 segundos manteniendo 95% de ETAs originales |

---