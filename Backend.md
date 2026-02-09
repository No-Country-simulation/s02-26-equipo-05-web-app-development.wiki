# Análisis y Arquitectura Backend

Esta sección detalla la estructura técnica del servidor, base de datos e integraciones.

## 1. Arquitectura C4 (Niveles 1, 2 y 3)

### Nivel 1: Contexto del Sistema
Muestra cómo el sistema interactúa con usuarios y servicios externos.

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

### Nivel 2: Contenedores
Separación lógica de la aplicación.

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
        database["(Base de Datos PostgreSQL)"]:::database
    end

    stripe(Stripe API):::system_ext
    pipedrive(Pipedrive API):::system_ext
    meta(Meta CAPI):::system_ext
    google(GA4 MP):::system_ext

    %% Relaciones
    customer --> |Visita sitio| webflow
    webflow --> |"Envía datos (JSON)"| api_app
    
    api_app --> |Persistencia de datos| database
    
    api_app --> |Inicia Checkout| stripe
    stripe --> |Webhook de Pago| api_app
    
    api_app --> |Sincroniza Datos| pipedrive
    api_app --> |Tracking Server-Side| meta
    api_app --> |Tracking Server-Side| google
```

### Nivel 3: Componentes (NestJS)
Módulos internos del API.

```mermaid
flowchart TD
    %% Estilos
    classDef component fill:#85bbf0,color:#000,stroke:#333,stroke-width:1px;
    classDef system_ext fill:#999,color:#fff,stroke:#666,stroke-width:2px;

    %% Nodos Externos
    webflow(Frontend):::component
    database["PostgreSQL"]:::component
    stripe(Stripe API):::system_ext
    pipedrive(Pipedrive API):::system_ext

    %% NestJS Internals
    subgraph "NestJS API"
        orders_ctrl(Orders Controller)
        orders_svc(Orders Service)
        
        payments_ctrl(Payments Controller)
        stripe_svc(Stripe Service)
        
        webhooks_ctrl(Webhooks Controller)
        webhooks_svc(Webhooks Service)

        crm_svc(CRM Service)
        analytics_svc(Analytics Service)
    end

    %% Relaciones NestJS
    webflow --> |POST /checkout| payments_ctrl
    payments_ctrl --> stripe_svc
    stripe_svc --> |Crea Sesión| stripe
    
    stripe --> |POST /webhook| webhooks_ctrl
    webhooks_ctrl --> webhooks_svc
    webhooks_svc --> |Actualiza Orden| orders_svc
    webhooks_svc --> |Dispara Sync| crm_svc
    webhooks_svc --> |Dispara Tracking| analytics_svc

    orders_svc --> |Guarda| database
    crm_svc --> |API| pipedrive
```

## 2. Modelo de Datos (PostgreSQL)
Esquema simplificado para el MVP.

### Entidad: Order
*   `id` (UUID): Identificador único.
*   `status` (Enum): `PENDING`, `PAID`, `FAILED`, `REFUNDED`.
*   `amount` (Integer): Monto en centavos (ej. 29700).
*   `currency` (String): 'usd'.
*   `customer_email` (String): Email del cliente.
*   `plan_type` (String): 'starter', 'compliance', 'business-box'.
*   `payment_intent_id` (String): ID de Stripe.
*   `created_at` (Timestamp).

## 3. Estrategia de Implementación
*   **Framework**: NestJS (Node.js + TypeScript).
*   **ORM**: TypeORM.
*   **Validación**: DTOs con `class-validator` y `class-transformer`.
*   **Seguridad**:
    *   CORS restringido al dominio de Webflow.
    *   Validación de firma criptográfica en Webhooks de Stripe.
    *   Variables de entorno (`.env`) validadas con `Joi`.

## 4. Notas sobre Integraciones
*   **Stripe**: Se usará Stripe Checkout (Hosted Page) para máxima seguridad y simplicidad.
*   **Pipedrive**: La sincronización es unidireccional. Si un cliente paga, se crea/actualiza en Pipedrive.
*   **Admin**: No existe panel de administración propio. La gestión se hace en los dashboards de Stripe y Pipedrive.
