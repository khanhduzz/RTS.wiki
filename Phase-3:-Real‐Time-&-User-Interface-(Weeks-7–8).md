**Goal:** Live feel with WebSocket + real(ish) VN data.

**Detailed Tasks:**

1. WebSocket / RSocket implementation (Spring WebFlux + STOMP) for live order book, prices, trades.
2. Market Data Service: Integrate free VN sources (SSI/TCBS public APIs or vnstock-inspired Java client) + fallback simulator.
3. Rate limiting (Redis) + API Gateway (Spring Cloud Gateway).
4. Authentication (Spring Security + JWT or Keycloak free).
5. Frontend: React + TypeScript + TanStack Query + lightweight charting (TradingView Lightweight or Chart.js).
6. Real-time updates (prices, order book depth).
7. Basic Vietnam trading rules (session checks via scheduler).

**Deliverables:**

- Live dashboard showing ticking prices and order book.
- Responsive UI.

**Free Tools:** Vite (frontend), WebSocket testing tools like wscat.

**Estimated Effort:** 60–80 hours.

**Milestone:** Open browser → see live simulated VN market + place orders that update in real time.