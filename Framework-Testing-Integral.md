# 🧩 Framework de Pruebas 

## 1. Principios Generales

Todas las historias seleccionadas deben tener al menos:

- **Pruebas manuales exploratorias** → validar reglas de negocio, escenarios límite y usabilidad básica.  
- **Pruebas de API (integración)** → validar contratos y flujos principales.  
- **Pruebas unitarias** → validar la lógica central en el código.  
- **Pruebas de usabilidad** → revisión en los flujos más usados.  
- **Pruebas de Internacionalización** → revisión que la aplicación soporte ingles / español.

### Automatización E2E (web/móvil)
- Se aplica **solo en flujos críticos**: login y creación de pedidos.  
- **Herramientas**: Cypress (web), Espresso (móvil).  

### Seguridad
- Validación específica en **login y manejo de datos sensibles**.  
- **Herramientas**: CodeGuru Security, Amazon Inspector.  

### Rendimiento
- Limitado a **escenarios priorizados**: listar productos y creación masiva de pedidos.  
- **Herramienta**: JMeter.  

---

## 3. Distribución de Esfuerzo

- **Pruebas manuales (exploratorias/usabilidad)**: 40% → presentes en todas las HU.  
- **Unitarias + API**: 30% → mayor foco en seguridad y latencia.  
- **Automáticas E2E (web/móvil)**: 15% → solo login y pedidos.  
- **Rendimiento + Seguridad no funcional**: 15% → escenarios puntuales (2 de carga, 2 de seguridad).  

---

