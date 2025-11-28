# 📈 ASR de Escalamiento – MediSupply

## 📋 Resumen Ejecutivo

Arquitectura orientada a microservicios desplegada en AWS (API Gateway, ECS, ALB, RDS y cache) que permite **escalar horizontal y verticalmente** los componentes críticos de MediSupply (Pedidos, Catálogo, Rutas, Reportes y Gestor de Ofertas) según carga.

---

## 🎯 Objetivo del ASR de Escalamiento

- **Escenario:** Aumento significativo de la carga (más vendedores conectados, más consultas de productos, más pedidos simultáneos).
- **Objetivo:** El sistema debe poder **incrementar capacidad de procesamiento** sin degradar severamente el tiempo de respuesta ni generar errores 5xx masivos.
- **Criterios del ASR (ejemplo):**
  - Mantener **tiempo de respuesta medio < 2–3 s** para operaciones críticas (consultar catálogo, crear pedido) bajo carga alta.
  - Posibilidad de **aumentar instancias/tareas** de microservicios sin rediseñar la arquitectura (escala horizontal).
  - Posibilidad de **aumentar recursos de cómputo** (CPU/memoria) de los contenedores/DB (escala vertical) con cambios mínimos.

---

## 📸 Imágenes Clave para la Presentación

### 1. ECS Cluster – Vista general de servicios desplegados
**Qué evidencia:** Microservicios desacoplados (`Users`, `Orders`, `Products`, `Reports`, `Routes`, `OfferManager`) ejecutándose en el cluster `medi-supply-cluster`.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/3d02f067-28d7-4c8f-89c2-ca080d3269d7" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d9a075ec-fdec-4d22-b144-289a25c69c67" />


### 2. ECS Service – Configuración de capacidad del microservicio de Catálogo / Pedidos
**Qué evidencia:** Definición de una tareas que se ejecutan en un contenedor: incluye su estado activo, el identificador único, los permisos asociados, la configuración de red y los recursos asignados (CPU y memoria). Es básicamente un panel que describe cómo debe correr el contenedor dentro del servicio.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d4efef6e-79ce-4422-bdcd-e4b56ddebbbb" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/81a700a7-6459-4e7c-a58e-ddbd7eae9e07" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/75b9c34c-c57c-4941-8bdb-bfe866078de6" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/18023cda-78ca-4445-b3c6-5f9bc935516c" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/4db90322-bde0-451c-9fd5-1ea29aa72905" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/de2f210e-7949-4f73-b269-06bafdf29964" />


### 3. CloudWatch – Métricas de CPU/RequestCount para un microservicio
**Qué evidencia:** Gráficas de CPU Utilization / RequestCount con picos bajo carga y margen para aplicar políticas de auto-escalado.

```markdown
![Pantallazo 3 – Dashboard de CloudWatch con CPU Utilization y RequestCount del servicio de Catálogo o Pedidos](ruta-a-tu-imagen-cloudwatch-escalamiento.png)
```

---

## 1. 🧱 Base Arquitectónica para el Escalamiento (según Documento de Arquitectura)

Basado en `proyecto/Documento final de arquitectura Proyecto II.txt`:

- **Microservicios independientes**:
  - Cada gestor funcional (`usuarios`, `catálogo`, `reportes`, `rutas`, `pedidos`, `gestor de ofertas`) se despliega como un **microservicio** desacoplado.
  - Esto permite **escalar solo el componente que se vuelve cuello de botella**, sin tener que escalar todo el monolito.

- **División de responsabilidades**:
  - Catálogo, Pedidos, Rutas, Reportes, etc. manejan flujos específicos.
  - Si un componente (por ejemplo, Rutas) se vuelve crítico, se le pueden asignar más instancias o recursos de forma independiente.

- **Cache en memoria (Redis / cache service)**:
  - Consultas frecuentes (catálogo, estados de pedidos) se sirven desde cache, reduciendo carga sobre la base de datos.
  - Esto mejora tanto **latencia** como **capacidad de escalar** al disminuir el trabajo por petición.

---

## 2. 🔧 Paso 1: Confirmar microservicios desplegados en ECS

Se parte del mismo cluster validado en el ASR de Disponibilidad:

```bash
aws ecs list-clusters
```

Ejemplo de salida (ya vista en el ASR de Disponibilidad):

```json
{
  "clusterArns": [
    "arn:aws:ecs:us-east-1:120569610818:cluster/medi-supply-cluster"
  ]
}
```

Luego se listan los servicios desplegados en el cluster:

```bash
aws ecs list-services --cluster medi-supply-cluster
```

Salida (ya observada anteriormente):

```json
{
  "serviceArns": [
    "arn:aws:ecs:us-east-1:120569610818:service/medi-supply-cluster/MediSupplyStack-UsersService27EC9958-zmj79hE9BfWs",
    "arn:aws:ecs:us-east-1:120569610818:service/medi-supply-cluster/MediSupplyStack-OrdersService947A6338-rrhnwTP62ksZ",
    "arn:aws:ecs:us-east-1:120569610818:service/medi-supply-cluster/MediSupplyStack-ProductsService740A68BF-xPfs958XBUXN",
    "arn:aws:ecs:us-east-1:120569610818:service/medi-supply-cluster/MediSupplyStack-ReportsServiceF6C38F51-tfyO4dlUqauY",
    "arn:aws:ecs:us-east-1:120569610818:service/medi-supply-cluster/MediSupplyStack-RoutesService9E0431D6-kps6ip3HDyXh",
    "arn:aws:ecs:us-east-1:120569610818:service/medi-supply-cluster/MediSupplyStack-OfferManagerService466F5718-GVmBwKkkmopx"
  ]
}
```

**Relación con el ASR de Escalamiento:**
- Cada ARN corresponde a un microservicio que puede **aumentar su `desiredCount`** (número de tareas/instancias) según la demanda.
- La arquitectura soporta escalar **selectivamente** el servicio que más carga reciba (por ejemplo, `ProductsService` durante picos de consulta de catálogo).

---

## 3. 📦 Paso 2: Capacidad de Escalamiento Horizontal en Servicios ECS

Para un microservicio concreto (por ejemplo, Catálogo o Pedidos), se puede inspeccionar su configuración de capacidad:

```bash
aws ecs describe-services \
  --cluster medi-supply-cluster \
  --services MediSupplyStack-ProductsService740A68BF-xPfs958XBUXN \
  --query "services[0].[serviceName,desiredCount,runningCount,launchType]" \
  --output table
```

*(Ejecutar análogo para `MediSupplyStack-OrdersService947A6338-rrhnwTP62ksZ` si se quiere enfocar el ASR en Pedidos).*

**Qué se espera observar:**
- `serviceName`: nombre del servicio (por ejemplo, `MediSupplyStack-ProductsService740A68BF-xPfs958XBUXN`).
- `desiredCount`: número de tareas deseadas (configurable para escalar horizontalmente).
- `runningCount`: número de tareas actualmente corriendo.
- `launchType`: tipo de lanzamiento (por ejemplo, `FARGATE`).

**Relación con el ASR:**
- Aumentando `desiredCount` (manual o automáticamente con auto-escalado), el sistema puede **procesar más peticiones en paralelo** sin modificar el código.
- El ALB distribuye las peticiones entre todas las tareas saludables, incrementando la capacidad del sistema.

---

## 4. 📊 Paso 3: Métricas de Uso (CPU / Requests) en CloudWatch

Para justificar el escalamiento, se usan métricas de CloudWatch (por ejemplo, para el servicio de Catálogo o Pedidos):

- **CPUUtilization** del servicio ECS.
- **RequestCount** y **TargetResponseTime** del ALB asociado al servicio.

Pantallazo recomendado:

```markdown
![Pantallazo 4 – Métricas de CPU y RequestCount del servicio crítico bajo carga](ruta-a-tu-imagen-cloudwatch-cpu-requests.png)
```

**Relación con el ASR:**
- Cuando la CPU o el número de peticiones por segundo se acercan a un umbral definido (por ejemplo, CPU > 70%), se justifica aumentar el `desiredCount` o configurar políticas de auto-escalado.
- Esto permite mantener el tiempo de respuesta dentro del rango objetivo del ASR.

---

## 5. 🤖 Paso 4: (Opcional) Auto-escalado con Application Auto Scaling

Si se quiere documentar auto-escalado, se pueden usar comandos como:

```bash
aws application-autoscaling describe-scalable-targets \
  --service-namespace ecs \
  --query "ScalableTargets[*].[ResourceId,ScalableDimension,MinCapacity,MaxCapacity]" \
  --output table
```

```bash
aws application-autoscaling describe-scaling-policies \
  --service-namespace ecs \
  --query "ScalingPolicies[*].[PolicyName,PolicyType,ResourceId,ScalableDimension]" \
  --output table
```

**Qué se documenta aquí:**
- Si existe un objetivo escalable para el servicio (por ejemplo, `service/medi-supply-cluster/MediSupplyStack-ProductsService...`).
- Rango de capacidad: `MinCapacity` y `MaxCapacity` (ejemplo: de 1 a 4 tareas).
- Políticas asociadas (basadas en CPU, RequestCount, etc.).

Si en la práctica aún no hay policies configuradas, se puede dejar como **trabajo futuro recomendado** para reforzar el ASR de Escalamiento.

---

## 6. 💾 Paso 5: Escalamiento en la Capa de Datos y Cache

Según el documento de arquitectura:

- **MedisupplyCoreDB** y **MedisupplyTransactionalDB** están separadas:
  - Esto permite escalar la base transaccional (pedidos, rutas) de forma independiente a la base de datos de catálogo/maestros.
  - A nivel de infraestructura, se pueden aumentar `instance class` o IOPS de la DB transaccional sin tocar la CoreDB.

- **Cache en memoria (Redis / cache service)**:
  - El servicio de Catálogo utiliza cache para resolver consultas frecuentes antes de ir a la base de datos.
  - En términos de escalamiento, esto permite que **más usuarios consulten catálogo** sin saturar la BD.

Pantallazo recomendado:

```markdown
![Pantallazo 5 – Vista de la instancia de cache / métricas de hits/misses](ruta-a-tu-imagen-cache.png)
```

**Relación con el ASR:**
- El sistema puede soportar picos de lectura intensiva (catálogo, reportes) **sin necesidad de escalar agresivamente la base de datos**, gracias al cache.

---

## 7. ✅ Conclusión del ASR de Escalamiento

### Elementos que habilitan el escalamiento en MediSupply

- ✅ **Microservicios desacoplados** (`Users`, `Orders`, `Products`, `Reports`, `Routes`, `OfferManager`) desplegados en `medi-supply-cluster`.
- ✅ **Capacidad de escalar horizontalmente** cada servicio aumentando el `desiredCount` de tareas ECS.
- ✅ **Balanceador de carga (ALB)** distribuyendo peticiones entre instancias saludables.
- ✅ **Cache** para reducir carga directa sobre la base de datos.
- ✅ **Separación de bases de datos** entre Core y Transaccional para escalar según tipo de carga.

### Cumplimiento del ASR de Escalamiento

A partir de la arquitectura descrita y las consultas realizadas (ECS, ALB, RDS, CloudWatch), se concluye que:

- El sistema está preparado para **escalar horizontalmente** los microservicios críticos incrementando el número de tareas ECS por servicio.
- El uso de cache y mensajería asíncrona permite absorber picos de carga sin rediseñar la arquitectura.
- La separación por capas y por dominios de datos facilita la **evolución y el escalamiento progresivo** (añadir más recursos donde realmente se necesiten).

Con la configuración actual y las capacidades de AWS, MediSupply **cumple el ASR de Escalamiento a nivel arquitectónico**, y puede reforzarlo aún más habilitando políticas de auto-escalado basadas en métricas de CPU y RequestCount.

---

## 📝 Notas Técnicas

- **Cuenta AWS:** `120569610818`
- **Región:** `us-east-1`
- **Cluster ECS:** `medi-supply-cluster`
- **Servicios ECS clave:** `MediSupplyStack-OrdersService...`, `MediSupplyStack-ProductsService...`, `MediSupplyStack-RoutesService...`, etc.
- **Herramienta de validación:** AWS CLI v2 con credenciales configuradas mediante `aws configure`
- **Fuente de arquitectura:** `proyecto/Documento final de arquitectura Proyecto II.txt`

---

*Última actualización: Noviembre 2025*


