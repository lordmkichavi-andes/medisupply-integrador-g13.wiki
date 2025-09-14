# Documentación de Usabilidad, Accesibilidad, Localización e Internacionalización

Este documento describe los parámetros y lineamientos a tener en cuenta para garantizar la correcta implementación de condiciones de **usabilidad, accesibilidad, localización e internacionalización**.

---

## Usabilidad

La aplicación debe ser intuitiva, clara y consistente en sus flujos de interacción.  

Parámetros clave:

- **Navegación consistente**: los menús mantienen la misma ubicación en todas las vistas.
- **Retroalimentación inmediata**: uso de *toasts*, *modales* o cambios visuales al ejecutar acciones.
- **Estados de carga y error**: cada acción debe tener un estado visible para el usuario.
- **Botones deshabilitados** hasta que se cumplan condiciones mínimas como formulario válidos.
- **Estándar de iconografía**: uso de iconos universales y comprensibles.

📌 *Pruebas en prototipo*: validación de navegación con **Prototype Hotspot en Figma**.  

Se configuraron interacciones en el modo Prototype de Figma y se probó que los botones y acciones principales redirigen correctamente a las pantallas asociadas

* Evidencia crear ruta base (Web)

https://github.com/user-attachments/assets/a800f036-578f-4701-a310-5697f44bf938

* Evidencia sugerir producto (Mobile)

https://github.com/user-attachments/assets/9d0808e3-68c4-40a1-a6f0-e84e1000164f

📌 *Pruebas en desarrollo*: al menos un **90% de las acciones deben mostrar retroalimentación visible y consistente**.

---

## Accesibilidad

El sistema debe permitir que todos los usuarios, incluidos quienes tienen limitaciones visuales, auditivas o motrices, puedan interactuar correctamente.

Parámetros clave:
- **Contraste de color**: textos con mínimo ratio de **4.5:1 (nivel AA)**.
- **Compatibilidad con lectores de pantalla** (atributos *aria-label*, *alt* en imágenes).
- **Navegación con teclado**: todos los elementos interactivos deben poderse recorrer con `Tab`.
- **Texto alternativo** para imágenes y multimedia.

📌 *Pruebas en prototipo*:  
- Validación de contraste con plugin **Contrast** en Figma.  

<img width="290" height="250" alt="Captura de pantalla 2025-09-14 a la(s) 3 42 37 p m" src="https://github.com/user-attachments/assets/7f6366fa-fe49-4d20-9cf1-8ae873552422" />

- Simulación de daltonismo con plugin **Color Blind** en Figma.  

|Tritanopia|Achromatopsia|Achromatomaly|
|----------|-------------|-------------|
|<img width="154" height="325" alt="Captura de pantalla 2025-09-14 a la(s) 4 07 59 p m" src="https://github.com/user-attachments/assets/fd98bc20-b8bf-48e8-b10c-8d7ae658d2c3" />|<img width="187" height="414" alt="Captura de pantalla 2025-09-14 a la(s) 4 09 28 p m" src="https://github.com/user-attachments/assets/ea956f06-3fdc-4094-888e-762f9be47556" />|<img width="187" height="414" alt="Captura de pantalla 2025-09-14 a la(s) 4 11 05 p m" src="https://github.com/user-attachments/assets/893445c3-3884-47b3-9608-dc2109d6b867" />|

📌 *Pruebas en desarrollo*:  
- Garantizar que **≥ 90% de las pantallas** cumplan contraste AA.  
- Verificación con herramientas como **Lighthouse (web)** y **Accessibility Scanner (Android)**.

---

## Localización

La aplicación debe adaptarse a distintos contextos culturales y regionales.  

Parámetros clave:
- **Formato de fechas y horas**: soportar `DD/MM/YYYY` y `MM/DD/YYYY` según configuración regional.  
- **Monedas y separadores numéricos**: `$`, `,` y `.` ajustados a la configuración del país.  
- **Soporte para zona horaria**: datos y reportes ajustados a la hora local del usuario.  


---

## Internacionalización

El sistema debe permitir su despliegue en distintos idiomas y configuraciones sin necesidad de reescribir el código.

Parámetros clave:
- **Soporte multi-idioma**: español e inglés.  

La aplicación soportará dos configuraciones regionales específicas:

1. **Español (CO - Colombia)**  
   - Idioma: Español neutro (con modismos locales opcionales en ayuda/mensajes).  
   - Moneda: COP ($).  
   - Formato de fecha: `DD/MM/YYYY`.  
   - Separadores numéricos: punto (`.`) para miles, coma (`,`) para decimales.  
   - Ejemplo: $1.250,50.  
* Ejemplo web Es-CO
<img width="656" height="428" alt="Captura de pantalla 2025-09-14 a la(s) 4 34 52 p m" src="https://github.com/user-attachments/assets/a934e2aa-e65e-423a-83c2-049a8b5851c2" />

2. **Inglés (US - Estados Unidos)**  
   - Idioma: Inglés estadounidense.  
   - Moneda: USD ($).  
   - Formato de fecha: `MM/DD/YYYY`.  
   - Separadores numéricos: coma (`,`) para miles, punto (`.`) para decimales.  
   - Ejemplo: $1,250.50.  
* Ejemplo web En-US
<img width="819" height="532" alt="Captura de pantalla 2025-09-14 a la(s) 4 32 37 p m" src="https://github.com/user-attachments/assets/1e9ce760-dd11-4bbd-8e3e-b700d46dc7e5" />

- **Codificación UTF-8** para soportar acentos y caracteres especiales.  

📌 *Pruebas en desarrollo*:  
- Cambiar idioma desde las configuraciones y validar que **≥ 95% de los textos cambien dinámicamente**.  

---

## Nota Importante
> ⚠️ **Nota**: Durante la elaboración del prototipo se realizaron pruebas con herramientas de Figma, obteniendo resultados satisfactorios en accesibilidad y usabilidad.  
> Sin embargo, es **indispensable garantizar esta misma validación en el desarrollo real**, tanto en **web como en móvil**, utilizando herramientas de verificación automatizadas y pruebas manuales.  
> Los porcentajes mínimos definidos (90% contraste accesible, 90% retroalimentación visible) deberán ser medidos y documentados como evidencia en la fase de desarrollo.









