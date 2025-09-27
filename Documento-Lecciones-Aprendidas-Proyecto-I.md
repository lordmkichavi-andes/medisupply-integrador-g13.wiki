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

## 6. 🎯 **RECOMENDACIONES BASADAS EN RESULTADOS**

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
- **Problema identificado:** Dificultad para localizar productos específicos en catálogos extensos (200+ productos)
- **Necesidad de ordenamiento:** Falta de criterios claros de ordenamiento que faciliten la navegación
- **Criterios de ordenamiento sugeridos:** Alfabético, por categoría, por popularidad, por fecha de creación
- **Sugerencia implementada:** Implementar icono de lupa más visible y funcionalidad de búsqueda intuitiva para mejorar la experiencia de usuario

**5. Mensajes de Confirmación y Colorimetría:**
- **Problema crítico:** Falta de diferenciación visual en mensajes de confirmación, error y éxito, todos con el mismo estilo (fondo blanco, misma tipografía, solo iconos)
- **Impacto en usabilidad:** Los mensajes pasan desapercibidos debido a la falta de contraste visual y diferenciación cromática

**10. Identificación de Roles:**
- **Problema de claridad:** Falta de indicadores visuales claros que identifiquen el rol del usuario autenticado en la interfaz
- **Solución sugerida:** Implementar indicador de rol prominente en la barra lateral con formato "Usuario - Rol" para mejorar la visibilidad del contexto de permisos

---

*Documento elaborado por el Grupo 13 - Maestría en Ingeniería de Software*  
*Universidad de los Andes - Proyecto Integrador 1*  
