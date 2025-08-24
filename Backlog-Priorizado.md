# 🎯 **BACKLOG PRIORIZADO**

### **Evaluación por ASR:**
Cada ASR se evalúa según:

1. **Prioridad de Negocio**: Basado en las prioridades del refinamiento.
2. **Facilidad Serverless**: Considerando la arquitectura.

- **Primer número**: Negocio (5: Alto, 3: Medio, 1: Bajo)
- **Segundo número**: Arquitectura (5: Alto, 3: Medio, 1: Bajo)

---

### **ASR-SEG-37 (5,5) - Autenticación Web**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Alta
**Suma**: 10 (Máxima priorización)
**Justificación**: Cognito nativo AWS, implementación directa
| ID | Historia | Descripción |
|----|----------|-------------|
| HU37 | Iniciar sesión | Autenticación básica con correo y contraseña |

### **ASR-SEG-104 (5,5) - Autenticación Móvil**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media-Alta
**Suma**: 10
**Justificación**: Cognito + API Gateway, integración móvil
| ID | Historia | Descripción |
|----|----------|-------------|
| HU104 | Inicio de sesión móvil | Autenticación para aplicación móvil |

### **ASR-SEG-38 (5,4) - Cierre de Sesión Web**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Baja
**Suma**: 9
**Justificación**: Gestión de tokens, invalidación compleja
| ID | Historia | Descripción |
|----|----------|-------------|
| HU38 | Cerrar sesión | Cierre seguro de sesión |

### **ASR-LAT-28 (5,4) - Catálogo de Productos**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media-Alta
**Suma**: 9
**Justificación**: DynamoDB + API Gateway, consultas simples
| ID | Historia | Descripción |
|----|----------|-------------|
| HU28 | Listar productos | Navegación del catálogo |

### **ASR-SEG-105 (5,4) - Cierre de Sesión Móvil**
**Evaluación**: Prioridad negocio: Media, Facilidad serverless: Baja
**Suma**: 9
**Justificación**: Gestión de sesiones móviles, sincronización
| ID | Historia | Descripción |
|----|----------|-------------|
| HU105 | Cierre de sesión móvil | Cierre seguro en móvil |

### **ASR-SEG-03 (5,3) - Gestión de Vendedores**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media
**Suma**: 8
**Justificación**: CRUD con roles, DynamoDB + Cognito
| ID | Historia | Descripción |
|----|----------|-------------|
| HU03 | Registrar vendedor | Crear vendedores con roles y zonas |

### **ASR-SEG-33 (5,3) - Gestión de Productos**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media
**Suma**: 8
**Justificación**: CRUD productos, validaciones complejas
| ID | Historia | Descripción |
|----|----------|-------------|
| HU33 | Crear producto individual | Creación de SKU individual |

### **ASR-LAT-106 (5,3) - Consulta de Clientes**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media-Alta
**Suma**: 9
**Justificación**: Consultas optimizadas, DynamoDB queries
| ID | Historia | Descripción |
|----|----------|-------------|
| HU106 | Consulta de cliente por vendedores | Información de clientes institucionales |

### **ASR-ESC-53 (5,3) - Registro de Visitas**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media
**Suma**: 8
**Justificación**: Formularios complejos, validaciones
| ID | Historia | Descripción |
|----|----------|-------------|
| HU53 | Registro de detalles de la visita | Historial de interacciones |

### **ASR-ESC-90 (5,3) - Estado de Pedidos**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media
**Suma**: 8
**Justificación**: Consultas en tiempo real, WebSockets
| ID | Historia | Descripción |
|----|----------|-------------|
| HU90 | Visualización de estado recibido | Confirmación de pedidos |

### **ASR-SEG-67 (5,3) - Registro de Clientes**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media-Alta
**Suma**: 8
**Justificación**: Formularios de registro, validaciones
| ID | Historia | Descripción |
|----|----------|-------------|
| HU67 | Registro de cliente institucional | Autoregistro de clientes |

### **ASR-SEG-01 (5,3) - Gestión de Proveedores**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media
**Suma**: 8
**Justificación**: CRUD complejo, validaciones normativas
| ID | Historia | Descripción |
|----|----------|-------------|
| HU01 | Registrar proveedor | Registro con validación normativa sanitaria |

### **ASR-LAT-76 (5,4) - Creación de Pedidos**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Media-Alta
**Suma**: 9
**Justificación**: APIs de pedidos, validaciones en tiempo real
| ID | Historia | Descripción |
|----|----------|-------------|
| HU76 | Creación directa de pedidos | Pedidos por clientes institucionales |

### **ASR-ESC-58 (5,3) - Pedidos en Línea**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Alta
**Suma**: 8
**Justificación**: APIs Lambda simples, DynamoDB
| ID | Historia | Descripción |
|----|----------|-------------|
| HU58 | Creación de pedidos en línea | Pedidos por gerentes de cuenta |

### **ASR-ESC-43 (5,2) - Reportes de Metas**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Baja
**Suma**: 7
**Justificación**: Queries complejas, agregaciones
| ID | Historia | Descripción |
|----|----------|-------------|
| HU43 | Reporte de cumplimiento de metas | Seguimiento de objetivos |

### **ASR-ESC-57 (4,3) - Sugerencias de Productos**
**Evaluación**: Prioridad negocio: Muy Baja, Facilidad serverless: Muy Difícil
**Suma**: 7
**Justificación**: Algoritmos de recomendación complejos
| ID | Historia | Descripción |
|----|----------|-------------|
| HU57 | Registro sugerencia de productos | Recomendaciones durante visitas |

### **ASR-LAT-10 (3,3) - Generación de Rutas**
**Evaluación**: Prioridad negocio: Media, Facilidad serverless: Media
**Suma**: 6
**Justificación**: Algoritmos de optimización, servicios AWS
| ID | Historia | Descripción |
|----|----------|-------------|
| HU10 | Generar rutas base | Optimización de rutas logísticas |

### **ASR-ESC-02 (3,3) - Carga Masiva**
**Evaluación**: Prioridad negocio: Media, Facilidad serverless: Baja
**Suma**: 6
**Justificación**: Procesamiento de archivos, S3 + Lambda
| ID | Historia | Descripción |
|----|----------|-------------|
| HU02 | Carga masiva desde plantilla | Importación masiva de productos |

### **ASR-ESC-64 (3,2) - Captura Multimedia**
**Evaluación**: Prioridad negocio: Media, Facilidad serverless: Muy Difícil
**Suma**: 5
**Justificación**: Procesamiento de archivos multimedia
| ID | Historia | Descripción |
|----|----------|-------------|
| HU64 | Captura de fotos y videos | Evidencia visual de visitas |

### **ASR-SEG-42 (3,2) - Reportes de Ventas**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Baja
**Suma**: 5
**Justificación**: Queries complejas, agregaciones por vendedor
| ID | Historia | Descripción |
|----|----------|-------------|
| HU42 | Generar reporte de ventas por vendedor | Evaluación de rendimiento |

### **ASR-ESC-39 (3,1) - Planes de Venta**
**Evaluación**: Prioridad negocio: Alta, Facilidad serverless: Baja
**Suma**: 4
**Justificación**: Gestión compleja de planes, múltiples dimensiones
| ID | Historia | Descripción |
|----|----------|-------------|
| HU39 | Crear plan de venta | Planes con metas trimestrales |

### **ASR-ESC-50 (3,1) - Visualización de Rutas**
**Evaluación**: Prioridad negocio: Media, Facilidad serverless: Media
**Suma**: 4
**Justificación**: Geolocalización, servicios de mapas AWS
| ID | Historia | Descripción |
|----|----------|-------------|
| HU50 | Visualización de ruta diaria | Mapa de rutas de visitas |

---
