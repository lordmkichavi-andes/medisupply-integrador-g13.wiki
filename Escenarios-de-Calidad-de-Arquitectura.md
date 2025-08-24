# 📋 **ESCENARIOS DE CALIDAD DE ARQUITECTURA (ASR)**

## 🔐 **SEGURIDAD**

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

### **ASR-SEG-67: Registro Seguro de Cliente Institucional**

| Elemento | Descripción |
|---|---|
| **Fuente** | Cliente institucional que desea registrarse en el portal de autoservicio |
| **Estímulo** | Intento de registro de un nuevo cliente institucional con información sensible (NIT/RUT, datos de contacto, licencias) |
| **Artefacto** | Módulo de registro de clientes en el sistema MediSupply |
| **Ambiente** | Entorno de producción normal, acceso remoto desde aplicación móvil |
| **Respuesta** | Validación de NIT/RUT frente a fuentes oficiales, cifrado de datos sensibles y confirmación de registro con verificación de identidad |
| **Medida de la Respuesta** | 100% de los datos sensibles cifrados en tránsito y en reposo; validación de NIT/RUT con precisión ≥ 99.9%.|

### **ASR-SEG-104: Inicio de sesión móvil**

| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario de la aplicación móvil de MediSupply (comercial o cliente institucional) |
| **Estímulo** | Intento de inicio de sesión con credenciales en la aplicación móvil |
| **Artefacto** | Módulo de autenticación de la aplicación móvil de MediSupply |
| **Ambiente** | Entorno de producción normal, acceso remoto desde dispositivos móviles en distintas redes y ubicaciones |
| **Respuesta** | El sistema debe validar las credenciales ingresadas, aplicar autenticación multifactor y asignar permisos de acceso según el rol del usuario |
| **Medida de la Respuesta** | 100% de las credenciales transmitidas cifradas mediante TLS 1.2 o superior; autenticación multifactor obligatoria; precisión ≥ 99.9% en la asignación de roles y permisos |

### **ASR-SEG-105: Cierre de sesión móvil**

| Elemento | Descripción |
|---|---|
| **Fuente** | Usuario de la aplicación móvil de MediSupply |
| **Estímulo** | Solicitud de cierre de sesión tras finalizar el uso de la aplicación o al trabajar en un dispositivo compartido |
| **Artefacto** | Módulo de autenticación y gestión de sesiones de la aplicación móvil MediSupply |
| **Ambiente** | Entorno de producción normal, acceso desde dispositivos móviles en redes seguras o públicas |
| **Respuesta** | El sistema debe cerrar la sesión del usuario, invalidar los tokens de autenticación activos y eliminar cualquier dato sensible almacenado en caché local |
| **Medida de la Respuesta** | 100% de las sesiones finalizadas deben invalidar tokens |


## ⚡ **LATENCIA**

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

### **ASR-LAT-76: Creación de Pedidos**

| Elemento | Descripción |
|---|---|
| **Fuente** | Cliente institucional autorizado que crea un pedido |
| **Estímulo** | Solicitud de creación de un nuevo pedido seleccionando productos del catálogo de MediSupply |
| **Artefacto** | Módulo de creación de pedidos del sistema MediSupply |
| **Ambiente** | Entorno de producción normal, con múltiples usuarios concurrentes realizando pedidos |
| **Respuesta** | El sistema debe validar la disponibilidad de productos, calcular el tiempo estimado de entrega y registrar el pedido en tiempo real |
| **Medida de la Respuesta** | Confirmación del pedido en menos de 2 segundos |

### **ASR-LAT-106: Consulta de Cliente por Parte de los Vendedore**

| Elemento | Descripción |
|---|---|
| **Fuente** | Vendedor de MediSupply que consulta información de clientes institucionales |
| **Estímulo** | Solicitud de visualización de datos de un cliente (contacto, historial de pedidos, estado de cuentas) |
| **Artefacto** | Módulo de consulta de clientes de la aplicación móvil de MediSupply |
| **Ambiente** | Entorno de producción normal, con múltiples vendedores concurrentes accediendo a la aplicación móvil |
| **Respuesta** | El sistema debe recuperar y mostrar la información solicitada de forma ágil, optimizando las consultas a la base de datos y el envío de resultados |
| **Medida de la Respuesta** | Tiempo de respuesta menor a 3 segundos en el 95% de las consultas|


## 📈 **ESCALABILIDAD**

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

### **ASR-ESC-50: Visualización de ruta diaria**

| Elemento | Descripción |
|---|---|
| **Fuente** | Gerente de cuenta de MediSupply. |
| **Estímulo** | Solicitud de visualización de la ruta diaria en el módulo de geolocalización de la aplicación móvil. |
| **Artefacto** | Módulo de visualización de ruta de visitas en la aplicación móvil de MediSupply |
| **Ambiente** | Entorno de producción con conexión de datos móviles, bajo alta concurrencia. |
| **Respuesta** | El sistema debe mostrar un mapa con los puntos de visita del día y la ruta optimizada en menos de 3 segundos.|
| **Medida de la Respuesta** | Soportar hasta 400 solicitudes concurrentes de visualización de ruta con un 99% de éxito. |

### **ASR-ESC-53: Registro de detalles de la visita**

| Elemento | Descripción |
|---|---|
| **Fuente** | Gerente de cuenta de MediSupply. |
| **Estímulo** | Carga de registros por al final de la visita. |
| **Artefacto** | Formulario de registro de visita del sistema MediSupply. |
| **Ambiente** | Entorno de producción con conexión de datos móviles, bajo alta concurrencia. |
| **Respuesta** | El sistema debe procesar y almacenar de forma segura hasta 1.000 registros de visita por hora sin degradar el rendimiento.|
| **Medida de la Respuesta** | Soportar hasta 400 solicitudes concurrentes de registro de visitas con un 99% de éxito |

### **ASR-ESC-57: Registro Sugerencia de productos**

| Elemento | Descripción |
|---|---|
| **Fuente** | Gerente de cuenta de MediSupply. |
| **Estímulo** | Registro de sugerencias de productos en el historial de clientes. |
| **Artefacto** | Formulario de registro de visita del sistema MediSupply. |
| **Ambiente** | Módulo de registro de visita del sistema MediSupply. |
| **Respuesta** | El sistema debe ser capaz de procesar las  sugerencias de productos, asociándolas correctamente a cada visita y cliente.|
| **Medida de la Respuesta** | La funcionalidad de registro de sugerencias debe soportar 400 registros concurrentes con un 99% de éxito. |

### **ASR-ESC-58: Creación de pedidos en línea**

| Elemento | Descripción |
|---|---|
| **Fuente** | Gerente de cuenta de MediSupply. |
| **Estímulo** | Creación de pedidos por parte del gerente de cuenta |
| **Artefacto** | Módulo de creación de pedidos en la aplicación móvil de MediSupply. |
| **Ambiente** | Entorno de producción durante picos de demanda. |
| **Respuesta** | El sistema debe ser capaz de registrar el nuevo pedido, sincronizando la información con el sistema logístico de manera confiable.|
| **Medida de la Respuesta** | La funcionalidad de creación de pedidos debe debe soportar 400 registros concurrentes con un 99% de éxito. |


### **ASR-ESC-64: Captura de fotos y videos**

| Elemento | Descripción |
|---|---|
| **Fuente** | Gerente de cuenta de MediSupply. |
| **Estímulo** | Carga de fotos y videos como evidencia de las visitas realizadas. |
| **Artefacto** | Módulo de captura de evidencia visual en la aplicación móvil de MediSupply. |
| **Ambiente** | Entorno de producción durante picos de demanda. |
| **Respuesta** | El sistema debe gestionar la carga de archivos multimedia de forma asíncrona, asegurando que todos los archivos sean almacenados de manera segura y asociados a la visita correcta.|
| **Medida de la Respuesta** | El sistema debe soportar hasta 1500 subidas de imágenes o 500 videos por hora, manteniendo la confiabilidad y la integridad de los datos. |


### **ASR-ESC-90: Visualización de Estado Recibido**

| Elemento | Descripción |
|---|---|
| **Fuente** | Cliente institucional que consulta el estado de sus pedidos |
| **Estímulo** | Solicitud de visualización del estado “Recibido” de un pedido registrado en MediSupply |
| **Artefacto** | Módulo de consulta de estado de pedidos del sistema MediSupply |
| **Ambiente** | Entorno de producción con alta concurrencia de usuarios durante campañas sanitarias o picos de operación |
| **Respuesta** | El sistema debe escalar automáticamente para procesar múltiples consultas simultáneas y mostrar el estado actualizado del pedido sin degradar el rendimiento |
| **Medida de la Respuesta** | Soportar hasta 400 consultas de estado por minuto |


---