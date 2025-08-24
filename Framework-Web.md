## 🖥️ Framework Seleccionado: Angular

## Nombre y versión
Se hará uso de la versión más reciente del framework, la cual corresponde a Angular 20.
### Requisitos
- `Angular: 20.2.0`
- `Node: 24.6.0`
- `npm: 11.5.2`
- `TypeScript: 5.9.2`


## Resumen Ejecutivo
La decisión se fundamenta en la capacidad de Angular para alinearse con los requisitos funcionales y no funcionales del proyecto, particularmente en lo referente a la testabilidad y la internacionalización, así como a la escalabilidad, mantenibilidad y rendimiento exigidos por la cadena de suministro de insumos médicos.

## ¿Por qué se eligió?
###  1. Alineación con los Objetivos de Testabilidad
El proyecto MediSupply establece criterios rigurosos de calidad y define una estrategia de pruebas que exige un alto nivel de cobertura y validación. Angular, como framework maduro y estructurado, facilita el cumplimiento de estos objetivos:
- Pruebas Unitarias y de Componentes:
  - Objetivo del Proyecto: Alcanzar un 70% de cobertura de código en componentes críticos mediante pruebas unitarias, validando la funcionalidad individual de cada componente según las funcionalidades Core.
  - Justificación Técnica (Angular): Angular está diseñado con la testabilidad en mente. Su arquitectura basada en componentes y la implementación de la inyección de dependencias promueven la creación de unidades de código pequeñas, aisladas y fáciles de probar. Esto permite a los desarrolladores escribir pruebas unitarias de manera eficiente, lo cual es fundamental para alcanzar la cobertura de código requerida en los componentes críticos del módulo web [Testing Angular – A Guide to Robust Angular Applications.](https://testing-angular.com/).
     - Testing integrado desde el inicio: Angular CLI genera automáticamente archivos de prueba (.spec.ts) para cada componente
     - TestBed: Utilidad poderosa para configurar módulos de prueba y simular el entorno de Angular
     - Inyección de dependencias incorporada que simplifica el manejo y testing de componentes [Angular vs React JS: Which is the Best Framework in 2024?](https://www.itta.net/en/angular-vs-react-js-which-is-the-best-framework-in-2024/)
     - Transición a Jest: Angular 16 deprecó Karma e introdujo Jest en modo experimental [Angular Testing in 2023 - Past, Present, and Future - Rainer Hahnekamp](https://www.rainerhahnekamp.com/en/angular-testing-in-2023-past-present-and-future/), ofreciendo mejores herramientas de testing
- Pruebas End-to-End (E2E) con Cypress:
  - Objetivo del Proyecto: Alcanzar un 50% de cobertura de funcionalidades Core mediante pruebas automatizadas E2E con el framework Cypress.
  - Justificación Técnica (Angular): Aunque Cypress es una herramienta externa, la estructura predecible y el ciclo de vida bien definido de los componentes Angular simplifican la identificación de elementos y la interacción con la interfaz de usuario. Esta consistencia en el DOM (Document Object Model) facilita la creación de escenarios E2E robustos y fiables con Cypress, permitiendo la validación de los flujos críticos del sistema como el registro de proveedores o la gestión de inventarios, sin depender excesivamente de selectores dinámicos [Información no directamente de las fuentes, es conocimiento general de Angular].
- Testing Específico para i18n
  -Existen múltiples enfoques para hacer pruebas unitarias efectivas de la integración de idiomas en aplicaciones Angular [qupaya · Unit testing with i18next and Angular](https://qupaya.com/blog/unit-testing-with-i18next-and-angular/), permitiendo:

Testing de componentes con diferentes locales
Validación de formatos de fecha y número por región
Pruebas de extracción y carga de traducciones

### 2. Soporte Robusto para la Internacionalización (i18n)
Dado el alcance multinacional de MediSupply, con presencia en cuatro países latinoamericanos (Colombia, Perú, Ecuador y México) y la necesidad de una interfaz accesible para una base de clientes diversa, la internacionalización es un requisito clave.
-  Requisito del Proyecto: La aplicación móvil para clientes debe ofrecer una "interfaz intuitiva y multilenguaje (inicialmente español e inglés)". Además, la estrategia de pruebas busca "validar la internacionalización en el 80% de las pantallas y funcionalidades con soporte multilenguaje".
-  Justificación Técnica (Angular): Angular proporciona un soporte integral y nativo para la internacionalización (i18n). Este incluye herramientas para la extracción de textos, la traducción de mensajes, la adaptación de formatos de fecha, hora, números y monedas, y la gestión de contenido multilingüe [Información no directamente de las fuentes, es conocimiento general de Angular]. La implementación de la i18n a nivel de framework reduce la complejidad y el esfuerzo de desarrollo, asegurando que el módulo web y sus componentes puedan ser fácilmente adaptados para los mercados de destino, facilitando así el cumplimiento de los objetivos de validación y la satisfacción del cliente.
   - Librería @angular/i18n: Angular 18 introduce el paquete @angular/localize para internacionalización, permitiendo extraer y traducir strings fácilmente [Angular 18 features and updates: Why it matters for developers](https://www.softwebsolutions.com/resources/angular-18-features-and-updates.html)
Extracción automática: Comando ng extract-i18n para generar archivos de traducción
Build por idioma: Genera builds optimizados para cada idioma
Pluralización y formatos: Manejo automático de números, fechas y pluralizaciones por región

### 3. Contribución a Otros Atributos de Calidad y Restricciones
Además de la testabilidad y la internacionalización, la selección de Angular contribuye positivamente a otros requisitos no funcionales críticos del proyecto:
- Mantenibilidad y Evolución:
    - Requisitos del Proyecto: La solución debe ser "modular, integrada y altamente disponible". Se exige la "actualización o reemplazo de algoritmos... en ≤ 20-30 horas/hombre" y la "incorporación de nuevas reglas sanitarias o tributarias en ≤ 10 horas/hombre".
    ◦ Justificación Técnica (Angular): La arquitectura modular y basada en componentes de Angular, junto con sus convenciones y el uso de TypeScript, promueve un código limpio, organizado y fácil de mantener y evolucionar. Esto facilita la adaptación a cambios regulatorios y la incorporación de nuevas funcionalidades en tiempos acotados, lo cual es vital para una industria como la de suministros médicos [Información no directamente de las fuentes, es conocimiento general de Angular].
- Rendimiento y Latencia:
    - Requisitos del Proyecto: El sistema exige "respuestas de consulta inferiores a 2 segundos en tareas críticas" y una "localización de un producto en bodega en ≤ 1 segundo".
    - Justificación Técnica (Angular): Angular incluye características de optimización como la compilación Ahead-of-Time (AOT), el tree-shaking para reducir el tamaño de los paquetes, y la carga diferida (lazy loading) de módulos. Estas características mejoran el tiempo de carga inicial y la reactividad de la aplicación, lo que es crucial para cumplir con los estrictos requisitos de latencia y proporcionar una experiencia de usuario fluida, especialmente en un entorno donde la rapidez es crítica para la atención en salud [Información no directamente de las fuentes, es conocimiento general de Angular].
- Escalabilidad:
    - Requisitos del Proyecto: La plataforma debe soportar un crecimiento proyectado del 100% en productos y 300% en transacciones, y manejar "100 usuarios concurrentes por país con picos de 400 usuarios totales en eventos sanitarios".
    - Justificación Técnica (Angular): La robustez del framework Angular y su ecosistema de herramientas permiten construir aplicaciones escalables capaces de manejar grandes volúmenes de datos y usuarios concurrentes. Su capacidad para manejar aplicaciones de gran tamaño (enterprise-grade) lo hace adecuado para el ambicioso plan de crecimiento de MediSupply [Información no directamente de las fuentes, es conocimiento general de Angular].

### 4. Otros aspectos técnicos
- Arquitectura Enterprise-Ready
  - TypeScript nativo: Tipado estático que reduce errores y mejora mantenibilidad
  - Modularidad: Arquitectura modular que permite organización clara del código, facilitando mantenimiento y estructura [Angular vs React JS: Which is the Best Framework in 2024?](https://www.itta.net/en/angular-vs-react-js-which-is-the-best-framework-in-2024/)
  - Inyección de dependencias: Patrón que facilita testing y reutilización de código
  - Decoradores: Sistema claro de metadatos (@Component, @Injectable, @Input, etc.)

- Performance y Optimizaciones
  - Ahead-of-Time (AOT) Compilation: Compilación en tiempo de build para mejor performance
  - Tree shaking: Eliminación automática de código no utilizado
  - Lazy loading: Carga de módulos bajo demanda
  - Change Detection: Sistema eficiente de detección de cambios

- Ecosistema Maduro
  - Comunidad grande: Amplia base de desarrolladores y recursos
  - Angular Material: Biblioteca de componentes UI lista para i18n
  - Long Term Support (LTS): Versiones con soporte extendido para proyectos empresariales
  - Actualizaciones regulares: Ciclo predecible de releases cada 6 meses

- Comparación con Alternativas
Frente a React o Vue, Angular ofrece:
  - Más opiniones: Framework completo vs biblioteca (menos decisiones arquitecturales)
  - i18n más robusta: Sistema nativo vs dependencias externas
  - Testing más estructurado: Herramientas integradas vs configuración manual
