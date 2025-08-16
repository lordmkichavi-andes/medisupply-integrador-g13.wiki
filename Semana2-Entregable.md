# 📋 **ENTREGA 2 - SISTEMA MEDISUPPLY**
## **Documento del Alcance y Visión de Arquitectura**

---

## 📊 **1. DOCUMENTO DEL ALCANCE**

### **1.1 EDT (Estructura de División del Trabajo)**

**Formato Árbol:**
- [Documento EDT - Formato Árbol](link-al-documento-edt-arbol)

**Formato Tabular:**
- [Documento EDT - Formato Tabular](link-al-documento-edt-tabular)

---

### 📊 **2. HOJA DE TRABAJO CON OBJETIVOS, RESTRICCIONES, REQUISITOS DE CALIDAD E HISTORIAS DE ARQUITECTURA**

- [Hoja de Trabajo](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/Hoja-de-trabajo-con-objetivos,-restricciones,--requisitos-de-calidad--e-historias-de-arquitectura)

---

## 🧪 **3. DOCUMENTO DE ESTRATEGIA DE PRUEBAS**

- [📋 Documento de Estrategia de Pruebas](https://drive.google.com/file/d/10Vv2tIUnYbbFpFwDqvXZtacrq-FPNUUi/view?usp=sharing)

**Contenido pendiente:**
- Componentes a probar
- Alcance de las pruebas (unitarias, módulo, integrales)
- Tipos de pruebas (manuales, automáticas, rendimiento, usabilidad, seguridad, internacionalización)

---

## 🏗️ **4. VISIÓN DE ARQUITECTURA**

### **4.1 Elementos Conceptuales**

#### **1. Problema de Negocio a Resolver**
MediSupply necesita optimizar su cadena de suministros médicos en 4 países (Colombia, Perú, Ecuador, México), reduciendo pérdidas anuales de USD $1,050,000 por vencimientos y cadena de frío, mientras gestiona 15,000 pedidos mensuales de 800+ instituciones de salud con 5,500 productos activos.

#### **2. Objetivos de los Stakeholders**

- **Dirección General:** Incrementar ingresos 10% anual hasta $142.4M en 4 años
- **Gerentes de Compras:** Optimizar gestión de 400+ proveedores y 5,500 SKUs
- **Equipo Comercial:** Gestionar 15,000 pedidos/mes con disponibilidad en tiempo real
- **Personal Logístico:** Controlar 25 centros de distribución y 90 vehículos
- **Clientes:** Recibir productos en <24 horas con trazabilidad completa

#### **3. Riesgos**

1. **Riesgo Regulatorio:** Cambios en normativas INVIMA, DIGEMID, COFEPRIS que detengan operación
2. **Riesgo Operacional:** Fallas en cadena de frío causando pérdidas de $400K/año
3. **Riesgo Tecnológico:** Caídas del sistema afectando SLA 99.95% requerido
4. **Riesgo de Escalabilidad:** Incapacidad de manejar picos de 400 pedidos/minuto

#### **4. Restricciones de Negocio y Tecnología**

**Negocio:**
- Cumplimiento normativo: INVIMA, DIGEMID, COFEPRIS, FDA
- Operación 24/7 en 4 países con diferentes zonas horarias
- Cadena de frío: 2-8°C, -20°C, -80°C
- SLA 99.95% disponibilidad

**Tecnología:**
- Apps móviles nativas iOS/Android
- Integración con sistemas legacy SOAP
- Latencia máxima 2 segundos
- Escalabilidad: 100-400 pedidos/minuto

#### **5. Esfuerzo Estimado**

- **MVP/Prototipo:** 16 semanas (8 arquitectura + 8 desarrollo) con 4 personas
- **Sistema Completo:** 18 meses con 12 desarrolladores
- **Infraestructura:** Arquitectura serverless AWS
- **Integración:** 8 meses para 5 sistemas externos
- **Validación:** 4 meses para certificación regulatoria

### **4.2 Modelos de Arquitectura**

#### **Modelo de Contexto**
[Ver Diagrama de Contexto](https://www.plantuml.com/plantuml/proxy?cache=no&t=20241201&src=https://raw.githubusercontent.com/wiki/lordmkichavi-andes/medisupply-integrador-g13/diagrama-contexto.plantuml)

#### **Modelo de Dominio**
[Ver Diagrama de Clases](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lordmkichavi-andes/medisupply-integrador-g13/diagrama-clases.plantuml)

#### **Modelo de Componentes**
[Ver Diagrama de Componentes](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lordmkichavi-andes/medisupply-integrador-g13/diagrama-componentes.plantuml)

#### **Modelo de Despliegue**
[Ver Diagrama de Despliegue](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lordmkichavi-andes/medisupply-integrador-g13/diagrama-despliegue.plantuml)

#### **Modelo de Arquitectura AWS**
[Ver Diagrama de Arquitectura AWS](https://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lordmkichavi-andes/medisupply-integrador-g13/diagrama-arquitectura-aws.plantuml)

---

## 📊 **5. BOARD DEL PROYECTO**

**Enlace al Board actualizado:** [link-al-board-del-proyecto]

**Estado actual:**
- Diagramas de arquitectura completados
- Documentos pendientes de desarrollo por el equipo

---



---

## 🔗 **ENLACES A DOCUMENTOS**

- [EDT - Formato Árbol](link-al-documento-edt-arbol)
- [EDT - Formato Tabular](link-al-documento-edt-tabular)
- [Restricciones y Objetivos](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/wiki/Hoja-de-trabajo-con-objetivos,-restricciones,--requisitos-de-calidad--e-historias-de-arquitectura)
- [📋 Estrategia de Pruebas](https://drive.google.com/file/d/10Vv2tIUnYbbFpFwDqvXZtacrq-FPNUUi/view?usp=sharing)
- [Board del Proyecto](link-al-board-del-proyecto)

---

*Documento generado para la Entrega 2 del Sistema MediSupply - Integrador G13* 