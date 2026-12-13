# LightCandle - E-Commerce Backend Architecture & Case Study

[![Live Website](https://img.shields.io/badge/Live_Production-lightcandle.pl-success?style=for-the-badge)](https://lightcandle.pl/)
![.NET 10](https://img.shields.io/badge/.NET-10.0_Web_API-512BD4?style=for-the-badge&logo=dotnet)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-316192?style=for-the-badge&logo=postgresql)
![Hangfire](https://img.shields.io/badge/Background_Jobs-Hangfire-FF6F00?style=for-the-badge)
![Docker](https://img.shields.io/badge/Deployment-Docker_Compose_&_Nginx-2496ED?style=for-the-badge&logo=docker)

> **Disclaimer:** This repository serves as a technical case study and architectural overview of a commercial B2C e-commerce platform ([lightcandle.pl](https://lightcandle.pl/)). To respect commercial confidentiality and intellectual property agreements, the proprietary source code remains private.

---

## 1. Project Overview
**Role:** Backend Developer  
**Timeline:** February 2026 – May 2026  

LightCandle is a live B2C e-commerce platform. I designed, engineered, and containerized the backend system from the ground up-translating business requirements into a relational database schema, implementing custom payment and logistics integrations, automating background processing, and preparing the production Docker setup.

---

## 2. Tech Stack & Key Libraries

* **Core Platform:** .NET 10.0, C#
* **ORM & Database:** 
  * PostgreSQL (custom Docker image with `hunspell-pl` dictionary for Polish full-text search)
  * Entity Framework Core 10 (`Npgsql`, `EFCore.NamingConventions` for automatic `snake_case` mapping, 100+ Code-First migrations)
* **Background Processing:** Hangfire with persistent PostgreSQL storage (delayed jobs & recurring CRON workers)
* **Security & Validation:** JWT Bearer Authentication (via `HttpOnly` cookies), `BCrypt.Net`, `FluentValidation`, IP-based `FixedWindowLimiter` (Rate Limiting)
* **Integrations & Documents:**
  * **PayU REST API** (custom OAuth2 + IPN webhook client)
  * **Apaczka API v2** (custom HMAC-SHA256 signed client)
  * **QuestPDF** (dynamic PDF invoice generation)
  * **MailKit** (transactional SMTP email notifications)

---

## 3. System & Deployment Architecture

The system runs in a containerized environment orchestrated via **Docker Compose** behind an **Nginx** reverse proxy handling SSL termination and traffic routing between the Nuxt frontend and the .NET 10 REST API.

```mermaid
flowchart TB
    Client([Customer Browser]) -->|HTTPS :443| Nginx[Nginx Reverse Proxy + SSL]
    
    subgraph Docker Network
        Nginx -->|/| Frontend[Nuxt Frontend Container]
        Nginx -->|/api| API[ASP.NET Core 10 Web API]
        API <-->|EF Core & Hangfire Storage| DB[(PostgreSQL + hunspell-pl)]
        API <-->|Volumes| Storage[(Local Storage: Uploads & PDF Invoices)]
    end

    API <-->|OAuth2 & IPN Webhooks| PayU[PayU Payment Gateway]
    API <-->|HMAC-SHA256 API| Apaczka[Apaczka Logistics API]
    API -->|SMTP / MailKit| Mail[Email Server]
```

### Internal Backend Structure (Layered Modular Monolith)
* **`Controllers/`** - REST API endpoints separated into storefront (`api/products`, `api/cart`, `api/orders`, `api/payments`) and role-protected admin modules (`api/admin/*`, `/hangfire`).
* **`Services/`** - Domain business logic (`OrderService`, `PayUService`, `ApaczkaIntegrationService`, `InvoiceService`, `DomainPromotionEngine`).
* **`Repositories/`** - Data access abstraction implementing the **Repository** and **Unit of Work** patterns.
* **`Workers/`** - Hangfire background jobs for payment timeouts, courier status synchronization, and EU Omnibus price compliance.
* **`Middlewares/`** - Centralized `ExceptionHandlingMiddleware` mapping domain exceptions (`NotFoundException`, `ConflictException`, `DbUpdateConcurrencyException`) to standardized HTTP JSON responses.

---

## 4. Key Engineering Challenges & Solutions

### 1. Idempotent PayU Webhooks & Payment Retry Mechanism
* **Challenge:** Payment gateways reject duplicate `extOrderId` values when a customer retries a failed payment, while asynchronous IPN (Instant Payment Notification) webhooks can arrive multiple times or out of order.
* **Solution:** 
  * Implemented an `extOrderId` suffix strategy (`{orderId}_{6-char-random-suffix}`), allowing customers to safely re-initiate payments for the same order without gateway collisions.
  * Built an IPN webhook endpoint verifying `OpenPayu-Signature` headers (MD5/SHA256) and enforcing strict state-machine checks so duplicate notifications never trigger duplicate invoice generation or stock deductions.

### 2. Automated Stock Reservation & Payment Timeouts (Hangfire)
* **Challenge:** Unpaid orders locking inventory indefinitely and blocking promo codes.
* **Solution:** Upon order creation, `OrderService` schedules a delayed **Hangfire** job (`CancelUnpaidOrderAsync`) set for 20 minutes. If payment is not confirmed within that window, the worker automatically cancels the order, restores product stock levels, and reverts promo code usage.

### 3. Logistics Integration & Status Sync (Apaczka API)
* **Challenge:** Integrating directly with Apaczka API (which requires custom `HMAC-SHA256` request signing) without documented webhook support for shipment tracking updates at the time of implementation.
* **Solution:** Built a scheduled **polling mechanism** using a recurring Hangfire job running every 3 hours. The worker fetches active shipments and queries courier statuses concurrently via `Parallel.ForEachAsync` capped at `MaxDegreeOfParallelism = 5`, mapping carrier states and triggering automated customer email notifications.

### 4. EU Omnibus Directive Compliance & Promotion Engine
* **Challenge:** Legal requirement to display the lowest product price from the last 30 days alongside promotions, plus supporting complex discount rules.
* **Solution:** Designed a `ProductPriceHistory` audit table paired with a daily Hangfire CRON job (`03:00 AM`) recalculating 30-day minimum prices, alongside a rule-based `DomainPromotionEngine` validating coupon requirements and usage limits.

### 5. Database Resilience & Query Optimization
* **Challenge:** Preventing transient database connection drops and avoiding Cartesian explosion on complex order queries (`Order` → `OrderItems` → `OrderAddress` → `OrderPackages` → `Invoice`).
* **Solution:** Configured EF Core with `EnableRetryOnFailure` (up to 5 retries) and `QuerySplittingBehavior.SplitQuery` to keep SQL execution fast and predictable under load.

---

## 5. Order, Payment & Fulfillment Sequence

```mermaid
sequenceDiagram
    actor Customer
    participant API as .NET 10 Web API
    participant Hangfire as Hangfire Worker
    participant DB as PostgreSQL
    participant PayU as PayU Gateway
    participant Apaczka as Apaczka API

    Customer->>API: POST /api/orders (Checkout)
    API->>DB: Reserve Stock & Save Order (Pending)
    API->>Hangfire: Schedule CancelUnpaidOrder (20 min)
    API->>PayU: Request OAuth Token & Create Payment
    PayU-->>API: 302 Redirect URL
    API-->>Customer: Redirect to PayU

    Customer->>PayU: Complete Payment
    PayU->>API: POST /api/payments/notify (IPN Webhook)
    API->>API: Verify OpenPayu-Signature
    API->>DB: Mark Order Paid (Idempotent)
    API->>API: Generate PDF Invoice (QuestPDF)
    API->>Customer: Send Confirmation + PDF Invoice (MailKit)

    Note over API,Apaczka: Admin Fulfillment & Background Sync
    API->>Apaczka: Create Shipment (HMAC-SHA256)
    Hangfire->>Apaczka: Recurring Sync (Parallel.ForEachAsync)
    Apaczka-->>Hangfire: Tracking Status Updates
    Hangfire->>DB: Update ShipmentStatus & Notify Customer
```

---

## 6. Lessons Learned & Future Improvements

Building a production e-commerce system from scratch highlighted several architectural trade-offs and areas I would approach differently in future iterations:

* **Automated Testing (Unit & Integration Tests):** Due to tight commercial deadlines, business logic (such as the promotion engine and payment state transitions) was verified mainly through manual testing and PayU Sandbox scenarios. Adding **xUnit** unit tests for `DomainPromotionEngine` and **Testcontainers** integration tests for order checkout flows would significantly increase confidence during refactoring.
* **Replacing Exception-Driven Control Flow with the Result Pattern:** Currently, predictable business rule violations (e.g., invalid promo codes, insufficient stock, or missing entities) throw custom exceptions (`BadRequestException`, `NotFoundException`) caught globally by `ExceptionHandlingMiddleware`. While fast to implement for an MVP, using exceptions for expected domain outcomes introduces stack-trace performance overhead and hides failure paths from method signatures. In future iterations, I would adopt the **Result Pattern** (e.g., `ErrorOr` or a custom `Result<T>` wrapper) for explicit error handling in the service layer, reserving exceptions strictly for unexpected system failures (HTTP 500).
* **Database Migrations Management:** Rapid development resulted in over 100 incremental EF Core migrations, executed automatically on app startup via `MigrateAsync()`. While convenient for single-container deployment, moving migrations to a dedicated CI/CD step and squashing historical migrations would make future multi-instance deployments safer.
* **Eliminating Redundant Repository & Unit of Work Wrappers:** Wrapping Entity Framework Core inside custom `Repository` and `UnitOfWork` abstractions introduced unnecessary boilerplate. Since `DbSet<T>` already implements the Repository pattern and `DbContext` natively acts as a Unit of Work (via Change Tracker and `SaveChangesAsync()`), injecting `AppDbContext` directly into domain services would simplify data access and make LINQ projections cleaner.
* **Transitioning from Technical Layers to Feature-Based Organization:** Organizing files strictly by technical role (`Controllers/`, `Services/`, `DTOs/`, `Validators/`) became harder to navigate as the codebase grew. Grouping files by business domain or feature first (e.g., `Features/Orders/`, `Features/Payments/`, `Features/Promotions/`)-and applying layering internally within each module—would keep related code co-located and make the project much easier to maintain.
