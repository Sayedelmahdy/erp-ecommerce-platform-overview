   ## Documentation
  - [Features](Docs/FEATURES.md)
  - [Architecture](Docs/ARCHITECTURE.md)
  # E-Commerce With ERP

  End-to-end backend platform that combines ERP operations with an e-commerce storefront in a single .NET 8 API. It
  covers the full commerce lifecycle: product setup, inventory, purchasing, sales, payments, shipping, and accounting,
  with strict access control for admins and staff.

  ## Ownership
  - Built solo end-to-end: architecture, data modeling, backend implementation, integrations, testing, and
  documentation.

  ## Product Summary
  This system targets retailers and wholesalers who need one source of truth for catalog, inventory, and finance while
  also running an online store. Admins operate the ERP side for stock, bills, entries, and configuration, while
  customers use the e-commerce side for browsing, cart, checkout, and order tracking. Inventory and pricing are shared
  across both sides, so every sale or return updates stock and accounting automatically.

  ## Core Workflows
  - Procurement -> inventory updates -> sales bills -> journal entries.
  - E-commerce catalog -> cart -> checkout -> order -> shipment -> delivery tracking.
  - Returns and adjustments reflected in stock and accounting.
  - Admin operations controlled by roles, permissions, and audit logs.

  ## Business Domains

  ERP and back office:
  - Inventory management with storages, units, variants, and stock movements.
  - Purchasing and sales bills with returns and entry posting.
  - Financial setup: accounts, currencies, cost centers, bill settings.
  - Organization structure: company branches, employees, roles, and permissions.
  - Admin tooling: settings, logs, statistics, and system options.

  E-commerce:
  - Product catalog with brands, categories, offers, discounts, reviews, and comments.
  - Cart, buy-now flow, checkout, and order lifecycle.
  - Customer profiles, favorites, tiers, addresses, and order history.
  - CMS content for site sections and pages.
  - Support tickets and customer communication.

  Shared services:
  - Multi-provider shipping with rate calculation, shipment creation, and tracking events.
  - Payment integrations for regional and global providers.
  - Email notifications, invoice PDF generation, and shipping label PDFs.
  - Media uploads and image handling for catalog assets.

  ## Key Features
  - Unified ERP + e-commerce workflow from catalog to shipment and accounting.
  - Policy-based authorization with role and permission claims.
  - Background jobs for shipping status checks and notifications.
  - PDF generation for invoices and shipping labels.
  - Barcode and QR support for operational workflows.
  - Refactored billing repositories to reduce duplication and prevent double-processing.

  ## Technical Highlights
  - Layered architecture (API, BLL, DAL, Domains, Shared DTOs).
  - Clean separation between ERP and e-commerce authentication flows.
  - Hangfire job scheduling for tracking and automated updates.
  - SignalR-ready structure for realtime updates.
  - Integrations isolated in DAL for testability and maintenance.

  ## Architecture
  - `E_Commerce.Api`: ASP.NET Core Web API and controllers.
  - `BLL`: business logic layer and application services.
  - `DAL`: data access, repositories, and provider integrations.
  - `E_Commerce.Domains`: domain entities and tables.
  - `ERP-SHARED`: shared DTOs, enums, and constants.

  ## Tech Stack
  - .NET 8, ASP.NET Core Web API
  - Entity Framework Core 8, SQL Server
  - Hangfire background jobs
  - AutoMapper, Serilog
  - Swagger/OpenAPI
  - Redis (optional caching)
  - SignalR
  - EPPlus, QuestPDF, ImageSharp, QRCoder, ZXing

  ## Integrations
  - Shipping providers: Manual rates, SMSA, Aramex
  - Payments: MyFatoorah, PayPal, Tabby
  - Email: Resend API
  - Media storage: Cloudinary
  - OAuth: Google authentication

  ## Security and Access Control
  - JWT authentication with separate ERP and e-commerce login flows.
  - Permission-based policies for sensitive ERP operations.
  - Role and permission claims cached for fast authorization checks.

  ## Testing and Validation
  - Postman collection: `POSTMAN_COLLECTION.json`
  - Environment: `POSTMAN_ENVIRONMENT.json`
  - Test report: `API_TEST_RESULTS.md` (32 endpoints, 100% pass in dev)

  ## Local Run (High Level)
  1. Install .NET 8 SDK and SQL Server.
  2. Set connection strings and provider keys in `E_Commerce.Api/appsettings.json`.
  3. Run the API:
     ```powershell
     dotnet run --project E_Commerce.Api/E_Commerce.Api.csproj

## Notes

  This repository focuses on backend services and integrations. Frontend clients can consume the API via the documented
  endpoints.