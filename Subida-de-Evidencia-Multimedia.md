# Diagrama de Secuencia: Subida de Evidencia Multimedia

## Objetivo

Este diagrama describe el flujo funcional para subir archivos multimedia desde una aplicación web o móvil. El proceso incluye publicación en cola, procesamiento asincrónico por workers y persistencia en base de datos. La arquitectura desacoplada permite escalar el procesamiento de archivos, manejar errores y responder rápidamente al usuario mientras el archivo se procesa en segundo plano.

---
| Diagrama |
|----------|
|<img width="1522" height="807" alt="componentes-multimedia drawio" src="https://github.com/user-attachments/assets/df5c242b-a8f9-419a-94ca-d0533dafde58" />|

---

## Componentes Involucrados

- **Aplicación móvil/web/otros**: Inicia la solicitud de subida de archivo.
- **API Gateway**: Orquesta la solicitud y la enruta hacia el servicio multimedia.
- **Service Podlets**: Publica el archivo en la cola para procesamiento.
- **Cola Podlets**: Almacena el evento de subida para ser consumido por el worker.
- **Worker Podlets**: Procesa el archivo y guarda metainformación.
- **WebSocket/DB**: Persistencia de metadatos y confirmación de procesamiento.

---

## Flujo Principal

```plaintext
Aplicación → API Gateway: POST /media/upload
API Gateway → Service Podlets: publicarArchivo()
Service Podlets → Cola Podlets: publicarMedia()
Cola Podlets → Worker Podlets: consumeMedia()
Worker Podlets → WebSocket/DB: guardarMetaInfoGraph_mediaData
WebSocket/DB → Worker Podlets: OK
Worker Podlets → Cola Podlets: confirmación
Cola Podlets → Service Podlets: confirmación
Service Podlets → API Gateway: confirmación
API Gateway → Aplicación: 202 Accepted (media procesando)

Flujos Alternativos y Manejo de Errores
plaintext
Si el archivo excede el tamaño permitido:
API Gateway → Aplicación: 413 Payload Too Large

Si el worker falla:
Service Podlets → Cola Podlets: publicarMediaFallida()
API Gateway → Aplicación: 503 Service Unavailable

Códigos de Respuesta
202 Accepted: Archivo recibido y en proceso.

413 Payload Too Large: Archivo excede el límite permitido.

503 Service Unavailable: Fallo en el procesamiento del archivo.