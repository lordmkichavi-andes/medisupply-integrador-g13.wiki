# Documentación de Diagrama

| Campo           | Descripción |
|----------------|-------------|
| **Proyecto**    | MediSupply |
| **ID**          | VC-004 |
| **Elaboración** | Equipo 13 |
| **Versión**     | 1.0 |
| **Vista**       | Funcional |
| **Modelo**      | Componentes |

---

| Diagrama |
|----------|
| <img width="766" height="992" alt="componentes-Visitas Móviles drawio" src="https://github.com/user-attachments/assets/4f70aea0-6ae9-4c64-81b9-8bf87fb3eb26" /> |

---

## Tácticas Aplicadas en el Diagrama

| **Táctica (atributo de calidad)** | **Descripción de aplicación en el diagrama** |
|----------------------------------|----------------------------------------------|
| Seguridad | El acceso desde la aplicación móvil está protegido por autenticación previa y validación de permisos para cada tipo de operación (consulta de rutas, sugerencias, reportes). |
|Integración | Se hace uso de APIs REST entre la aplicación móvil y los servicios de negocio (Catálogo, Sugerencias, Reportes, Rutas), con contratos simples y validación de datos. |
| Disponibilidad | El componente **Health Monitor** realiza chequeos periódicos sobre el estado del **Repositorio Inventario**, permitiendo recuperación automática ante fallos. |
| Escalabilidad | Los servicios de negocio están desacoplados y pueden escalar horizontalmente. El componente **Generación de rutas** permite procesamiento distribuido en eventos de alta demanda. |

---

## Patrones de Diseño Aplicados

| **Patrón de Diseño** | **Aplicación en el Sistema** | **Relación con ASRs** |
|----------------------|------------------------------|------------------------|
| Microservicios | Los servicios de **Catálogo**, **Reportes**, y **Rutas** están desacoplados y se comunican por APIs. | Escalabilidad, mantenibilidad |
| Repository Pattern | Aplicado en cada servicio para separar lógica de negocio del acceso a datos. | Mantenibilidad, trazabilidad |
| Health Check Pattern | El **Health Monitor** verifica la disponibilidad del repositorio y genera alertas ante fallos. | Disponibilidad, recuperación ante fallos |
| Event-Driven Architecture | El componente de **rutas** puede operar de forma asíncrona, permitiendo desacoplar el cálculo de rutas del flujo principal. | Escalabilidad, latencia |

---

## Razonamiento sobre decisiones arquitectónicas

El diseño del módulo de Visitas móviles está orientado a ofrecer una experiencia eficiente y confiable para los usuarios en campo. La arquitectura se organiza en capas que permiten desacoplar la lógica de negocio, facilitar el mantenimiento y escalar componentes según demanda.

La aplicación móvil se comunica con servicios especializados mediante APIs REST, lo que permite una integración fluida y segura. Cada servicio (Catálogo, Reportes, Rutas) está desacoplado y puede evolucionar de forma independiente, lo que responde a los atributos de escalabilidad y mantenibilidad.

El componente **Redis** mejora la latencia en consultas frecuentes, mientras que el **Health Monitor** asegura la disponibilidad del repositorio de inventario. La **Generación de rutas** opera de forma distribuida y asíncrona, permitiendo optimizar recorridos sin afectar el flujo principal de la aplicación.

Esta arquitectura está alineada con los objetivos operativos de MediSupply, permitiendo que los usuarios móviles accedan a información crítica en tiempo real, incluso en condiciones de alta demanda o conectividad limitada.
