**Goal:** Decouple components using events (foundation for scalability).

**Detailed Tasks:**

1. Install Redpanda/Kafka via Docker Compose.
2. Define Avro/JSON schemas for key events (OrderPlaced, TradeExecuted, PortfolioUpdated).
3. Implement producers/consumers with Spring Kafka (or Spring Cloud Stream).
4. Convert internal calls to event publishing (e.g., after matching → publish TradeExecuted).
5. CQRS basics: Write side (commands) → events → read models (projections to Postgres/Mongo).
6. Idempotency (eventId + Redis) + Dead Letter Queue setup.
7. Error handling & retry patterns (Resilience4j).
8. Market Data Simulator (replay historical ticks from CSV with scheduled delays).

**Deliverables:**

* Event-driven flow working end-to-end.
* Basic backtesting via replay.

**Free Tools:** Redpanda Docker, Avro Maven plugin, AKHQ or Redpanda Console (UI for topics).

**Pitfalls to Avoid:** Over-partitioning early; test consumer groups and exactly-once semantics.

**Estimated Effort:** 70–90 hours.

**Milestone:** Simulate market data → orders auto-matched via events → portfolio updated.