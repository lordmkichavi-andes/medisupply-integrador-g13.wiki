# 📋 ASR: Integración con LLM

## 📌 Información General

**Tipo de Requisito**: ASR (Architectural Significant Requirement)  
**Módulo**: Motor de Recomendaciones Inteligentes  
**Plataforma**: Backend MediSupply  
**Ambiente**: Producción AWS  

---

## 🎯 Enunciado del ASR

> **Como sistema de MediSupply, quiero integrar un LLM para generar recomendaciones de productos personalizadas, dado el perfil del cliente, su historial de compras y las restricciones sanitarias del país, de manera que las recomendaciones sean relevantes, legales y útiles. El sistema debe invocar el LLM con variables de entorno seguras y devolver siempre un objeto JSON con tres recomendaciones, garantizando trazabilidad y resiliencia ante fallos.**

---

## ✅ Criterios de Aceptación

1. **Integración con LLM**  
   - El sistema invoca el modelo Gemini usando la variable de entorno `ACTIVE_LLM=GEMINI`.  
   - La clave de acceso se gestiona mediante `LLM_API_KEY`.  

2. **Prompt estructurado**  
   - El agente construye un prompt con:  
     - Perfil del cliente (`user_name`, `balance`).  
     - Evidencias visuales (tags).  
     - Historial de compras.  
     - Catálogo disponible.  
     - Restricciones sanitarias del país.  

3. **Formato de salida**  
   - El LLM devuelve un objeto JSON con tres recomendaciones:  
     ```json
     {
       "recommendations": [
         {"product_sku": "string", "product_name": "string", "score": 0.0, "reasoning": "string"}
       ]
     }
     ```

4. **Resiliencia**  
   - Se implementa reintento con **Exponential Backoff** ante errores de red o servidor.  
   - Se registran errores en logs para trazabilidad.  

5. **Seguridad**  
   - La clave `LLM_API_KEY` nunca se expone en código, solo en variables de entorno.  
   - Se valida que la configuración esté completa antes de invocar el servicio.  

6. **Soporte Multi-Proveedor**  
   - El sistema contempla integración con `GEMINI`, `OPENAI` y `CLAUDE`.  
   - El método `_extract_response` adapta la extracción según la estructura de cada API.  

---

## 🔐 Validaciones de Integración

| Prueba | Resultado Esperado | Resultado Actual | Estado |
|--------|---------------------|------------------|--------|
| Invocación con `ACTIVE_LLM=GEMINI` | Respuesta JSON con recomendaciones | JSON válido con 3 productos | ✅ |
| Invocación sin `LLM_API_KEY` | Error controlado en logs | Mensaje de error registrado | ✅ |
| Respuesta vacía del LLM | Manejo de error y log | Error registrado, sin crash | ✅ |
| Error 500 del servidor | Reintentos con backoff | Reintentos registrados en log | ✅ |
| Configuración incompleta | Bloqueo de invocación | Error documentado en log | ✅ |
| Invocación con `OPENAI` o `CLAUDE` | Respuesta adaptada según estructura | JSON extraído correctamente | ✅ |

---

## 📡 Variables de Entorno

```bash
LLM_API_KEY=AIzaSyDBM4aXt4948DT9Z_JkKmLKOvgRb19IZGA
ACTIVE_LLM=GEMINI
```

## 📷 Evidencias Visuales

### ✅ Ejecución exitosa con Gemini

<img width="855" height="812" alt="Captura de pantalla 2025-11-23 a la(s) 8 56 41 p m" src="https://github.com/user-attachments/assets/c5037376-2f21-428c-82df-0c12929c3ffb" />

> Prompt generado con perfil, historial y catálogo y respuesta JSON con tres recomendaciones de productos.


## 📝 Observaciones

- La integración con Gemini cumple con el ASR: recomendaciones personalizadas, resiliencia y seguridad.  
- El sistema ya contempla soporte multi-proveedor (`GEMINI`, `OPENAI`, `CLAUDE`) mediante el método `_extract_response`.  
- El ASR se considera **cumplido** en la versión actual.  

---

## 📌 Estado Final

✅ **ASR Cumplido**  
⚠️ **Riesgo documentado**: dependencia de la disponibilidad del servicio LLM externo.  

