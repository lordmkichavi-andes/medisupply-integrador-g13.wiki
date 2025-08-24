# 🧩 Framework de Pruebas 

## 1. Principios Generales

Todas las historias seleccionadas deben tener al menos:

- **Pruebas manuales exploratorias** → validar reglas de negocio, escenarios límite y usabilidad básica.  
  - *Gestión de hallazgos*: GitHub Issues.  

- **Pruebas de API (integración)** → validar contratos y flujos principales.  
  - *Herramienta*: Postman.  

- **Pruebas unitarias** → validar la lógica central en el código.  
  - *Herramienta*: Pytest.  

- **Pruebas de usabilidad** → revisión en los flujos más usados.  
  - *Gestión de hallazgos*: GitHub Issues.  

- **Pruebas de Internacionalización** → revisión que la aplicación soporte inglés / español.  
  - *Gestión de hallazgos*: GitHub Issues.  

### Automatización E2E (web/móvil)
- Se aplica **solo en flujos críticos**: login y creación de pedidos.  
- **Herramientas**: Cypress (web), Espresso (móvil).  

### Seguridad
- Validación específica en **login y manejo de datos sensibles**.  
- **Herramientas**: Amazon CodeGuru Security (SAST), Amazon Inspector (análisis de vulnerabilidades).  

### Rendimiento
- Limitado a **escenarios priorizados**: listar productos y creación masiva de pedidos.  
- **Herramienta**: Apache JMeter.  

---

## 3. Distribución de Esfuerzo

- **Pruebas manuales (exploratorias/usabilidad)**: 40% → presentes en todas las HU. *(GitHub Issues)*  
- **Unitarias + API**: 30% → mayor foco en seguridad y latencia. *(Pytest + Postman)*  
- **Automáticas E2E (web/móvil)**: 15% → solo login y pedidos. *(Cypress + Espresso)*  
- **Rendimiento + Seguridad no funcional**: 15% → escenarios puntuales. *(JMeter, CodeGuru Security, Amazon Inspector)*  

---
