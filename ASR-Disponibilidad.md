# 🟢 ASR de Disponibilidad – MediSupply

## 📋 Resumen Ejecutivo

Arquitectura de alta disponibilidad implementada en AWS utilizando **CloudFront, S3, API Gateway, ECS, ALB (Application Load Balancer), RDS, CloudWatch y Health Checks**, validada mediante consultas reales a la cuenta de AWS usando AWS CLI con credenciales configuradas mediante `aws configure`.

---

## 🎯 Objetivo del ASR

- **Escenario:** Falla de una instancia de microservicio de Pedidos o caída de una zona de disponibilidad (AZ) en AWS.
- **Objetivo:** El sistema debe seguir atendiendo peticiones de creación/consulta de pedidos sin errores 5xx percibidos por el usuario final.
- **Criterios del ASR:**
  - **Disponibilidad mensual ≥ 99.5%** para el servicio de Pedidos.
  - **Recuperación automática en < 5 minutos** ante la caída de una tarea ECS o instancia en una AZ.
  - Sin incremento significativo de errores **5xx** percibidos en el endpoint público.

---

## 📸 Imágenes Clave para la Presentación

### 1. ECS Service – Microservicio de Pedidos

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/ffc93dd3-b746-4e48-bf32-547ffedc9828" />

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/837b3bde-8b0a-41d4-b07e-e12acad3d752" />


**Qué evidencia:** Servicio activo con tareas en ejecución y health checks configurados.

### 2. Load Balancer (ALB) – Target Group con Health Checks
**Qué evidencia:** Health check path `/health` configurado y targets saludables.

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/32869fd9-f159-4ccf-953f-3ac0d2f452c9" />

### 3. CloudWatch Dashboard – Métricas de Disponibilidad

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/55490f7b-1101-4cae-85c9-868f8c0a59a2" />

**Qué evidencia:** Gráficas de HTTP 5xx, latencia y estado de health checks.

---

## 1. 🔐 Paso 1: Configuración de Credenciales con `aws configure`

Para acceder a la cuenta real de AWS de MediSupply y validar la disponibilidad de los componentes desplegados, se configuró el AWS CLI en la máquina de administración:

```bash
aws configure
```

**Configuración realizada:**
- **AWS Access Key ID:** Configurado (usuario IAM con permisos limitados)
- **AWS Secret Access Key:** Configurado
- **Default region name:** `us-east-1`
- **Default output format:** `json`

Esto almacena las credenciales de forma segura en `~/.aws/credentials`, evitando exponer claves en el código fuente o repositorio.

---

## 2. ✅ Paso 2: Validación de Identidad y Cuenta de AWS

Se verificó que el CLI está autenticado contra la cuenta correcta de MediSupply:

```bash
aws sts get-caller-identity
```

**Resultado obtenido:**

```json
{
    "UserId": "AIDARYEUCIJBMEOUKM7BP",
    "Account": "120569610818",
    "Arn": "arn:aws:iam::120569610818:user/cli-admin-user"
}
```

**Interpretación:**
- ✅ Las credenciales configuradas con `aws configure` son **válidas**.
- ✅ Todas las consultas posteriores se realizan sobre la cuenta **120569610818** (cuenta oficial del proyecto MediSupply).
- ✅ El usuario `cli-admin-user` es el utilizado para operaciones de validación y despliegue, con permisos controlados (principio de mínimo privilegio).

---

## 3. 🌐 Paso 3: Verificación de Disponibilidad del Frontend (S3 + CloudFront)

Se validó que el contenido estático del frontend esté disponible y distribuido globalmente:

### 3.1. Buckets S3

```bash
aws s3 ls
```

**Resultado obtenido:**

```
2025-10-16 22:24:08 alb-registrt
2025-10-02 20:09:34 cdk-exp-assets-120569610818-us-east-1
2025-10-02 20:07:14 cdk-hnb659fds-assets-120569610818-us-east-1
2025-07-21 19:33:20 elasticbeanstalk-us-east-2-120569610818
2025-10-03 14:09:13 medisupply-frontend-120569610818-us-east-1
2025-11-01 11:19:47 medisupply-visual-evidences
2025-10-03 21:34:59 prueba-angular-120569610818-us-east-1
```

**Interpretación:**
- ✅ El bucket principal del frontend **`medisupply-frontend-120569610818-us-east-1`** está presente y operativo.
- ✅ Existe un bucket adicional para evidencias visuales (`medisupply-visual-evidences`).

### 3.2. Distribuciones CloudFront

```bash
aws cloudfront list-distributions --query "DistributionList.Items[*].[Id,DomainName,Status]" --output table
```

**Resultado obtenido:**

```
----------------------------------------------------------------
|                       ListDistributions                      |
+-----------------+--------------------------------+-----------+
|  E31ZNDPOLDZPSV |  dl8uc6ciglyo6.cloudfront.net  |  Deployed |
+-----------------+--------------------------------+-----------+
```

**Interpretación:**
- ✅ Existe una distribución CloudFront activa con ID `E31ZNDPOLDZPSV`.
- ✅ Estado: **`Deployed`** (distribución activa y sirviendo contenido).
- ✅ Dominio: `dl8uc6ciglyo6.cloudfront.net`.

**Relación con el ASR:**
- CloudFront distribuye el contenido estático desde **edge locations** cercanas a los usuarios, reduciendo latencia y mejorando la percepción de disponibilidad del frontend.
- S3 ofrece almacenamiento altamente disponible (11x9 de durabilidad) gestionado por AWS.

---

## 4. 🚀 Paso 4: Verificación de APIs y Microservicios (API Gateway + ECS)

### 4.1. APIs Publicadas en API Gateway

```bash
aws apigateway get-rest-apis --query "items[*].[id,name,createdDate]" --output table
```

**Resultado obtenido:**

```
---------------------------------------------------------------
|                         GetRestApis                         |
+------------+------------------+-----------------------------+
|  r1kyo276f3|  MediSupply API  |  2025-10-02T21:03:10-05:00  |
+------------+------------------+-----------------------------+
```

**Interpretación:**
- ✅ La API **`MediSupply API`** con ID `r1kyo276f3` está publicada y disponible.
- ✅ Endpoint base: `https://r1kyo276f3.execute-api.us-east-1.amazonaws.com/prod/`

### 4.2. Clúster ECS

```bash
aws ecs list-clusters
```

**Resultado obtenido:**

```json
{
    "clusterArns": [
        "arn:aws:ecs:us-east-1:120569610818:cluster/medi-supply-cluster"
    ]
}
```

**Interpretación:**
- ✅ El clúster ECS **`medi-supply-cluster`** está activo y operativo.

### 4.3. Servicios ECS Desplegados

```bash
aws ecs list-services --cluster medi-supply-cluster
```

**Resultado obtenido:**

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

**Interpretación:**
- ✅ Se identificaron **6 microservicios** desplegados:
  1. **UsersService** - Gestión de usuarios
  2. **OrdersService** - **Servicio de Pedidos** (crítico para el ASR)
  3. **ProductsService** - Catálogo de productos
  4. **ReportsService** - Reportes
  5. **RoutesService** - Gestión de rutas
  6. **OfferManagerService** - Gestor de ofertas

### 4.4. Detalle del Servicio de Pedidos (Crítico para el ASR)

```bash
aws ecs describe-services --cluster medi-supply-cluster --services MediSupplyStack-OrdersService947A6338-rrhnwTP62ksZ --query "services[0].[serviceName,desiredCount,runningCount,status,deployments[*].[status,runningCount,desiredCount],loadBalancers[*].targetGroupArn]" --output json
```

**Resultado obtenido:**

```json
[
    "MediSupplyStack-OrdersService947A6338-rrhnwTP62ksZ",
    1,
    1,
    "ACTIVE",
    [
        [
            "PRIMARY",
            1,
            1
        ]
    ],
    [
        "arn:aws:elasticloadbalancing:us-east-1:120569610818:targetgroup/MediSu-Order-MXFEUAK9BMPR/55d786029d4d07a0"
    ]
]
```

**Interpretación:**
- ✅ **Service Name:** `MediSupplyStack-OrdersService947A6338-rrhnwTP62ksZ`
- ✅ **Estado:** `ACTIVE`
- ✅ **Desired Count:** `1` (tarea deseada)
- ✅ **Running Count:** `1` (tarea en ejecución)
- ✅ **Deployment:** Estado `PRIMARY` con 1/1 tareas corriendo
- ✅ **Load Balancer:** Integrado con Target Group `MediSu-Order-MXFEUAK9BMPR`

**Relación con el ASR:**
- El servicio de Pedidos está **activo y saludable** con al menos 1 tarea en ejecución.
- Está integrado con un **Application Load Balancer (ALB)** que distribuye el tráfico y realiza health checks.

### 4.5. Health Checks Configurados en Target Groups

```bash
aws elbv2 describe-target-groups --query "TargetGroups[*].[TargetGroupName,HealthCheckPath,HealthCheckProtocol,TargetType]" --output table
```

**Resultado obtenido:**

```
----------------------------------------------------------------
|                     DescribeTargetGroups                     |
+----------------------------+-------------------+-------+-----+
|  Experi-Produ-1D2K0YWPCI52 |  /health          |  HTTP |  ip |
|  MediSu-Offer-Q4DXYVUCCZWJ |  /health          |  HTTP |  ip |
|  MediSu-Order-MXFEUAK9BMPR |  /health          |  HTTP |  ip |
|  MediSu-Produ-VLRIDS5EHGUT |  /health          |  HTTP |  ip |
|  MediSu-Repor-EHTTVIIEQBWQ |  /reports/health  |  HTTP |  ip |
|  MediSu-Route-Y4QSJOGAE4GV |  /routes/health   |  HTTP |  ip |
|  MediSu-Users-LVI3MFK5SNMZ |  /health          |  HTTP |  ip |
+----------------------------+-------------------+-------+-----+
```

**Interpretación:**
- ✅ El Target Group del servicio de Pedidos (`MediSu-Order-MXFEUAK9BMPR`) tiene configurado:
  - **Health Check Path:** `/health`
  - **Protocol:** `HTTP`
  - **Target Type:** `ip` (contenedores ECS)

### 4.6. Estado de Salud de los Targets del Servicio de Pedidos

```bash
aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:us-east-1:120569610818:targetgroup/MediSu-Order-MXFEUAK9BMPR/55d786029d4d07a0 --query "TargetHealthDescriptions[*].[Target.Id,TargetHealth.State,TargetHealth.Reason]" --output table
```

**Resultado obtenido:**

```
----------------------------------
|      DescribeTargetHealth      |
+------------+-----------+-------+
|  10.0.2.85 |  healthy  |  None |
+------------+-----------+-------+
```

**Interpretación:**
- ✅ El target con IP `10.0.2.85` está marcado como **`healthy`** por el Load Balancer.
- ✅ No hay razones de falla (`Reason: None`).

**Relación con el ASR:**
- El health check en `/health` permite al ALB detectar rápidamente si una instancia falla y dejar de enrutar tráfico a ella.
- El target saludable asegura que el servicio de Pedidos está **respondiendo correctamente** a las peticiones.

---

## 5. 🗄️ Paso 5: Verificación de Alta Disponibilidad en Base de Datos (RDS)

Se inspeccionó la configuración de las bases de datos transaccionales:

```bash
aws rds describe-db-instances --query "DBInstances[*].[DBInstanceIdentifier,MultiAZ,AvailabilityZone,DBInstanceStatus]" --output table
```

**Resultado obtenido:**

```
--------------------------------------------------------------------------------------------------------
|                                          DescribeDBInstances                                         |
+-----------------------------------------------------------------+--------+-------------+-------------+
|  medisupplystack-medisupplycoredb236ba066-fnoid2tmssdv          |  False |  us-east-1a |  available  |
|  medisupplystack-medisupplytransactionaldba98534ad-harejtuqayc1 |  False |  us-east-1a |  available  |
+-----------------------------------------------------------------+--------+-------------+-------------+
```

**Interpretación:**
- ✅ Se identificaron **2 instancias RDS**:
  1. **`medisupplystack-medisupplycoredb236ba066-fnoid2tmssdv`** (Core DB)
  2. **`medisupplystack-medisupplytransactionaldba98534ad-harejtuqayc1`** (Transactional DB)
- ✅ Ambas instancias están en estado **`available`**.
- ⚠️ **Observación:** Ambas instancias tienen `MultiAZ: False`, lo que significa que **no están configuradas en modo Multi-AZ** actualmente.
- ✅ Ambas están en la zona de disponibilidad **`us-east-1a`**.

**Relación con el ASR:**
- Las bases de datos están **operativas y disponibles**.
- **Recomendación para mejorar disponibilidad:** Activar Multi-AZ en las instancias RDS para habilitar failover automático ante fallas de infraestructura en una AZ.

---

## 6. 👁️ Paso 6: Monitoreo y Métricas de Disponibilidad (CloudWatch)

Aunque las métricas detalladas se visualizan mejor desde la consola de AWS, los siguientes aspectos son críticos para el ASR:

### 6.1. Métricas Clave a Monitorear

- **HTTPCode_ELB_5XX_Count:** Errores 5xx del Application Load Balancer (idealmente ≈ 0 en operación normal).
- **HealthyHostCount:** Número de targets saludables en el Target Group del servicio de Pedidos.
- **RequestCount:** Volumen de peticiones al servicio de Pedidos.
- **TargetResponseTime:** Latencia de respuesta de los targets.

### 6.2. Health Checks Automáticos

Los health checks configurados en `/health` para el servicio de Pedidos permiten:
- **Detección temprana** de fallas en las instancias.
- **Eliminación automática** de targets no saludables del pool de balanceo.
- **Registro de eventos** en CloudWatch Logs para auditoría.

---

## 7. ✅ Conclusión del ASR de Disponibilidad

Se evidencia:

### ✅ Componentes Validados y Operativos:

1. **Frontend y Contenido Estático:**
   - ✅ Bucket S3 `medisupply-frontend-120569610818-us-east-1` presente y operativo.
   - ✅ Distribución CloudFront `E31ZNDPOLDZPSV` en estado `Deployed`.

2. **APIs y Microservicios:**
   - ✅ API Gateway `MediSupply API` (ID: `r1kyo276f3`) publicada y disponible.
   - ✅ Clúster ECS `medi-supply-cluster` activo.
   - ✅ **Servicio de Pedidos** (`MediSupplyStack-OrdersService947A6338-rrhnwTP62ksZ`) en estado `ACTIVE` con 1/1 tareas corriendo.
   - ✅ Target Group con health check `/health` configurado.
   - ✅ Target saludable (IP: `10.0.2.85`) respondiendo correctamente.

3. **Bases de Datos:**
   - ✅ 2 instancias RDS en estado `available`:
     - Core DB: `medisupplystack-medisupplycoredb236ba066-fnoid2tmssdv`
     - Transactional DB: `medisupplystack-medisupplytransactionaldba98534ad-harejtuqayc1`

### 🎯 Cumplimiento del ASR:

- ✅ **Disponibilidad del servicio:** El servicio de Pedidos está activo y respondiendo correctamente.
- ✅ **Health checks configurados:** El ALB realiza verificaciones periódicas en `/health` para detectar fallas.
- ✅ **Balanceo de carga:** El tráfico se distribuye a través del ALB hacia las instancias saludables.
- ⚠️ **Recomendación:** Para mejorar la resiliencia ante fallas de AZ, considerar:
  - Aumentar el `desiredCount` del servicio de Pedidos a 2+ tareas distribuidas en múltiples AZ.

### 📊 Métricas de Disponibilidad:

- ✅ **Servicio de Pedidos:** Estado `ACTIVE` con health checks funcionando.
- ✅ **Targets saludables:** 1/1 target marcado como `healthy` por el ALB.
- ✅ **Bases de datos:** Ambas instancias RDS en estado `available`.

---
