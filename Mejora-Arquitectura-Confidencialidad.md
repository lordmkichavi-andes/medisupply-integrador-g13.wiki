# Conclusiones del Experimento

A nuestro entender lo que ahora conociamo con el uso de Cognito como **autorizador Lambda**. Quedó plasmado en código una política de acceso contextual (usuario, rol, horario, país, riesgo) que el API Gateway aplica *antes* de llegar a una la lógica de negocio. Esto valida exactamente lo que el experimento buscaba: separar la seguridad del servicio de negocio, medir su impacto y mantener trazabilidad de cada decisión.

---

## Ventajas Obtenidas

### 1. ABAC real sin tocar microservicios
Se definieron **atributos de negocio en Cognito** (región, `country_code`, `timezone`, rol, departamento, horarios, países autorizados, tolerancia al riesgo, etc.). El autorizador los consulta/deriva y decide `Allow/Deny` con base en ese contexto. Esta es una gran ganancia porque **mueve las reglas de acceso al dominio de identidad**, no al código de cada microservicio, y permite evolucionar las políticas sin redeploys del backend.

### 2. Contrato de contexto claro hacia el backend
El autorizador no solo devuelve la política; también **inyecta un `context` con** (username, email, rol, `risk_score`, tiempos) que las funciones detrás del API consumen y reportan en su logs. Ese contrato quedó explícito y probado principalmente con el endpoints `/test`, . El resultado fue una **auditoría más sencilla y la posibilidad de usar *feature flags* por política** sin cambios en el servicio.

### 3. Rendimiento operativo gracias a caché en el autorizador
Se logro implementar una **caché de tokens**, que evita recalcular la identidad en cada request. Para la ejecución de pruebas concurrentes, esto **recorta latencia y costo**, sin sacrificar la decisión de autorización, ya que el caché vence y se renueva cuando corresponde.

### 4. Cobertura de escenarios de negocio en pruebas
El mapeo de perfiles de demostración (admin, highrisk, 24x7, restricted, etc.) y la lógica de horario/países permitidos nos dejó **ensayar reglas complejas de forma controlada**, sin depender de datos productivos. Esto aceleró el aprendizaje y nos proporcionó ejemplos repetibles para el plan de pruebas del experimento.

---

## Aprendizaje Técnico Clave

Logramos una **"front door" realmente contextual**. El autorizador extrae el token y la IP de origen de forma robusta (usando `headers` o `authorizationToken` como fallback; y `X-Forwarded-For` o `requestContext.identity.sourceIp`) y usa una heurística simple para resolver el país (y "fallar cerrando" si es desconocido).

Con esto comprobamos que la decisión de acceso puede considerar **quién, cuándo y desde dónde** en tiempo constante, y devolver un `Allow` con contexto o un `Deny` limpio.

---

## Coherencia con la Arquitectura

La cadena **API Gateway → Autorizador Lambda con Cognito → y un endpoint de pruebas ** quedó desplegada y es medible. Los endpoints protegidos consumen el contexto del autorizador.