# Beneficios detectados experimento de Confidencialidad

## Lo que logramos

Si miramos lo que realmente construimos, el logro más importante fue entender completamente cómo funciona el **autorizador Lambda con cognito** y crear una **política de acceso que considera el contexto** (quién es el usuario, qué rol tiene, desde qué hora y país se conecta, y qué nivel de riesgo representa). Esta política se ejecuta en el **API Gateway** antes de que cualquier petición llegue a nuestra lógica de negocio.

Esto confirma exactamente lo que queríamos probar:
- Mantener la seguridad separada de los servicios de negocio
- Medir qué impacto tiene este enfoque
- Registrar cada decisión de acceso para auditoría

---

## Primera ventaja: Control de acceso basado en atributos sin modificar microservicios

Configuramos información de negocio directamente en **Cognito** (como región, código de país, zona horaria, rol, departamento, horarios permitidos, países autorizados y tolerancia al riesgo). El autorizador consulta estos datos y decide si permite o niega el acceso según el contexto completo.

**¿Por qué es importante?**  
Las reglas de acceso ahora viven en el sistema de identidad, no en el código de cada microservicio. Esto significa que podemos cambiar las políticas sin tener que volver a desplegar todo el backend.

---

## Segunda ventaja: Información clara y consistente hacia el backend

El autorizador no solo decide si permite el acceso, también enriquece la petición con información útil (nombre de usuario, email, rol, puntuación de riesgo y marcas de tiempo). Las funciones que están detrás del API reciben esta información y la pueden usar en sus respuestas y registros.

**¿Qué conseguimos?**
- Un contrato claro y probado con los endpoints `/test`, `/secure/data` y `/admin/dashboard`
- Auditorías más simples
- Capacidad de activar o desactivar funcionalidades según la política, sin tocar el código del servicio

---

## Tercera ventaja: Mejor rendimiento gracias al uso de caché

Implementamos un sistema de caché para tokens y perfiles de usuario con tiempo de vida limitado. Esto evita tener que verificar la identidad desde cero en cada petición. En las pruebas con múltiples usuarios simultáneos, esto redujo tanto el tiempo de respuesta como los costos, mientras mantenía la seguridad (el caché se actualiza automáticamente cuando expira).

---

## Cuarta ventaja: Pruebas completas de escenarios reales de negocio

Creamos perfiles de prueba representativos: administrador, usuario de alto riesgo, acceso 24/7, acceso restringido, entre otros. Probamos la lógica de horarios permitidos y restricciones por país.

**¿Qué ganamos?**
- Poder probar reglas complejas de forma controlada, sin usar datos de producción
- Casos de prueba que podemos repetir para validar la confidencialidad en diferentes situaciones:
  - Usuario autenticado
  - Usuario no autenticado
  - Token expirado
  - Token inválido

---

## Descubrimiento técnico importante: Control de acceso según el contexto

El autorizador obtiene de forma confiable tanto el **token** como la **dirección IP de origen**:
- Busca en los headers o usa `authorizationToken` como alternativa
- Lee `X-Forwarded-For` o `requestContext.identity.sourceIp` según disponibilidad
- Tiene una lógica simple para determinar el país y, si no puede determinarlo, niega el acceso por seguridad

**¿Qué significa esto?**
El sistema puede tomar decisiones considerando **quién hace la petición, cuándo la hace y desde dónde** de forma rápida y eficiente, devolviendo un permiso con contexto adicional o una negación clara.

---

## Todo funciona como lo planeamos

La cadena completa quedó desplegada y podemos medir su funcionamiento en tiempo real.