🚀 CI/CD para Microservicios del Backend

<img width="720" height="457" alt="image" src="https://github.com/user-attachments/assets/26e376f3-37bc-4fb8-a316-6ee7bdbefd82" />

El flujo CI/CD para microservicios automatiza el proceso de integración y despliegue del backend en AWS ECS. Cada vez que se hace un push o pull request a las ramas principales, GitHub Actions detecta qué microservicios cambiaron, ejecuta las pruebas, construye las imágenes Docker y las publica en Amazon ECR usando credenciales seguras almacenadas como Secrets (AWS_ACCESS_KEY_ID y AWS_SECRET_ACCESS_KEY). Luego, despliega automáticamente los servicios actualizados en el clúster ECS configurado.