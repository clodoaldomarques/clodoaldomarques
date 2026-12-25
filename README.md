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
- Hexagonal Architecture (Ports & Adapters)
- Design Patterns (GoF)
- Circuit breakers and resilience patterns
- API gateways, JWT authentication and tenant isolation
- Decimal-safe financial calculations
- Benchmarking and performance profiling
- OpenAPI contracts and MCP servers

### Cloud & Infrastructure

- AWS
- Kubernetes
- Docker / Docker Compose
- Terraform
- Minikube
- LocalStack
- Kong (DB-less API gateway)
- DynamoDB
- Grafana Loki / Tempo
- k6 (load testing)

### Messaging

- Amazon SQS (long polling, DLQ, retry policies, redrive)
- Amazon SNS (topic fan-out, subscription filter policies)
- Event-driven systems
- Message-based architectures
- Correlation IDs and distributed context propagation

### Data

- MySQL
- DynamoDB
- Database migrations (versioned SQL scripts)
- SQL / NoSQL modeling for financial domains

### Observability

- OpenTelemetry (traces, metrics, logs)
- OTLP Collector
- Prometheus
- Grafana
- Zipkin
- Structured logging (Zap / slog)
- Liveness and readiness probes
- Custom metrics and runtime metrics

### AI & Developer Tools

- Generative AI
- Local LLMs (Ollama, Qwen2.5-Coder)
- AI-assisted software development
- Spec-Driven Development (SDD) and reverse-engineered specs
- Agent instructions (`AGENTS.md`) and AI-assisted workflows
- OpenAPI-first API contracts and generated Postman collections
- Mermaid, C4 and BPMN diagrams

---

## 🧩 Engineering Focus

I'm particularly interested in:

- Distributed systems
- Microservices architecture
- Event-driven systems
- Backend scalability and asynchronous processing
- Resilient services (circuit breakers, DLQs, retries)
- Cloud-native architectures
- API gateways, authentication and tenant isolation
- Reproducible local infrastructure
- Observability and health checks
- Performance benchmarking
- Spec-driven development
- AI-assisted software engineering

---

# ⭐ Featured Projects

My GitHub portfolio explores different aspects of modern backend engineering. The most recent work centers on a Ledger platform built as a set of independent Go services that share infrastructure through a common SDK and a local API gateway.

## [Ledger Events](https://github.com/clodoaldomarques/ledger-events)

**Go · Echo · MySQL · SNS · Kong/JWT · OpenTelemetry · core-sdk**

Central API for accounting events. It resolves processing rules from Ledger Config, evaluates amount/fee expressions, persists events in MySQL and publishes them to SNS (`events-sns-topic`) for asynchronous consumption. It also exposes a read-only, tenant-scoped query API for persisted events and their entries.

The project explores:

- Request correlation (`x-cid`, `x-tenant`) and tenant isolation with `core-sdk/pkg/auth`
- Multiple producers (`regular`, `balances`, `migration`) selecting the matching Ledger Config script flow
- Decimal-safe expression evaluation with `core-sdk/pkg/expression`
- Circuit breaker for the Ledger Config HTTP client
- `GET /v1/ledger/events` with filters, pagination, a 3-month maximum range and all entries per event
- Liveness/readiness probes with dependency checks
- Benchmark tests and coverage tooling
- OpenAPI contract, C4/domain/DER/BPMN models and reverse-engineered SDD specs

---

## [Ledger Config](https://github.com/clodoaldomarques/ledger-config)

**Go · Echo · DynamoDB · SNS · Kong/JWT · Terraform · Kubernetes · OpenTelemetry**

Go HTTP service that centralizes the ledger rules (scripts) used by the other Ledger services. Configurations are stored in DynamoDB and every mutation publishes an event to SNS (`config-sns-topic`).

The project explores:

- Platform, tenant and program configuration levels
- Script flows (`regular` / `balances` / `migration`) with decimal expressions
- Balance-keyed test configuration seeds for the Lab
- Domain/application/infra layering with generated mocks and `make arch-check`
- Tenant enforcement behind Kong (`x-tenant`) and body `org_id` validation
- Health checks, custom metrics, coverage tooling and benchmarks
- CPU/memory/trace profiling
- OpenAPI contract and Mermaid C4 architecture diagrams
- Terraform reference, Kubernetes manifests, LocalStack and Docker Compose

---

## [Ledger Worker](https://github.com/clodoaldomarques/ledger-worker)

**Go · AWS · SQS · SNS · Circuit Breaker · OpenTelemetry · Kubernetes · Terraform**

Event-driven Go worker that consumes `process_entry` SNS notifications from `balances-sns-topic` through the filtered `balance-sqs-queue`, transforms them into domain events with decimal arithmetic and forwards them to the Ledger Events API as producer `balances`.

The project explores:

- SNS notification envelope unwrapping and event validation
- Mapping entry impacts (`CREDIT`/`DEBIT`) to decimal `Amounts` per balance
- Retries with exponential backoff and jitter for `429`/`5xx`/network errors
- `Idempotency-Key` propagation and a circuit breaker for resilient HTTP communication
- Distributed tracing, structured logging and graceful shutdown
- Health endpoints, benchmark tests and generated mocks
- OpenAPI contract, Kubernetes deployment, Terraform reference and Mermaid C4 diagrams / SDD specs

---

## [Auth API](https://github.com/clodoaldomarques/auth-api)

**Go · Echo · DynamoDB · JWT (HS256) · bcrypt · Kong · OpenTelemetry · core-sdk**

Identity service and token issuer for the Ledger platform. It stores tenant clients in DynamoDB (`AuthTenants`), verifies bcrypt-hashed client secrets and issues signed HS256 JWTs that Kong validates at the edge.

The project explores:

- Client credentials flow (`POST /v1/auth/token`) with a generic response for invalid credentials
- Tenant claim contract (`iss = org_id`, `sub = client_id`) aligned with Kong consumers
- Trusted `x-tenant` injection at the gateway and tenant isolation as defense in depth
- bcrypt-hashed client secrets stored in DynamoDB (`AuthTenants`) with rotation by replacing the hash
- Health probes, tracing, structured logging and graceful shutdown
- Docker Compose + LocalStack, demo tenant seeder, Kubernetes manifests and CI image publishing
- OpenAPI contract and reverse-engineered SDD specs
- Documented lab security trade-offs (shared HS256 secret and one Kong consumer per tenant; RS256/JWKS recommended for production)

---

## [Core SDK](https://github.com/clodoaldomarques/core-sdk)

**Go · AWS SDK v2 · SNS · SQS · OpenTelemetry · Zap · slog · Echo middleware**

Reusable Go library that centralizes the infrastructure components shared by the backend services.

The project provides:

- AWS configuration with custom endpoints (LocalStack-friendly)
- SNS publisher with health checks and event serialization
- SQS producer and consumer with long polling, concurrent workers, retry based on receive count and DLQ handling
- Tenant isolation middleware (`pkg/auth`) that trusts the gateway-injected `x-tenant`, checks route params/body tenant fields and skips health/MCP routes
- Structured logging with Zap and OpenTelemetry/slog bridges
- OTLP tracer, meter, HTTP client propagation and Echo middleware for HTTP metrics
- Decimal expression evaluation and shared request-header handling
- Health checks in the SNS/SQS adapters, offline table-driven tests for `pkg/expression` and `pkg/auth` (`go test ./...`; no build/test CI, only a tag-driven release workflow) and as-built SDD specs

---

## [Infra Local](https://github.com/clodoaldomarques/infra-local)

**Minikube · Kubernetes · LocalStack · Kong · MySQL · Observability · k6**

Reusable local cloud-native environment for developing and testing distributed systems. Everything is plain YAML under `minikube/<component>/`, applied with a single Makefile.

It brings together:

- Kong (DB-less) as the single HTTP ingress: JWT validation, rate limiting, correlation ID, trusted `x-tenant` injection from the authenticated consumer and service-prefixed routes
- LocalStack (SQS, SNS, DynamoDB, S3) provisioned through `make provision`, including `ConfigTable`, `AuthTenants`, topics, queues, DLQs, redrive and filtered subscriptions
- MySQL 8.0, Redis, MockServer and StackPort
- Ollama and k6 for local AI experiments and load testing, including k6 metrics exported to OpenTelemetry
- OpenTelemetry Collector, Prometheus, Zipkin, Loki, Tempo manifests and Grafana dashboards
- Postman collections generated from each service's `api/openapi.yaml` and published to a Postman workspace
- Reverse-engineered SDD specs and reusable `minikube/kong` documentation

The goal is to provide a reproducible local platform so application repositories don't duplicate infrastructure configuration.

---

## [Balances API](https://github.com/clodoaldomarques/balances-api)

**Go · Echo · MySQL · Versioned SQL migrations · SNS · SQS · Kong/JWT · OpenTelemetry · MCP · Kubernetes**

Go backend service for balance management, integrating synchronous APIs with asynchronous messaging and cloud-native infrastructure.

The project explores:

- Account, limits, status and entry operations with decimal-safe balance calculations
- Hexagonal ports-and-adapters layout with `make arch-check`
- Event publication to SNS (`balances-sns-topic`) and asynchronous processing by workers
- Tenant-scoped HTTP API behind Kong with `core-sdk/pkg/auth` defense in depth
- Daily balance query (`GET /v1/balances/daily`) over the `daily_balances` read model projected by `balances-worker`
- Read-only MCP server (`POST /mcp`, `get_account`) for local AI-client experiments
- Database migrations and local AWS development with LocalStack
- Observability with spans, metrics, structured logs and health checks
- OpenAPI contract, Docker Compose stack, Kubernetes deployment and Terraform reference

---

## [Code Review Agent](https://github.com/clodoaldomarques/codereview-agent)

**Go · Ollama · Qwen2.5-Coder · Generative AI · Docker Compose**

An experimental Go API exploring AI-assisted code review using a locally hosted Large Language Model.

The project explores the intersection between:

- Backend engineering
- Generative AI and local LLM inference
- Prompt engineering
- Developer tooling
- Containerized local AI development with Docker Compose and model provisioning

---

# 🔭 Other Projects

### [Balances Worker](https://github.com/clodoaldomarques/balances-worker)

Go background worker that consumes balance events from SQS (`balances-sqs-queue`, subscribed to `balances-sns-topic`), maps SNS-wrapped events and projects the `daily_balances` read model in MySQL, keeping reporting workload isolated from the synchronous API. Its only HTTP endpoint is the local health probe (`GET /`); the daily balance query is served by Balances API. It includes hexagonal architecture, observability and release automation (`v2.1.0`).

### [Architecture & Go Studies](https://github.com/clodoaldomarques/architecture)

Small independent Go modules and studies exploring software architecture and concurrency patterns: hexagonal domain events, observer, semaphore, fan-out/fan-in, Fibonacci, region comparisons, concurrency experiments and a `capital-gains` CLI with Cobra and hexagonal design.

### [Collections](https://github.com/clodoaldomarques/collections)

Bruno and Postman collections plus environments used to exercise the APIs locally and on Kubernetes.

---

# 🏗️ Architecture & Engineering

A recurring theme across my projects is the separation of responsibilities between APIs, workers, messaging, shared libraries, identity and infrastructure. Kong is the single entry point for application HTTP traffic; workers consume asynchronous events and are not exposed through business routes.

```text
                       ┌──────────────────────┐
   clients ──JWT──────▶│      Kong gateway    │  DB-less: JWT validation,
                       │   (infra-local)      │  rate limiting, x-cid,
                       └──────────┬───────────┘  trusted x-tenant
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │ /auth-api               │ /balances-api           │ /ledger-config, /ledger-events
        ▼                         ▼                         ▼
┌──────────────┐          ┌────────────────┐        ┌────────────────┐
│   Auth API   │          │  Balances API  │        │  Ledger Config │
│ client creds │          │ accounts /     │        │ scripts by     │
│ -> HS256 JWT │          │ entries /      │        │ level and flow │
│  DynamoDB    │          │ daily query    │        │   DynamoDB     │
└──────────────┘          └───────┬────────┘        └───────┬────────┘
                                  │ events                  │ config events
                                  ▼                         ▼
                         balances-sns-topic         config-sns-topic
                          │             │                 │
              balances-sqs-queue   balance-sqs-queue   script-sqs-queue
               (all events)        (process_entry)
                    │                  │
                    ▼                  ▼
          ┌──────────────────┐  ┌──────────────────┐
          │ Balances Worker  │  │  Ledger Worker   │
          │ projects daily_  │  │ maps impacts and │
          │ balances in MySQL│  │ forwards events  │
          └────────┬─────────┘  └────────┬─────────┘
                   │ daily_balances      │ POST /v1/ledger/events
                   ▼                     ▼
          ┌──────────────────┐  ┌──────────────────┐
          │      MySQL       │◀─│  Ledger Events   │──▶ events-sns-topic
          │ balances + ledger│  │ evaluates rules  │
          └────────▲─────────┘  └────────┬─────────┘
                   │                     │ HTTP + circuit breaker
                   └─────────────────────┘ (Ledger Events -> Ledger Config)
                                          ▲
                                          │ GET /v1/balances/daily (reads daily_balances)
                                       Balances API
```

Shared foundation:

```text
┌───────────────────────┬───────────────────────┬───────────────────────┐
│       core-sdk        │      infra-local      │     Observability     │
│ AWS / SQS / SNS       │ Minikube / LocalStack │ OTel -> Zipkin/Tempo  │
│ auth / tracing/logging│ Kong / MySQL / Redis  │ Prometheus / Loki     │
│ expression eval       │ MockServer / Ollama/k6│ Grafana dashboards    │
└───────────────────────┴───────────────────────┴───────────────────────┘
```

The services depend on abstractions rather than concrete infrastructure, share reusable building blocks through `core-sdk`, validate tenant boundaries behind Kong, and run against a reproducible environment provided by `infra-local`.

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
├── Hexagonal Architecture
├── Circuit breakers / retries / idempotency
└── Decimal arithmetic

Identity & Edge
├── Kong (DB-less API gateway)
├── JWT (HS256 lab / RS256-ready design)
├── Tenant isolation (x-tenant)
└── OpenAPI contracts

Cloud & Messaging
├── AWS (SNS / SQS / DynamoDB)
├── SQS / SNS (DLQ, retries, filters)
└── LocalStack

Infrastructure
├── Kubernetes
├── Minikube
├── Docker / Docker Compose
├── Terraform (reference)
└── k6

Databases
├── MySQL
├── DynamoDB
├── Versioned SQL migrations
└── Redis

Observability
├── OpenTelemetry / OTLP
├── Prometheus
├── Grafana
├── Zipkin / Tempo
├── Loki
└── Zap / slog

AI & Tooling
├── Ollama / Local LLMs (Qwen2.5-Coder)
├── MCP (Model Context Protocol)
├── SDD specs / AGENTS.md
├── OpenAPI / generated Postman collections
└── Mermaid / C4 / BPMN diagrams
```

---

# 📚 Engineering Principles

I value:

- **Simplicity over unnecessary complexity**
- **Separation of concerns**
- **Clear boundaries between services**
- **Explicit and maintainable architecture**
- **Security in depth** (gateway validation + service-side tenant checks)
- **Automation and reproducible infrastructure**
- **Observability and health checks**
- **Resilience (circuit breakers, DLQs, retries, idempotency)**
- **Measured performance (benchmarks and profiles)**
- **Specifications that document real behavior**
- **Continuous learning**

---

# 📈 Current Focus

Currently focused on deepening my expertise in:

**Go · Distributed Systems · Cloud-Native Architecture · AWS · Kubernetes · Event-Driven Systems · DynamoDB · Kong & JWT Authentication · Observability · Spec-Driven Development · AI-assisted Software Engineering**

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
