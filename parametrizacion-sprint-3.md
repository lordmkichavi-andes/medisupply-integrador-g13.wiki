# CI/CD – Parametrización

## 🚀 CI/CD para Microservicios del Backend

<img width="720" height="457" alt="image" src="https://github.com/user-attachments/assets/eab3480d-f6e3-445c-9258-c916665eff7d" />

El flujo CI/CD para microservicios automatiza el proceso de integración y despliegue del backend en AWS ECS. Cada vez que se hace un push o pull request a las ramas principales, GitHub Actions detecta qué microservicios cambiaron, ejecuta las pruebas, construye las imágenes Docker y las publica en Amazon ECR usando credenciales seguras almacenadas como Secrets (AWS_ACCESS_KEY_ID y AWS_SECRET_ACCESS_KEY). Luego, despliega automáticamente los servicios actualizados en el clúster ECS configurado.

### 🔧 Configuración Parametrizada del Backend

#### Variables de Entorno Globales
```yaml
env:
  AWS_REGION: us-east-1
  ECS_CLUSTER: medi-supply-cluster
  MIN_COVERAGE: 70
```

#### Triggers Parametrizados
```yaml
on:
  push:
    branches: [ main, develop, 'feature/*' ]
  pull_request:
    branches: [ main, develop ]
```

#### Parámetros de Concurrencia
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### 🔍 Detección Inteligente de Cambios

El pipeline utiliza un job `detect-changes` que:
- Compara archivos modificados contra la rama base
- Identifica qué microservicios específicos cambiaron
- Genera un output JSON con los servicios afectados
- Funciona tanto para push directos como pull requests

### 🧪 Pipeline de Testing y Build

#### Testing Automatizado
```yaml
test_build_push:
  needs: detect-changes
  if: needs.detect-changes.outputs.changed-services != '[]'
  strategy:
    matrix:
      service: ${{ fromJSON(needs.detect-changes.outputs.changed-services) }}
```

#### Validaciones por Microservicio

- **Linting**: Verificación de código con flake8
- **Testing**: Pruebas unitarias con pytest y cobertura mínima
- **Docker Build**: Construcción de imagen optimizada

### 🚀 Despliegue Automatizado a ECS

#### Configuración de Despliegue
```yaml
deploy_prod:
  needs: [detect-changes, test_build_push]
  if: github.ref == 'refs/heads/main'
  environment:
    name: production
    url: https://cdk-exp-container-assets-120569610818-us-east-1
```

#### Proceso de Despliegue

1. **ECR Push**: Subida de imagen Docker con tag único
2. **ECS Update**: Actualización de Task Definition
3. **Service Rollout**: Despliegue gradual en Fargate
4. **Health Check**: Verificación de estado del servicio

---

## 🌐 CI/CD para el Frontend con Angular y AWS

<img width="720" height="457" alt="image" src="https://github.com/user-attachments/assets/8ab1bac2-6e4a-4516-8f3c-abb19cbdc711" />

Este flujo CI/CD automatiza el proceso de construcción, prueba y despliegue del frontend en Angular hacia AWS S3 y CloudFront. Cada vez que se realiza un push o pull request en ramas como develop, main o feature/*, GitHub Actions ejecuta tareas que instalan dependencias, ejecutan pruebas unitarias con verificación de cobertura, y construyen la aplicación en modo producción. Si la rama es main, el pipeline despliega automáticamente los archivos generados en un bucket de Amazon S3, actualiza el contenido y luego invalida la caché en CloudFront. Las credenciales necesarias (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY y CLOUDFRONT_DISTRIBUTION_ID) se guardan como Secrets.

### 🔧 Parametrización del Frontend

#### Variables de Entorno

- `AWS_REGION`: Región de despliegue
- `S3_BUCKET`: Bucket de destino
- `CLOUDFRONT_DISTRIBUTION_ID`: ID de distribución CDN

#### Condiciones de Despliegue
```yaml
if: github.ref == 'refs/heads/main'
```

### 🏗️ Proceso de Build Angular

1. **Install Dependencies**: Instalación de node_modules
2. **Lint Check**: Verificación de código con ESLint
3. **Unit Tests**: Pruebas con Jasmine/Karma
4. **Build Production**: Compilación optimizada
5. **Deploy to S3**: Subida de archivos estáticos
6. **CloudFront Invalidation**: Limpieza de caché

---

## 🤖 Motor de Recomendación con LLM

### 🔧 Configuración de Variables de Entorno

El sistema de recomendaciones utiliza un modelo de lenguaje (LLM) para generar sugerencias inteligentes. Las siguientes variables de entorno deben configurarse como **GitHub Secrets** para garantizar la seguridad de las credenciales:

#### Secrets Requeridos para el Motor de Recomendación

| Variable | Descripción | Valor Configurado |
|----------|-------------|-------------------|
| `LLM_API_KEY` | Clave de autenticación para el servicio LLM de Google | Almacenado como Secret |
| `ACTIVE_LLM` | Proveedor de LLM activo en el sistema | `GEMINI` |
| `LLM_MODEL` | Modelo específico de LLM a utilizar | `gemini-2.5-flash` |

### 📋 Configuración en GitHub Actions

Para integrar el motor de recomendación en el pipeline CI/CD, estos secrets se incluyen en las variables de entorno del workflow:
```yaml
env:
  AWS_REGION: us-east-1
  ECS_CLUSTER: medi-supply-cluster
  MIN_COVERAGE: 70
  # Configuración del Motor de Recomendación
  ACTIVE_LLM: ${{ secrets.ACTIVE_LLM }}
  LLM_MODEL: ${{ secrets.LLM_MODEL }}
```

Y en los steps que requieran acceso al LLM:
```yaml
- name: Deploy with LLM Configuration
  env:
    LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
    ACTIVE_LLM: ${{ secrets.ACTIVE_LLM }}
    LLM_MODEL: ${{ secrets.LLM_MODEL }}
```

### 🚀 Despliegue del Motor de Recomendación

El motor de recomendación se despliega automáticamente junto con los microservicios del backend. Las variables de entorno se inyectan en el contenedor ECS durante el proceso de despliegue, permitiendo que el servicio se comunique con el proveedor LLM configurado (Gemini).

---