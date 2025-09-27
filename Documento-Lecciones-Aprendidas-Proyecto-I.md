# 📚 **DOCUMENTO DE LECCIONES APRENDIDAS - PROYECTO I**
## **MediSupply**

---

## 🏗️ **LECCIONES APRENDIDAS**

## 1. 🛠️ **LECCIONES TÉCNICAS**

### 1.1 **Experimentos de Arquitectura**

#### ✅ **Experimento de Confidencialidad**
- **Propósito:** Validar controles de acceso contextual para proteger confidencialidad de datos
- **Tecnologías utilizadas:** AWS Cognito, Lambda (Autorizador), API Gateway, ECS Fargate, RDS PostgreSQL

#### ✅ **Experimento de Latencia - Resultados Documentados:**
- **Propósito:** Validar que la presencia de caché permite responder en ≤ 2 segundos
- **Tecnologías utilizadas:** Python/Flask, PostgreSQL, Redis, Postman, Locust

#### ✅ **Tecnologías Implementadas en Experimentos:**
- **AWS CDK:** Para definición y provisionamiento de infraestructura
- **Amazon API Gateway:** Gestión y exposición de APIs
- **ECS Fargate:** Para despliegue de microservicios en contenedores
- **Amazon RDS (PostgreSQL):** Base de datos relacional
- **Amazon ElastiCache (Redis):** Sistema de caché
- **Application Load Balancer:** Distribución de tráfico

### 1.3 **Prototipado y Usabilidad**

#### ✅ **Prototipos Desarrollados:**
- **Prototipo Web:** Figma con versión final e interactiva
- **Prototipo Móvil:** Figma con versión final e interactiva

#### ✅ **Criterios de Usabilidad Implementados:**
- **Navegación consistente:** Menús en ubicación fija
- **Retroalimentación inmediata:** Toasts, modales, cambios visuales
- **Estados de carga y error:** Estados visibles para cada acción
- **Botones deshabilitados:** Hasta cumplir condiciones mínimas
- **Estándar de iconografía:** Iconos universales y comprensibles

#### ✅ **Criterios de Accesibilidad Implementados:**
- **Contraste de color:** Ratio mínimo 4.5:1 (nivel AA)
- **Compatibilidad con lectores de pantalla:** Atributos aria-label, alt en imágenes
- **Navegación con teclado:** Elementos interactivos accesibles con Tab
- **Validación con herramientas:** Plugin Contrast y Color Blind en Figma

---

## 2. 👥 **LECCIONES DE GESTIÓN Y PROCESO**

### 2.1 **Metodología de Experimentación**

#### ✅ **Proceso de Experimentación Documentado:**
- **Diseño de experimentos:** Propósito, respuesta esperada, interpretación de resultados
- **Tecnologías asociadas:** Especificación clara de herramientas y servicios
- **Nivel de incertidumbre:** Evaluación de riesgos técnicos

### 2.2 **Lecciones del Plan de Trabajo y Priorización**

#### ✅ **Feedback Recibido sobre Sprint 1:**
- **Problema identificado:** Registro de usuario no genera valor inmediato al usuario
- **Recomendación:** Priorizar pantallas donde el usuario pasa 80% del tiempo
- **Enfoque sugerido:** Máximo valor desde el primer sprint

#### ✅ **Historias de Usuario Duplicadas Identificadas:**
- **Creación de Pedidos:** Dos historias similares (directa vs en línea) con mismo puntaje
- **Problema:** Diferencia mínima entre vendedor y cliente seleccionando productos
- **Recomendación:** Consolidar en una sola historia reutilizable

#### ✅ **Priorización Mejorada Sugerida:**
1. **Generación de Rutas:** Indispensable para supervisores
2. **Creación de Pedidos:** Funcionalidad core del sistema
3. **Reportes de Ventas:** Valor alto para supervisores
4. **Localización de Productos en Bodegas:** Crítico para logística

#### ✅ **Recomendaciones para Futuros Sprints:**
1. **Enfoque en valor de usuario:** Priorizar funcionalidades donde usuarios pasan más tiempo
2. **Evitar duplicación:** Consolidar historias similares
3. **Validar diferencias reales:** Asegurar que historias separadas aporten valor único

### 2.3 **Internacionalización y Localización**

#### ✅ **Configuraciones Implementadas:**
- **Español (CO - Colombia):**
  - Idioma: Español neutro
  - Moneda: COP ($)
  - Formato de fecha: DD/MM/YYYY
  - Separadores numéricos: punto (.) para miles, coma (,) para decimales
  - Ejemplo: $1.250,50

- **Inglés (US - Estados Unidos):**
  - Idioma: Inglés estadounidense
  - Moneda: USD ($)
  - Formato de fecha: MM/DD/YYYY
  - Separadores numéricos: coma (,) para miles, punto (.) para decimales
  - Ejemplo: $1,250.50

#### ✅ **Criterios de Validación:**
- **Codificación UTF-8:** Para soportar acentos y caracteres especiales
- **Cambio dinámico de idioma:** ≥ 95% de textos deben cambiar dinámicamente
- **Validación en prototipo:** Pruebas realizadas con herramientas de Figma

---

## 3. 🏛️ **LECCIONES DE ARQUITECTURA Y DISEÑO**

### 3.1 **Estrategias de Caché Implementadas**

#### ✅ **Cache-Aside (Lazy Loading):**
- **Lectura (GET):** Si consulta está en caché, se sirve desde ahí. Si no, se consulta BD, se guarda en caché y se devuelve
- **Escritura (PUT/UPDATE):** Cuando cambia stock/precio, se invalida entrada en caché
- **Consistencia:** La próxima lectura genera cache miss y obtiene valor actualizado
- **TTL:** Redis gestiona automáticamente con políticas LRU/LFU

#### ✅ **Resultados de Estrategia de Caché:**
- **Escenario 1 (Solo lectura):** 100% tasa de aciertos, latencia P95: 150ms
- **Escenario 2 (Lectura/escritura):** 90.92% tasa de aciertos, latencia P95: 240ms
- **Propagación de actualizaciones:** 10ms (vs 200ms objetivo)
- **Consistencia de datos:** 100% en ambos escenarios

### 3.2 **Tácticas de Arquitectura Aplicadas**

#### ✅ **Tácticas de Confidencialidad:**
- **Identificar Actores:** Amazon Cognito para gestión de identidades y tokens JWT
- **Autorizar Acciones:** API Gateway con Autorizador Lambda para validación contextual
- **Mantener traza de Auditoría:** CloudWatch Logs para registro inmutable

#### ✅ **Tácticas de Latencia:**
- **Gestionar recursos - Caché:** Estrategia Cache-Aside con invalidación selectiva
- **Reducir sobrecarga:** Shared-Data con ElastiCache para consultas frecuentes
- **Desacoplar tiempo de respuesta:** Caché independiza rendimiento de BD
- **Monitorizar:** Medición de cache hits/misses y latencia

### 3.3 **Lecciones del Experimento de Confidencialidad**

#### ✅ **Arquitectura de Seguridad Implementada:**
- **Componentes involucrados:**
  - Amazon API Gateway: Endpoint seguro de reportes
  - AWS Lambda (Autorizador): Lógica de autorización personalizada
  - Amazon Cognito: Proveedor de identidad y tokens JWT
  - Microservicio Reportes: Lógica de negocio en ECS Fargate
  - Amazon RDS PostgreSQL: Almacenamiento de datos

#### ✅ **Conectores de Seguridad:**
- **Invocación del Autorizador:** Comunicación síncrona API Gateway-Lambda
- **Enrutamiento a Backend:** Tráfico seguro desde API Gateway a microservicio
- **Consulta a Base de Datos:** Conexiones TCP/IP seguras

#### ✅ **Validación de Controles de Acceso:**
- **Contexto de solicitud:** Validación de horario
- **Autenticación:** Validación de tokens
- **Auditoría:** Registro inmutable en CloudWatch Logs

#### ✅ **Punto de Sensibilidad Identificado:**
- **Integración Autorizador Lambda + API Gateway:** Validación de contexto de seguridad antes de invocar microservicio
- **Validación requerida:** Eficiencia de aplicación de reglas dinámicas sin latencia inaceptable

#### ✅ **Beneficios Arquitectónicos Comprobados:**
- **Desacoplamiento:** La seguridad opera independientemente de la lógica de negocio
- **Observabilidad:** Cada decisión de acceso queda registrada y es medible
- **Trazabilidad completa:** Auditoría de todas las decisiones de autorización

#### ✅ **Ventajas Arquitectónicas Implementadas:**

**1. ABAC sin impacto en microservicios:**
- Gestión centralizada de atributos en Cognito 
- Evaluación dinámica de atributos para decisiones contextuales
- Evolución de políticas sin cambios en microservicios

**2. Contrato de datos enriquecido:**
- Inyección de contexto
- Capa de auditoría simplificada por consistencia de datos

**3. Framework de pruebas:**
- Perfiles de prueba que representan arquetipos reales (admin, high-risk, 24x7, restricted)
- Validación de lógica compleja sin dependencia de datos productivos
- Escenarios reproducibles y cobertura de casos límite

#### ✅ **Modelo Arquitectónico Ajustado:**
- **Evolución:** De autorización distribuida a arquitectura centralizada y contextual
- **Componentes clave:** API Gateway + Autorizador Lambda como punto único de control
- **Cognito enriquecido:** Con atributos de negocio contextuales
- **Pipeline de contexto:** Inyección de metadatos de seguridad a servicios

#### ✅ **Impacto Arquitectónico Medido:**
- **Desacoplamiento total:** Entre seguridad y lógica de negocio
- **Evolución de políticas:** Sin redeploy de microservicios
- **Trazabilidad completa:** De decisiones de autorización
- **Maduración hacia Zero Trust:** Evaluación individual de cada solicitud en su contexto completo

---

## 4. 🧪 **LECCIONES DE CALIDAD Y EXPERIMENTACIÓN**

### 4.1 **Resultados de Experimentos Documentados**

#### ✅ **Experimento de Latencia - Análisis de Resultados:**
- **Escenario 1 (Búsqueda y Navegación):** ✅ EXITOSO
  - Latencia P95: 150ms (objetivo < 200ms)
  - Tasa de aciertos caché: 100% (objetivo ≥ 95%)
  - Latencia promedio: 121.16ms (objetivo < 150ms)
  - Consistencia BD: 100%

- **Escenario 2 (Actualización en Tiempo Real):** ✅ EXITOSO CON OBSERVACIONES
  - Latencia de propagación: 10ms (objetivo < 200ms)
  - Consistencia de datos: 100%
  - Tasa de errores: 0% (objetivo < 1%)
  - Latencia P95: 240ms (objetivo < 200ms) - NO CUMPLE
  - Tasa de aciertos caché: 90.92% (objetivo ≥ 95%) - NO CUMPLE

#### ✅ **Herramientas de Pruebas Utilizadas:**
- **Locust:** Para pruebas de carga con 400 usuarios concurrentes
- **Postman:** Para pruebas de API
- **AWS CDK:** Para infraestructura como código
- **CloudWatch:** Para monitoreo y logs

---

## 6. 🎯 **RECOMENDACIONES BASADAS EN RESULTADOS**

### 6.1 **Recomendaciones de Arquitectura**

#### ✅ **Recomendaciones del Experimento de Confidencialidad:**
1. **Implementar ABAC (Attribute-Based Access Control):**
   - Centralizar gestión de atributos de negocio en AWS Cognito
   - Configurar políticas dinámicas basadas en contexto del usuario

2. **Optimizar Puerta de Entrada Contextual:**
   - Implementar validación de acceso en API Gateway
   - Configurar Lambda Authorizer para validaciones dinámicas

3. **Separar Responsabilidades de Seguridad:**
   - Desacoplar lógica de autorización del código de aplicación
   - Utilizar servicios AWS nativos para políticas de seguridad
   - Ventaja documentada: Escalabilidad independiente de servicios

#### ✅ **Recomendaciones del Experimento de Latencia:**
1. **Implementar Estrategia de Caché Cache-Aside:**
   - Configurar Redis (ElastiCache) para operaciones de lectura frecuentes
   - Implementar invalidación automática con TTL

#### ✅ **Recomendaciones de Arquitectura de Microservicios:**
1. **Separación Selectiva de Bases de Datos:**
   - Recomendación: Evaluar la posibilidad de separar las bases de datos para los funcionalidades más críticas (como el de pedidos)
   - Solución propuesta: Implementar bases de datos, manteniendo una base de datos compartida para servicios menos críticos

2. **Implementar Tempranamente CI/CD Pipeline:**
   - Configurar GitHub Actions para build, test y deployment

### 6.3 **Recomendaciones de UX Basadas en Resultados**

#### ✅ **Criterios de Usabilidad Documentados:**
2. **Retroalimentación Inmediata:**
   - Uso de toasts, modales o cambios visuales al ejecutar acciones

3. **Estados de Interfaz:**
   - Botones deshabilitados hasta que se cumplan condiciones mínimas como formularios válidos

**1. Navegabilidad y Scroll Bars:**
- **Recomendación:** Implementar scroll bars visibles donde aplique.

**2. Escalabilidad de Listas:**
- **Recomendación:** Implementar búsqueda y filtrado para listas extensas

**3. Búsqueda y Filtrado de Productos:**
- **Establecer Criterios de ordenamiento sugeridos: Alfabético, por categoría, por popularidad, por fecha de creación

**5. Mensajes de Confirmación y Colorimetría:**
- **Problema crítico:** "el tema de la colorimetría y los mensajes de confirmación las pantallas solamente el mismo mensaje en fondo blanco misma letra inclusive y solamente con un pluma una x o un cheque que no es tan claro y tiene que cambiar de fondo para que haya un contraste de colores y que sea muy evidente que hubo un error"
- **Impacto en usabilidad:** "hay cuentas pasan súper desapercibido el mensaje"

**10. Identificación de Roles:**
- **Solución sugerida: Implementar indicador de rol prominente en la barra lateral con formato "Usuario - Rol" para mejorar la visibilidad del contexto de permisos

---

## 📚 **REFERENCIAS Y DOCUMENTACIÓN**

### **Entregables Semanas 4-7:**
- [Semana 4 - Modelos de Arquitectura](Semana4-Entregable.md)
- [Semana 5 - Arquitectura Refinada](Semana5-Entregable.md)
- [Semana 6 - Experimentos y Prototipos](Semana6-Entregable.md)
- [Semana 7 - Resultados Finales](Semana7.md)

### **Experimentos Implementados:**
- [Diseño Experimento Confidencialidad](Diseño-experimento-‐-confidencialidad.md)
- [Diseño Experimento Latencia](Diseño-experimento-‐-latencia-v3.md)
- [Resultados Experimento Latencia](Resultados-experimento-‐-Consulta-catálogo.md)
- [Parte 2 Experimento Confidencialidad](Parte-2-Experimento-Confidencialidad.md)

### **Repositorios y Enlaces:**
- [Repositorio Experimento Confidencialidad](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/tree/main/experimentoConfidencialidad)
- [Repositorio Experimento Latencia](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/tree/main/experimentoLatencia)
- [Prototipo Web Figma](https://www.figma.com/design/4Slwvx2cvRCydf1JecQTxC/MediSupply)
- [Prototipo Móvil Figma](https://www.figma.com/design/4Slwvx2cvRCydf1JecQTxC/MediSupply)

---

*Documento elaborado por el Grupo 13 - Maestría en Ingeniería de Software*  
*Universidad de los Andes - Proyecto Integrador 1*  
