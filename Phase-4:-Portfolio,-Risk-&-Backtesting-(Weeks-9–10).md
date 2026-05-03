**Goal:** Add business value layers.

**Detailed Tasks:**

1. Portfolio Service: Event sourcing (store events, rebuild state) or hybrid (snapshot + events).
2. Risk Engine: Pre-trade checks (balance, position limits), basic VaR simulation.
3. Backtesting Engine: Historical data loader + replay engine with configurable speed/strategies.
4. Notification Service (email via Gmail SMTP free tier or WebSocket alerts).
5. Analytics read models (MongoDB for flexible queries).
6. Comprehensive tests (including load with Gatling).

**Deliverables:**

* Portfolio history & risk dashboard.
* Backtest report generation (e.g., PNL, win rate).

**Free Tools:** TA4J (technical analysis), Apache Commons Math for stats.

**Estimated Effort:** 50–70 hours.