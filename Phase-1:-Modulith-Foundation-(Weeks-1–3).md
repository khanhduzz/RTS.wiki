**Goal:** Solid domain model + basic working system in one application (easier refactoring later).

**Detailed Tasks:**
1. Project setup: Spring Initializr → Java 21, Spring Boot 3.3+, Web, Data JPA, Validation, Test, Docker.
2. Domain modeling (DDD): Aggregates (Order, Portfolio, Trade), Value Objects, Repositories.
3. In-memory Order Book implementation (price-time priority using ConcurrentSkipListMap + Deque).
4. Basic matching engine + REST endpoints for place/cancel orders.
5. PostgreSQL integration (Supabase) + Flyway/Liquibase migrations.
6. User & basic portfolio management.
7. Unit + integration tests (Testcontainers for Postgres).
8. Basic UI: Simple React/Vite frontend or Thymeleaf for quick start.

**Deliverables:**
* Working CRUD + matching in monolith.
* Domain events defined.
* GitHub repo with good README + architecture diagram (C4 or Draw.io).

**Free Tools:** VS Code + Extension Pack for Java, Supabase, Testcontainers.

**Estimated Effort:** 60–80 hours.

**Milestone Demo:** Place orders → see matching & portfolio update.