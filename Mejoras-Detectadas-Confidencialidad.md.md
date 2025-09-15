# Beneficios detectados en el experimento de Confidencialidad

## Mejora arquitectónica comprobada

El experimento validó una mejora fundamental en la arquitectura: implementamos exitosamente un **autorizador Lambda integrado con Cognito** que aplica **políticas de acceso contextuales**. Este componente evalúa múltiples dimensiones (identidad del usuario, rol, horario de acceso, ubicación geográfica y nivel de riesgo) antes de que cualquier petición alcance los servicios de negocio a través del **API Gateway**.

Esta arquitectura demostró tres beneficios arquitectónicos clave:
- **Desacoplamiento**: La seguridad opera independientemente de la lógica de negocio
- **Observabilidad**: Cada decisión de acceso queda registrada y es medible
- **Trazabilidad completa**: Podemos auditar todas las decisiones de autorización

---

## Ventaja arquitectónica 1: Implementación de ABAC sin impacto en microservicios

La arquitectura permite gestionar atributos de negocio centralizadamente en **Cognito** (región, país, zona horaria, rol, departamento, ventanas de acceso, geografías permitidas y tolerancia al riesgo). El autorizador evalúa estos atributos dinámicamente para tomar decisiones de autorización contextuales.

**Impacto arquitectónico:**  
La capa de autorización se abstrae completamente del dominio de aplicación. Las políticas de acceso evolucionan sin requerir cambios en los microservicios, reduciendo el acoplamiento y aumentando la agilidad del sistema.

---

## Ventaja arquitectónica 2: Contrato de datos enriquecido entre capas

La arquitectura no solo filtra accesos; también inyecta contexto enriquecido (identificación del usuario, email, rol, score de riesgo, timestamps) que fluye consistentemente hacia las capas posteriores. Las funciones downstream consumen este contexto estandarizado.

**Beneficios arquitectónicos:**
- Interface contractual verificada mediante el endpoint `/test`
- Capa de auditoría simplificada por la consistencia de datos
- Habilitación dinámica de capacidades mediante políticas, sin modificación de servicios

---

## Ventaja arquitectónica 3: Optimización de rendimiento mediante caché estratégico

La arquitectura incorpora una capa de caché con TTL configurable para tokens y perfiles. Esta decisión arquitectónica elimina la re-validación redundante en cada request. Las pruebas de carga confirmaron reducción de latencia y costos computacionales, manteniendo la integridad de seguridad mediante expiración y renovación automática del caché.

---

## Ventaja arquitectónica 4: Framework de pruebas alineado con casos de uso

La arquitectura soporta perfiles de prueba que representan arquetipos reales (admin, high-risk, 24x7, restricted). El diseño permite validar lógica compleja de autorización (restricciones temporales y geográficas) sin dependencia de datos productivos.

**Capacidades arquitectónicas validadas:**
- Escenarios reproducibles para diferentes estados de autenticación
- Cobertura de casos límite (tokens expirados, inválidos)
- Aislamiento completo del ambiente de pruebas

---

## Innovación técnica: Puerta de entrada contextual

La arquitectura implementa extracción robusta de metadatos de seguridad:
- Recuperación flexible del token (headers múltiples con fallback a `authorizationToken`)
- Detección confiable de IP origen (`X-Forwarded-For` con fallback a `requestContext.identity.sourceIp`)
- Resolución heurística del país con política fail-closed para casos indeterminados

**Ventaja arquitectónica:**
El sistema toma decisiones multidimensionales (identidad + tiempo + ubicación) con latencia constante, emitiendo autorizaciones enriquecidas o denegaciones explícitas según corresponda.

---
