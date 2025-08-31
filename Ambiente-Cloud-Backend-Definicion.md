# ☁️ **Ambiente Cloud para Backend**

## 🌍 **Ambientes definidos**

**Local**: para desarrollo y pruebas rápidas con datos sintéticos.

**Producción (PROD)**: único ambiente en la nube para operación real. Incluye auditoría, backups y despliegues canarios con rollback.

La infraestructura de backend se desplegará en la región us-east-1 de AWS, utilizando una arquitectura serverless.

## 👥 **Roles y permisos**

Dev: trabaja en Local, sin acceso a PROD.

Ops: administra PROD (despliegues, monitoreo, incidentes).

Auditor: solo lectura de logs y auditoría en PROD.

SecAdmin: configura permisos, llaves, y asegura que la seguridad se aplique correctamente en PROD.

Se aplica siempre principio de mínimo privilegio con IAM/SSO.

## 🏗️ **Componentes de Aplicación**

### **Amazon API Gateway**
Gestiona todo el tráfico API entrante a través de endpoints RESTful. Es responsable de la autorización de solicitudes, el control de tráfico (throttling) y de dirigir las peticiones a la función Lambda correspondiente.

### **AWS Lambda**
Constituye la capa de cómputo donde se ejecuta la lógica de negocio en microservicios desarrollados en Python. Cada función responde a eventos de API Gateway u otros servicios.

### **Amazon Aurora Serverless (RDS)**
Es el sistema de base de datos relacional. Almacena todos los datos de la aplicación y escala su capacidad de cómputo y memoria automáticamente según la demanda para mantener un rendimiento óptimo.

### **Amazon S3**
Provee almacenamiento de objetos para artefactos como plantillas de importación y para archivos multimedia generados por el usuario, como fotos y videos.

## 🔧 **Componentes de Soporte y Red**

### **AWS CloudWatch**
Proporciona la observabilidad del sistema, centralizando métricas y logs de todos los servicios para el monitoreo y la depuración de errores.

### **AWS IAM**
Define y gestiona los permisos entre los servicios de AWS, asegurando que cada componente solo tenga acceso a los recursos estrictamente necesarios para su funcionamiento.

### **Amazon VPC**
Crea un entorno de red aislado y seguro donde residen los recursos críticos como la base de datos, permitiendo una comunicación privada y controlada con las funciones Lambda.

## 🚀 **Componentes de Despliegue (CI/CD)**

### **Serverless Framework (v3.0)**
Será la herramienta de Infraestructura como Código (IaC) para definir todos los recursos de la aplicación (Lambdas, endpoints de API, permisos). Simplifica el empaquetado y la configuración del despliegue a través de un archivo serverless.yml.

### **AWS CodePipeline**
Orquestará el proceso de CI/CD. Ejecutará los comandos del Serverless Framework para empaquetar y desplegar la aplicación de forma automática tras pasar las pruebas.

### **AWS CodeDeploy**
Gestionará la estrategia de despliegue de las funciones Lambda, permitiendo realizar actualizaciones controladas y seguras, como despliegues Canary, para minimizar el riesgo de errores en producción.

## 🔄 **Flujo**

Merge a main dispara AWS CodePipeline.

Paso 1: Build + pruebas unitarias (Pytest).

Paso 2: Análisis de seguridad estático (CodeGuru Security).

Paso 3: Despliegue automático a PROD con CodeDeploy.

Estrategia: canary (10% → 100%).

## 📊 **Componentes de Diagnóstico y Mensajería**

### **AWS X-Ray**
Ofrece análisis de rendimiento y trazabilidad de las solicitudes a través de los distintos microservicios, permitiendo identificar y solucionar cuellos de botella.

### **AWS SNS y SQS**
Habilitan la comunicación asíncrona y desacoplada entre servicios. Se usarán para procesar tareas de larga duración o en segundo plano, mejorando la resiliencia y la escalabilidad del sistema.

## 🧪 **Herramientas para Testing**

La estrategia de testing se centrará en la automatización integrada en el pipeline de CI/CD para una validación continua de la calidad y el cumplimiento de los ASRs.

### **Pruebas Unitarias y de Integración**
- **Pytest**: Para la validación de la lógica de negocio y las interacciones entre componentes dentro del backend.

### **Pruebas Funcionales de API (Backend)**
- **Postman**: Para probar directamente los endpoints de la API y validar la funcionalidad del backend de forma aislada. Se usarán colecciones de Postman para verificar contratos de API, respuestas, códigos de estado y el manejo de errores de cada microservicio.

### **Pruebas End-to-End (E2E)**
- **Cypress**: Para automatizar los flujos de usuario en la aplicación web.
- **Espresso**: Para la automatización de pruebas funcionales en la aplicación móvil Android.

### **Pruebas de Carga y Rendimiento**
- **Apache JMeter**: Para simular altas cargas de usuarios y medir métricas clave de rendimiento (tiempos de respuesta, tasa de errores) y validar los ASRs de escalabilidad.

### **Pruebas de Seguridad (AWS Native)**
- **Amazon CodeGuru Security**: Se integrará en CodePipeline para realizar análisis estático (SAST) del código fuente. Detecta vulnerabilidades, secretos expuestos y desviaciones de las mejores prácticas de seguridad antes de que el código sea desplegado.

- **Amazon Inspector**: Proporcionará análisis de vulnerabilidades automatizado para las funciones Lambda una vez desplegadas. Escanea continuamente las funciones y sus dependencias en busca de vulnerabilidades de software conocidas (CVEs), ofreciendo una capa de seguridad sobre el entorno en ejecución.

### **Gestión de Hallazgos**
- **GitHub Issues**: Se utilizará como sistema centralizado para el reporte y seguimiento de los hallazgos identificados en todas las fases de prueba.

## **📑 Auditoría y trazabilidad**

Todas las operaciones críticas (p. ej. asignación de roles) quedan registradas en CloudTrail con logs inmutables.

Los registros solo son accesibles en PROD por Auditor y SecAdmin para garantizar trazabilidad y cumplimiento.

---
