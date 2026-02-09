# Análisis y Arquitectura Frontend

Esta sección detalla la estructura visual y de navegación del sitio Webflow.

## 1. Mapa del Sitio (Site Map)
Estructura jerárquica de las páginas públicas y el flujo de conversión.

*   **Páginas Públicas**:
    *   `Inicio (/)`: Landing Page principal.
    *   `Servicios (/services)`: Detalle de LLC, C-Corp, Bookkeeping.
    *   `Precios (/pricing)`: Tabla comparativa de planes.
    *   `Nosotros (/about)`: Misión y equipo.
    *   `Contacto (/contact)`: Formulario simple.
*   **Funnel de Conversión (Onboarding)**:
    *   `/onboarding`: Single Page Application (SPA) lógica o Multi-step form.
        *   Paso 1: Contacto.
        *   Paso 2: Entidad.
        *   Paso 3: Nombre.
        *   Paso 4: Plan.
        *   Paso 5: Checkout.
*   **Post-Venta**:
    *   `/success`: Confirmación de pago.

## 2. Diagrama de Flujo de Pantallas (UX Flow)
Visualización del recorrido del usuario inspirado en **doola**.

```mermaid
flowchart TD
    %% Estilos
    classDef public fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef funnel fill:#e0f2f1,stroke:#00695c,stroke-width:2px;
    classDef action fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;

    %% Nodos
    subgraph "Sitio Público"
        Home(Inicio):::public
        Pricing(Precios):::public
        Services(Servicios):::public
    end

    subgraph "Funnel Onboarding"
        Start(Paso 1: Contacto):::funnel
        Entity(Paso 2: Entidad/Estado):::funnel
        NameCheck(Paso 3: Verif. Nombre):::funnel
        PlanSelection(Paso 4: Plan):::funnel
        Checkout(Paso 5: Pago):::funnel
    end

    subgraph "Finalización"
        Success(Éxito):::action
    end

    %% Flujos
    Home -->|CTA Principal| Start
    Pricing -->|Elegir Plan| Start
    Services -->|Incorporar| Start

    Start --> Entity
    Entity --> NameCheck
    NameCheck --> PlanSelection
    
    PlanSelection -->|Plan elegido| Checkout
    Checkout -->|Pago OK (Stripe)| Success
```

## 3. Componentes Visuales Clave

### A. Landing Page
*   **Hero Section**: Titular fuerte ("Lanza tu empresa en EE.UU."), subtexto de confianza y botón CTA primario.
*   **Social Proof**: Logos de empresas ("Trust Badges") inmediatamente debajo del Hero.
*   **Value Props**: Iconografía limpia explicando los 3 pilares (Formación, Banca, Cumplimiento).

### B. Página de Precios
*   **Toggle Anual/Mensual**: Switch interactivo que cambia los precios mostrados.
*   **Tarjetas de Planes**:
    *   **Starter**: Básico.
    *   **Total Compliance**: Resaltado (etiqueta "Recomendado" o "Popular").
    *   **Business-in-a-Box**: Premium.
*   **Tabla de Características**: Checklist detallado para comparar (Mobile-friendly: acordeones).

### C. Funnel de Onboarding (Componentes de Formulario)
*   **Barra de Progreso**: Indicador visual (paso 1 de 5) en la parte superior.
*   **Inputs Validados**: Campos con feedback inmediato (borde rojo si error, verde si ok).
*   **Dropdowns Inteligentes**: Estados (Wyoming/Delaware primeros).
*   **Botones de Navegación**: "Atrás" (secundario) y "Siguiente" (primario).
*   **Resumen de Lateral (Desktop)**: Muestra qué se está comprando y el total acumulado.

### D. Checkout
*   **Stripe Payment Element**: IFrame o componente seguro de Stripe embebido para ingresar tarjeta.
*   **Resumen Final**: Desglose de costos antes de pagar.
*   **Garantía**: Textos de seguridad ("SSL Encrypted", "No hidden fees").
