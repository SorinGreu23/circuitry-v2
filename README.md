# Circuitry
*Microservices Web App created using .NET 10.0*

---
- This project was created for learning purposes in order to experiment with a new concept for me: **Multi-architectural microservices**
- Each service is developed using a different architecture, depending on the use case (Vertical Slice Architecture, DDD, N-Layered, etc.)

*(Work is currently in progress)*

## Update - 24/12/2026 ✅
Well, I got back to this project to finish it, haha!
Here are some updates:
- Developed Discount.Grpc microservice ✅
- Implemented synchronous communication between Basket and Discount using gRPC ✅
- Added the Domain and Infrastructure layers for Ordering ✅
- Ordering use cases and endpoints *(work in progress)*

## Update - 24/01/2025 ✅
- Developed Catalog.API microservice ✅
- Developed Basket.API microservice ✅
- Added distributed caching using Redis for Basket.API ✅

## Services List
- **Catalog.API** - using Vertical Slice Architecture + CQRS, leveraging Marten on top of PostgreSQL ✅
- **Basket.API** - using Vertical Slice Architecture + CQRS, leveraging Marten on top of PostgreSQL + Redis as distributed cache ✅
- **Discount.Grpc** - simple gRPC service in a single project, using EF Core and SQLite ✅
- **Ordering** - implementation of DDD + Clean Architecture, leveraging EF Core and SQL Server *(work in progress, as of December 2026)*

How they talk to each other (as of December 2026):

```mermaid
flowchart LR
    Client -->|HTTP| Catalog[Catalog.API]
    Client -->|HTTP| Basket[Basket.API]
    Catalog --> CatalogDb[(PostgreSQL)]
    Basket --> BasketDb[(PostgreSQL)]
    Basket --> Redis[(Redis)]
    Basket -->|gRPC| Discount[Discount.Grpc]
    Discount --> DiscountDb[(SQLite)]
    Ordering[Ordering.API] --> OrderDb[(SQL Server)]
```

- When a basket is stored, Basket.API asks Discount.Grpc for a coupon for each item and deducts it from the price
- Everything shared between services lives in **Circuitry.BuildingBlocks** (CQRS interfaces, validation and logging behaviours, exception handling)
- To be added: reverse proxy + client app

## Technologies Used List (*will be updated accordingly*):
- .NET 10.0
- Carter
- gRPC
- MediatR
- FluentValidation
- Mapster
- Scrutor
- Marten
- Entity Framework Core
- PostgreSQL
- SQL Server
- SQLite
- Redis
- Docker

## How to run it
- You will need [Docker](https://www.docker.com/) and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- All commands run from the `src/` folder

### Using Docker Compose

1. Create the HTTPS dev certificate used by the containers:

   ```bash
   dotnet dev-certs https -ep ~/.aspnet/https/aspnetapp.pfx -p <password>
   ```

2. Create a `src/.env` file with the same password

   ```env
   CERT_PASSWORD=<password>
   ```

3. Start everything:

   ```bash
   docker compose up -d --build
   ```

This starts Catalog, Basket, Discount and all the databases. Ordering.API is not in Docker Compose yet *(in progress)*, so it has to be run using the SDK.

### Using the .NET SDK + CLI

Start only the databases and Redis, then run each service in its own terminal:

```bash
docker compose up -d catalogdb basketdb distributedcache orderdb

dotnet run --project Services/Catalog/Catalog.API --launch-profile https
dotnet run --project Services/Discount/Discount.Grpc --launch-profile https
dotnet run --project Services/Basket/Basket.API --launch-profile https
dotnet run --project Services/Ordering/Ordering.API --launch-profile https
```
