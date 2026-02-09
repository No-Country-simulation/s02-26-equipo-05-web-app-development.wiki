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

## 2. Arquitectura C4 (Full Architecture)

### Nivel 1: Diagrama de Contexto (C1)
Muestra la interacción de alto nivel con sistemas externos.
a
```mermaid
flowchart TD
    %% Estilos
    classDef person fill:#08427b,color:#fff,stroke:#0d5aa7,stroke-width:2px;
    classDef system fill:#1168bd,color:#fff,stroke:#0d5aa7,stroke-width:2px;
    classDef system_ext fill:#999,color:#fff,stroke:#666,stroke-width:2px;

    %% Nodos
    customer(Cliente):::person
    ecommerce_system(MVP E-commerce):::system

    stripe(Stripe):::system_ext
    pipedrive(Pipedrive CRM):::system_ext
    meta(Meta API - CAPI):::system_ext
    google(Google Analytics 4):::system_ext
    email_provider(Proveedor Email):::system_ext

    %% Relaciones
    customer --> |Navega, compra| ecommerce_system

    ecommerce_system --> |Crea sesiones de pago| stripe
    ecommerce_system --> |Sincroniza Leads/Ventas| pipedrive
    ecommerce_system --> |Envía eventos de conversión| meta
    ecommerce_system --> |Envía eventos de conversión| google
    ecommerce_system --> |Envía emails transaccionales| email_provider
    customer --> |Ingresa datos de tarjeta| stripe
```

### Nivel 2: Diagrama de Contenedores (C2)
Muestra la separación lógica entre Frontend, Backend y Base de Datos.

```mermaid
flowchart TD
    %% Estilos
    classDef person fill:#08427b,color:#fff,stroke:#0d5aa7,stroke-width:2px;
    classDef container fill:#438dd5,color:#fff,stroke:#333,stroke-width:2px;
    classDef database fill:#2f95c7,color:#fff,stroke:#333,stroke-width:2px;
    classDef system_ext fill:#999,color:#fff,stroke:#666,stroke-width:2px;

    %% Nodos
    customer(Cliente):::person

    subgraph "Plataforma E-commerce"
        webflow(Frontend Webflow):::container
        api_app(API NestJS):::container
        database[(Base de Datos PostgreSQL)]:::database
    end

    stripe(Stripe API):::system_ext
    pipedrive(Pipedrive API):::system_ext
    meta(Meta CAPI):::system_ext
    google(GA4 MP):::system_ext

    %% Relaciones
    customer --> |Visita sitio| webflow
    webflow --> |Envía datos (JSON)| api_app
    
    api_app --> |Persistencia de datos| database
    
    api_app --> |Inicia Checkout| stripe
    stripe --> |Webhook de Pago| api_app
    
    api_app --> |Sincroniza Datos| pipedrive
    api_app --> |Tracking Server-Side| meta
    api_app --> |Tracking Server-Side| google
```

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

    %% NestJS Internals
    subgraph "NestJS API"
        direction TB
        
        %% Controllers (Entry Points)
        leads_ctrl(Leads Controller):::component
        checkout_ctrl(Checkout Controller):::component
        webhooks_ctrl(Webhooks Controller):::component

        %% Domain Services
        leads_svc(Leads Service):::service
        orders_svc(Orders Service):::service
        
        %% Integration Services
        stripe_svc(Stripe Service):::service
        crm_svc(Pipedrive Service):::service
        tracking_svc(Tracking Service):::service
    end

    %% Relaciones (Flujo)
    
    %% 1. Captura de Lead
    webflow --> |POST /api/leads| leads_ctrl
    leads_ctrl --> leads_svc
    leads_svc --> |Persiste| database
    leads_svc --> |Sync Persona| crm_svc
    
    %% 3. Checkout (Orders)
    webflow --> |POST /checkout/intent| checkout_ctrl
    checkout_ctrl --> orders_svc
    orders_svc --> |Calcula Total| stripe_svc
    stripe_svc --> |Crea PaymentIntent| stripe
    orders_svc --> |Crea Orden PENDING| database

    %% 4. Webhooks & Fulfillment
    stripe --> |POST /webhooks/stripe| webhooks_ctrl
    webhooks_ctrl --> |Valida Evento| stripe_svc
    webhooks_ctrl --> |Confirma Pago| orders_svc
    
    orders_svc --> |Update STATUS=PAID| database
    orders_svc --> |Crea Deal| crm_svc
    orders_svc --> |Envía Evento Purchase| tracking_svc
    
    %% Salidas Integraciones
    crm_svc --> pipedrive
    tracking_svc --> meta
```

## 3. Modelo de Datos (Esquema PostgreSQL)

Necesitamos **2 Tablas Principales** para separar "Interesados" de "Clientes Pagos".

### A. Tabla `leads` (Captura Temprana)
Almacena la info del **Paso 1**. Vital para recuperar carritos abandonados.
*   `id` (UUID, PK)
*   `email` (String, Unique)
*   `first_name` (String)
*   `last_name` (String)
*   `phone` (String, Optional)
*   `pipedrive_id` (String, Optional) - ID de la persona en el CRM.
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
*   `updated_at` (Timestamp).

## 4. Estrategia de Tracking (Payloads)

Para cumplir con la sincronización de analíticas, estos son los registros exactos que enviaremos Server-Side.

### A. Meta Conversions API (CAPI)
**Evento**: `Purchase`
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
**Evento**: `purchase`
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

## 5. Estrategia de Migraciones
Usaremos **TypeORM Migrations** (Code-First):
1.  Definimos las entidades `Lead` y `Order` en TypeScript.
2.  Corremos `npm run typeorm:generate` para crear el SQL.
3.  Corremos `npm run typeorm:run` para aplicar a Supabase.
