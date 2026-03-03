# Documentación del Proyecto: E-commerce MVP

Bienvenido a la Wiki técnica del proyecto. Aquí encontrarás la arquitectura, análisis de requerimientos y planes de implementación, separados por área.

## Diagramas C4 - Arquitectura del proyecto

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
        webflow(Frontend Angular):::container
        api_app(API NestJS):::container
        database[(Base de Datos PostgreSQL)]:::database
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

## 📚 Secciones

### 1. [Arquitectura Frontend](Frontend)
*   **Enfoque**: Angular 
*   **Contenido**:
    *   Mapa del Sitio (Site Map).
    *   Flujo de Pantallas (Diagrama C3).
    *   Desglose de Componentes Visuales.

### 2. [Arquitectura Backend](Backend)
*   **Enfoque**: NestJS + PostgreSQL
*   **Contenido**:
    *   Diagramas C4 (Contexto, Contenedores, Componentes).
    *   Esquema de Base de Datos.
    *   Estrategia de API y Servicios (Stripe, Pipedrive, Meta y Google ads).

---

## Resumen del Stack Tecnológico

| Componente | Tecnología | Notas |
| :--- | :--- | :--- |
| **Frontend** | Angular | Última version |
| **Backend** | NestJS | Node.js TS. Patrón Modular. |
| **Base de Datos** | PostgreSQL | Relacional. Gestionada con TypeORM. |
| **Pagos** | Stripe | Checkout Sessions + Webhooks. |
| **CRM** | Pipedrive | Sincronización unidireccional (Venta -> Deal). |
| **Tracking** | Meta CAPI / GA4 | Eventos Server-Side para precisión. |
