# Análisis y Arquitectura Backend

Esta sección detalla la estructura técnica del servidor, base de datos e integraciones.

## 1. Funcionalidades del Backend (Mapping Frontend -> Backend)

Basado en el flujo de usuario (Frontend), el backend debe soportar:

| Etapa Frontend | Acción del Usuario | Requerimiento Backend | Integración |
| :--- | :--- | :--- | :--- |
| **Paso 1: Contacto** | Ingresa Nombre/Email | **Endpoint**: `POST /api/leads` <br> **Lógica**: Guardar en BD y enviar a CRM. | Pipedrive (Crear Persona) |
| **Paso 5: Checkout** | Clic en "Pagar" | **Endpoint**: `POST /api/checkout/create-intent` <br> **Lógica**: Calcular total y hablar con Stripe. | Stripe (PaymentIntent) |
| **Background** | Pago Exitoso | **Webhook**: `POST /api/webhooks/stripe` <br> **Lógica**: Marcar Orden como PAGADA. | Stripe (Webhook) |
| **Post-Venta** | Confirmación | **Servicio**: Fulfillment <br> **Lógica**: Crear Deal en CRM, enviar Email, Trackear. | Pipedrive, Meta CAPI, Resend |

## 2. Arquitectura C4

### Nivel 3: Diagrama de Componentes (C3)
Detalla los módulos internos del API NestJS y cómo manejan los Leads y Órdenes.

```mermaid
flowchart TD
    %% Estilos
    classDef component fill:#85bbf0,color:#000,stroke:#333,stroke-width:1px;
    classDef service fill:#b3e5fc,color:#000,stroke:#333,stroke-width:1px;
    classDef system_ext fill:#999,color:#fff,stroke:#666,stroke-width:2px;

    %% Nodos Externos
    webflow(Frontend):::component
    database[(PostgreSQL)]:::component
    stripe(Stripe API):::system_ext
    pipedrive(Pipedrive API):::system_ext
    meta(Meta/Google API):::system_ext
    ga4(Google Analytics 4):::system_ext

    %% NestJS Internals
    subgraph "NestJS API"
        direction TB
        
        %% Controllers (Entry Points)
        leads_ctrl(Leads Controller):::component
        payments_ctrl(Payments Controller):::component
        webhooks_ctrl(Webhooks Controller):::component
        users_ctrl(Users Controller):::component

        %% Domain Services
        leads_svc(Leads Service):::service
        orders_svc(Orders Service):::service
        users_svc(Users Service):::service
        
        %% Integration Services
        payments_svc(Payments Service):::service
        crm_svc(Pipedrive Service):::service
        tracking_svc(Tracking Service):::service
        email_svc(Email Service):::service
    end

    %% Relaciones (Flujo)
    
    %% 1. Captura de Lead
    webflow --> |POST /api/leads| leads_ctrl
    leads_ctrl --> leads_svc
    leads_svc --> |Persiste| database
    leads_svc --> |Sync Persona| crm_svc
    
    %% 3. Checkout (Payments & Orders)
    webflow --> |POST /api/payments/create-intent| payments_ctrl
    payments_ctrl --> payments_svc
    payments_svc --> |Calcula Total| orders_svc
    payments_svc --> |Crea PaymentIntent| stripe

    %% 4. Webhooks & Fulfillment
    stripe --> |POST /api/webhooks| webhooks_ctrl
    webhooks_ctrl --> |Crea Orden PAID| orders_svc
    webhooks_ctrl --> |Confirma Pago| orders_svc
    
    orders_svc --> |Update STATUS=PAID| database
    webhooks_ctrl --> |Crea Deal| crm_svc
    webhooks_ctrl --> |Envía Evento Purchase| tracking_svc
    orders_svc --> |Envía Email Confirmación| email_svc
    
    %% Salidas Integraciones
    crm_svc --> |Sync Persona / Won Deal| pipedrive
    tracking_svc --> |CAPI| meta
    tracking_svc --> |Measurement Protocol| ga4
    email_svc --> |SMTP/API| email_provider(Email Provider):::system_ext
```

## 3. Arquitectura de Módulos NestJS
Organización del código fuente en `src/`.

### A. Core Modules (Globales)
Módulos transversales que proveen utilidades a toda la app.
*   `DbModule`: Configuración de TypeORM y conexión a DB.
*   `ConfigModule`: Validación de variables de entorno (.env).

### B. Feature Modules (Verticales)
Módulos de negocio que agrupan Controladores, Servicios y Entidades.
*   `LeadsModule`:
    *   Imports: `TypeOrmModule.forFeature([Lead])`, `PipedriveModule`, `TrackingModule`.
    *   Controller: `LeadsController`.
    *   Service: `LeadsService`.
*   `OrdersModule`:
    *   Imports: `TypeOrmModule.forFeature([Order])`.
    *   Controller: `OrdersController`.
    *   Service: `OrdersService`.
*   `PaymentsModule`:
    *   Imports: `OrdersModule`.
    *   Controller: `PaymentsController`.
    *   Service: `PaymentsService` (Maneja la lógica de Stripe SDK on-the-fly).
*   `UsersModule`:
    *   Imports: `TypeOrmModule.forFeature([User])`.
    *   Controller: `UsersController`.
    *   Service: `UsersService`.
*   `WebhooksModule`:
    *   Imports: `StripeModule`, `OrdersModule`, `PipedriveModule`, `TrackingModule`, `EmailModule`.
    *   Controller: `WebhooksController`.
    *   Service: `WebhooksService` (Orquestador de eventos).

### C. Integration Modules (Horizontales)
Wrappers alrededor de APIs externas o lógicas transversales.
*   `PipedriveModule` -> Exports `PipedriveService`. Emplea un `PipedriveSyncService` escuchando pasivamente (Patrón Asíncrono `@OnEvent('lead.created')`) para registrar Personas sin bloquear la petición HTTP principal. Durante el Webhook, crea el "Deal" como *Won*.
*   `TrackingModule` -> Exports `TrackingService`. Captura UTMs y Click IDs (`fbclid`, `gclid`), hashea correos/teléfonos (SHA-256) y se comunica (Server-to-Server) con Meta Conversions API (CAPI) y Google Analytics 4 (Measurement Protocol) para reportar Leads y Ventas blindadas.
*   `EmailModule` -> Exports `EmailService`.
## 3. Modelo de Datos (Esquema PostgreSQL)

Aquí se visualiza la relación entre `leads`, `orders` y la tabla de auditoría `webhook_events`.

```mermaid
erDiagram
    LEADS ||--o{ ORDERS : "realiza"
    LEADS {
        uuid id PK
        string email UK
        string first_name
        string last_name
        string phone
        string pipedrive_id
        string utm_source
        string utm_medium
        string utm_campaign
        string fbclid
        string gclid
        timestamp created_at
    }
    ORDERS {
        uuid id PK
        uuid lead_id FK
        enum status "PENDING, PAID, FAILED"
        int total_amount
        string currency
        enum plan_type
        string company_name
        string entity_type
        string registration_state
        string stripe_payment_intent_id UK
        string order_number UK
        jsonb items
        timestamp updated_at
    }
    WEBHOOK_EVENTS {
        uuid id PK
        string source
        string event_type
        string event_id UK
        jsonb payload
        boolean processed
        text processing_error
        timestamp created_at
    }
```

Necesitamos **2 Tablas Principales** para separar "Interesados" de "Clientes Pagos".

### A. Tabla `leads` (Captura Temprana)
Almacena la info del **Paso 1**. Vital para recuperar carritos abandonados.
*   `id` (UUID, PK)
*   `email` (String, Unique)
*   `first_name` (String)
*   `last_name` (String)
*   `phone` (String, Optional)
*   `pipedrive_id` (String, Optional) - ID de la persona en el CRM.
*   `utm_source` (String, Optional) - Ej: 'facebook', 'google'.
*   `utm_medium` (String, Optional) - Ej: 'cpc', 'email'.
*   `utm_campaign` (String, Optional) - Ej: 'summer_sale'.
*   `fbclid` (String, Optional) - Click ID único de Facebook Ads.
*   `gclid` (String, Optional) - Click ID único de Google Ads.
*   `created_at` (Timestamp)

### B. Tabla `orders` (La Transacción)
Almacena la info del **Paso 5**.
*   `id` (UUID, PK)
*   `lead_id` (UUID, FK) -> Relación con la tabla `leads`.
*   `status` (Enum): `PENDING`, `PAID`, `FAILED`.
*   `total_amount` (Integer): Monto en centavos (ej. 29700 para $297.00).
*   `currency` (String): 'usd'.
*   `plan_type` (Enum): 'starter', 'compliance', 'business_box'.
*   `company_name` (String): El nombre de empresa que quieren registrar.
*   `entity_type` (String): 'llc' o 'c-corp'.
*   `registration_state` (String): 'WY', 'DE', etc.

*   `stripe_payment_intent_id` (String, Unique).
*   `order_number` (String, Unique): Identificador legible (ej: 'ORD-1001').
*   `items` (JSONB): Detalles completos de lo comprado (snapshot).
*   `updated_at` (Timestamp).

### C. Tabla `webhook_events` (Audit Log)
Registro crudo de eventos para depuración y reintentos.
*   `id` (UUID, PK)
*   `source` (String): 'stripe', 'pipedrive'.
*   `event_type` (String): 'payment_intent.succeeded', etc.
*   `event_id` (String, Unique): ID original del proveedor (para idempotencia).
*   `payload` (JSONB): El JSON completo recibido.
*   `processed` (Boolean): Default `false`.
*   `processing_error` (Text, Optional): Si falló, por qué.
*   `created_at` (Timestamp).

## 4. Estrategia de Tracking (Payloads)

Para cumplir con la sincronización de analíticas, estos son los registros exactos que enviaremos Server-Side.

### A. Meta Conversions API (CAPI)

**Evento 1**: `Lead` (Paso 1)
**Payload JSON**:
```json
{
  "event_name": "Lead",
  "event_time": 1707483921,
  "action_source": "website",
  "user_data": {
    "em": "hash_sha256(email)",
    "ph": "hash_sha256(phone)",
    "client_ip_address": "..."
  }
}
```

**Evento 2**: `Purchase` (Paso 5)
**Payload JSON**:
```json
{
  "event_name": "Purchase",
  "event_time": 1707483921,
  "action_source": "website",
  "user_data": {
    "em": "hash_sha256(email)",
    "ph": "hash_sha256(phone)",
    "client_ip_address": "192.168.1.1",
    "client_user_agent": "Mozilla/5.0..."
  },
  "custom_data": {
    "currency": "USD",
    "value": 297.00,
    "content_name": "Starter Plan",
    "order_id": "uuid-de-la-orden"
  }
}
```

### B. Google Analytics 4 (Measurement Protocol)

**Evento 1**: `generate_lead` (Paso 1)
**Payload JSON**:
```json
{
  "client_id": "capturado_del_cookie_Frontend",
  "events": [{
    "name": "generate_lead"
  }]
}
```

**Evento 2**: `purchase` (Paso 5)
**Payload JSON**:
```json
{
  "client_id": "capturado_del_cookie_Frontend",
  "events": [{
    "name": "purchase",
    "params": {
      "currency": "USD",
      "value": 297.00,
      "transaction_id": "uuid-de-la-orden",
      "items": [{
        "item_id": "starter_plan",
        "item_name": "Starter Plan",
        "price": 297.00,
        "quantity": 1
      }]
    }
  }]
}
```
