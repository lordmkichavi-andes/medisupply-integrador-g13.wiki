# 1.2 Vista de Despliegue — Modelos y asignación a nodos

![Vista de despliegue — Semana 5](diagramas-despliegue-semana-5.jpg)

La figura muestra la asignación de componentes y conectores a los nodos de ejecución: frontends servidos vía CDN, API Gateway/Ingress con TLS y WAF, servicios backend en contenedores con autoescalado, base de datos transaccional con réplicas de lectura y backups automatizados, almacenamiento de objetos para evidencias, y capa de observabilidad (logs, métricas y trazas) centralizada. Esta configuración soporta los escenarios de disponibilidad, seguridad y latencia definidos para el MVP.
