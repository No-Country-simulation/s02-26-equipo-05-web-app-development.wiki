# Análisis y Arquitectura Frontend

Esta sección detalla la estructura visual y de navegación del sitio Webflow.

## 1. Mapa del Sitio (Site Map)
Estructura jerárquica de las páginas públicas y el flujo de conversión.

*   **Páginas Públicas**:
    *   `Inicio (/home)`: Landing Page principal.
    *   `Servicios (/services)`: Detalle de LLC, C-Corp, Bookkeeping.
    *   `Precios (/pricing)`: Tabla comparativa de planes.
    *   `Nosotros (/about-us)`: Misión, visión y equipo fundador.
*   **Funnel de Conversión (Onboarding)**:
    *   `/onboarding`: Secuencia lógica conectada al `OnboardingStore`.
        *   **Step 1**: Contacto (Captura de Lead).
        *   **Step 2**: Identidad de Empresa & Estado.
        *   **Step 3**: Selección de Paquete.
        *   **Step 4**: Checkout (Resumen).
        *   **Step 5**: Pago (Stripe).
*   **Post-Venta**:
    *   `/onboarding-success`: Pantalla de felicitaciones y próximos pasos.

## 2. Diagrama de Flujo de Pantallas (UX Flow)
Visualización del recorrido del usuario.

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
        About(Nosotros):::public
    end

    subgraph "Funnel Onboarding"
        Step1(1: Lead):::funnel
        Step2(2: Empresa/Estado):::funnel
        Step3(3: Paquete):::funnel
        Step4(4: Checkout):::funnel
        Step5(5: Pago Stripe):::funnel
    end

    subgraph "Finalización"
        Success(Éxito):::action
    end

    %% Flujos
    Home -->|CTA Principal| Step1
    Pricing -->|Elegir Plan| Step1
    Services -->|Incorporar| Step1
    About --> Step1

    Step1 --> Step2
    Step2 --> Step3
    Step3 --> Step4
    Step4 --> Step5
    
    Step5 -->|Pago OK| Success
```

## 3. Componentes Modulares de Interfaz (Angular Standalone)

El frontend está altamente componentizado usando la sintaxis moderna Standalone de Angular, eliminando la necesidad de `NgModules` compartidos.

### A. Páginas Públicas (`/pages`)
Construidas mediante ensamblaje de componentes reutilizables:
*   **Home (`home.ts`)**: Invoca a `Hero`, `FeaturesGrid` y `SocialProof`.
*   **About-Us (`about-us.ts`)**: Se compone de 5 secciones (`HeroSection`, `MissionSection`, `ValuesSection`, `TeamSection` y `TrustSection`).

### B. Secuencia de Onboarding (`/onboarding`)
Orquestado por `onboarding.ts` y sincronizado mediante signals en el `OnboardingStore`.
*   **`step-indicator.ts`**: Barra de progreso visual que lee el State actual.
*   **`step-1-lead.ts`**: Formulario visual; inyecta UTMs al backend ocultamente.
*   **`step-2-entity-and-company.ts`**: Captura los detalles legales del negocio.
*   **`step-3-package.ts`**: Tarjetas de selección con el resumen del plan interactivo.
*   **`step-4-checkout.ts`**: Pantalla de revisión que suma los Fees Estatales al Plan.
*   **`step-5-payment.ts`**: Monta el `Stripe Elements` (Tarjeta) y cierra la venta con Meta/GA4 Event al confirmar.

## 3. Arquitectura y Routing (Angular 21 SSR)

El frontend está construido sobre **Angular 21** con **Server-Side Rendering (SSR)** activo. Para maximizar el rendimiento y evitar advertencias de NodeJS, el servidor utiliza `withFetch()` en `provideHttpClient()`, reemplazando el antiguo XHR.

### Módulo de Enrutamiento (`app.routes.ts`)
Se utiliza un patrón avanzado de **Layout Routing** para separar la experiencia pública de la transaccional:

1. **Grupo Marketing (`MarketingLayout`)**:
   - Envuelve las rutas `/home`, `/pricing`, `/services`, `/about-us`.
   - Inyecta automáticamente la barra de navegación (Navbar) y el pie de página (Footer) comunes.
2. **Grupo Aislado (Onboarding)**:
   - Las rutas `/onboarding` y `/onboarding-success` están **fuera** del `MarketingLayout`.
   - Implementan un diseño libre de distracciones (Frictionless Checkout), ocultando menús y enlaces externos para maximizar las tasas de conversión.

## 4. Estrategia de Tracking Global (AnalyticsService)

Para garantizar que ninguna campaña publicitaria pierda su atribución, el frontend implementa una captura silenciosa a nivel Raíz (`app.ts`):

1. **Atrapado Automático**: Al cargar `app.ts`, el `AnalyticsService.captureUrlParams()` escanea la URL buscando UTMs (`utm_source`, `utm_campaign`, etc.) y Click IDs (`fbclid` de Meta, `gclid` de Google Analytics).
2. **Almacenamiento Persistente**: Guarda estos valores en el `LocalStorage` del navegador. Si el usuario navega entre la página principal y la de precios antes de registrarse, los parámetros sobreviven.
3. **Inyección en Payload**: Durante el Paso 1 (`step-1-lead.ts`), los parámetros ocultos se extraen del LocalStorage y se envían junto al formulario de contacto mediante un `POST /api/leads`.
4. **DataLayer Events**: El frontend emite eventos locales al GTM (Google Tag Manager) usando `trackEvent('page_view')` y `trackEvent('purchase')` justo antes de las redirecciones.
