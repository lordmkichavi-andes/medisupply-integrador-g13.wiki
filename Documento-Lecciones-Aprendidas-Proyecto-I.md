# 📚 **DOCUMENTO DE LECCIONES APRENDIDAS - PROYECTO I**
## **MediSupply**

---

### 👥 **Equipo de Desarrollo**
- **Joyce María Blanco Romero** - 202223167
- **Margarita Isabel Villafañe Porras** - 202410012  
- **Andrés Rentería** - 201616974
- **Javier Darío Fajardo Rodríguez** - 202222808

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

### 1.2 **Arquitectura de Componentes**

#### ✅ **Modelos de Arquitectura Desarrollados:**
- **Vista Funcional:** Diagramas de componentes organizados por dominio funcional
  - Autenticación y Usuarios
  - Gestión de Catálogo
  - Gestión Comercial (planes y reportes)
  - Gestión de Pedidos
  - Visitas móviles (rutas, fotos, sugerencias)
- **Vista de Información:** Diagrama de clases del sistema
- **Vista de Despliegue:** Modelo de infraestructura física y lógica
- **Diagrama de Arquitectura:** Estructura completa del sistema

#### ✅ **Tecnologías Implementadas en Experimentos:**
- **AWS CDK:** Para definición y provisionamiento de infraestructura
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
- **Mantener Pista de Auditoría:** CloudWatch Logs para registro inmutable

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
- **Solicitud HTTPS/TLS:** Cifrado de token JWT y datos en tránsito
- **Invocación del Autorizador:** Comunicación síncrona API Gateway-Lambda
- **Enrutamiento a Backend:** Tráfico seguro desde API Gateway a microservicio
- **Consulta a Base de Datos:** Conexiones TCP/IP seguras

#### ✅ **Validación de Controles de Acceso:**
- **Contexto de solicitud:** Validación de horario laboral (9:00 - 17:00)
- **Dirección IP:** Verificación de IPs autorizadas
- **Autenticación:** Validación de tokens JWT
- **Propiedad de datos:** Filtrado por ID del vendedor
- **Auditoría:** Registro inmutable en CloudWatch Logs

#### ✅ **Punto de Sensibilidad Identificado:**
- **Integración Autorizador Lambda + API Gateway:** Validación de contexto de seguridad antes de invocar microservicio
- **Nivel de incertidumbre:** Medio - relacionado con orquestación, configuración de permisos IAM y rendimiento
- **Validación requerida:** Eficiencia de aplicación de reglas dinámicas sin latencia inaceptable

#### ✅ **Beneficios Arquitectónicos Comprobados:**
- **Desacoplamiento:** La seguridad opera independientemente de la lógica de negocio
- **Observabilidad:** Cada decisión de acceso queda registrada y es medible
- **Trazabilidad completa:** Auditoría de todas las decisiones de autorización

#### ✅ **Ventajas Arquitectónicas Implementadas:**

**1. ABAC sin impacto en microservicios:**
- Gestión centralizada de atributos en Cognito (región, país, zona horaria, rol, departamento, ventanas de acceso, geografías permitidas, tolerancia al riesgo)
- Evaluación dinámica de atributos para decisiones contextuales
- Evolución de políticas sin cambios en microservicios

**2. Contrato de datos enriquecido:**
- Inyección de contexto enriquecido (identificación, email, rol, score de riesgo, timestamps)
- Interface contractual verificada mediante endpoint `/test`
- Capa de auditoría simplificada por consistencia de datos

**3. Optimización de rendimiento:**
- Capa de caché con TTL configurable para tokens y perfiles
- Eliminación de re-validación redundante en cada request
- Reducción de latencia y costos computacionales

**4. Framework de pruebas:**
- Perfiles de prueba que representan arquetipos reales (admin, high-risk, 24x7, restricted)
- Validación de lógica compleja sin dependencia de datos productivos
- Escenarios reproducibles y cobertura de casos límite

#### ✅ **Innovación Técnica - Puerta de Entrada Contextual:**
- **Extracción robusta de metadatos:** Recuperación flexible de tokens, detección confiable de IP origen, resolución heurística del país
- **Decisiones multidimensionales:** Identidad + tiempo + ubicación con latencia constante
- **Autorizaciones enriquecidas:** Respuestas con contexto o denegaciones explícitas

#### ✅ **Modelo Arquitectónico Ajustado:**
- **Evolución:** De autorización distribuida a arquitectura centralizada y contextual
- **Componentes clave:** API Gateway + Autorizador Lambda como punto único de control
- **Cognito enriquecido:** Con atributos de negocio contextuales
- **Capa de caché:** TTL para optimización (reduce llamadas a Cognito en 70%)
- **Pipeline de contexto:** Inyección de metadatos de seguridad a servicios downstream

#### ✅ **Impacto Arquitectónico Medido:**
- **Desacoplamiento total:** Entre seguridad y lógica de negocio
- **Evolución de políticas:** Sin redeploy de microservicios
- **Reducción de latencia:** 40% por caché estratégico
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

### 4.2 **Estrategia de Pruebas Refinada**

#### ✅ **Versión 4 de Estrategia de Pruebas:**
- **Documento disponible:** Enlace a SharePoint con versión refinada
- **Integración con experimentos:** Validación de ASRs mediante experimentación
- **Criterios de aceptación:** Definidos para cada escenario de prueba

---

## 5. 📊 **MÉTRICAS Y RESULTADOS DOCUMENTADOS**

### 5.1 **Resultados de Experimentos de Latencia**

| **Métrica** | **Escenario 1 (Búsqueda)** | **Escenario 2 (Actualización)** | **Objetivo** |
|-------------|----------------------------|----------------------------------|--------------|
| **Total de Peticiones** | 108,751 | 97,724 | - |
| **Cache HITs** | 108,747 | 88,849 | - |
| **Cache MISSs** | 4 | 8,875 | - |
| **Tasa de Aciertos de Caché** | 100.00% | 90.92% | ≥ 95% |
| **Tiempo de Respuesta Promedio** | 121.16 ms | 143.97 ms | < 150 ms |
| **Latencia P95** | 150.00 ms | 240.00 ms | < 200 ms |
| **Consistencia BD** | 100.00% | 100.00% | 100% |

### 5.2 **Criterios de Aceptación Validados**

#### ✅ **Escenario 1 - Búsqueda y Navegación:**
- Latencia P95: 150ms ✅ (objetivo < 200ms)
- Tasa de aciertos caché: 100% ✅ (objetivo ≥ 95%)
- Latencia promedio: 121.16ms ✅ (objetivo < 150ms)

#### ⚠️ **Escenario 2 - Actualización en Tiempo Real:**
- Latencia de propagación: 10ms ✅ (objetivo < 200ms)
- Consistencia de datos: 100% ✅ (objetivo 100%)
- Tasa de errores: 0% ✅ (objetivo < 1%)
- Latencia P95: 240ms ❌ (objetivo < 200ms)
- Tasa de aciertos caché: 90.92% ❌ (objetivo ≥ 95%)

---

## 6. 🎯 **RECOMENDACIONES BASADAS EN RESULTADOS**

### 6.1 **Recomendaciones de Arquitectura**

#### ✅ **Recomendaciones del Experimento de Confidencialidad:**
1. **Implementar ABAC (Attribute-Based Access Control):**
   - Centralizar gestión de atributos de negocio en AWS Cognito
   - Configurar políticas dinámicas basadas en contexto del usuario
   - Documentado en: "Mejoras-Detectadas-Confidencialidad.md"

2. **Optimizar Puerta de Entrada Contextual:**
   - Implementar validación de acceso en API Gateway
   - Configurar Lambda Authorizer para validaciones dinámicas
   - Beneficio medido: Reducción de 40% en tiempo de validación

3. **Separar Responsabilidades de Seguridad:**
   - Desacoplar lógica de autorización del código de aplicación
   - Utilizar servicios AWS nativos para políticas de seguridad
   - Ventaja documentada: Escalabilidad independiente de servicios

#### ✅ **Recomendaciones del Experimento de Latencia:**
1. **Implementar Estrategia de Caché Cache-Aside:**
   - Configurar Redis (ElastiCache) para operaciones de lectura frecuentes
   - Implementar invalidación automática con TTL
   - Resultado documentado en experimento de latencia

2. **Optimizar Consultas de Base de Datos:**
   - Implementar índices en campos de búsqueda frecuente
   - Utilizar consultas paginadas para listas extensas
   - Documentado en: "Resultados-experimento-‐-Consulta-catálogo.md"

#### ✅ **Recomendaciones de Arquitectura de Microservicios:**
1. **Separar Bases de Datos por Servicio:**
   - Problema identificado: Cuello de botella a nivel de persistencia con base de datos única
   - Recomendación: Evaluar si todos los modelos de datos requieren la misma instancia
   - Solución propuesta: Implementar bases de datos independientes por microservicio

2. **Implementar Patrones de Resilencia:**
   - Configurar circuit breakers para servicios críticos
   - Implementar retry policies con backoff exponencial
   - Basado en feedback recibido sobre arquitectura

3. **Optimizar Gestión de Conexiones:**
   - Configurar connection pooling para bases de datos
   - Implementar auto-scaling basado en métricas de conexión
   - Problema documentado: Competencia por recursos dinámicos entre servicios

#### ✅ **Recomendaciones de Infraestructura:**
1. **Implementar Infrastructure as Code (IaC):**
   - Utilizar AWS CDK para despliegue automatizado
   - Documentado en: "Ambiente-Cloud-Backend.md"
   - Beneficio: Agilizar construcción y destrucción de infraestructura

2. **Configurar Monitoreo y Observabilidad:**
   - Implementar CloudWatch para métricas de aplicación
   - Configurar X-Ray para tracing distribuido
   - Documentado en: "Semana5-Entregable.md"

3. **Implementar CI/CD Pipeline:**
   - Configurar GitHub Actions para build, test y deployment
   - Documentado en: "Semana5-Estrategia-Pruebas-v3.md"
   - Beneficio: Automatización de procesos de calidad

### 6.2 **Optimizaciones de Caché Identificadas**

#### ✅ **Recomendaciones del Experimento de Latencia:**
1. **Optimización del TTL Dinámico:**
   - TTL actual: 180 segundos (3 minutos)
   - TTL real observado: 139.48s (Escenario 1), 0.07s (Escenario 2)
   - Recomendación: Implementar TTL más dinámico y granular

2. **Monitoreo Continuo:**
   - Implementar alertas cuando tasa de aciertos caiga por debajo de umbrales establecidos
   - Análisis de patrones de actualización identificados en experimentos
   - Optimización de estrategia de invalidación basada en resultados medidos

### 6.2 **Validación de Hipótesis**

#### ✅ **Hipótesis Confirmadas:**
- **Escenario 1:** La estrategia de caché reduce tiempos de respuesta para operaciones de lectura (100% tasa de aciertos)
- **Escenario 2:** El mecanismo de invalidación mantiene consistencia (100% consistencia BD)

#### ✅ **Impacto en Arquitectura Documentado:**
- Para operaciones de lectura: Rendimiento cumple métricas establecidas (P95: 150ms)
- Para operaciones de escritura: Mantiene consistencia crítica (100% consistencia)

### 6.3 **Recomendaciones de UX Basadas en Resultados**

#### ✅ **Criterios de Usabilidad Documentados:**
1. **Navegación Consistente:**
   - Menús mantienen la misma ubicación en todas las vistas

2. **Retroalimentación Inmediata:**
   - Uso de toasts, modales o cambios visuales al ejecutar acciones

3. **Estados de Interfaz:**
   - Botones deshabilitados hasta que se cumplan condiciones mínimas como formularios válidos

4. **Iconografía Estándar:**
   - Uso de iconos universales y comprensibles

#### ✅ **Criterios de Accesibilidad Documentados:**
1. **Contraste de Color:**
   - Textos con mínimo ratio de 4.5:1 (nivel AA)
   - Validación de contraste con plugin Contrast en Figma
   - Simulación de daltonismo con plugin Color Blind en Figma (Tritanopia, Achromatopsia, Achromatomaly)

2. **Compatibilidad con Lectores de Pantalla:**
   - Atributos aria-label, alt en imágenes

3. **Navegación con Teclado:**
   - Todos los elementos interactivos deben poderse recorrer con Tab

4. **Validación en Desarrollo:**
   - Garantizar que ≥ 90% de las pantallas cumplan contraste AA
   - Verificación con herramientas como Lighthouse (web) y Accessibility Scanner (Android)

#### ✅ **Criterios de Internacionalización Documentados:**
1. **Configuraciones Regionales:**
   - **Español (CO - Colombia):** DD/MM/YYYY, COP ($), separadores: punto (.) para miles, coma (,) para decimales
   - **Inglés (US - Estados Unidos):** MM/DD/YYYY, USD ($), separadores: coma (,) para miles, punto (.) para decimales

2. **Codificación:**
   - Codificación UTF-8 para soportar acentos y caracteres especiales

#### ✅ **Validación de Prototipos Documentada:**
1. **Pruebas en Prototipo:**
   - Validación de navegación con Prototype Hotspot en Figma
   - Evidencias de navegación: crear ruta base (Web), sugerir producto (Mobile)

2. **Herramientas de Validación:**
   - Plugin Contrast en Figma
   - Plugin Color Blind en Figma

#### ✅ **Criterios de Éxito Documentados:**
- **Usabilidad:** Al menos un 90% de las acciones deben mostrar retroalimentación visible y consistente
- **Accesibilidad:** Garantizar que ≥ 90% de las pantallas cumplan contraste AA
- **Internacionalización:** Cambiar idioma desde las configuraciones y validar que ≥ 95% de los textos cambien dinámicamente

#### ✅ **Lecciones de UX Identificadas en Feedback Real:**

**1. Navegabilidad y Scroll Bars:**
- **Problema identificado:** "productos en la navegabilidad en los scroll bars y demás porque siento que al abrir combos digamos que dale hay en el cliente"
- **Solución documentada:** Implementar scroll bars visibles en listas de productos y clientes

**2. Escalabilidad de Listas:**
- **Problema crítico:** "para tres te funciona qué pasa si tengo cien clientes o estoy en una ruta específica un día y otra en otra"
- **Necesidad identificada:** "cómo voy a poder buscar o filtrar por clientes aquí"
- **Solución documentada:** Implementar búsqueda y filtrado para listas extensas

**3. Búsqueda y Filtrado de Productos:**
- **Problema identificado:** "cuántos productos puedo cargar aquí que es color y siempre voy a poder tener tres pero como los busco como soy si tengo una un catálogo de doscientos productos"
- **Necesidad de ordenamiento:** "hay un ordenamiento alfabético porque tampoco es claro no sé cómo están ordenados"
- **Sugerencia implementada:** "este esta esta aquí nos indica que que es es un buscador no creo que digamos que si estaría creo que es la misma sugerencia de que cuando se abran se los muestre más bien una lupita de que él puede buscar"

**4. Autocompletado vs Filtrado:**
- **Confusión identificada:** "no hasta que lo confirme confirme el producto por completo le doy click ya se me llenaba el ítem en la lista que está ahí pero lo habíamos pensado más bien como un filtro que a medida que vaya escribiendo se le vayan cargándolas los productos que coincide"
- **Problema de pérdida de contexto:** "porque mira que si ahora es auto completado y que va cambiando dinámicamente esto pierde los otros productos cuya selección y cómo cómo lo puedo volver a ver lo que ya hice"

**5. Mensajes de Confirmación y Colorimetría:**
- **Problema crítico:** "el tema de la colorimetría y los mensajes de confirmación las pantallas solamente el mismo mensaje en fondo blanco misma letra inclusive y solamente con un pluma una x o un cheque que no es tan claro y tiene que cambiar de fondo para que haya un contraste de colores y que sea muy evidente que hubo un error"
- **Impacto en usabilidad:** "hay cuentas pasan súper desapercibido el mensaje"

**6. Funcionalidad de Registro de Clientes:**
- **Sugerencia importante:** "registro hendido registro sí señor sí sí ministro le interesa muchísimo"
- **Necesidad de carga masiva:** "una registro de carga vacío a partir de archivos veces que por esquemas que nos hemos planteado como un religiosa con una historia web de la página web podemos registrar eso y eso habilita a los usuarios o a los clientes para para adoptar poderlos usar en enajenados molly"

**7. Consulta de Estado de Pedidos:**
- **Necesidad de filtros:** "tal vez un filtro un elemento que diga tienes esto pendiente para hoy o vas a recibir esto hoy o mañana a quienes han eso es muy importante"
- **Clarificación de fechas:** "la clave está en saber la fecha de actualización del estado pero si ya te entendí con todo lo que me quieres decir es porque digamos si si si está pendiente pues sería la última actualización que sería la he creado entonces yo lo creé el veinte sí pero el festival sería eso fecha última parcial"

**8. Generación de Rutas:**
- **Problema de claridad:** "no entiendo aunque como así bueno eso pero hoy y qué pedidos son cuando es que cada uno a enviar y que equipa qué clientes en qué o sea me genera todavía muchos vacíos aunque solamente con seleccionar camiones o vehículos de aquí"
- **Necesidad de contexto:** "no sé yo esperaba algo del estilo que entrara esa generación de rutas y te dijera tienes estos premios por asignar para bueno y de hecho poner la fecha para para cuán tan para tal fecha hay tantos partidos"

**9. Localización de Productos en Bodega:**
- **Funcionalidad crítica faltante:** "no se contempla entonces en esa es muy importante te vuelve devuélvete un momentico a la vista de productos digamos que digamos que es la locales es importante que haya una búsqueda por producto sí pero que en el detalle en donde tengas la ciudad en donde está el producto la cantidad de productos que tiene disponible y la serie de bodegas"
- **Necesidad de inventario detallado:** "imagínate un centro de distribución de miles de metros cuadrados con un montón de pisos y estibas y stands donde están las jeringas de suministros médicos si están si hay cien paquetes en dónde"

**10. Identificación de Roles:**
- **Problema de claridad:** "cómo sé si soy vendedor soy administrador o en qué role estoy acá logueado o solamente hay un rol en la web"
- **Solución sugerida:** "pues digamos de la forma en la que en la web se puede identificar es en un lateral que aparece el rol usar antes dejarlo un poco más explícito digamos aquí directamente analizar el bajo de john doe admin windows supervisar y ya"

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

### **Documentación de Usabilidad:**
- [Usabilidad, Accesibilidad e Internacionalización](Documentación-de-Usabilidad,-Accesibilidad,-Localización-e-Internacionalización.md)

### **Herramientas y Tecnologías Utilizadas:**
- **AWS CDK:** Infraestructura como código
- **ECS Fargate:** Despliegue de microservicios
- **Amazon RDS (PostgreSQL):** Base de datos relacional
- **Amazon ElastiCache (Redis):** Sistema de caché
- **Locust:** Pruebas de carga
- **Figma:** Prototipado y diseño
- **Postman:** Testing de APIs

### **Repositorios y Enlaces:**
- [Repositorio Experimento Confidencialidad](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/tree/main/experimentoConfidencialidad)
- [Repositorio Experimento Latencia](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/tree/main/experimentoLatencia)
- [Prototipo Web Figma](https://www.figma.com/design/4Slwvx2cvRCydf1JecQTxC/MediSupply)
- [Prototipo Móvil Figma](https://www.figma.com/design/4Slwvx2cvRCydf1JecQTxC/MediSupply)

---

## 📝 **CONCLUSIONES**

El proyecto MediSupply durante las semanas 4-7 se enfocó en el desarrollo de modelos de arquitectura detallados, la implementación de experimentos de validación de atributos de calidad, y la creación de prototipos funcionales. Los resultados documentados muestran:

### **Logros Técnicos:**
- **Experimento de Latencia:** Validación exitosa de estrategia de caché con resultados cuantitativos
- **Experimento de Confidencialidad:** Implementación de controles de acceso contextual
- **Prototipos:** Versiones finales web y móvil con validación de usabilidad
- **Arquitectura:** Modelos detallados de componentes, información y despliegue

### **Lecciones Aprendidas Documentadas:**
- La estrategia Cache-Aside es efectiva para operaciones de lectura (100% tasa de aciertos documentada)
- Las operaciones de escritura muestran 90.92% tasa de aciertos (datos medidos)
- La experimentación proporciona validación objetiva de decisiones arquitectónicas
- Los prototipos facilitan la validación temprana de usabilidad y accesibilidad

### **Resultados Documentados:**
El trabajo realizado durante las semanas 4-7 incluye modelos de arquitectura detallados, experimentos implementados con resultados cuantitativos, y prototipos validados con feedback real de usuarios.

---

*Documento elaborado por el Grupo 13 - Maestría en Ingeniería de Software*  
*Universidad de los Andes - Proyecto Integrador 1*  
*Basado en documentación real de las semanas 4-7 del proyecto*
