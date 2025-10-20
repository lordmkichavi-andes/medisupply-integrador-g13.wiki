# Gráficos de Cierre Sprint

**Sprint:** Sprint 1  
**Período:** 13/10/2025 - 19/10/25  
**Total de puntos:** 23 puntos

---

## 📊 Burndown Chart

### Gráfico de Burndown del Sprint
<img width="720" height="420" alt="image" src="https://github.com/user-attachments/assets/fc857724-bd4d-47b4-8cb4-7f727b86d011" />

### Análisis de Progreso vs Planificación

El arranque lento del Sprint 2 encaja con que el equipo concentró esfuerzo en HU042 (8 pts, con exigencia de Seguridad ASR-SEG-01) y HU010 (5 pts, generación de rutas ≤5s), ambas de mayor complejidad técnica y dependencia de pruebas/validaciones; esto generó WIP alto y pocas HUs “cerradas” al inicio. A mitad del sprint se observa la caída acelerada del burndown: indica que se liberaron en bloque HU042 y HU010 tras superar integración/QA, y se cerraron HU090 (seguimiento de pedido, 5 pts) y HU058 (creación de pedidos online, 5 pts), más acotadas funcionalmente, lo que permitió converger a cero. La relación entre historias sugiere que Seguridad y performance (HU042/HU010) fueron los cuellos de botella tempranos que retrasaron el cierre, mientras que las HUs sin atributos de calidad críticos (HU090/HU058) aportaron el “sprint finish” al final; para sostener este patrón sin riesgo, conviene planificar validaciones de seguridad y pruebas de rendimiento de HU042/HU010 desde el día 1 para evitar que vuelvan a acumularse y desplazar el cierre hacia el final.

---

## 📈 Velocity Chart 

### Gráfico de Velocidad del Equipo

<img width="720" height="420" alt="velocity_chart_sprint1" src="https://github.com/user-attachments/assets/cc5825ee-2bfb-461f-b822-9d9cb3a9a746" />

### Análisis de Velocidad
La grafica de esta semana sprint cuenta un cierre de las historias: comprometimos 23 puntos y entregamos 23 puntos. Empezamos con poca visibilidad de avance porque las historias más exigentes (como la HU042 y la HU010) concentraron esfuerzo y pruebas, ademas de ajustes necesarios transversales del equipo en infraestructura, pero al destrabarlas nos liberamos en bloquer y la barra de “Real” alcanzó a la de “Planeado”. En una línea: arrancamos lentos, aceleramos al final y cumplimos exactamente lo prometido; la lección es anticipar los problemas y dependencias para que esa capacidad de entrega se vea sin comprometer esfueros adicionales.

---

## 💎 Value Chart

### Gráfico de Valor Entregado
<img width="720" height="420" alt="image" src="https://github.com/user-attachments/assets/9862fba2-90d9-4f5a-b4cd-419c6a45ba2f" />


### Análisis de Valor
Con el cierre del sprint y todas las historias completadas (23/23 pts), el Business Value real alcanza al planeado: pasamos de un arranque de ~10% BV (6/23) a 100% de cumplimiento del BV comprometido para el sprint; es decir, el valor liberado al negocio quedó alineado con el objetivo inicial, confirmando que la desaceleración temprana fue transitoria y el flujo de valor se materializó al final.

---

## 🚀 Release Burndown Chart 

### Gráfico de Burndown de Release
<img width="720" height="432" alt="image" src="https://github.com/user-attachments/assets/bd9c29cb-3551-4c3f-ab02-793bc52207aa" />

### Gestión de Release
El Release Burndown parte con 101 pts y, tras el Sprint 1, el trabajo restante real queda en 78 pts, mientras que la trayectoria ideal lo proyectaba en ~67 pts; es decir, vamos ~11 pts por encima de lo esperado (rezago ≈ un 11% del total inicial). Si mantenemos esta pendiente real, la liberación no alcanzaría el objetivo en el Sprint 3 (la línea ideal baja a 34 en S2 y 0 en S3). La lectura operativa: el primer sprint quemó 23 pts (buena salida), pero por debajo del ritmo medio requerido (~33–34 pts/sprint). Para converger a la línea ideal en S2/S3 se necesita aumentar throughput (cerrar más HUs por sprint), reducir WIP y adelantar QA/integración de historias grandes, priorizando las de mayor valor/risgo para evitar arrastrarlas y que comprometan el cierre de la versión.

---

## 🧪 Code Coverage Chart

### Gráfico de Cobertura de Código
<img width="720" height="432" alt="image" src="https://github.com/user-attachments/assets/47fe62b9-d05f-43b1-a0ea-45df70e5173d" />

### Análisis por Módulo
| Módulo | Cobertura | Estado |
|--------|-----------|--------|
| Frontend | 86.97% | ✅ |
| Backend | 80% | ✅ |
| Mobile | 0.4% | ❌ |

En Frontend y Backend las pruebas unitarias están en un nivel saludable: hay base para refactors, integración continua estable y detección temprana de regresiones; aun así, conviene reforzar casos límite y pruebas alrededor de integraciones externas para evitar falsos verdes. En Mobile, en cambio, la cobertura es claramente una deuda técnica: hoy limita la confianza en cambios y hace frágiles los ciclos end-to-end.

---
