# 📋 **ESCENARIOS DE CALIDAD DE ARQUITECTURA**

### 📋 **Escenarios de Calidad de Seguridad**

| Identificador | Descripción | 
|---------------|-------------|
| **(SEG-01-ESC01)** | Quiero como representante comercial MediSupply, cuando almaceno los datos de un pedido, dado que el sistema opera normalmente, quiero que sólo las personas autorizadas puedan ver su contenido, para respetar su privacidad. Esto debe suceder 100% de las veces. |
| **(SEG-01-ESC02)** | Quiero como usuario de logistica de MediSupply, cuando modifico los datos de un producto, dado que el sistema opera normalmente, quiero que sólo yo pueda modificar el lote de vencimiento del producto, para para reducir pérdidas por caducidad. Esto debe suceder el 100% de las veces. |

### 📋 **Escenarios de Calidad de Escalabilidad**
| Identificador | Descripción | 
|---------------|-------------|
| **(ESC-01-ESC01)** | **Como** vendedor de MediSupply, **Cuando** consulto el stock multi-bodega mientras múltiples vendedores realizan consultas similares, **Dado que** el sistema opera con alta concurrencia de hasta 400 usuarios, **Quiero** que el sistema responda todas las consultas sin degradación del servicio, **Para** prometer disponibilidad real al cliente, **Esto debe cumplirse** procesando 400 consultas concurrentes con respuesta ≤ 2 segundos cada una. |
| **(ESC-01-ESC02)** | **Como** auxiliar logístico de MediSupply, **Cuando** localizo productos en bodega mientras otros auxiliares realizan consultas similares, **Dado que** el sistema opera con múltiples usuarios concurrentes, **Quiero** que el sistema devuelva la ubicación exacta sin afectar otras operaciones, **Para** preparar pedidos a tiempo, **Esto debe cumplirse** soportando 400 consultas concurrentes con respuesta ≤ 1 segundo cada una. |