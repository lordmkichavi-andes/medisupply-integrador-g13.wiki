# 🎯 **BACKLOG PRIORIZADO**

## 🌳 **ÁRBOL DEL BACKLOG PRIORIZADO**

```
                                          🎯 UTILIDAD
                                               |
      _________________________________________|______________________________________________
     |                         |                               |                              |
🔐 SEGURIDAD              ⚡ DESEMPEÑO                        DISPONIBILIDAD             🔄 INTEGRACIÓN
     |                         |                                     |                         |
 ____|________              ___|________                             |                         |
|             |            |            |                     ASR-DISP-01                 ASR-INT-01
ASR-CONF-01 ASR-SEG-01    ASR-LAT-01  ASR-ESC-01              (5,2)                          (3,3)
(5,5)       (5,3)         (5,4)       (5,3)
```

-----

-----

## 📊 **REQUISITOS DE CALIDAD CON PRIORIDAD**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│             │    │             │    │             │
│  CLIENTES   │    │ ASR-CONF-01 │    │ ARQUITECTO  │
│             │    │  (5,5)      │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ASR-LAT-01 │
                   │  (5,4)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ASR-SEG-01 │
                   │  (5,3)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ASR-ESC-01 │
                   │  (5,2)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │ ASR-DISP-01 │
                   │  (5,2)      │
                   └─────────────┘
                   ┌─────────────┐
                   │             │
                   │  ASR-INT-01 │
                   │  (3,3)      │
                   └─────────────┘
 
                   5: Alto, 3: Medio, 1: Bajo
```

-----

-----

### **Evaluación por ASR:**

Cada ASR se evalúa según:

1.  **Prioridad de Negocio**: Basado en las prioridades del refinamiento.
2.  **Arquitectura**: Considerando la arquitectura.

<!-- end list -->

  - **Primer número**: Negocio (5: Alto, 3: Medio, 1: Bajo)
  - **Segundo número**: Arquitectura (5: Alto, 3: Medio, 1: Bajo)

-----

### **ASR-CONF-01 (5,5) - Confidencialidad de Datos de Cliente**

| ID | Historia | Descripción |
|---|---|---|
| HU-CONF-01 | Consultar clientes asignados | Vendedores solo pueden consultar la información de los clientes institucionales que tienen asignados, denegando todo acceso no autorizado. |

### **ASR-DISP-01 (5,2) - Alta Disponibilidad de Pedidos**

| ID | Historia | Descripción |
|---|---|---|
| HU-DISP-01 | Continuidad del servicio de pedidos | El servicio de creación de pedidos debe permanecer disponible y recuperarse en menos de 2 minutos si un nodo del sistema falla. |

### **ASR-LAT-01 (5,4) - Rendimiento del Catálogo**

| ID | Historia | Descripción |
|---|---|---|
| HU-LAT-01 | Visualización rápida del catálogo | El catálogo de productos debe cargarse y visualizarse en menos de 2 segundos con hasta 400 usuarios concurrentes. |

### **ASR-SEG-01 (5,3) - Control de Acceso a Reporte de Ventas por Vendedor**

| ID | Historia | Descripción |
|---|---|---|
| HU-SEG-01 | Generación de reporte de ventas por vendedor restringida | Solo los usuarios con rol de supervisor pueden generar el reportes de ventas por vendedor; los intentos no autorizados deben ser bloqueados y registrados. |

### **ASR-ESC-01 (5,3) - Escalabilidad del Catálogo de Productos**

| ID | Historia | Descripción |
|---|---|---|
| HU-ESC-01 | Soportar aumento de consultas | El sistema debe manejar un aumento de 10 a 30 consultas de productos por segundo sin interrupciones ni degradación del servicio. |

### **ASR-INT-01 (3,3) - Monitoreo de Rutas de Visitas en Tiempo Real**

| ID | Historia | Descripción |
|---|---|---|
| HU-INT-01 | Visualizar ubicación de ruta de visitas | Los supervisores pueden ver en un mapa la ubicación en tiempo real de ruta de visitas, con una actualización de menos de 500ms. |