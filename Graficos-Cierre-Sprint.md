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
![image](https://github.com/user-attachments/assets/97c2345f-5c86-4a22-baf3-8300cfc5409c)

### Análisis de Valor
Analizado desde la perspectiva del Business Value Chart, la comparación de las dos semanas del Sprint 1 revela una historia de entrega de valor acelerada. Al finalizar la primera semana, con solo 5 de los 23 puntos de historia completados, el equipo había entregado apenas un 22% del valor de negocio total planeado para el sprint, mostrando una brecha significativa con el objetivo. Sin embargo, durante la segunda semana, el equipo realizó un esfuerzo masivo para completar los 18 puntos restantes, lo que provocó que el valor de negocio real entregado saltara del 22% al 100%. Por lo tanto, el gráfico de valor de negocio demuestra que el sprint pasó de un estado de bajo impacto en la primera mitad a una entrega de valor completa y exitosa gracias al trabajo concentrado en su semana final.

---

## 🚀 Release Burndown Chart 

### Gráfico de Burndown de Release
<img width="720" height="432" alt="image" src="https://github.com/user-attachments/assets/bd9c29cb-3551-4c3f-ab02-793bc52207aa" />

### Gestión de Release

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

---
