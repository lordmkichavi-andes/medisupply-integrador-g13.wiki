## 📱 Framework Seleccionado: Kotlin con Jetpack Compose

## Nombre y versión
Se hará uso de la versión más reciente y estable de Kotlin y Jetpack Compose, integradas en **Android Studio Narwhal Feature Drop | 2025.1.2**.  

### Requisitos
- `Kotlin: 2.0.0`  
- `Jetpack Compose: 1.7.0`  
- `Android Studio: Narwhal Feature Drop | 2025.1.2 Patch 1`  
- `Gradle: 8.7`  
- `JVM Target: 17`  
- `minSdk: 24`  
- `targetSdk: 35`  

---

## Resumen Ejecutivo
La selección de **Kotlin con Jetpack Compose** como framework móvil responde a la necesidad de MediSupply de construir un sistema **ágil, seguro, escalable y con excelente experiencia de usuario**.  
Este stack aprovecha el soporte oficial de Google, el ecosistema Android Jetpack y las capacidades modernas de Kotlin, lo que garantiza **menor tiempo de desarrollo, alta mantenibilidad y preparación para escalabilidad futura multiplataforma**.  

---

## ¿Por qué se eligió?

### 1. Alineación con los Objetivos de Testabilidad
El proyecto exige un nivel alto de calidad, incluyendo pruebas unitarias, de integración y E2E en funcionalidades críticas:  

- **Pruebas Unitarias y de UI en Compose**  
  - *Objetivo*: Alcanzar un 70% de cobertura en componentes críticos.  
  - *Justificación Técnica*: Jetpack Compose incluye **Compose Testing**, que permite simular interacciones de usuario de manera nativa sin layouts XML.  
  - Integración fluida con **JUnit y Espresso**, simplificando las pruebas instrumentadas.  

- **Pruebas End-to-End (E2E)**  
  - *Objetivo*: 50% de cobertura en flujos core (ej: creación de pedidos, seguimiento de entregas).  
  - *Justificación Técnica*: El modelo declarativo de Compose produce un DOM estable y predecible, lo que facilita la automatización con **Firebase Test Lab** o herramientas de CI/CD.  

---

### 2. Soporte Robusto para Escalabilidad y Futuro Multiplataforma
- **Requisito del Proyecto**: soportar crecimiento en usuarios concurrentes y evolucionar hacia soluciones multiplataforma.  
- **Justificación Técnica**:  
  - Kotlin es compatible con **Kotlin Multiplatform (KMM)**, permitiendo en el futuro reutilizar la lógica de negocio en iOS.  
  - Compose está avanzando hacia **Compose Multiplatform**, habilitando compartir componentes de UI entre Android, escritorio e incluso web.  

---

### 3. Contribución a Otros Atributos de Calidad y Restricciones

- **Mantenibilidad y Evolución**  
  - *Requisito*: Incorporar nuevas funcionalidades en ≤ 20 horas/hombre.  
  - *Justificación*: La naturaleza declarativa de Compose y el tipado seguro de Kotlin producen código **modular, limpio y fácil de mantener**, reduciendo la deuda técnica.  

- **Latencia y Rendimiento**  
  - *Requisito*: Consultas críticas en < 2 segundos; localización de pedidos en < 1 segundo.  
  - *Justificación*: Kotlin permite concurrencia con **corutinas**, y Compose optimiza renderizado nativo, garantizando tiempos de respuesta ágiles en escenarios de pedidos y rastreo.  

- **Escalabilidad**  
  - *Requisito*: soportar picos de 400 usuarios concurrentes.  
  - *Justificación*: La integración con arquitecturas **MVVM y Clean Architecture**, junto con backend escalable vía APIs REST/GraphQL, permite mantener fluidez de la app en eventos de alta demanda.  

---

### 4. Otros Aspectos Técnicos

- **Arquitectura Moderna y Segura**
  - Null-safety de Kotlin para prevenir errores comunes.  
  - Integración con **Hilt (DI)** para inyección de dependencias.  
  - Persistencia local con **Room** y **DataStore**.  
  - Seguridad en tránsito con **TLS 1.3** y cifrado AES-256 en reposo.  

- **Performance y Optimizaciones**
  - Renderizado más eficiente que XML clásico.  
  - Soporte de **Lazy Lists** para catálogos extensos.  
  - Animaciones fluidas nativas para mejorar experiencia de usuario.  

- **Ecosistema en Crecimiento**
  - Soporte oficial de Google y actualizaciones frecuentes.  
  - Amplia comunidad y documentación.  
  - Compatibilidad con librerías Jetpack (Navigation, Lifecycle, WorkManager, Firebase).  

---

### Comparación con Alternativas
- **Flutter**: Multiplataforma desde inicio, pero con menor integración nativa y dependiente de un motor gráfico externo.  
- **React Native**: Popular y multiplataforma, pero depende de bridges para acceder a APIs nativas, lo que puede impactar el rendimiento.  
- **Jetpack Compose**: 100% nativo en Android, optimizado por Google, con evolución hacia multiplataforma sin sacrificar rendimiento ni ecosistema Android.  

---

## Conclusión
La adopción de **Kotlin con Jetpack Compose ** garantiza un desarrollo móvil **robusto, moderno y escalable**, alineado con los objetivos estratégicos de MediSupply.  
Este framework permite entregar una aplicación segura, con tiempos de respuesta óptimos, preparada para crecer en volumen de usuarios y evolucionar a nuevas plataformas en el futuro.
