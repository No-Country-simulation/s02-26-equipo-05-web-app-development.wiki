# Documentación del Proyecto: E-commerce MVP

Bienvenido a la Wiki técnica del proyecto. Aquí encontrarás la arquitectura, análisis de requerimientos y planes de implementación, separados por área.

## 📚 Secciones

### 1. [Arquitectura Frontend](Frontend_Analysis.md)
*   **Enfoque**: Webflow
*   **Contenido**:
    *   Mapa del Sitio (Site Map).
    *   Flujo de Pantallas (Diagrama C3).
    *   Desglose de Componentes Visuales.

### 2. [Arquitectura Backend](Backend_Analysis.md)
*   **Enfoque**: NestJS + PostgreSQL
*   **Contenido**:
    *   Diagramas C4 (Contexto, Contenedores, Componentes).
    *   Esquema de Base de Datos.
    *   Estrategia de API y Servicios (Stripe, Pipedrive, Meta).

---

## 🚀 Resumen del Stack Tecnológico

| Componente | Tecnología | Notas |
| :--- | :--- | :--- |
| **Frontend** | Webflow | Plataforma No Code |
| **Backend** | NestJS | Node.js TS. Patrón Modular. |
| **Base de Datos** | PostgreSQL | Relacional. Gestionada con TypeORM. |
| **Pagos** | Stripe | Checkout Sessions + Webhooks. |
| **CRM** | Pipedrive | Sincronización unidireccional (Venta -> Deal). |
| **Tracking** | Meta CAPI / GA4 | Eventos Server-Side para precisión. |
