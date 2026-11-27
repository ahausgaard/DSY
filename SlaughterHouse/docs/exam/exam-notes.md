# Exam notes – where each question lives in the SlaughterHouse code

Maps the 9 questions in `DSY-Exam Questions-A26.docx` to the theory in `PRO3_11Summary.pdf` (slide numbers in brackets) and to concrete code in this repo. Paths are relative to this file.

The exam format (slides 2–3): you talk first, then the examiner asks *"How did you use this / how could you have used this / what else could you have done"*. Each section below therefore ends with **"what else could I have done"** talking points.

## Coverage at a glance

| # | Topic | Covered in SlaughterHouse? |
|---|-------|----------------------------|
| 1 | Distributed systems | ✅ Yes, through the C4 diagrams and the overall architecture |
| 2 | REST | ✅ Yes, the three REST controllers |
| 3 | gRPC | ✅ Yes, `traceability.proto` and `TraceabilityEndpoint` |
| 4 | Indirect communication | ✅ Yes, the stations publish to RabbitMQ |
| 5 | Middleware / IoC / DI | ✅ Yes, Spring, RabbitMQ, JPA and gRPC |
| 6 | Contract vs convention | ✅ Yes: REST and AMQP JSON (convention) vs gRPC (contract) |
| 7 | **Peer-to-peer** | ❌ **No code.** The project is client-server/broker. The question only asks you to *compare* it with your assignment, so prepare the comparison. |
| 8 | **Distributed transactions** | ⚠️ **Only local transactions.** There are `@Transactional` and row locks against one PostgreSQL database, but no transaction spans two resources and there is no 2PC. You must explain 2PC from theory. |
| 9 | Inter-service communication | ✅ Yes: synchronous (REST/gRPC) and asynchronous (AMQP) |

> **Gaps:** **7 (Peer-to-peer)** has no code at all. **8 (Distributed transactions)** only has single-database ACID transactions, no 2PC. Of the two, 8 is the bigger risk: question 7 is built around comparing P2P with your assignment, but question 8 expects you to explain how 2PC works, and you have nothing of your own to show for it. (`managing-transactions/` next to this repo is the Spring "Managing Transactions" guide. It is also local `@Transactional` on one database, not distributed.)

---

## 1. Distributed systems

**Theory:** definition, *components on networked computers that communicate and coordinate only by passing messages* (slide 4). CAP (5), challenges (6), transparencies (7), architectures: client-server (8), 3-tier (9), P2P (10), microservices (11). C4 diagrams (13–16).

**In the code**
- **C4 diagrams:** [task4-containerDiagram.puml](../task4-containerDiagram.puml) (current architecture), [task4-componentDiagram.puml](../task4-componentDiagram.puml), and the older task 3.5 context/container/component diagrams plus PNGs in `docs/`.
- **Architecture = client-server + 3-tier + broker:**
  - Presentation tier: the console stations ([ReceptionStation](../../src/main/java/slaughterhouse/station/ReceptionStation.java), [CuttingStation](../../src/main/java/slaughterhouse/station/CuttingStation.java), [PackingStation](../../src/main/java/slaughterhouse/station/PackingStation.java)) and the gRPC/REST clients
  - Logic tier: the `service` package ([RegistrationService](../../src/main/java/slaughterhouse/service/RegistrationService.java), [CuttingService](../../src/main/java/slaughterhouse/service/CuttingService.java), [PackingService](../../src/main/java/slaughterhouse/service/PackingService.java), [TraceabilityService](../../src/main/java/slaughterhouse/service/TraceabilityService.java))
  - Persistence tier: the `persistence` package plus PostgreSQL ([schema.sql](../../src/main/resources/db/schema.sql))
  - The server is the only container that talks to the database (stated in the container diagram).
- **CAP / failure handling:** the stations favour **availability**. They keep working while the server is down because messages wait in the queue. [CuttingRecord](../../src/main/java/slaughterhouse/station/CuttingRecord.java) does local checks "without asking the server, which may be down", and the server is "the final word". This is eventual consistency, a good CAP example to bring up.
- **Heterogeneity / openness:** gRPC with a `.proto` lets a client in any language (e.g. a supermarket's system) do traceability lookups.

**What else could I have done:** split into microservices (one per station plus a traceability service, slides 41–44). Discuss the pros (independent deploy, fault isolation) and cons (more communication, data consistency is harder, which leads into question 8).

---

## 2. REST

**Theory:** request-reply over HTTP, resources as URIs, HTTP methods, status codes, stateless, uniform interface (32–37). HATEOAS/HAL (38–40).

**In the code**
- [RegistrationController](../../src/main/java/slaughterhouse/api/rest/RegistrationController.java): `@RestController @RequestMapping("/animals")`
  - `POST /animals` returns **201 Created** plus a `Location` (via `ResponseEntity.created(...)`), or **200** if the animal already existed (an idempotent resend)
  - `GET /animals/{animalId}` gets one resource
  - `GET /animals?farm=…` and `GET /animals?date=…` filter with query parameters (slide 36, *"GET /friend?city=Horsens"*)
- [CuttingController](../../src/main/java/slaughterhouse/api/rest/CuttingController.java) handles `/trays` and `/parts`, and [PackingController](../../src/main/java/slaughterhouse/api/rest/PackingController.java) handles products.
- **Status codes:** [RestExceptionHandler](../../src/main/java/slaughterhouse/api/rest/RestExceptionHandler.java) maps `NotFoundException` to **404** and `RuleViolationException` to **409 Conflict** (matches the table on slide 35).
- **DTOs and marshalling to JSON:** the `api/rest/dto` records, e.g. [RegisterAnimalRequest](../../src/main/java/slaughterhouse/api/rest/dto/RegisterAnimalRequest.java), with Bean Validation (`@NotNull`, `@Positive`, triggered by `@Valid`). This links to the DTO slide (28).
- **Stateless:** no sessions. Every request carries the client-generated ids it needs.
- **Tests:** `RegistrationControllerTest`, `CuttingControllerTest` and `PackingControllerTest` in `src/test/.../api/rest`. Manual tests are in the Postman collection under `DSY/postman/`.

**Be ready to discuss**
- `POST /trays/{trayId}/close` is an **operation embedded in the URL**, which is one of the "typical violations" (slide 37). The RESTful alternative is `PATCH /trays/{trayId}` with `{ "closedAt": … }`. Be able to defend or criticise your choice.
- Creating with `POST` but a **client-chosen id** is close to what `PUT /animals/{id}` means (slide 35: PUT creates or overwrites a known id). Why did you choose POST?
- No HATEOAS/HAL links. You could add them with Spring HATEOAS (`_links`), at the cost of complexity ("overkill", slide 39).

---

## 3. gRPC

**Theory:** RPC with an IDL, code generation for client and server (20–21). Protocol Buffers: compact binary, fields identified by position, `message` and `service` (22–24).

**In the code**
- **IDL:** [traceability.proto](../../src/main/proto/traceability.proto). It has a `service TraceabilityService` with 4 `rpc`s, and `message`s with numbered fields (`string animal_id = 1;`). `repeated string animal_ids` is used for lists.
- **Code generation:** the `protobuf-maven-plugin` with `protoc-gen-grpc-java` in [pom.xml](../../pom.xml) generates `slaughterhouse.proto.*` (`option java_package`) at build time.
- **Server side:** [TraceabilityEndpoint](../../src/main/java/slaughterhouse/api/grpc/TraceabilityEndpoint.java)
  - `@GrpcService` and `extends TraceabilityServiceGrpc.TraceabilityServiceImplBase`, the generated base class
  - Replies go through the `StreamObserver`: `onNext` then `onCompleted`, or `onError` on failure
  - Errors map to gRPC status codes (`Status.NOT_FOUND`, `Status.INVALID_ARGUMENT`) instead of HTTP codes
  - Port 9090 (`spring.grpc.server.port` in [application.properties](../../src/main/resources/application.properties))
- **Mapping domain objects to messages:** [MessageMapper](../../src/main/java/slaughterhouse/api/grpc/MessageMapper.java) uses the generated builders (`AnimalReply.newBuilder()...build()`). The domain stays separate from the wire format (slide 25: "focus on the domain model").
- **Client side:** [TraceabilityGrpcIntegrationTest](../../src/test/java/slaughterhouse/api/grpc/TraceabilityGrpcIntegrationTest.java) builds a `TraceabilityServiceBlockingStub` with `newBlockingStub(...)`, which is the generated client proxy.
- **Why gRPC here:** traceability/recall is queried by *external* parties (the quality manager, distributors), so a strict contract that works in any language makes sense.

**What else could I have done:** server streaming (`returns (stream ProductReply)`) for large recall result sets, or an async/future stub instead of the blocking one.

---

## 4. Indirect communication

**Theory:** an intermediary, so components are not directly coupled (45). **Space uncoupling** means the sender and receiver don't know each other's identity. **Time uncoupling** means they don't have to be alive at the same time (46). Group communication, publish-subscribe, message queues (47–51), the AMQP model, exchange types, RabbitMQ API (52–57).

**In the code**
- **Why:** the stations must keep working when the server is down (a production line can't stop). See the comments in [StationConnection](../../src/main/java/slaughterhouse/station/StationConnection.java): *"The station never waits for the server; the queue holds its messages until the server takes them"*.
- **Producer (raw RabbitMQ client API, slide 57):** in `StationConnection`
  - `ConnectionFactory`, `newConnection()`, `createChannel()`
  - `queueDeclare(Queues.REGISTRATIONS, true, false, false, null)` declares a **durable** queue
  - `basicPublish("", Queues.REGISTRATIONS, MessageProperties.PERSISTENT_TEXT_PLAIN, …)` publishes to the **default direct exchange `""`** with the queue name as routing key (slide 57)
- **Consumer (Spring AMQP):** [StationListener](../../src/main/java/slaughterhouse/api/amqp/StationListener.java) uses `@RabbitListener(queuesToDeclare = @Queue(Queues.REGISTRATIONS))`. Spring calls `onMessage` for you (link to IoC in question 5).
- **Time uncoupling:** a durable queue, persistent messages, and `queuesToDeclare` on both sides, so either can start first. The station and server never need to run at the same time.
- **Space uncoupling:** the station only knows the queue name ([Queues](../../src/main/java/slaughterhouse/messaging/Queues.java)), never the server's host or port. The server doesn't know which station sent a message.
- **Ordering:** a **single queue** for all stations keeps "tray closed" ahead of "product packed" (comment in `Queues`). This is a design trade-off worth explaining.
- **Reliability:** the message is acked only after the listener returns (after the DB commit). `default-requeue-rejected=false` stops poison messages from looping forever. Idempotency comes from **station-generated UUIDs** plus the "already exists, return it" check in each service, so at-least-once delivery is safe.
- **Container diagram:** dashed arrows are *indirect/async*, solid arrows are *direct/sync* (legend in `task4-containerDiagram.puml`).

**What else could I have done:** use a named **topic** or **fanout exchange** (slides 53–56) so new subscribers (e.g. a statistics or label-printing service) can receive "product packed" events without changing the stations. That is true publish-subscribe instead of a point-to-point queue.

---

## 5. Middleware, IoC and DI

**Theory:** middleware is the layer between the application and the OS that handles communication (12). DI means injecting dependencies through an interface or constructor instead of `new` (29). Components/beans (30). IoC, "Don't call us, we'll call you", with Spring as the IoC container (31).

**In the code**
- **Middleware in use:** Spring Boot (web MVC, gRPC server starter, AMQP), RabbitMQ (message-oriented middleware), JPA/Hibernate (object-relational middleware, hiding the DBMS), and the gRPC runtime plus protobuf (RPC middleware). See dependencies in [pom.xml](../../pom.xml).
- **Constructor injection everywhere:**
  - `RegistrationController(RegistrationService registrationService)`
  - `StationListener(RegistrationService, CuttingService, PackingService)`
  - `CuttingService(AnimalRepository, PartTypeRepository, PartRepository, TrayRepository)`
  - No `new` of collaborators. Spring builds the object graph, which is exactly slide 29's class B taking `iA` in its constructor.
- **Programming to interfaces:** the repositories (e.g. [AnimalRepository](../../src/main/java/slaughterhouse/persistence/AnimalRepository.java), `extends JpaRepository<Animal, UUID>`) are **interfaces only**. Spring generates the implementation at runtime and injects it. Derived queries like `findByDeliveryFarmCvr` show convention over code.
- **IoC ("we'll call you"):** you never call `registerAnimal` from a `main` loop yourself.
  - `@RestController` and `@PostMapping`: Spring calls the method when an HTTP request arrives
  - `@GrpcService`: Spring calls `getAnimal(...)` when an RPC arrives
  - `@RabbitListener`: Spring calls `onMessage(...)` when a message arrives
  - `@RestControllerAdvice` / `@ExceptionHandler`: Spring calls the handler when an exception escapes
  - `@Transactional`: Spring wraps the method in begin/commit/rollback through a proxy
- **Contrast for the exam:** the **stations are not IoC**. [ReceptionStation](../../src/main/java/slaughterhouse/station/ReceptionStation.java) has its own `main` and `while (true)` loop and calls `new StationConnection(...)` itself. This is a nice side-by-side example of "I call the library" vs "the framework calls me".
- **DI in tests:** the service tests (`CuttingServiceTest`, etc.) can pass mock repositories straight into the constructor. That is the payoff of DI.

---

## 6. Contract-based vs convention-based communication

**Theory:** convention-based means developers agree on a standard, but nothing verifies it (sockets, REST). Contract-based means a shared IDL that both sides are generated or checked from (RMI, gRPC, …) (19–21).

**In the code: both forms side by side**
- **Contract:** [traceability.proto](../../src/main/proto/traceability.proto). Client and server stubs are generated from the same file, so a wrong field type or missing rpc is a **compile error**.
- **Convention, REST:** URLs such as `/animals/{id}`, JSON field names from the DTO records, and the meaning of status codes (404/409) are agreed by convention. Nothing stops a client from posting `"liveWeight"` instead of `"liveWeightKg"` until it fails at runtime (Bean Validation catches some of it).
- **Convention, AMQP:** the stations and server agree on JSON messages through [StationMessage](../../src/main/java/slaughterhouse/messaging/StationMessage.java) (`@JsonTypeInfo` with an `"@type"` name) and [MessageJson](../../src/main/java/slaughterhouse/messaging/MessageJson.java).
  - Point to discuss: you **mitigated** the convention problem by **sharing Java types** (`Queues.REGISTRATIONS`, the `StationMessage` records) between station and server. Comment in `Queues`: *"so the two sides can't disagree"*. This only works because both are Java in the same codebase; a Python station would get no help.
  - The weak spot is in `AnimalRegistered` and `ReceptionStation`: `species` is a `String` that "must match the server's domain.Species" (`Species.valueOf`). That is a pure convention, unchecked until runtime.
- **Why contract here:** external partners do traceability lookups, so a versioned, typed, language-neutral contract is worth the extra tooling.

**What else could I have done:** add an OpenAPI spec for REST (a contract for a convention-based technology), or use protobuf/Avro for the AMQP payloads too.

---

## 7. Peer-to-peer ❌ (no code: prepare a comparison)

**Theory (58–62):** every host has the same functionality and they communicate directly. Pros: no bottleneck, scales, resilient. Cons: payment and addressing are hard, ids are random GUIDs. Routing overlays, flooding, hot-potato, tree (DNS), circular (Pastry, O(log n)).

**Comparison with SlaughterHouse:**
- SlaughterHouse is the opposite: **one central server and one central broker**. The stations are thin clients with different roles, so they are **not peers with the same functionality**. The server and RabbitMQ are both a bottleneck and a single point of failure.
- **One thing that is P2P-like:** ids are **randomly generated UUIDs** made at the edge (`UUID.randomUUID()` in the stations), the same idea as random GUIDs in P2P (slide 58). Stations don't need a central id authority, so they can work offline.
- Why P2P would be a bad fit: the domain needs **one authoritative, consistent record** for food-safety recalls (traceability), which is hard without a central store. The trust and validation rules in `CuttingService` and `PackingService` would have to be replicated and agreed on.
- Where P2P *could* fit: several slaughterhouses sharing traceability data with each other without one owner (a federated or ledger-like setup), with lookup by animal GUID through something like Pastry routing.

---

## 8. Distributed transactions ⚠️ (only local transactions in the code)

**Theory (63–67):** a transaction is a set of reads and writes that ends in COMMIT or ABORT. **ACID**. Concurrency problems: lost update, inconsistent read, dirty read, premature write. Read/write locks, two-phase *locking*. A naive distributed commit is unsafe. **Two-phase commit**: CanYouCommit → Yes/No → DoCommit → HaveCommitted (+ GetStatus), and the uncertain state if the coordinator fails.

**What you *can* show (local ACID):**
- **Atomicity/consistency:** `@Service @Transactional` on [CuttingService](../../src/main/java/slaughterhouse/service/CuttingService.java), [PackingService](../../src/main/java/slaughterhouse/service/PackingService.java) and [RegistrationService](../../src/main/java/slaughterhouse/service/RegistrationService.java). In `registerPart`, `tray.addWeight(...)` and `partRepository.save(...)` commit together, or both roll back when a `RuleViolationException` is thrown.
- **Isolation, preventing a lost update (slide 64):** `findByIdForUpdate` in [TrayRepository](../../src/main/java/slaughterhouse/persistence/TrayRepository.java) uses `@Lock(LockModeType.PESSIMISTIC_WRITE)`, a write (exclusive) lock held **until commit** (slide 65: "keep all locks until abort/commit"). Without it, two parts arriving at once could both pass the `hasRoomFor` weight check.
- **Durability:** PostgreSQL. Also durable queues and persistent messages in RabbitMQ.
- `@Transactional(readOnly = true)` on the getters.

**Where it *would* become distributed, which is the interesting exam point:**
- `StationListener` touches **two resources**: it consumes from RabbitMQ and writes to PostgreSQL. You did **not** use 2PC/XA across them. Instead:
  1. the DB transaction commits,
  2. then Spring acks the message.
  3. If the server crashes between 1 and 2, the message is redelivered and the **idempotent** check (an existing id returns `created = false`) makes the second delivery harmless.
- This is the standard *alternative* to 2PC: at-least-once delivery plus idempotent consumers. You should be able to explain **why** (2PC blocks, needs XA support, and the coordinator is a single point of failure that can leave participants in an uncertain state) and **how 2PC would look** with the DB and broker as participants.

**What else could I have done:** split into microservices with a database each (e.g. traceability separately). Packing a product would then span two databases, and you'd need 2PC or a saga with compensating actions.

---

## 9. Inter-service communication

**Theory:** combine questions 2–4. Synchronous request-reply (REST, gRPC) vs asynchronous/indirect (message queues, publish-subscribe), and how each fits client-server, 3-tier, microservices and P2P.

**In the code: all three styles in one system**

| Style | Where | Why chosen |
|-------|-------|------------|
| Async, indirect (AMQP) | Stations to RabbitMQ to the server: `StationConnection.publish` and `StationListener.onMessage` | Stations must not stop when the server is down. Gives time and space uncoupling. |
| Sync request-reply (gRPC) | Quality manager / distributor to the server: `TraceabilityEndpoint` | A recall needs an answer *now*. Strict contract for external parties. |
| Sync request-reply (REST/HTTP+JSON) | `RegistrationController`, `CuttingController`, `PackingController` | Simple, human-testable (Postman), universal. The same services sit behind it as behind AMQP. |
| In-process | Controllers, listener and endpoint all call the **same** service beans | One business-logic tier, several "API adapters" (`api/rest`, `api/grpc`, `api/amqp`). |

- Show the **same operation reached three ways:** `registerAnimal` is called from `RegistrationController.registerAnimal` (REST), from `StationListener.handle` in the `AnimalRegistered` case (AMQP), and the result is later readable through `TraceabilityEndpoint.getAnimal` (gRPC).
- The container diagram ([task4-containerDiagram.puml](../task4-containerDiagram.puml)) shows sync (solid) vs async (dashed) arrows.
- **Per architecture:**
  - 3-tier: logic tier to DB over JDBC/JPA
  - Client-server: the gRPC/REST clients
  - Microservices: if split, the services would talk over REST/gRPC (sync) or events over RabbitMQ (async, preferred for loose coupling)
  - P2P: direct host-to-host
