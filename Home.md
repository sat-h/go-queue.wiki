Welcome to the go-queue wiki!

#  Project Overview: Resilient Job Queue & Worker System

##  Objective

Build a fault-tolerant, scalable job queue and worker system using **Go** and **Redis**, with full observability and **Kubernetes** deployment.

---

##  Core Technologies

- **Go (Golang)**
- **Redis**
- **Docker** & **Kubernetes** (Minikube or kind)
- **Prometheus**, **OpenTelemetry**
- Structured logging with **Zap** or **Logrus**

---

##  Key Features

-  **REST API** for job submission
-  **Redis-backed job queue**
-  **Worker service** with:
    - Concurrency via goroutines
    - Retry mechanisms and exponential backoff
    - Graceful shutdown with `context.Context` and signal handling
-  **Resilience patterns** including:
    - Exponential backoff
    - Timeout controls
    - Circuit breaker (`sony/gobreaker`)
    - Dead-letter queue for failed jobs
-  **Containerized services** with health/liveness/readiness probes
-  **Kubernetes manifests** for deployment, configuration, and orchestration
-  **Observability** stack:
    - Metrics with Prometheus
    - Structured logs (Zap/Logrus)
    - Distributed tracing with OpenTelemetry

    
* [Project Roadmap](Project_Development_Plan.md)
---
* [Learning Log](Learning-Log)