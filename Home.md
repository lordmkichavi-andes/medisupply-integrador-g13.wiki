# 📋 Entregable Semana 1 - Proyecto MediSupply

## 📅 ¿Qué se realizó en la Semana 1?

En esta primera semana del proyecto, el equipo del Grupo 13 realizó las siguientes actividades:

### ✅ **Actividades Completadas:**
1. **Análisis del problema de MediSupply:** Identificación de los principales problemas en las áreas de compras, comercial y logística
2. **Definición de objetivos del proyecto:** Establecimiento de metas claras y medibles
3. **Identificación de requisitos funcionales:** Desglose detallado de las épicas y features para componentes web y móvil
4. **Selección de herramienta de gestión:** GitHub Projects como plataforma principal
5. **Constitución del equipo:** Definición de roles y compromisos
6. **Estimación preliminar:** Capacidad del equipo y velocidad proyectada
7. **Identificación de restricciones:** Técnicas y del proyecto
8. **Análisis de riesgos:** Principales factores de riesgo identificados

### 🎯 **Entregables de la Semana:**
- [📋 Enlace Tablero GitHub Projects ](https://github.com/users/lordmkichavi-andes/projects/11/views/1)
- [📄 Acta de Constitución del Equipo](https://drive.google.com/file/d/1a2Kvfx1E8ehZn-EptSGZUIXxbD_6iwm4/view?usp=sharing) (PDF)

---

## 📊 Resumen Ejecutivo

**Proyecto:** Sistema de Optimización de la Cadena de Suministros Médicos para MediSupply  
**Equipo:** Grupo 13  
**Fecha:** 11 de agosto de 2025

## 🎯 Entendimiento del Problema

### Contexto del Negocio
MediSupply es una empresa multinacional de distribución de insumos médicos con presencia en 4 países latinoamericanos (Colombia, Perú, Ecuador y México), procesando ~15,000 pedidos mensuales con ingresos de ~$8.1M USD/mes. 

### Problemas Identificados

**1. Área de Compras:**
- Falta de integración con inventarios reales y demanda proyectada
- Pérdidas anuales de ~$650,000 USD por vencimientos y rupturas en cadena de frío
- Duplicación de compras entre países por falta de portafolio global unificado
- Información incompleta sobre proveedores

**2. Área Comercial:**
- Solo 35% de comerciales tiene acceso actualizado al inventario
- 25% de pedidos requieren reprogramación por falta de disponibilidad
- Pérdida de confianza del cliente por promesas incumplidas
- Falta de herramientas con alertas sanitarias y pronósticos epidemiológicos

**3. Área Logística:**
- Pérdidas anuales de más de $400,000 USD por deterioro de productos sensibles
- Planificación semiautomática de rutas causando ineficiencias
- 8% de entregas en zonas remotas deben repetirse
- Devoluciones no rastreadas adecuadamente

### Objetivos del Proyecto
- Incrementar ingresos 10% anual
- Aumentar clientes activos 5% anual
- Incrementar pedidos mensuales 12% anual
- Reducir pérdidas por vencimiento 60% en el primer año
- Reducir pedidos rechazados 30% en dos años
- Tiempo de entrega ≤24 horas para instituciones críticas
- Satisfacción del cliente ≥90%

## 🏗️ Requisitos Funcionales de Alto Nivel

### 🖥️ **COMPONENTE WEB**

#### **ÉPICA WEB-01: Módulo de Compras y Proveedores**
*Sistema para gestionar el registro y catálogo de los 400+ proveedores certificados y sus 5,500 productos activos, permitiendo carga individual y masiva con validación de certificaciones sanitarias.*

**Features:**
- **WEB-F01:** Registro de proveedores con validación de certificaciones (FDA, EMA, INVIMA, DIGEMID, COFEPRIS)
- **WEB-F02:** Carga masiva de productos incluyendo fichas técnicas, valores unitarios y tiempos de entrega

#### **ÉPICA WEB-02: Módulo de Ventas y Clientes**
*Sistema para administrar los 150 gerentes de cuenta, sus metas comerciales y el seguimiento del desempeño de ventas por producto, región y periodo.*

**Features:**
- **WEB-F03:** Registro de vendedores con asignación de instituciones (20-30 por vendedor)
- **WEB-F04:** Creación de planes de venta con metas por trimestre
- **WEB-F05:** Consulta de reportes de desempeño por comercial, producto o zona geográfica

#### **ÉPICA WEB-03: Módulo de Logística e Inventarios**
*Sistema para gestionar inventarios en los 25 centros de distribución y optimizar la distribución mediante generación automática de rutas para la flota de 90 vehículos.*

**Features:**
- **WEB-F06:** Consulta y localización de productos en bodega con información de lote, fecha de vencimiento y condiciones de almacenamiento
- **WEB-F07:** Generación de rutas de entrega con asignación automática de pedidos a vehículos según restricciones (cadena de frío, seguridad, alto valor)

### 📱 **COMPONENTE MÓVIL**

#### **ÉPICA MOV-01: Módulo de Fuerza de Ventas**
*Aplicación para que los 150 gerentes de cuenta gestionen sus visitas diarias, registren interacciones con clientes y creen pedidos consultando disponibilidad en tiempo real.*

**Features:**
- **MOV-F01:** Consulta de cartera de clientes asignados con historial de compras
- **MOV-F02:** Consulta de ruta de visitas del día con tiempos de desplazamiento
- **MOV-F03:** Registro de visita con geolocalización, nombre del contacto y hallazgos
- **MOV-F04:** Creación de pedidos con consulta de inventario por producto, lote, bodega y país
- **MOV-F05:** Captura de fotos/videos de equipos médicos para procesamiento y recomendaciones

#### **ÉPICA MOV-02: Módulo de Clientes Institucionales**
*Portal de autoservicio para que hospitales, clínicas y laboratorios gestionen directamente sus pedidos y consulten estados de entrega.*

**Features:**
- **MOV-F06:** Registro de cliente institucional con validación de número de identificación tributaria
- **MOV-F07:** Creación de pedidos seleccionando productos, cantidades y fechas de entrega
- **MOV-F08:** Consulta de estado de pedidos (recibido, en preparación, en tránsito, entregado, devuelto)
- **MOV-F09:** Visualización del camión asignado con seguimiento en mapa y tiempo estimado

---

*Documento preparado por el Grupo 13 para el curso Proyecto Final 1 - MISW4501*  
*Universidad de los Andes - Maestría en Ingeniería de Software* 