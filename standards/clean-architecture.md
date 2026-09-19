# Clean Architecture Standards

Rules for structuring boundaries, dependencies, and modules so business logic survives framework and infrastructure changes.

## 1. The Dependency Rule

Source code dependencies point strictly inward:

```text
Frameworks & Drivers  -->  Interface Adapters  -->  Application (Use Cases)  -->  Domain
   (DB, HTTP, UI)         (Controllers, Mappers)      (Orchestration, Ports)     (Entities, Rules)
```

- **Domain** imports nothing from Application, Adapters, or Frameworks.
- **Application** imports Domain and defines **ports** (interfaces) for external capabilities; it never imports concrete DB clients, HTTP libraries, or UI frameworks.
- **Interface Adapters** translate external shapes (HTTP requests, DB rows, queue messages) into domain inputs/outputs and implement Application ports.
- **Frameworks & Drivers** wire concrete implementations together at the composition root.

## 2. Layer Responsibilities

| Layer | Owns | Must Never Contain |
| :--- | :--- | :--- |
| **Domain** | Entities, value objects, domain errors, pure invariants, state transitions | ORM decorators/models, SQL, HTTP status codes, env vars, framework imports |
| **Application** | Use-case workflows, transaction boundaries, port interfaces, input/output commands | Direct DB queries, `req`/`res` objects, JSX/HTML, SDK-specific payloads |
| **Adapters** | HTTP handlers/controllers, CLI commands, repository implementations, DTO mappers | Business rules, pricing/permission logic, multi-step domain orchestration |
| **Infrastructure** | App bootstrap, DI container/composition root, DB connection pools, migrations, config | Domain conditionals or feature logic |

## 3. Module & Seam Design

- **Deep modules over shallow wrappers**: a module's interface should be much simpler than its implementation. Do not create `UserService -> UserRepository -> PrismaUser` chains where every layer is a 1:1 pass-through.
- **Boundary DTO mapping**: convert ORM records and external API responses into internal domain types inside the adapter. Never let `req.body` or database table schemas bleed into use cases.
- **Wrap only owned seams**: put external services (payments, email, storage, third-party APIs) behind a small port interface you control. Do not wrap language primitives or simple utility libraries in custom interfaces just for ceremony.
- **Vertical cohesion**: organize by feature/domain slice first (`billing/`, `auth/`, `orders/`), applying Clean Architecture layers inside or across each cohesive slice rather than scattering one feature across giant top-level `controllers/`, `services/`, `models/` dumps when the codebase grows.
- **Single composition root**: wire concrete dependencies in one startup entry (`main` / `container` / `appFactory`) so dependencies flow explicitly downward via constructor or function injection.

## 4. Practical Sizing (Avoid Over-Engineering)

Match ceremony to actual complexity:

- **Small script / single-purpose CLI**: keep clean pure functions separated from I/O in 1–3 files; do not invent 4 directories and abstract factories.
- **Service / web app / multi-feature product**: enforce full inward Dependency Rule with explicit Domain, Use Cases, Ports, and Adapters.

## 5. Testing Along Architectural Seams

- **Domain & Use Cases**: fast, isolated unit tests running in milliseconds using in-memory port fakes (no network, no real DB).
- **Adapters & Integration**: targeted tests against real or containerized dependencies (SQL migrations, HTTP routing, serialization, auth middleware).
- **End-to-End**: minimal critical-path smoke tests verifying the composition root and primary user flows.
