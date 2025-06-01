# Post-MVP Handover

* Circuit Breaker, Dead letter queue, and timeout for jobexecution
  * Originally planned as [Phase 3](Project_Development_Plan#-phase-3-add-resilience-patterns), but deferring to post-MVP to maintain focus on core functionality.
  * Without them, the project would still implement important principles for scalability and high availability with the core features backoff, graceful shutdown, containerisation, Kubernates deployment and horizontal scaling
  * They improve resilience and observability. Without them, the system may be less robust against persistent downstream failures and harder to debug job failures


