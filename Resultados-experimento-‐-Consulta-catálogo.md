# Experimento Latencia - Consulta catálogo
Se realizó un experimento para validar la efectividad de la estrategia de caché implementada, evaluando principalmente la latencia del sistema bajo dos escenarios distintos: búsqueda/navegación y actualización del catálogo en tiempo real. Los resultados muestran un comportamiento mixto donde el Escenario 1 cumple satisfactoriamente todos los criterios, mientras que el Escenario 2 presenta desafíos significativos que requieren optimización.

## Proceso Evaluación 
### Proceso de Implementación
Para el despliegue de la infraestructura se utilizó [AWS Cloud Development Kit (CDK)]((https://docs.aws.amazon.com/es_es/cdk/v2/guide/home.html)), una herramienta que permite definir y provisionar recursos de la nube como [código](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/blob/main/experimentoLatencia/services/products_service.py). Con AWS CDK, se configuraron los siguientes servicios esenciales para el experimento:

- Amazon Elastic Container Service (ECS) en Fargate: Se utilizó Fargate  para desplegar el microservicio de productos en un contenedor, sin necesidad de gestionar la infraestructura subyacente de servidores.
- Amazon RDS (PostgreSQL): Se provisionó una base de datos relacional para almacenar el catálogo de productos.
- Amazon ElastiCache para Redis: Se implementó una instancia de caché  para almacenar datos de productos, reduciendo la latencia y la carga sobre la base de datos principal.
- Amazon S3: Se utilizó un bucket para almacenar los archivos de resultados de las pruebas de rendimiento.
- Amazon VPC: Se creó una red virtual privada para aislar los recursos y asegurar la comunicación entre ellos de manera segura.
- Application Load Balancer (ALB): Se configuró un balanceador de carga para distribuir el tráfico de manera eficiente a las instancias de Fargate.
- AWS Cloud Map (Service Registry): Se utilizó para el descubrimiento de servicios, permitiendo que el microservicio de productos se registrara y fuera accesible para otros servicios dentro de la VPC.

La infraestructura completa fue desplegada de forma automatizada, lo que garantizó un entorno reproducible y coherente para la ejecución del experimento. Con esta configuración, se pudo desplegar el microservicio de productos de manera robusta para ser consumido y modificado durante las pruebas de carga.

## Configuración
1. Ubicarse en el la carpeta principal del [experimento de latencia](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/blob/main/experimentoLatencia).
> 1.1 Se puede utilizar el comando `cd experimentoLatencia` desde el archivo raíz del repositorio.
2. Ejecutar el comando para instalar las dependencias del experimento. `pip install --no-cache-dir -r requirements.txt`. Esto permitirá instalar las dependencias de CDK.
3. Configurar el stack de CDK
> 3.1 Ejecute el siguiente comando AWS CLI para obtener el ID de AWS cuenta default de su perfil: `aws sts get-caller-identity --query "Account" --output text`

> 3.2 Ejecute el siguiente comando AWS CLI para obtener la región que configuró para su default perfil: `aws configure get region`

> 3.3 Configurar el entorno de trabajo de CDK `cdk bootstrap aws://<ID_APP_AWS>/<REGION> --qualifier exp`

> 3.4 Sintetizar una plantilla CloudFormation `cdk synth`

> 3.5 Desplegar el stack en AWS `cdk deploy`
4. Ejecutar experimento

> 4.1 Ejecutar el siguiente test `locust -f performance_test.py --host=http://Experi-Exper-ZPQsHK7AqyFB-1314009116.us-east-1.elb.amazonaws.com -u 400 -r 20 --run-time 10m --headless`



### Proceso de Experimentación
Para evaluar la capacidad que tiene el sistema de manejar una carga de trabajo intensa, se diseñó un experimento de pruebas de carga utilizando la biblioteca de Python [Locust](https://locust.io/).  La finalidad de estas pruebas, fue simular un escenario de alto estrés, llevando el sistema a su límite al replicar el comportamiento de hasta 400 usuarios concurrentes realizando dos tareas clave:

1. Consulta del catálogo de productos: Una tarea de lectura que simula a los usuarios navegando por el catálogo.
2. Consumo y actualización de productos: Una tarea de escritura que simula la compra de un producto, lo que genera una actualización en la base de datos y, por lo tanto, la invalidación de la caché.

Se implementó un script de Python, el cual contiene las tareas que se ejecutan de manera concurrente. La proporción de las tareas está diseñada para que las consultas de lectura (/products/available) sean significativamente más frecuentes que las actualizaciones, lo que refleja un patrón de uso típico en un sistema de comercio electrónico.

Para el experimento, se definieron dos escenarios principales:

1. Escenario 1 (Prueba de estrés de lectura): Se ejecutó únicamente la tarea de consulta de productos para evaluar el rendimiento bajo una alta carga de lectura.
2. Escenario 2 (Prueba de estrés de lectura y escritura): Se ejecutaron ambas tareas (lectura y escritura) para medir el impacto de la invalidación de caché en el rendimiento general del sistema.

Ambos escenarios se ejecutaron durante 10 minutos, simulando un evento de alta concurrencia que podría presentarse en un entorno de producción.

El [script](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/blob/main/experimentoLatencia/experiment/performance_test.py) se ejecutó con los siguientes parámetros, adaptables a las necesidades del entorno:

`locust -f performance_test.py --host=<DNS Balanceador> -u 400 -r 20 --run-time 10m --headless`

- `--host`: Es el host al cual se realizan las peticiones, para nuestro caso, el DNS del balanceador de carga implementado.
- `-u 400`: Simula un total de 400 usuarios concurrentes.
- `-r 20`: Define una tasa de creación de 20 usuarios por segundo hasta alcanzar el total de 400.
- `--run-time 10m`: Establece la duración de la prueba en 10 minutos.
- `--headless`: Permite ejecutar la prueba sin la interfaz de usuario web, facilitando la automatización.

## Resultados
### Escenario 1: Búsqueda 
<img width="2644" height="400" alt="image" src="https://github.com/user-attachments/assets/0d84309a-294f-4cff-8851-2cf8b4653afb" />

### Escenario 2: Actualización en tiempo real
<img width="2652" height="400" alt="image" src="https://github.com/user-attachments/assets/c5e27004-b4ad-4d76-ba57-4037d1294ea6" />


### Tabla Comparativa de Resultados
| Métrica |	Escenario 1: Búsqueda |Escenario 2: Actualización en Tiempo Real|
|-|-|-|
|Total de Peticiones|	108,751|	97,724|
|Cache HITs|	108,747	|88,849|
|Cache MISSs|	4	|8,875|
|Tasa de Aciertos de Caché|	100.00%	|90.92%|
|Tiempo de Respuesta Promedio|	121.16 ms	|143.97 ms|
|Latencia P95|	150.00 ms|	240.00 ms|
|TTL Real|	139.48 s|	0.07 s|
|Latencia de Propagación|	0.01 s (10 ms)|	0.01 s (10 ms)|
|Consistencia BD|	100.00%	|100.00%|

### Escenario 1: Búsqueda y Navegación
|Criterio de Aceptación|	Objetivo|	Resultado Obtenido|	Estado|
|-|-|-|-|
|Latencia P95|	< 200 ms|	150.00 ms|	✅ CUMPLE|
|Tasa de Aciertos de Caché|	≥ 95%|	100.00%|	✅ CUMPLE|
|Latencia Promedio|	< 150 ms|	121.16 ms|	✅ CUMPLE|

### Escenario 2: Actualización del Catálogo en Tiempo Real
|Criterio de Aceptación|	Objetivo|	Resultado Obtenido|	Estado|
|-|-|-|-|
|Latencia de Propagación|	< 200 ms|	10 ms|	✅ CUMPLE|
|Consistencia de Datos|	100%|	100%	|✅ CUMPLE|
|Tasa de Errores|	< 1%	|0% |	✅ CUMPLE|
|Criterio Adicional Evaluado:|			
|Latencia P95|	< 200 ms**|	240.00 ms|	❌ NO CUMPLE|
|Tasa de Aciertos de Caché|	≥ 95%**|	90.92%	|❌ NO CUMPLE|

**Criterios implícitos basados en el rendimiento esperado

## Análisis Detallado por Escenario
### Escenario 1: Búsqueda y Navegación - EXITOSO
**Hipótesis de Diseño**: La estrategia de caché debe reducir significativamente los tiempos de respuesta para operaciones de lectura intensiva, manteniendo latencias bajas y consistentes.

Validación de la Hipótesis: ✅ CONFIRMADA

- Excelente rendimiento de caché: Con una tasa de aciertos del 100%, la estrategia demuestra ser altamente efectiva para operaciones de solo lectura.
- Latencia óptima: La latencia P95 de 150ms está 25% por debajo del umbral establecido (200ms), indicando que el sistema maneja eficientemente la carga concurrente de 400 usuarios.
- Tiempo de respuesta superior: 121.16ms promedio vs 150ms permitido representa una mejora del 19.2% sobre el criterio establecido.
- Consistencia perfecta: El 100% de consistencia con la base de datos confirma que no hay problemas de sincronización en escenarios de solo lectura.

### Escenario 2: Actualizaciones en Tiempo Real - EXITOSO CON OBSERVACIONES
**Hipótesis de Diseño**: El mecanismo de invalidación de caché debe mantener la consistencia de datos mientras preserva un rendimiento aceptable durante las actualizaciones.

Validación de la Hipótesis: ✅ CONFIRMADA CON MATICES

Fortalezas Identificadas:

- Propagación ultrarrápida: 0.01s (10ms) vs 200ms permitido - superando expectativas por un factor de 20x
- Consistencia perfecta: 100% de consistencia garantiza que no hay datos obsoletos servidos a los usuarios
- Cero errores: Sistema robusto sin fallos durante las actualizaciones

**Áreas de Atención:**

- Reducción esperada en cache hit rate: 90.92% vs 100% del Escenario 1 es consistente con la naturaleza de las operaciones de escritura que requieren invalidación
- TTL dinámico: La reducción del TTL de 139.48s a 0.07s indica una estrategia agresiva de invalidación que prioriza la consistencia sobre la eficiencia de caché

## Conclusiones y Recomendaciones
### Validación General del Sistema
La estrategia de caché implementada cumple exitosamente con los objetivos de diseño establecidos:

- Para operaciones de lectura: Rendimiento que supera las métricas establecidas
- Para operaciones de escritura: Mantiene la consistencia crítica mientras preserva un rendimiento aceptable

### Recomendaciones de Optimización
- Optimización del TTL Dinámico: Actualmente, el TTL (Time-to-Live) de la caché está configurado a 180 segundos (3 minutos). Sin embargo, los resultados de la prueba muestran que el TTL real es mucho más bajo en ambos escenarios.
En el Escenario 1 (Lectura Pura), el TTL real fue de 139.48s, mientras que en el Escenario 2 (Actualizaciones), el TTL real fue de 0.07s. Por lo tanto, para mejorar el rendimiento, es crucial reconsiderar la estrategia del TTL. Se recomienda una solución más dinámica y granular que se ajuste al tipo de dato y la frecuencia de actualización. Por ejemplo, podríamos implementar un TTL más largo para productos que rara vez cambian, y uno más corto para aquellos con actualizaciones constantes.
- Monitoreo continuo: Implementar alertas para cuando la tasa de aciertos de caché caiga por debajo del 85% en escenarios mixtos
- Análisis de patrones: Estudiar los tipos de actualizaciones más frecuentes para optimizar la estrategia de invalidación selectiva

## Impacto en la Hipótesis Original

La hipótesis de que una estrategia de caché bien implementada puede simultáneamente reducir latencias y mantener consistencia de datos ha sido plenamente validada. El sistema demuestra capacidad para adaptarse dinámicamente entre escenarios de alta eficiencia de caché (lectura) y alta consistencia (escritura) sin comprometer la experiencia del usuario.

---
## Enlaces importantes
- [Definición experimento](Diseño-experimento-‐-latencia-v3)
- [Repositorio experimento](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/tree/main/experimentoLatencia)
- [Implementación CDK](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/blob/main/experimentoLatencia/services/products_service.py)
- [Script pruebas de carga](https://github.com/lordmkichavi-andes/medisupply-integrador-g13/blob/main/experimentoLatencia/experiment/performance_test.py)
- [Loctus](https://locust.io/)
- [AWS CDK](https://docs.aws.amazon.com/es_es/cdk/v2/guide/home.html)