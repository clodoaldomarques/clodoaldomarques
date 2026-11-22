# Hi, I'm Clodoaldo Marques 👋

### Senior Backend Software Engineer | Go | Distributed Systems | Cloud-Native

I'm a Senior Software Engineer with 15+ years of experience and strong performance over the last 4 years in mission-critical microservices for the banking and financial sector. Solid experience in Golang, Java, and Kotlin, with expertise in Domain-Driven Design (DDD), Clean Architecture, Design Patterns (GoF), and Cloud Native practices. Worked on the core banking platform at Pismo/Visa, dealing with high scalability and regulatory requirements. Solid experience in observability (OpenTelemetry, Prometheus, Grafana, Honeycomb) and container orchestration (Docker/Kubernetes) in production environments. Seeking to evolve into Staff Engineer and Architecture roles, with a focus on technical leadership and business impact.

---

## 🚀 What I Work With

### Backend

- Go (Golang)
- Java / Kotlin
- REST APIs (Echo)
- Microservices
- Distributed Systems
- Event-Driven Architecture
- Asynchronous Processing
- Software Architecture
- Design Patterns (GoF)
- Circuit breakers and resilience patterns
- Decimal-safe financial calculations
- Benchmarking and performance profiling

### Cloud & Infrastructure

- AWS
- Kubernetes
- Docker
- Terraform
- Minikube
- LocalStack
- DynamoDB
- Grafana Loki / Tempo
- k6 (load testing)

### Messaging

- Amazon SQS (long polling, DLQ, retry policies)
- Amazon SNS
- Event-driven systems
- Message-based architectures
- Correlation IDs and distributed context propagation

### Data

- MySQL
- DynamoDB
- Database migrations (Flyway)
- SQL / NoSQL modeling for financial domains

### Observability

- OpenTelemetry (traces, metrics, logs)
- Prometheus
- Grafana
- Zipkin
- Structured logging (Zap / slog)
- Liveness and readiness probes
- OTLP collectors and custom metrics

### AI & Developer Tools

- Generative AI
- Local LLMs (Ollama, Qwen2.5-Coder)
- AI-assisted software development
- Spec-Driven Development (SDD) and reverse-engineered specs
- Agent instructions (`AGENTS.md`) and AI-assisted workflows
- API collections (Bruno / Postman)
- Mermaid and C4-style diagrams

---

## 🧩 Engineering Focus

I'm particularly interested in:

- Distributed systems
- Microservices architecture
- Event-driven systems
- Backend scalability and asynchronous processing
- Resilient services (circuit breakers, DLQs, retries)
- Cloud-native architectures
- Reproducible local infrastructure
- Observability and health checks
- Performance benchmarking
- Spec-driven development
- AI-assisted software engineering

---

# ⭐ Featured Projects

My GitHub portfolio explores different aspects of modern backend engineering. The most recent work centers on a Ledger platform built as a set of independent Go services that share infrastructure through a common SDK.

## [Ledger Events](https://github.com/clodoaldomarques/ledger-events)

**Go · Echo · MySQL · DynamoDB · SNS · OpenTelemetry · core-sdk**

Central API for accounting events. It resolves processing rules from Ledger Config, evaluates amount/fee expressions, persists events in MySQL and publishes them to SNS for asynchronous consumption.

The project explores:

- Request correlation (`x-cid`, `x-tenant`) and context propagation
- Expression evaluation with `core-sdk/pkg/expression`
- Circuit breaker for the Ledger Config HTTP client
- Liveness/readiness probes with dependency checks
- Benchmark tests and coverage tooling
- C4/Mermaid diagrams, ER model and reverse-engineered SDD specs

---

## [Ledger Config](https://github.com/clodoaldomarques/ledger-config)

**Go · Echo · DynamoDB · SNS · Terraform · Kubernetes · OpenTelemetry**

Go HTTP service that centralizes the ledger rules (scripts) used by the other Ledger services. Configurations are stored in DynamoDB and every mutation publishes an event to SNS.

The project explores:

- Platform, tenant and program configuration levels
- Script flows (`regular` / `migration`) with decimal expressions
- Domain/application/infra layering with generated mocks
- Health checks, custom metrics and coverage tooling
- Benchmarks and CPU/memory/trace profiling
- Terraform, Kubernetes manifests and LocalStack
- Postman collection and Mermaid architecture diagrams

---

## [Ledger Worker](https://github.com/clodoaldomarques/ledger-worker)

**Go · AWS · SQS · Circuit Breaker · OpenTelemetry · Kubernetes · Terraform**

Event-driven Go worker that consumes balance events from SQS, transforms them into domain events and forwards them to the Ledger Events API.

The project explores:

- Event deserialization and domain transformation with decimal arithmetic
- Circuit breaker for resilient HTTP communication
- Distributed tracing, structured logging and graceful shutdown
- Health endpoints, benchmark tests and generated mocks
- Kubernetes deployment and Terraform provisioning
- Mermaid C4 diagrams and SDD specs

---

## [Core SDK](https://github.com/clodoaldomarques/core-sdk)

**Go · AWS SDK v2 · SNS · SQS · OpenTelemetry · Zap · slog**

Reusable Go library that centralizes the infrastructure components shared by the backend services.

The project provides:

- AWS configuration with custom endpoints (LocalStack-friendly)
- SNS publisher with health checks
- SQS producer and consumer with long polling, concurrent workers, retry based on receive count and DLQ handling
- Structured logging with Zap and OpenTelemetry/slog bridges
- OTLP tracer, meter and Echo middleware for HTTP metrics
- Decimal expression evaluation and shared request-header handling
- Health-check helpers and SDD specs

---

## [Infra Local](https://github.com/clodoaldomarques/infra-local)

**Minikube · Kubernetes · LocalStack · Docker · Observability · k6**

Reusable local cloud-native environment for developing and testing distributed systems. Everything is plain YAML under `minikube/<component>/`, applied with a single Makefile.

It brings together:

- LocalStack (SQS, SNS, DynamoDB, S3) and StackPort
- MySQL 8.0 and Redis
- MockServer and Ollama
- OpenTelemetry Collector, Prometheus, Zipkin, Loki, Tempo and Grafana
- k6 for load testing, including metrics exported to OpenTelemetry
- Grafana dashboards and reverse-engineered SDD specs

The goal is to provide a reproducible local platform so application repositories don't duplicate infrastructure configuration.

---

## [Balances API](https://github.com/clodoaldomarques/balances-api)

**Go · AWS · SQS · SNS · Kubernetes · Terraform · MySQL · Flyway · LocalStack**

Go backend service for balance management, integrating synchronous APIs with asynchronous messaging and cloud-native infrastructure.

The project explores:

- Go backend development and event-driven architecture
- AWS messaging and Infrastructure as Code
- Database migrations and local AWS development with LocalStack
- Observability with spans and structured logs
- Kubernetes deployment on Minikube

---

## [Code Review Agent](https://github.com/clodoaldomarques/codereview-agent)

**Go · Ollama · Qwen2.5-Coder · Generative AI**

An experimental Go API exploring AI-assisted code review using a locally hosted Large Language Model.

The project explores the intersection between:

- Backend engineering
- Generative AI and local LLM inference
- Prompt engineering
- Developer tooling

---

# 🔭 Other Projects

### [Balances Worker](https://github.com/clodoaldomarques/balances-worker)

Go background worker that processes balance events and generates daily balance reports, keeping reporting workload isolated from the synchronous API.

### [Collections](https://github.com/clodoaldomarques/collections)

Bruno and Postman collections plus environments used to exercise the APIs locally and on Kubernetes.

---

# 🏗️ Architecture & Engineering

A recurring theme across my projects is the separation of responsibilities between APIs, workers, messaging, shared libraries and infrastructure.

```text
  Balances domain
  ┌──────────────────┐   events   ┌──────────────────┐
  │   Balances API   │ ─────────▶ │  Balances Worker │
  └────────┬─────────┘            │  Daily reports   │
           │                      └──────────────────┘
           │ MySQL / Flyway
           ▼
  ┌──────────────────┐            ┌──────────────────┐
  │     MySQL        │  ◀──────── │  Ledger Events   │
  └──────────────────┘   persist  └────────┬─────────┘
                                          │ ▲
                              rules       │ │ events
                                          ▼ │
  ┌──────────────────┐   events   ┌────────┴─────────┐
  │  Ledger Config   │ ─────────▶ │      SNS/SQS     │
  │ DynamoDB / SNS   │            └────────┬─────────┘
  └──────────────────┘                     ▼
                                 ┌──────────────────┐
                                 │  Ledger Worker   │
                                 │ forwards events  │
                                 └──────────────────┘

  Shared foundation
  ┌───────────────────────┬───────────────────────┬───────────────────────┐
  │       core-sdk        │      infra-local      │     Observability     │
  │ AWS / SQS / SNS       │ Minikube / LocalStack │ OTel ─▶ Zipkin/Tempo  │
  │ tracing / logging     │ MySQL / Redis / k6    │ Prometheus / Loki     │
  │ expression eval       │ MockServer / Ollama   │ Grafana dashboards    │
  └───────────────────────┴───────────────────────┴───────────────────────┘
```

The services depend on abstractions rather than concrete infrastructure, share reusable building blocks through `core-sdk`, and run against a reproducible environment provided by `infra-local`.

---

# 🛠️ Technology Stack

```text
Languages
├── Go
└── Java / Kotlin

Backend
├── REST APIs (Echo)
├── Microservices
├── Distributed Systems
├── Event-Driven Architecture
├── Circuit breakers
└── Decimal arithmetic

Cloud
├── AWS
├── SQS / SNS (DLQ, retries)
└── DynamoDB

Infrastructure
├── Kubernetes
├── Docker
├── Terraform
├── Minikube
├── LocalStack
└── k6

Databases
├── MySQL
├── DynamoDB
└── Flyway

Observability
├── OpenTelemetry
├── Prometheus
├── Grafana
├── Zipkin / Tempo
├── Loki
└── Zap / slog

AI & Tooling
├── Ollama / Local LLMs
├── AI-assisted development
├── SDD specs / AGENTS.md
├── Bruno / Postman
└── Mermaid / C4 diagrams
```

---

# 📚 Engineering Principles

I value:

- **Simplicity over unnecessary complexity**
- **Separation of concerns**
- **Clear boundaries between services**
- **Explicit and maintainable architecture**
- **Automation and reproducible infrastructure**
- **Observability and health checks**
- **Resilience (circuit breakers, DLQs, retries)**
- **Measured performance (benchmarks and profiles)**
- **Specifications that document real behavior**
- **Continuous learning**

---

# 📈 Current Focus

Currently focused on deepening my expertise in:

**Go · Distributed Systems · Cloud-Native Architecture · AWS · Kubernetes · Event-Driven Systems · DynamoDB · Observability · Spec-Driven Development · AI-assisted Software Engineering**

I'm particularly interested in backend engineering challenges involving **high-scale systems, asynchronous processing, resilient distributed architectures, performance optimization and cloud-native platforms**.

---

# 🤝 Let's Connect

I'm open to connecting with engineers, architects, recruiters and companies working on interesting backend and distributed-systems problems.

### LinkedIn

[linkedin.com/in/clodoaldomarques](https://www.linkedin.com/in/clodoaldomarques/)

### GitHub

[github.com/clodoaldomarques](https://github.com/clodoaldomarques)

---

> Building backend systems, exploring distributed architectures, and continuously learning new ways to solve engineering problems.
