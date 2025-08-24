# 🎯 **BACKLOG PRIORIZADO**

## 🌳 **ÁRBOL DEL BACKLOG PRIORIZADO**

```
                                    🎯 UTILIDAD
                                       |
                    _____________________|_____________________
                   |                                           |
              📈 DESEMPEÑO                                🔐 SEGURIDAD
                   |                                           |
          _________|_________                          ________|________
         |                   |                        |                |
    🚀 ESCALABILIDAD    ⚡ LATENCIA                  🔐 SEG-37      🔐 SEG-104
         |                   |                      (5,5)           (5,5)
         |                   |                        |                |
    _____|_____         _____|_____              ____|____        ____|____
   |     |     |       |     |     |            |         |      |         |
ESC-02 ESC-39 ESC-43  LAT-28 LAT-76 LAT-106   SEG-38  SEG-105  SEG-03  SEG-33
(3,3)  (3,1)  (5,2)   (5,4)  (5,3)  (5,3)     (5,4)   (5,4)    (5,3)   (5,3)
   |     |     |       |     |     |            |         |      |         |
ESC-53 ESC-90 ESC-57  LAT-10               SEG-67    SEG-01  SEG-42
(5,3)  (5,3)  (4,3)   (3,3)                (5,3)     (5,3)   (3,2)
   |     |     |
ESC-58 ESC-64 ESC-50
(5,3)  (3,2)  (3,1)
```

---

---

## 📊 **REQUISITOS DE CALIDAD CON PRIORIDAD**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│             │    │             │    │             │
│  CLIENTES   │    │  SEG-37     │    │ ARQUITECTO  │
│             │    │  (5,5)      │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-104    │
                   │  (5,5)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-38     │
                   │  (5,4)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  LAT-28     │
                   │  (5,4)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-105    │
                   │  (5,4)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-03     │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-33     │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  LAT-106    │
                   │  (5,4)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-53     │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-90     │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-67     │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-01     │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  LAT-76     │
                   │  (5,4)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-58     │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-43     │
                   │  (5,2)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-57     │
                   │  (4,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  LAT-10     │
                   │  (3,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-02     │
                   │  (3,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-64     │
                   │  (3,2)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  SEG-42     │
                   │  (3,2)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-39     │
                   │  (3,1)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ESC-50     │
                   │  (3,1)      │
                   └─────────────┘

                                   5: Alto, 3: Medio, 1: Bajo
```

---

---


### **Evaluación por ASR:**
Cada ASR se evalúa según:

1. **Prioridad de Negocio**: Basado en las prioridades del refinamiento.
2. **Arquitectura**: Considerando la arquitectura.

- **Primer número**: Negocio (5: Alto, 3: Medio, 1: Bajo)
- **Segundo número**: Arquitectura (5: Alto, 3: Medio, 1: Bajo)

---

### **ASR-SEG-37 (5,5) - Autenticación Web**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU37 | Iniciar sesión | Autenticación básica con correo y contraseña |

### **ASR-SEG-104 (5,5) - Autenticación Móvil**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU104 | Inicio de sesión móvil | Autenticación para aplicación móvil |

### **ASR-SEG-38 (5,4) - Cierre de Sesión Web**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU38 | Cerrar sesión | Cierre seguro de sesión |

### **ASR-LAT-28 (5,4) - Catálogo de Productos**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU28 | Listar productos | Navegación del catálogo |

### **ASR-SEG-105 (5,4) - Cierre de Sesión Móvil**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU105 | Cierre de sesión móvil | Cierre seguro en móvil |

### **ASR-SEG-03 (5,3) - Gestión de Vendedores**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU03 | Registrar vendedor | Crear vendedores con roles y zonas |

### **ASR-SEG-33 (5,3) - Gestión de Productos**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU33 | Crear producto individual | Creación de SKU individual |

### **ASR-LAT-106 (5,3) - Consulta de Clientes**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU106 | Consulta de cliente por vendedores | Información de clientes institucionales |

### **ASR-ESC-53 (5,3) - Registro de Visitas**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU53 | Registro de detalles de la visita | Historial de interacciones |

### **ASR-ESC-90 (5,3) - Estado de Pedidos**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU90 | Visualización de estado recibido | Confirmación de pedidos |

### **ASR-SEG-67 (5,3) - Registro de Clientes**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU67 | Registro de cliente institucional | Autoregistro de clientes |

### **ASR-SEG-01 (5,3) - Gestión de Proveedores**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU01 | Registrar proveedor | Registro con validación normativa sanitaria |

### **ASR-LAT-76 (5,3) - Creación de Pedidos**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU76 | Creación directa de pedidos | Pedidos por clientes institucionales |

### **ASR-ESC-58 (5,3) - Pedidos en Línea**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU58 | Creación de pedidos en línea | Pedidos por gerentes de cuenta |

### **ASR-ESC-43 (5,2) - Reportes de Metas**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU43 | Reporte de cumplimiento de metas | Seguimiento de objetivos |

### **ASR-ESC-57 (4,3) - Sugerencias de Productos**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU57 | Registro sugerencia de productos | Recomendaciones durante visitas |

### **ASR-LAT-10 (3,3) - Generación de Rutas**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU10 | Generar rutas base | Optimización de rutas logísticas |

### **ASR-ESC-02 (3,3) - Carga Masiva**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU02 | Carga masiva desde plantilla | Importación masiva de productos |

### **ASR-ESC-64 (3,2) - Captura Multimedia**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU64 | Captura de fotos y videos | Evidencia visual de visitas |

### **ASR-SEG-42 (3,2) - Reportes de Ventas**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU42 | Generar reporte de ventas por vendedor | Evaluación de rendimiento |

### **ASR-ESC-39 (3,1) - Planes de Venta**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU39 | Crear plan de venta | Planes con metas trimestrales |

### **ASR-ESC-50 (3,1) - Visualización de Rutas**
| ID | Historia | Descripción |
|----|----------|-------------|
| HU50 | Visualización de ruta diaria | Mapa de rutas de visitas |

---

