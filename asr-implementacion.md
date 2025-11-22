# 🔐 ASR de Seguridad - Medisupply

## 📋 Resumen Ejecutivo

Arquitectura de seguridad implementada en AWS utilizando **S3, CloudFront, API Gateway, CloudWatch, Secrets Manager y Cognito**, complementada con seguridad a nivel de aplicación (Angular).

---

## 📸 Explicación

### 1. Dashboard de API Gateway (Evidencia de Monitoreo)

<img width="715" height="381" alt="image" src="https://github.com/user-attachments/assets/92fb7afc-71e0-44db-b7d9-a2d4ce38a775" />

<img width="698" height="376" alt="image" src="https://github.com/user-attachments/assets/2bf73a81-5f53-4a8c-b8b5-43e51605d41f" />

<img width="1406" height="757" alt="image" src="https://github.com/user-attachments/assets/d1d2e605-8306-48e3-81ef-403a7bb166b2" />


**Qué evidencia:** Trazabilidad completa, detección de anomalías (Incidente Nov 11) y métricas de errores en tiempo real.

### 2. CloudFront Behaviors (Evidencia de Encriptación)

<img width="3402" height="1640" alt="image" src="https://github.com/user-attachments/assets/91cf5fbc-ba2e-4857-a378-3b431ed858a8" />

**Qué evidencia:** Enforzamiento de HTTPS y políticas de caché seguro.

### 3. CloudWatch Logs (Evidencia de Auditoría)

<img width="1457" height="765" alt="image" src="https://github.com/user-attachments/assets/b6c470dd-3d68-420f-96bb-f0d3d4a580f0" />

**Qué evidencia:** Logs estructurados, timestamps UTC, sanitización de passwords y validación de roles.

### 4. Cognito User Groups (Evidencia de RBAC)

<img width="1179" height="377" alt="image" src="https://github.com/user-attachments/assets/56484c29-2571-45cd-829b-c739e0639573" />

**Qué evidencia:** Segregación de funciones y control de acceso basado en roles (RBAC).

---

## 1. 🗄️ Almacenamiento Seguro (S3)

**Recurso:** `medisupply-frontend-120569610818-us-east-1`

**Controles Implementados:**
- ✅ **Bloqueo de acceso público:** Activado
- ✅ **Encriptación en reposo:** SSE-S3
- ✅ **Logging:** Habilitado para auditoría

---

## 2. 🌐 Seguridad Perimetral (CloudFront)

**Recurso:** Distribution ID `E31ZNDPOLDZPSV`

**📸 Script de Demostración (Sobre Imagen 2):**

1. **Enforzamiento HTTPS:**
   - Señalar **Viewer protocol policy:** "Redirect HTTP to HTTPS"
   - "Todo tráfico HTTP inseguro es rechazado/redirigido"

2. **Protección:**
   - Señalar **Cache Policy:** Managed-CachingOptimized

3. **Prueba:**
   - Abrir `http://dl8uc6ciglyo6.cloudfront.net`
   - Mostrar el candado de seguridad inmediato

---

## 3. 🛡️ Monitoreo de API (API Gateway)

**Recurso:** API `prod` | URL: `https://r1kyo276f3.execute-api.us-east-1.amazonaws.com/prod/`

**📸 Análisis de Evidencia (Sobre Imagen 1 - Dashboard):**

**Visibilidad:**
- Se observan picos de tráfico (~160 llamadas el 15 Nov)

**Detección de Incidentes (11 Nov):**
- El dashboard muestra correlación de **Latencia Alta (~1400ms)** con picos de **Errores 4xx/5xx**
- **Conclusión:** El sistema alertó visualmente sobre una anomalía/intento de acceso no autorizado

**Auditoría:**
- Botón "Ver en CloudWatch" permite bajar al nivel de log individual por petición

---

## 4. 🔐 Gestión de Identidad (Cognito)

**Componente:** User Pools - Groups

**📸 Script de Demostración (Sobre Imagen 4):**

1. **Segregación:**
   - Mostrar los 5 grupos definidos: `admin`, `clientes`, `compras`, `logistica`, `ventas`

2. **Priorización:**
   - El grupo `admin` tiene prioridad 1

3. **Integración:**
   - Estos grupos se inyectan en el JWT y son validados por los Guards de Angular

---

## 5. 👁️ Observabilidad (CloudWatch Logs)

**📸 Análisis de Evidencia (Sobre Imagen 3):**

**Inicialización:**
- Logs confirman `Base de datos inicializada correctamente` (2025-11-22T19:47:39)

**Trazabilidad:**
- Evento `=== INICIO VALIDACIÓN DE USUARIOS ===`

**Privacidad:**
- Los logs muestran roles (SELLER, PROVIDER) pero no exponen credenciales en texto plano

---

## 6. 🛡️ Control de Acceso (IAM) & Secretos

### IAM (Least Privilege)

**Política para CI/CD (GitHub Actions):**
```json
{
  "Effect": "Allow",
  "Action": ["s3:PutObject", "cloudfront:CreateInvalidation"],
  "Resource": "arn:aws:s3:::medisupply-frontend-120569610818-us-east-1/*"
}
```

**Evidencia:** El rol de despliegue solo tiene permiso de escritura en el bucket específico y de invalidación en CloudFront. No tiene acceso administrativo completo.

### Secrets Manager

- ✅ **Credenciales:** Base de datos y claves de API no existen en el código fuente
- ✅ **Encriptación:** Protegidos con KMS

---

## 7. 💻 Seguridad en Aplicación (Angular)

### Defensa en Profundidad

**Interceptor** (`auth.interceptor.ts`): Inyección automática de token Bearer

**Guards** (`role.guard.ts`):
```typescript
data: { allowedRoles: ['ADMIN'] } // Bloqueo a nivel de ruta cliente
```

**Sanitización:** `user-validation.service.ts` previene inyección básica antes de enviar al backend

**Archivos clave:**
- `src/app/interceptors/auth.interceptor.ts` - Autenticación
- `src/app/guards/role.guard.ts` - Autorización
- `src/app/guards/auth.guard.ts` - Protección de rutas
- `src/app/services/auth.service.ts` - Gestión de sesión

---

## ✅ Checklist de Demostración Rápida (10 Min)

- [ ] **[AWS S3]:** Mostrar pestaña "Permissions" (Block Public Access: On)
- [ ] **[AWS CloudFront]:** Mostrar pestaña "Behaviors" (Redirect HTTP to HTTPS)
- [ ] **[AWS API Gateway]:** Mostrar Dashboard con rango de fechas 08-22 Nov. Señalar el incidente del día 11
- [ ] **[AWS CloudWatch]:** Mostrar un log stream reciente. Filtrar por "VALIDACIÓN"
- [ ] **[AWS Cognito]:** Mostrar lista de Grupos y sus prioridades
- [ ] **[Navegador]:** Intentar acceder a una ruta protegida sin login (Redirección)

---

## 📊 Métricas de Seguridad

- ✅ **100% de tráfico** pasa por HTTPS (CloudFront)
- ✅ **0 accesos directos** al bucket S3 desde internet (solo CloudFront)
- ✅ **Encriptación en reposo** habilitada en S3
- ✅ **Logs completos** de todas las operaciones (CloudWatch + CloudTrail)
- ✅ **Control de acceso basado en grupos** (Cognito RBAC)
- ✅ **Auditoría completa** de cambios administrativos (CloudTrail)

---
