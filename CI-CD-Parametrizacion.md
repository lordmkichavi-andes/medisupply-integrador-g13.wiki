🚀 CI/CD para Microservicios del Backend

<img width="720" height="457" alt="image" src="https://github.com/user-attachments/assets/26e376f3-37bc-4fb8-a316-6ee7bdbefd82" />

El flujo CI/CD para microservicios automatiza el proceso de integración y despliegue del backend en AWS ECS. Cada vez que se hace un push o pull request a las ramas principales, GitHub Actions detecta qué microservicios cambiaron, ejecuta las pruebas, construye las imágenes Docker y las publica en Amazon ECR usando credenciales seguras almacenadas como Secrets (AWS_ACCESS_KEY_ID y AWS_SECRET_ACCESS_KEY). Luego, despliega automáticamente los servicios actualizados en el clúster ECS configurado.


🌐 CI/CD para el Frontend con Angular y AWS

Este flujo CI/CD automatiza el proceso de construcción, prueba y despliegue del frontend en Angular hacia AWS S3 y CloudFront. Cada vez que se realiza un push o pull request en ramas como develop, main o feature/*, GitHub Actions ejecuta tareas que instalan dependencias, ejecutan pruebas unitarias con verificación de cobertura, y construyen la aplicación en modo producción. Si la rama es main, el pipeline despliega automáticamente los archivos generados en un bucket de Amazon S3, actualiza el contenido y luego invalida la caché en CloudFront. Las credenciales necesarias (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY y CLOUDFRONT_DISTRIBUTION_ID) se guardan como Secrets.

<img width="1152" height="791" alt="image" src="https://github.com/user-attachments/assets/8ab1bac2-6e4a-4516-8f3c-abb19cbdc711" />
