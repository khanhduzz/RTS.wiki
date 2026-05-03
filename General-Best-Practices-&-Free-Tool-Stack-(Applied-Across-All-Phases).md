* **Java:** Java 21 (LTS) with Virtual Threads, Records, Pattern Matching.
* **Framework:** Spring Boot 3.3+ (WebFlux for reactive where needed).
* **Build:** Maven (stable) or Gradle.
* **Events:** Redpanda (Kafka-compatible, easier local setup) or Apache Kafka.
* **DB:** PostgreSQL (Supabase free tier) + TimescaleDB for time-series; MongoDB Atlas free for read models.
* **Cache:** Redis (local Docker or free cloud).
* **Testing:** JUnit 5 + Testcontainers (spin up real Kafka/Postgres/Redis) + Mockito.
* **CI/CD:** GitHub Actions (free).
* **Local Infra:** Docker Desktop + Docker Compose.
* **K8s:** Minikube or Kind (free local).
* **Code Quality:** SonarQube Community (local), Checkstyle, Lombok (judiciously), MapStruct.
* **Version Control:** Git + GitHub (feature branches, PRs, Conventional Commits).
* **Documentation:** README + ADR (Architecture Decision Records) + Swagger/OpenAPI.
* **Monitoring:** Prometheus + Grafana (Docker).
* **AI Coding Help:** Free tools like Continue.dev (VS Code) + Ollama for local assistance.

**Pitfall Avoidance:** Start small (modulith), use Testcontainers early, profile performance with VisualVM/JMH, implement idempotency & DLQ from day 1.