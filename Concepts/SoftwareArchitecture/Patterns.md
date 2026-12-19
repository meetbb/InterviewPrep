# 11 Important Software Architecture Patterns

> Every pattern answers the same questions: **What → Problem it solves → How → Trade-offs → Use / Avoid → Interview line.**

---

## 0. Quick Map (read this every day)

### How the patterns relate

```
Monolith (2-tier) ──► 3-tier (SPA/App + API) ──► Modular Monolith ──► Microservices ──► Event-Driven
                                                                         │
                                                       ┌─────────────────┼──────────────────┐
                                                  API Gateway           BFF         Distributed Tracing
                                                                                     Micro-frontends

Patterns for the inside of ONE service/app:   Hexagonal / Onion / Clean,  CQRS,  Microkernel (plug-ins)
Patterns for AI systems:                     Zero-Token (rules-first LLM),  Agent Loop,  Supervisor Multi-agent
```

Most of these patterns move **complexity from the code into the infrastructure**. You only pay that cost when team size, scale, or failure isolation require it.

### One-line summary

| # | Pattern | One line | Main cost |
|---|---------|----------|-----------|
| 1 | Monolith (2-tier) | One deployable app talking to one database | Everything scales and deploys together |
| 2 | 3-tier (SPA + API) | UI, API server and DB are separate tiers | You have to design and version an API contract |
| 3 | Modular Monolith | One deployable, strict module boundaries inside | Boundaries need discipline and tooling to enforce |
| 4 | Microservices | Independently deployable services, each owning its data | Network calls, distributed data, ops overhead |
| 5 | Event-Driven | Services react to published facts (events) asynchronously | Eventual consistency, harder to debug |
| 6 | Hexagonal / Onion / Clean | Business logic in the centre, frameworks at the edges | More interfaces and boilerplate |
| 7 | CQRS | Separate models for writes (commands) and reads (queries) | Two models to keep in sync |
| 8 | Zero-Token LLM | Deterministic rules first, LLM only for unknown cases | Rules need maintenance |
| 9 | Agent Loop | `while` loop: build context → call model → run tools | Limited context window, cost, safety |
| 10 | Supervisor Multi-agent | One agent routes work to specialised sub-agents | More tokens, latency, hand-off errors |
| 11 | Microkernel (Plug-in) | Small stable core + plug-ins that extend it | Plug-in contract versioning |

---

## 1. Monolith, 2-tier

![2-tier Monolith architecture: clients → one monolith app (3 layers) → separate database](./images/01-2-tier-monolith.svg)

**What:** The whole application (UI rendering + business logic + data access) is **one deployable unit** running on a server. The database runs separately. So there are 2 tiers: **app server** and **database**.

**Analogy:** A small restaurant where one chef takes the order, cooks, and serves. Very fast for a small place, but the chef becomes the bottleneck as the restaurant grows.

**How the code is organised:** Usually **layered architecture**:
```
Presentation layer  (Controllers / Views — this is where MVC lives)
Business layer      (Services)
Data access layer   (Repositories / DAO)
        │
     Database
```
- **MVC is a presentation pattern**, not the whole architecture. MVC organises the UI part; layered architecture organises the full app. Classic example: a Spring MVC app rendering server-side HTML pages.

**Pros:** Simple to build, test, debug and deploy. In-process function calls (fast). One database = real ACID transactions.
**Cons:** Must scale the whole app even if only one part is busy. One bug (memory leak, crash) can take down everything. Large codebase slows teams down; every change redeploys everything.

**Use when:** New product, small team, unclear domain. ("Monolith First" — Martin Fowler.)
**Avoid when:** Many teams need to deploy independently, or parts of the system have very different scaling needs.

> **Trap:** *Tier* = physical deployment unit (separate machine/process). *Layer* = logical code organisation. A monolith can have 3 layers but only 2 tiers.

---

## 2. 3-tier: SPA + API

![3-tier: client tier → API contract → API server → database](./images/02-3-tier-spa-api.svg)

**What:** The UI is moved out of the server into its own tier — a **SPA (React/Angular) or a mobile app** — which talks to a backend **API**. Tiers: **Presentation (client) → Application (API server) → Data (DB)**.

**Problem it solves:** One backend can now serve many clients (web, iOS, Android). Frontend and backend teams can work and deploy separately.

**The most important thing here is the API contract.** Three common API styles:

| Style | How it works | Best for | Watch out |
|-------|--------------|----------|-----------|
| **REST** | Resources + HTTP verbs, usually JSON | Default choice for public and client APIs; easy HTTP caching | Over-fetching / under-fetching; many round trips |
| **GraphQL** | Client sends a query describing exactly the fields it needs; single endpoint | Many different clients needing different data shapes | HTTP caching is harder; expensive queries need limits |
| **gRPC** | Binary Protobuf over HTTP/2; generated client code; streaming | Fast **service-to-service** calls inside the backend | Browsers need gRPC-Web proxy; not human-readable |

**iOS link:** Every iOS app you built that calls a backend is the presentation tier of a 3-tier system.

> **Interview line:** "3-tier decouples the client from the server through an API contract. That contract is the thing you must version carefully, because old mobile app versions stay installed for months."

---

## 3. Modular Monolith

![Modular monolith: modules with public APIs inside one process, schema per module](./images/03-modular-monolith.svg)

**What:** Still **one deployable unit**, but the code is split into **modules with strict boundaries** (e.g. `Orders`, `Payments`, `Users`). A module may only talk to another module through its **public interface**, never by reaching into its internal classes or tables.

**Analogy:** One office building with separate departments. Departments communicate through the reception desk (public interface), not by walking into each other's filing cabinets.

**Key rules:**
- Each module **owns its own data** (its own tables/schema). No module reads another module's tables directly.
- The same modularity can be applied to the **frontend** (feature modules) and to the **database** (schema per module).
- Common capabilities can be pulled into shared **internal services** — e.g. **Auth, Email, Analytics** — used by all modules. This is a step towards a service-oriented mindset.
- Enforce boundaries with tooling, not just good intentions: **Spring Modulith / ArchUnit** (Java), **Swift Package Manager modules** (iOS).

**Pros:** Team independence in code, simple deployment, still in-process calls and one transaction. **Best stepping stone to microservices**: a clean module can later be extracted into a service.
**Cons:** Still one process → one module's crash or memory leak takes the **whole app down** (shared "blast radius"). Still deployed together. Boundaries erode over time without enforcement.

> **Interview line:** "Modular monolith gives me most of the organisational benefits of microservices without the distributed-systems cost. I start here and extract a service only when there's a real reason — independent scaling, independent deployment, or failure isolation."

---

## 4. Microservices

![Microservices behind an API Gateway, each with its own database](./images/04-microservices.svg)

**What:** Modules become **independently deployable services**. Each service runs in its own process (often its own server/container), exposes its own API, and **owns its own database** ("database per service").

**Analogy:** A food court instead of one restaurant. Each stall has its own kitchen and staff. If the pizza stall closes, the burger stall still serves customers — but now you need a shared payment system, signs, and coordination between stalls.

**Problem it solves:**
- **Fault isolation** — one service failing does not bring down the whole system (if designed with timeouts/circuit breakers).
- **Independent deployment** and **independent scaling** per service.
- **Team autonomy** — each team owns a service end-to-end (Conway's Law: system structure mirrors team structure).

**Costs (the part interviewers care about):**
- Many deployments, CI/CD pipelines, monitoring, service discovery, container orchestration (Kubernetes).
- Function calls become **network calls** → latency, timeouts, partial failures. Need **retries, timeouts, circuit breakers** (e.g. Resilience4j).
- **No cross-service ACID transaction.** Multi-service workflows use the **Saga pattern** (sequence of local transactions + compensating actions).
- Debugging needs distributed tracing (see below).

**CAP / PACELC (corrected):**
- **CAP:** When a **network Partition** happens, a distributed system must choose **Consistency** *or* **Availability**.
- **PACELC:** If Partition → choose A or C; **Else** (normal operation) → choose **Latency** or **Consistency**.
- So "to get strong consistency across services, we pay with latency" is the **PACELC** trade-off, not CAP.

**Migration from a monolith:** **Strangler Fig pattern** — put a proxy/gateway in front, move one feature at a time into a new service, until the old monolith is "strangled".

### 4a. API Gateway
**What:** A **single entry point** in front of all microservices. No service is directly exposed to the internet.

```
Client ──► API Gateway ──► Orders Service
                      ├──► Payments Service
                      └──► Users Service
```

**Handles cross-cutting concerns once instead of in every service:** routing, authentication, rate limiting, **TLS (HTTPS) termination**, request logging, sometimes response caching and request aggregation.
**Examples:** Spring Cloud Gateway, Kong, AWS API Gateway, NGINX.
**Risks:** Can become a **single point of failure** (run multiple instances behind a load balancer) and a bottleneck. **Keep business logic out of the gateway.**

### 4b. Backend for Frontend (BFF)

![Web BFF and Mobile BFF in front of shared services](./images/04b-backend-for-frontend.svg)
**What:** A **separate backend layer per client type** — e.g. Web BFF, Mobile BFF. Each BFF calls the same downstream microservices but shapes the response for its client.

**Why:** A web dashboard may need large, detailed payloads; a mobile screen needs small payloads, fewer round trips, and battery/network-friendly responses. One generic API serves both badly.

**Benefits:** Aggregates many service calls into **one call per screen** (less latency for mobile), client-specific caching, client team owns its BFF and can move fast.
**API style:** A BFF can expose REST *or* GraphQL. GraphQL is popular, but not required.
**Risks:** Duplicated logic across BFFs; business rules must stay in the services, not in the BFFs.

> **iOS link:** "If the iOS app makes 6 calls to render one screen, I'd propose a Mobile BFF endpoint that returns the screen's data in one response."

### 4c. Distributed Logging & Tracing (Observability)

![Trace ID flowing through services into central logs, with a span waterfall](./images/04c-distributed-tracing.svg)
**Problem:** One user request passes through many services. When it fails, which service broke?

**Three pillars of observability:**
1. **Logs** — sent from every service to one **central** place (ELK stack, Loki, CloudWatch).
2. **Metrics** — numbers over time (latency, error rate) → Prometheus + Grafana.
3. **Traces** — the full path of one request across services.

**How tracing works:** The edge (client or API Gateway) creates a **Correlation / Trace ID**. It is passed in a header (standard: W3C `traceparent`) through `Client → API Gateway → BFF → downstream services`. Every service logs it, so you can search all logs for one ID. Each hop is a **span**. Tools: **OpenTelemetry** (standard), Jaeger, Zipkin.

> **iOS link:** Send a request ID header from the app and log it with crash/error reports, so a mobile bug can be traced through the backend.

### 4d. Micro-frontends

![App shell composing micro-frontends deployed by separate teams](./images/04d-micro-frontends.svg)
**What:** Applying microservices thinking to the frontend — split the web app into pieces owned and **deployed independently** by different teams, composed at runtime (e.g. Webpack Module Federation) or build time.
**Must have:** A **shared Design System** so the UI looks consistent.
**Risks:** Inconsistent UX, duplicated dependencies, larger bundles.
**iOS note:** A native app ships as **one binary** through the App Store, so true independent deployment is not possible. The closest equivalents are **feature modules (SPM packages)** owned by different teams, and **server-driven UI**.

---

## 5. Event-Driven Architecture (EDA)

![Orders publishes events to Kafka; consumers react independently](./images/05-event-driven.svg)

**What:** Services communicate by **publishing events** — facts about something that already happened (`OrderPlaced`, `PaymentCompleted`) — to an **event broker** (Kafka, RabbitMQ, AWS SNS/SQS). Other services **subscribe** and react. The producer does not know or wait for the consumers.

**Analogy:** A newspaper. The publisher prints the news once; anyone who subscribed reads it whenever they want. The publisher doesn't call each reader.

**Problem it solves (corrected):** In request/response microservices, Service A calls B, which calls C, which calls D. If D is slow or down, the **whole chain fails** (tight *temporal* coupling). With events:
- Producers and consumers are **decoupled** — they don't need to be online at the same time.
- New consumers can be added **without changing the producer**.
- Spikes are absorbed by the broker (buffering).

> Note: EDA does **not** make request tracing easier — it makes it **harder**, because there's no single call chain. You need tracing IDs inside events too.

**Example — Order flow:**
```
Orders Service ──publishes──► [Kafka topic: orders]  "OrderPlaced {orderId: 42, items, userId}"
                                   │
          ┌───────────────┬────────┴───────┬────────────────┐
     Inventory        Delivery           Email           Analytics
   (reserve stock)  (schedule)     (send confirmation)  (record sale)
          │
   publishes "StockReserved" or "OutOfStock" ──► Orders Service updates order status
```
1. Orders Service saves the order and publishes `OrderPlaced` (containing the **order ID**).
2. Inventory, Delivery, Email and Analytics each consume it independently.
3. Some consumers publish **new events** (`StockReserved`, `OutOfStock`) so other services can react — this chain of events is how multi-step workflows happen.

**Consistency (corrected):** EDA gives **eventual consistency**, not immediate consistency. For a short moment, Orders may say "placed" while Inventory hasn't reserved stock yet. The UI must handle this (e.g. "Order processing…").

**Must-know reliability concepts:**

| Concept | Problem | Solution |
|---------|---------|----------|
| **Idempotent consumer** | Brokers deliver **at-least-once**, so the same event can arrive twice (e.g. email sent twice). | Store each processed `eventId`; skip an event already seen. Processing twice = same result. |
| **Transactional Outbox** | Saving to the DB and publishing to Kafka are two separate systems. One can succeed while the other fails ("dual write"). | Write the event into an `outbox` table in the **same DB transaction** as the data. A relay process then publishes it to Kafka. |
| **Dead Letter Queue (DLQ)** | An event that always fails (bad data, bug) is retried forever and blocks the events behind it. | After N retries, move it to a separate DLQ for inspection and replay later. |
| **Ordering** | Kafka guarantees order only **within one partition**. `OrderCancelled` could be processed before `OrderPlaced`. | Use `orderId` as the message key, so all events for one order go to the same partition. |

**Choreography vs Orchestration** (two ways to run a multi-step workflow / Saga):

| | Choreography | Orchestration |
|---|--------------|---------------|
| **How** | Each service reacts to events and publishes its own. No central brain. | A central coordinator (Saga orchestrator) tells each service what to do next. |
| **Analogy** | Dancers who each know their own moves | An orchestra following one conductor |
| **Pros** | Loose coupling, no single point of control | The whole flow is visible in one place; easier to debug and change |
| **Cons** | Hard to see the full flow as the number of steps grows | The orchestrator is extra code and can become a bottleneck |
| **Use for** | Simple flows with few steps | Complex flows with many steps and compensations |

**Use when:** Many consumers react to the same thing, workflows can be asynchronous, you need to absorb spikes.
**Avoid when:** The user needs an immediate, strongly consistent answer (e.g. "is this username taken?"), or the system is small.

---

## 6. Hexagonal, Onion, and Clean Architecture

![Clean architecture rings and hexagonal ports and adapters](./images/06-hexagonal-onion-clean.svg)

These three are **the same core idea** with different names and drawings. They describe how to structure the inside of **one** app or service.

**Core idea — the Dependency Rule:** Business logic sits in the **centre** and knows nothing about frameworks, databases, UI or network. **Source-code dependencies point inward only.** The outside depends on the inside, never the reverse. This is achieved with **Dependency Inversion**: the core defines interfaces, the outer layers implement them.

**Analogy:** A laptop (core) with standard ports (USB-C). It doesn't care whether you plug in a Dell or Apple monitor — any device that fits the port works. You can replace the monitor without opening the laptop.

| Name | Author / year | How it's drawn |
|------|---------------|----------------|
| **Hexagonal (Ports & Adapters)** | Alistair Cockburn, 2005 | Core in a hexagon. **Ports** = interfaces owned by the core. **Adapters** = implementations at the edge. *Driving* adapters call in (REST controller, UI); *driven* adapters are called by the core (DB, email, payment gateway). |
| **Onion** | Jeffrey Palermo, 2008 | Concentric rings: Domain Model → Domain Services → Application Services → outer ring (UI, Infrastructure, Tests). |
| **Clean** | Robert C. Martin, 2012 | Rings: **Entities** → **Use Cases** → **Interface Adapters** (controllers, presenters, gateways) → **Frameworks & Drivers** (DB, web, UI). |

**Spring Boot example:**
```java
// Core (inside) — defines the port
interface OrderRepository { void save(Order o); }
class PlaceOrderUseCase {
    private final OrderRepository repo;          // depends on interface, not JPA
    PlaceOrderUseCase(OrderRepository repo) { this.repo = repo; }
}
// Adapter (outside) — implements the port
@Repository class JpaOrderRepository implements OrderRepository { ... }
```

**iOS example:** `FetchProfileUseCase` depends on a `ProfileRepository` **protocol**; `RemoteProfileRepository` (URLSession) and `MockProfileRepository` (tests) implement it. The ViewModel calls the use case.

**Pros:** Business logic is testable without DB/network; can swap frameworks (e.g. Core Data → SwiftData) without touching the core.
**Cons:** More files, interfaces and mapping between layers. Overkill for simple CRUD apps.

> **Interview line:** "All three enforce the dependency rule: dependencies point toward the domain. The practical test is — can I unit-test my business logic without a database, network, or UI framework?"

---

## 7. CQRS (Command Query Responsibility Segregation)

![CQRS: command side writes, projector syncs, query side reads](./images/07-cqrs.svg)

**What:** Split the system into two sides:
- **Command side (writes):** changes state (`PlaceOrder`, `CancelOrder`). Uses a model designed for **business rules and validation**.
- **Query side (reads):** returns data, **no side effects**. Uses a model designed for **fast reading** (often denormalised, pre-joined).

It grew from **CQS** (Bertrand Meyer): a method should either change state *or* return data, not both. CQRS applies it at the architecture level (Greg Young).

**Analogy:** A library. The back office (writes) catalogues new books with strict rules. The front desk (reads) has a simple, fast search index. The index updates a little after a new book is catalogued.

**Problem it solves:** Reads and writes usually have very different needs. Most systems read far more than they write (e.g. 100:1). One model optimised for both ends up good at neither.

**Levels of CQRS:**
```
Level 1: Same database, separate code models for read and write   (simple, consistent)
Level 2: Write DB ──(events / replication)──► Read DB / Read Replica / Elasticsearch
         (read side scales separately, but is eventually consistent)
```
- Often paired with **Event Sourcing** (store every event instead of current state), but CQRS does **not** require it.

**Use when:** Heavy read/write imbalance, complex domain, read screens need very different shapes than write models (dashboards, search).
**Avoid when:** Simple CRUD — it doubles the models for no benefit.
**Cost:** With separate stores, the read side is **eventually consistent** (a user may not see their own update instantly → handle "read-your-own-writes").

---

## 8. LLM Integration: Zero-Token Architecture (Rules-first, LLM as fallback)

![Rules engine first, LLM fallback, validated rules loop back](./images/08-zero-token-llm.svg)

**Goal:** Classify every order (e.g. "electronics / fragile / high-value") without paying LLM tokens for every single event.

**How it actually works (corrected):** The rules **do not get sent to the LLM**. The rules run **on their own, in normal code** — that's why they cost **zero tokens**. The LLM is only called when no rule matches.

```
OrderPlaced event (Kafka)
        │
        ▼
 Rules Engine (regex, keyword lists, lookup tables)  ──match──► Classification   (0 tokens, ~1 ms)
        │ no match
        ▼
       LLM  ──► Classification
        │
        └──► Propose a new rule from this answer ──(validated/reviewed)──► added to Rules Engine
```
- Over time, the rules cover more cases, so LLM calls (and cost) **trend towards zero**.
- **The LLM only solves edge cases**, and each edge case it solves teaches the rules engine.

**Benefits:** Huge cost reduction, faster (no network call for most events), deterministic and auditable results for known cases.
**Risks:** A bad LLM-generated rule is then applied to **every** future order → **validate new rules** (tests, human review, confidence threshold). Rules can go stale as data changes → monitor rule hit rate and accuracy.

> **General principle:** Use the cheapest deterministic method first; escalate to the expensive, non-deterministic one only when needed. (Same idea as a cache in front of a database.)

---

## 9. Agent Architecture (example: Claude Code)

![Agent loop: build context, call model, permission check, run tools, repeat](./images/09-agent-loop.svg)

**What:** An AI agent is basically a **`while` loop**:
```
while true:
    context  = build_context()          # system prompt + memory + history + user prompt
    response = call_model(context)
    if response has no tool calls: break # model gave its final answer
    results  = run_tools(response.tool_calls)   # after permission checks
    history.append(response, results)
```

**Important detail:** The **model never runs tools itself**. It only *asks* for a tool call (e.g. "read file X"). The **harness** (the program around the model) checks permissions, runs the tool, and feeds the result back into the next loop.

**What gets built into the context window on every call:**
1. System prompt (rules, tool definitions)
2. Memory files — `CLAUDE.md` (project instructions) + `MEMORY.md` (saved facts)
3. Skills — only **names/descriptions** are loaded; the full skill body is loaded **on demand** (saves context)
4. Conversation history + tool results
5. The latest user prompt

**Session state** also includes: todo list, tool definitions, skills, MCP servers (external tool connections), permissions.

**Key constraint — the context window is finite.** When the conversation gets too long, older parts are **summarised (compacted)**. That's why loading skill bodies on demand and keeping tool outputs short matter.

**Risks:** Infinite loops (need step limits), cost per loop, unsafe tool actions (need permissions/sandbox), context overflow.

---

## 10. Multi-agent: Supervisor Model

![Supervisor agent delegating to research, coding and review sub-agents](./images/10-supervisor-multi-agent.svg)

**What:** One **Supervisor agent** receives the task, breaks it down, and **delegates** to **specialised sub-agents** (Research agent, Coding agent, Review agent). Each sub-agent has a **narrow prompt, limited tools, and its own small context**, and returns a **summary** back to the supervisor.

```
                 Supervisor (plans, routes, combines results)
                /            |              \
     Research agent     Coding agent     Review agent
     (web search)       (edit files)     (read-only)
```

**Analogy:** A project manager who doesn't write code but assigns work to specialists and combines their results.

**Why not one big agent?** If every specialised instruction and tool is put into one agent, its context becomes crowded → **context dilution**: it follows instructions less reliably and picks the wrong tools. Sub-agents keep each context small and focused, and their intermediate work (e.g. 50 search results) never fills the supervisor's context — only the summary does.

**Costs:** More total tokens, more latency, and information can be **lost in hand-off** (sub-agent summary misses something important). Errors in one sub-agent propagate.

**Other topologies:** single agent with tools (start here), sequential pipeline (A → B → C), hierarchical (supervisors of supervisors), parallel fan-out.

> **Interview line:** "Start with a single agent. Split into a supervisor + sub-agents only when the tool set or context grows too large for one agent to stay accurate."

---

## 11. Microkernel Architecture (Plug-in Architecture)

![Plug-in architecture and monolithic vs microkernel OS kernels](./images/11-microkernel.svg)

**What:** A **small, stable core system** that provides only the minimum features, plus **plug-ins** that add functionality. Plug-ins connect through a well-defined **plug-in contract** (interface) and a **registry** so the core can discover them.

**Analogy:** A smartphone OS (core) plus apps (plug-ins). The phone works without any extra apps; each app adds a feature through the OS's defined APIs.

**Software examples:** VS Code / Eclipse / IntelliJ (extensions), web browsers (extensions), Jenkins (plugins), payment systems with one plug-in per payment provider, insurance rule engines with one plug-in per region.

**Operating-system meaning (corrected):**
- **Linux is NOT a microkernel** — it is a **monolithic kernel** (drivers, file systems, networking all run in kernel space). Its *loadable kernel modules* are plug-in-like, but they still run inside the kernel.
- True microkernels: **QNX, MINIX 3, seL4** — only scheduling, memory and IPC in the kernel; drivers run as separate user-space processes.
- **macOS / iOS (XNU)** is a **hybrid** kernel: Mach microkernel + BSD layer in the same kernel space.
- OS trade-off: microkernels are more fault-isolated and secure, but slower because of extra message passing (IPC) between components.

**Pros:** Easy to extend without changing the core; features can be added/removed per customer; core stays stable and well-tested.
**Cons:** Designing a plug-in contract that stays **backward compatible** is hard; a badly written plug-in can still hurt performance or stability unless isolated.

**iOS link:** App Extensions (widgets, share extensions, keyboards) are a plug-in model — the OS is the core, extensions follow a fixed contract.

---

## Common Traps (things interviewers catch)

1. **Tier ≠ layer.** Tier = deployment unit; layer = code organisation.
2. **MVC ≠ the whole architecture.** It's a presentation pattern.
3. **CAP is about network partitions**, not latency. Latency vs consistency is **PACELC**.
4. **Microservices are not automatically better.** They trade code complexity for operational and distributed-data complexity.
5. **Microservices without database-per-service** = a "distributed monolith" (worst of both worlds).
6. **EDA gives eventual consistency** and makes tracing **harder**, not easier.
7. **Consumers must be idempotent** — delivery is usually at-least-once.
8. **CQRS does not require Event Sourcing.**
9. **Hexagonal, Onion and Clean are the same dependency-rule idea.**
10. **Zero-token rules run in code, not in the LLM prompt.**
11. **Linux is monolithic, not a microkernel.**

---

## Self-Test (answer aloud, then expand to check)

<details><summary>1. When would you choose a modular monolith over microservices?</summary>
Small/medium team, domain still changing, no need for independent scaling or deployment yet. You keep simple deployment and ACID transactions, and can extract services later along the module boundaries.
</details>

<details><summary>2. How do you keep data consistent across microservices without a distributed transaction?</summary>
Saga pattern — a sequence of local transactions; if a step fails, run compensating actions (e.g. refund payment). Combine with the transactional outbox and idempotent consumers.
</details>

<details><summary>3. What is the difference between an API Gateway and a BFF?</summary>
Gateway = one generic entry point handling cross-cutting concerns (auth, rate limiting, TLS, routing). BFF = one backend per client type that aggregates and shapes data for that client. They are often used together: Client → Gateway → BFF → services.
</details>

<details><summary>4. A user places an order but the order list doesn't show it immediately. Which patterns might cause this, and how do you fix the UX?</summary>
EDA / CQRS with a separate read store → eventual consistency. Fix: optimistic UI update on the client, read-your-own-writes (read from write side for the creator), or show a "processing" state.
</details>

<details><summary>5. How does a request ID help debug a mobile bug in a microservices system?</summary>
The app (or gateway) generates a trace ID, passes it in a header through every service and into event metadata; all logs include it, so one search shows the full path and the failing service.
</details>

<details><summary>6. Why is it called "zero-token"?</summary>
Known cases are classified by deterministic rules in code, costing no LLM tokens. Only unmatched cases go to the LLM, and its answers become new rules — so token usage trends to zero.
</details>

<details><summary>7. Why use sub-agents instead of one agent with every tool?</summary>
To avoid context dilution: each sub-agent has a small, focused context and tool set, and only returns a summary to the supervisor. Cost: more tokens, latency, and hand-off information loss.
</details>

<details><summary>8. Give a non-OS example of microkernel architecture.</summary>
VS Code: a small core editor plus extensions registered through a defined extension API.
</details>

<details><summary>9. What is the difference between a tier and a layer? How many of each does a classic Spring MVC monolith have?</summary>
A tier is a separately deployed unit (its own process or machine). A layer is a logical way of organising code. A classic Spring MVC monolith has 3 layers (presentation, business, data access) but only 2 tiers (app server + database).
</details>

<details><summary>10. Your team says "we use microservices", but every service reads and writes the same shared database. What is the problem?</summary>
It is a "distributed monolith". Services are coupled through the shared schema: one team's table change can break other services, and they cannot deploy or scale independently. You get the network cost of microservices without the independence. Fix: database per service, and share data only through APIs or events.
</details>

<details><summary>11. Someone says: "CAP theorem means microservices trade latency for consistency." Correct them.</summary>
CAP only applies during a network partition: the system must choose Consistency or Availability. The latency vs consistency trade-off during normal operation comes from PACELC (if Partition: A or C; Else: Latency or Consistency).
</details>

<details><summary>12. When would you pick REST, GraphQL or gRPC?</summary>
REST: the default for public and client APIs, simple and easy to cache over HTTP. GraphQL: many different clients that each need different data shapes from one endpoint. gRPC: fast, strongly typed service-to-service calls inside the backend (binary Protobuf over HTTP/2, supports streaming).
</details>

<details><summary>13. How would you migrate a large monolith to microservices without a big-bang rewrite?</summary>
Strangler Fig pattern. Put a gateway or proxy in front of the monolith, extract one feature (ideally an already well-separated module) into a new service, route its traffic to the new service, and repeat until the monolith is gone or small. Each step is small and can be rolled back.
</details>

<details><summary>14. The API Gateway goes down and the whole system is unreachable. What went wrong in the design?</summary>
The gateway was a single point of failure. Run several gateway instances behind a load balancer, keep the gateway stateless, and keep business logic out of it so it stays simple and fast.
</details>

<details><summary>15. A customer received the same "Order confirmed" email twice. Why, and how do you fix it?</summary>
Brokers deliver events at-least-once, so the Email consumer processed the same OrderPlaced event twice (e.g. it crashed before committing its offset). Make the consumer idempotent: store each processed eventId and skip events already seen.
</details>

<details><summary>16. The Orders Service saves an order in the database, but the OrderPlaced event never reaches Kafka. What is this problem called and how do you fix it?</summary>
The dual-write problem: the DB write and the Kafka publish are two separate systems, so one can succeed while the other fails. Fix with the Transactional Outbox: write the event into an outbox table in the same DB transaction as the order, and a relay process publishes it to Kafka afterwards.
</details>

<details><summary>17. Why might OrderCancelled be processed before OrderPlaced in Kafka, and how do you prevent it?</summary>
Kafka only guarantees order within a single partition. If the two events go to different partitions, consumers can process them in any order. Use orderId as the message key so all events for one order go to the same partition.
</details>

<details><summary>18. When should you NOT use CQRS?</summary>
For simple CRUD apps where reads and writes look the same. CQRS doubles the number of models, and with a separate read store it adds eventual consistency. Use it only when read and write needs are very different (heavy read load, dashboards, search).
</details>

<details><summary>19. In Hexagonal Architecture, what is a port and what is an adapter? Give one Spring Boot and one iOS example.</summary>
A port is an interface owned by the core business logic. An adapter is an implementation of that port at the edge. Spring Boot: OrderRepository (port) implemented by JpaOrderRepository (adapter). iOS: ProfileRepository protocol (port) implemented by RemoteProfileRepository using URLSession, or by MockProfileRepository in tests (adapters).
</details>

<details><summary>20. How do you know if your Clean Architecture is actually working?</summary>
You can unit-test your business logic (use cases, entities) without a database, network or UI framework, and you can swap a framework (e.g. Core Data to SwiftData, or one REST client for another) without changing the core. If the core imports framework code, the dependency rule is broken.
</details>

<details><summary>21. In the zero-token design, the LLM suggested a wrong rule and now hundreds of orders are misclassified. How should the design have prevented this?</summary>
LLM-generated rules must be validated before going live: test them against known labelled orders, require a confidence threshold, and/or human review. Also monitor each rule's hit rate and accuracy so a bad rule is detected and rolled back quickly.
</details>

<details><summary>22. In an agent loop, who actually runs the tools: the model or the harness? Why does it matter?</summary>
The harness. The model only requests a tool call; the harness checks permissions, runs the tool, and returns the result to the model in the next loop. This is where safety lives: permissions, sandboxing and step limits are enforced by the harness, not trusted to the model.
</details>

<details><summary>23. Is Linux a microkernel? Is iOS?</summary>
No. Linux is a monolithic kernel (drivers and file systems run in kernel space); loadable kernel modules are plug-in-like but still run inside the kernel. iOS and macOS use XNU, a hybrid kernel (Mach microkernel + BSD layer in the same kernel space). True microkernels are QNX, MINIX 3 and seL4.
</details>

<details><summary>24. Your iOS app makes 6 API calls to render the Home screen and is slow on mobile networks. What architecture change would you propose?</summary>
Add a Mobile BFF with one endpoint that returns all the data the Home screen needs, shaped for mobile. The BFF calls the downstream services in parallel on the fast server network, so the app makes one round trip instead of six and receives a smaller payload.
</details>
