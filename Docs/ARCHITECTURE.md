 # Architecture

  ## Overview
  Single API built on a layered architecture to keep business logic, data access, and integrations cleanly separated.

  ```mermaid
  graph TD
    Client[Web/Mobile Clients] --> API[ASP.NET Core API]
    API --> BLL[Business Logic Layer]
    BLL --> DAL[Data Access Layer]
    DAL --> DB[(SQL Server)]
    DAL --> Providers[Shipping / Payments / Email / Media]
    API --> Jobs[Hangfire Jobs]
    Jobs --> DAL

  ## Layers

  - E_Commerce.Api: Web API controllers, middleware, authentication, routing.
  - BLL: business rules, validation, and application services.
  - DAL: repositories, integrations, provider adapters.
  - E_Commerce.Domains: domain entities and database tables.
  - ERP-SHARED: shared DTOs, enums, and constants.

  ## Security Model

  - JWT authentication.
  - Separate ERP and e-commerce login flows.
  - Policy-based authorization with role and permission claims.

  ## Background Processing

  - Hangfire jobs for shipping status checks and notification tasks.

  ## Integration Points

  - Shipping providers: Manual, SMSA, Aramex.
  - Payments: MyFatoorah, PayPal, Tabby.
  - Email: Resend API.
  - Media storage: Cloudinary.
  - OAuth: Google authentication.
