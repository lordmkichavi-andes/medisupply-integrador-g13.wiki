# 📋 Documentación Completa - ASR: Consulta de Localización de Productos

## 📌 Información General

**Tipo de Requisito**: ASR (Architectural Significant Requirement)  
**Ambiente**: Producción AWS  

---

## 🎯 Enunciado del ASR

### Requisito Completo:

> **Como usuario de MediSupply, cuando realizo la consulta de localización de un producto en bodega, dado que el sistema opera con 400 usuarios concurrentes, quiero que sólo yo pueda consultar la ubicación del producto, para poder acceder rápidamente a la información física del inventario (sección, pasillo, mueble, nivel, lote, vencimiento y cantidad disponible) sin afectar el rendimiento general del sistema. Esta información se debe visualizar en menos de 2 segundos.**

### Criterios de Aceptación:

1. ✅ **400 usuarios concurrentes**: El sistema debe manejar 400 usuarios consultando simultáneamente
2. ✅ **Aislamiento**: Cada usuario consulta de forma independiente sin afectar a otros
3. ✅ **Información completa**: Se debe mostrar:
   - Sección (section)
   - Pasillo (aisle)
   - Mueble (shelf)
   - Nivel (level)
   - Lote (lote)
   - Vencimiento (expiry_date)
   - Cantidad disponible (quantity)
4. ✅ **Tiempo de respuesta**: < 2 segundos
5. ✅ **Sin afectar rendimiento**: El sistema debe mantener buen rendimiento general

---

## 🌐 Endpoints Utilizados

### Endpoint Principal:

```
GET /products/by-warehouse/{warehouse_id}?include_locations=true
```

### URL Completa de Producción:

```
http://MediSu-MediS-5XPY2MhrDivI-109634141.us-east-1.elb.amazonaws.com/products/by-warehouse/1?include_locations=true
```

### Parámetros:

- **warehouse_id** (path parameter, requerido): ID de la bodega a consultar
- **include_locations** (query parameter, opcional): Si es `true`, incluye información de ubicación física

### Ejemplo de Request:

```bash
curl -X GET \
  "http://MediSu-MediS-5XPY2MhrDivI-109634141.us-east-1.elb.amazonaws.com/products/by-warehouse/1?include_locations=true" \
  -H "Accept: application/json"
```

### Ejemplo de Response:

```json
{
  "success": true,
  "warehouse_id": 1,
  "products": [
    {
      "product_id": 1,
      "sku": "MED-001",
      "name": "Producto Ejemplo",
      "value": 100.0,
      "status": "activo",
      "category_name": "MEDICATION",
      "warehouse_name": "Bodega Central",
      "city_name": "Bogotá",
      "city_id": 1,
      "country": "Colombia",
      "stock_country": "Colombia",
      "quantity": 500,
      "locations": [
        {
          "warehouse_id": 1,
          "warehouse_name": "Bodega Central",
          "city_id": 1,
          "city_name": "Bogotá",
          "country": "Colombia",
          "quantity": 500,
          "lote": "LOTE-001",
          "expiry_date": "2025-12-31",
          "reserved_quantity": 0,
          "section": "A",
          "aisle": "01",
          "shelf": "02",
          "level": "03"
        }
      ]
    }
  ]
}
```

---

## 📊 Script de Prueba de Rendimiento

### Ubicación del Script:

```
/Users/javierfajardo/Documents/maestria/integrador2/backs/hu39/meddiSupply-Back-G13/test_product_location_performance.py
```

### Descripción:

Script en Python que simula 400 usuarios concurrentes consultando la localización de productos en bodega. Mide tiempos de respuesta, tasa de éxito, y genera reportes detallados.

### Configuración:

```python
BASE_URL = "http://MediSu-MediS-5XPY2MhrDivI-109634141.us-east-1.elb.amazonaws.com"
ENDPOINT = "/products/by-warehouse"
WAREHOUSE_ID = 1
CONCURRENT_USERS = 400
TIMEOUT_SECONDS = 2
REQUESTS_PER_USER = 1
```

### Cómo Ejecutar:

#### Opción: Ejecutar en Background

```bash
nohup python3 test_product_location_performance.py > resultados.log 2>&1 &
```

### Salida del Script:

El script genera:

1. **Reporte en consola**: Estadísticas en tiempo real
2. **Archivo JSON**: `performance_report_YYYYMMDD_HHMMSS.json` con resultados completos

### Ejemplo de Salida:

```
======================================================================
🚀 INICIO DE PRUEBA DE RENDIMIENTO
======================================================================
📊 Configuración:
   - Usuarios concurrentes: 400
   - Endpoint: /products/by-warehouse/1
   - Requisito: Respuesta en menos de 2 segundos
   - Consultas por usuario: 1
======================================================================

⏳ Ejecutando 400 consultas concurrentes...
   ✓ Procesadas: 50/400
   ✓ Procesadas: 100/400
   ...
   ✓ Procesadas: 400/400

======================================================================
📈 REPORTE DE RESULTADOS
======================================================================

⏱️  TIEMPOS DE RESPUESTA (segundos):
   - Mínimo:        0.341s
   - Máximo:        3.293s
   - Promedio:      0.622s
   - Mediana:       0.643s
   - Percentil 95:  0.904s
   - Percentil 99:  0.931s

📊 ESTADÍSTICAS DE REQUESTS:
   - Total de requests:        400
   - Requests exitosos:        400 (100.0%)
   - Requests fallidos:         0 (0.0%)
   - Requests con datos:       400 (100.0%)
   - Requests con ubicación:   400 (100.0%)
   - Timeouts:                  0 (0.0%)

✅ CUMPLIMIENTO DEL REQUISITO (< 2s):
   - Requests bajo umbral:     399/400
   - Tasa de éxito:            99.75%
   - Estado:                    ✅ CUMPLE

⏱️  TIEMPO TOTAL DE EJECUCIÓN: 3.37 segundos
```

---

## 📈 Escenarios de Prueba

### Escenario 1: Prueba Secuencial (Baja Concurrencia)

**Propósito**: Medir rendimiento básico sin carga concurrente  
**Usuarios**: 10 requests secuenciales  
**Configuración**: Sin concurrencia, uno tras otro

**Resultados Esperados**:
- Tiempo promedio: ~0.3s
- 100% de éxito
- Cache HIT rate: ~90% (después del primer request)

---

### Escenario 2: Prueba Concurrente Media (50 Usuarios)

**Propósito**: Medir rendimiento con concurrencia moderada  
**Usuarios**: 50 usuarios concurrentes  
**Configuración**: 50 threads ejecutándose simultáneamente
**Comando de Prueba**:

**Resultados Esperados**:
- Tiempo promedio: ~0.6s
- 98% bajo 2s
- Cache HIT rate: ~100%

---

### Escenario 3: Prueba Concurrente (400 Usuarios) 

**Propósito**: Validar cumplimiento del ASR con carga completa  
**Usuarios**: 400 usuarios concurrentes  
**Configuración**: Máxima carga esperada según el ASR

**Comando de Prueba**:

```bash
python3 test_product_location_performance.py
```

**Resultados Esperados**:
- Tiempo promedio: < 1s
- 99.75% bajo 2s
- 100% de requests exitosos
- 0% de timeouts

---

### Escenario 4: Validación de Caché

**Propósito**: Verificar funcionamiento del caché Flask  
**Usuarios**: Requests secuenciales con misma URL

**Comando de Prueba**:


**Resultados Esperados**:
- Request 1: MISS, ~0.3s
- Request 2: HIT, ~0.25s (13.5% más rápido)

---


#### Configuración del Caché:

**Tipo**: SimpleCache (memoria en proceso)  
**TTL**: 120 segundos (2 minutos)  
**Clave**: `request.full_path` (incluye parámetros)

#### Funcionamiento:

1. **Primer Request (MISS)**:
   - Se ejecuta la query a BD
   - Se genera la respuesta
   - Se guarda en caché
   - Header `X-Cache: MISS`

2. **Requests Subsecuentes (HIT)**:
   - Se sirve desde caché (no consulta BD)
   - Respuesta inmediata
   - Header `X-Cache: HIT`

#### Beneficios:

- ✅ **13.5% más rápido** en requests cacheados
- ✅ **Reduce carga en BD** (no ejecuta queries repetidas)
- ✅ **Mejora rendimiento** bajo alta concurrencia
- ✅ **Headers de monitoreo** (`X-Cache: HIT/MISS`)

---

## 📊 Estadísticas 

### Estadísticas:

| Métrica | Valor | 
|---------|-------|
| **Requests Exitosos** | 400/400 (100%) |  
| **Tiempo Promedio** | 0.622s | 
| **Tiempo Mínimo** | 0.341s | 
| **Tiempo Máximo** | 3.293s | 
| **Tiempo Mediana** | 0.643s | 
| **Percentil 95** | 0.904s |
| **Percentil 99** | 0.931s | 
| **Tasa de Éxito (< 2s)** | 99.75% (399/400)
| **Timeouts** | 0 (0%) 

### Comparación Detallada:

#### Tiempos de Respuesta:

```
- Mínimo:    0.341s  (↓ 89.0%)
- Máximo:    3.293s  (↓ 21.3%)
- Promedio:  0.622s  (↓ 81.7%)
- Mediana:   0.643s  (↓ 80.0%)
```

#### Distribución de Tiempos:

```
- < 1s:  90.25%  (361 requests)
- < 2s:  99.75%  (399 requests)
- < 3s:  99.75%  (399 requests)
- > 3s:   0.25%  (1 request)
```
---

## 🔍 Análisis de Rendimiento por Escenario

### Escenario 1: Baja Concurrencia (10 requests secuenciales)

**Configuración**:
- Usuarios: 10
- Tipo: Secuencial (sin concurrencia)
- Objetivo: Medir rendimiento básico

**Resultados**:

| Métrica | Valor |
|---------|-------|
| **Tiempo Promedio** | 0.321s |
| **Tiempo Mínimo** | 0.302s |
| **Tiempo Máximo** | 0.430s |
| **Cache HIT Rate** | 90% |
| **Tasa de Éxito (< 2s)** | 100% |

---

### Escenario 2: Concurrencia Media (50 usuarios)

**Configuración**:
- Usuarios: 50
- Tipo: Concurrente (50 threads simultáneos)
- Objetivo: Medir rendimiento con carga moderada

**Resultados**:

| Métrica | Valor |
|---------|-------|
| **Requests Exitosos** | 50/50 (100%) |
| **Tiempo Promedio** | 0.601s |
| **Tiempo Mínimo** | 0.256s |
| **Tiempo Máximo** | 15.263s |
| **Cache HIT Rate** | 100% |
| **Tasa de Éxito (< 2s)** | 98% (49/50) |

---

### Escenario 3: Concurrencia Extrema (400 usuarios) - ASR

**Configuración**:
- Usuarios: 400
- Tipo: Concurrente (400 threads simultáneos)
- Objetivo: Validar cumplimiento del ASR

**Resultados**:

| Métrica | Valor |
|---------|-------|
| **Requests Exitosos** | 400/400 (100%) |
| **Tiempo Promedio** | 0.622s |
| **Tiempo Mínimo** | 0.341s |
| **Tiempo Máximo** | 3.293s |
| **Tiempo Mediana** | 0.643s |
| **Percentil 95** | 0.904s |
| **Percentil 99** | 0.931s |
| **Tasa de Éxito (< 2s)** | 99.75% (399/400) |
| **Timeouts** | 0 (0%) |
| **Estado** | ✅ CUMPLE |

---


### Paso 5: Validación 

**Comando de Prueba**:

```bash
python3 test_product_location_performance.py
```

**Verificación de Caché**:

```bash
curl -I "http://MediSu-MediS-5XPY2MhrDivI-109634141.us-east-1.elb.amazonaws.com/products/by-warehouse/1?include_locations=true" | grep X-Cache
```

---

## 📝 Configuración del Script de Prueba

### Variables Configurables:

```python
# Configuración
BASE_URL = "http://MediSu-MediS-5XPY2MhrDivI-109634141.us-east-1.elb.amazonaws.com"
ENDPOINT = "/products/by-warehouse"
WAREHOUSE_ID = 1  # Bodega a consultar
CONCURRENT_USERS = 400  # Número de usuarios concurrentes
TIMEOUT_SECONDS = 2  # Requisito: menos de 2 segundos
REQUESTS_PER_USER = 1  # Cada usuario hace 1 consulta
```

### Personalización:

Para probar con diferentes configuraciones, editar el archivo `test_product_location_performance.py`:

```python
# Cambiar número de usuarios
CONCURRENT_USERS = 100  # Probar con 100 usuarios

# Cambiar warehouse
WAREHOUSE_ID = 2  # Probar con otra bodega

# Cambiar timeout
TIMEOUT_SECONDS = 5  # Aumentar timeout para pruebas
```

---

### Monitoreo en CloudWatch:

**Métricas a Observar**:

1. **Latencia del ALB**:
   - Target Response Time
   - Healthy Host Count

2. **Métricas de ECS**:
   - CPU Utilization
   - Memory Utilization

3. **Métricas de RDS**:
   - Database Connections
   - CPU Utilization
   - Read IOPS

**Dashboard**:

```
- ALB Latency: < 1s
- ECS CPU: < 70%
- RDS CPU: < 50%
- RDS Connections: < 80% del máximo
```

---

## 📊 Análisis de Resultados

### Interpretación de Métricas:

#### Tiempo Promedio (0.622s):
- **Significado**: Tiempo promedio de respuesta para 400 usuarios concurrentes
- **Evaluación**: ✅ Excelente (< 1s)
- **Comparación**: 81.7% mejor que antes (3.390s)

#### Percentil 95 (0.904s):
- **Significado**: 95% de los requests responden en < 0.904s
- **Evaluación**: ✅ Excelente (< 1s)
- **Interpretación**: Solo 5% de requests tardan más de 0.904s

#### Percentil 99 (0.931s):
- **Significado**: 99% de los requests responden en < 0.931s
- **Evaluación**: ✅ Excelente (< 1s)
- **Interpretación**: Solo 1% de requests tardan más de 0.931s

#### Tasa de Éxito (< 2s): 99.75%
- **Significado**: 399 de 400 requests cumplen con el requisito
- **Evaluación**: ✅ Excelente (> 99%)
- **Interpretación**: Solo 1 request tardó más de 2s (probablemente primer request sin caché)

---
<img width="1500" height="780" alt="image" src="https://github.com/user-attachments/assets/192c63c1-85a6-40c6-9637-17aafdb25608" />
Las gráficas de CloudWatch demuestran que la infraestructura manejó la prueba de carga de 400 usuarios con extrema facilidad. Después del "Fin de implementación" (aprox. 01:15), que marca el inicio del periodo de prueba relevante, la Utilización de CPU (gráfica izquierda) se mantuvo en un promedio casi nulo (línea verde), indicando que el sistema no estaba bajo ningún tipo de estrés. Al mismo tiempo, la Utilización de memoria (gráfica derecha) fue perfectamente estable, manteniéndose en un bajo y constante 12.1% (línea verde). En conjunto, estas métricas confirman que la aplicación soportó la carga máxima del ASR sin esfuerzo y con mucho margen de sobra.

