## Quickstart

This guide shows how to run and interact with services locally.

Prerequisites:
- Java 17+, Maven/Gradle for Java services
- Python 3.9+, pip for Python services
- Node.js 18+ for Node services
- .NET 6+ for C# services

### Services

- Catalog (Spring Boot):
  - Build/run: `./gradlew bootRun` in `apps/acme-catalog`
  - Base URL: `http://localhost:8080`
  - API: `docs/services/catalog.md`

- Assist (Spring Boot):
  - Build/run: `./mvnw spring-boot:run` or Gradle in `apps/acme-assist`
  - Base URL: `http://localhost:8080`
  - API: `docs/services/assist.md`

- Payment (Spring Boot):
  - Build/run: `./gradlew bootRun` in `apps/acme-payment`
  - Base URL: `http://localhost:8080`
  - API: `docs/services/payment.md`

- Cart (Flask):
  - Install: `pip install -r apps/acme-cart/requirements.txt`
  - Run: `python apps/acme-cart/cart.py`
  - Base URL: `http://localhost:5000`
  - API: `docs/services/cart.md`

- Identity (Spring Boot):
  - Build/run: `./gradlew bootRun` in `apps/acme-identity`
  - Base URL: `http://localhost:8080`
  - API: `docs/services/identity.md`

- Order (.NET 6):
  - Run: `dotnet run` in `apps/acme-order`
  - Base URL: `http://localhost:5000` (or as configured)
  - API: `docs/services/order.md`

### Common

- Health checks may vary; see each service reference.
- For secured endpoints (Cart, Order), provide Authorization headers as documented.

