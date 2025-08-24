### **ASR-SEG-02: Registro Seguro de Cliente Institucional**

| Elemento | Descripción |
|---|---|
| **Fuente** | Cliente institucional que desea registrarse en el portal de autoservicio |
| **Estímulo** | Intento de registro de un nuevo cliente institucional con información sensible (NIT/RUT, datos de contacto, licencias) |
| **Artefacto** | Módulo de registro de clientes en el sistema MediSupply |
| **Ambiente** | Entorno de producción normal, acceso remoto desde aplicación móvil |
| **Respuesta** | Validación de NIT/RUT frente a fuentes oficiales, cifrado de datos sensibles y confirmación de registro con verificación de identidad |
| **Medida de la Respuesta** | 100% de los datos sensibles cifrados en tránsito y en reposo; validación de NIT/RUT con precisión ≥ 99.9%; confirmación de identidad obligatoria antes de habilitar acceso |
