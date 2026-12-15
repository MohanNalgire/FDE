# System Design

> [← Data Structure](../Phase1/Data%20Structure.md) | [↑ FDE Index](../README.md) | [System architecture →](System%20architecture.md)

System design is the process of defining components, data flows, interfaces, and trade-offs to meet functional and non-functional requirements. For an FDE, system design means building solutions that are reliable, scalable, secure, and practical for customer environments.

## Learning outcomes

- Gather requirements and define system scope.
- Design scalable, reliable, and maintainable systems.
- Reason about trade-offs (consistency, latency, cost, complexity).
- Choose appropriate storage, communication, and infrastructure components.
- Communicate designs clearly with diagrams and APIs.

## Syllabus

### 1. System design fundamentals

#### 1.1 What system design covers
- Functional requirements (what the system does).
- Non-functional requirements (how well it does it).
- Architecture, components, data model, APIs, deployment, operations.

#### 1.2 Requirements and constraints
- Users, use cases, and core flows.
- Traffic estimates: QPS/RPS, peak load, read/write ratio.
- Data estimates: size per record, growth, retention.
- Latency, availability, consistency, durability targets.
- Budget, timeline, team skills, compliance.

#### 1.3 Back-of-the-envelope estimation
- Requests per second.
- Storage per day/month/year.
- Bandwidth.
- Cache size.
- Why estimates matter: they drive design choices.

### 2. Non-functional requirements (NFRs)

#### 2.1 Scalability
- Vertical scaling (scale up) vs horizontal scaling (scale out).
- Stateless vs stateful services.
- Bottleneck identification.

#### 2.2 Availability and reliability
- Availability targets (e.g., 99.9%).
- Redundancy and failover.
- Fault tolerance.
- Single point of failure (SPOF).

#### 2.3 Performance
- Latency vs throughput.
- p50/p95/p99 latency.
- Tail latency.

#### 2.4 Consistency and durability
- Strong vs eventual consistency.
- Data durability guarantees.
- Replication and quorum (intro).

#### 2.5 Security and compliance
- Authentication and authorization.
- Encryption in transit/at rest.
- Secrets management.
- Audit logs, PII, compliance awareness.

#### 2.6 Maintainability and observability
- Simplicity.
- Monitoring, logging, tracing, alerting.
- Operability and debugging.

### 3. High-level design process

1. Clarify requirements and constraints.
2. Define APIs and core data model.
3. Draw high-level architecture.
4. Deep dive into critical components.
5. Address scaling, reliability, and failure modes.
6. Discuss trade-offs and alternatives.

### 4. Networking and communication

#### 4.1 Network basics
- DNS.
- TCP vs UDP.
- HTTP/HTTPS.
- TLS basics.
- CDN.

#### 4.2 API styles
- REST, GraphQL, gRPC (see [API Types](../Phase3/API%20Types.md)).
- Request/response vs streaming.
- Idempotency.
- Pagination, filtering, versioning.

#### 4.3 Communication patterns
- Synchronous (HTTP/gRPC).
- Asynchronous (queues/events).
- Webhooks.
- WebSockets/SSE for real-time updates.

### 5. Load balancing and traffic management

- Load balancer role: distribute traffic, health checks.
- L4 vs L7 load balancing.
- Algorithms: round robin, least connections, weighted, hash-based.
- Reverse proxy.
- API gateway: auth, rate limiting, routing, aggregation.
- Rate limiting: token bucket, leaky bucket, fixed/sliding window.

### 6. Caching

#### 6.1 Why cache
- Reduce latency.
- Reduce load on database/service.
- Improve throughput.

#### 6.2 Cache layers
- Client/browser cache.
- CDN cache.
- Application/in-memory cache.
- Distributed cache (Redis/Memcached).

#### 6.3 Caching patterns
- Cache-aside (lazy loading).
- Read-through.
- Write-through.
- Write-back/write-behind.

#### 6.4 Cache concerns
- Cache invalidation.
- TTL (time to live).
- Eviction policies: LRU, LFU, FIFO.
- Cache stampede / thundering herd.
- Hot keys.

### 7. Data storage

#### 7.1 Database types

| Type | Examples | Best for |
|---|---|---|
| Relational (SQL) | PostgreSQL, MySQL | Structured data, transactions, joins |
| Document | MongoDB | Flexible JSON-like documents |
| Key-value | Redis, DynamoDB | Fast lookups, simple access |
| Wide-column | Cassandra | Large-scale writes, distributed data |
| Search | Elasticsearch | Full-text search, analytics |
| Object storage | S3 | Files, blobs, media |

#### 7.2 SQL vs NoSQL
- Schema and query flexibility.
- Transactions and consistency.
- Scaling model.
- Access patterns.

#### 7.3 Data modeling
- Entities and relationships.
- Normalization vs denormalization.
- Indexes.
- Primary keys, foreign keys.
- Partition keys (NoSQL).

#### 7.4 Indexing
- B-tree indexes.
- Composite indexes.
- Trade-off: faster reads, slower writes, more storage.

#### 7.5 Replication
- Leader-follower (primary-replica).
- Multi-leader (awareness).
- Leaderless (awareness).
- Read replicas.
- Replication lag.

#### 7.6 Partitioning/sharding
- Why shard: data/traffic beyond one node.
- Strategies: range, hash, directory.
- Hot partitions.
- Rebalancing.
- Cross-shard queries.

### 8. Consistency and distributed systems basics

- CAP theorem (practical understanding).
- ACID (SQL transactions).
- BASE (eventual consistency).
- Strong vs eventual consistency.
- Idempotency and retries.
- Distributed locks (awareness).

### 9. Asynchronous processing and messaging

#### 9.1 Message queues and streams
- Queue: point-to-point work distribution.
- Pub/sub: broadcast events to subscribers.
- Examples: RabbitMQ, SQS, Kafka (awareness).

#### 9.2 Use cases
- Background jobs.
- Email/notification sending.
- Event-driven workflows.
- Decoupling services.
- Load leveling.

#### 9.3 Delivery concerns
- At-most-once, at-least-once, exactly-once (conceptual).
- Retries and dead-letter queues.
- Ordering.
- Consumer idempotency.

### 10. Reliability and resilience

- Health checks.
- Timeouts.
- Retries with exponential backoff and jitter.
- Circuit breaker.
- Bulkhead.
- Graceful degradation.
- Failover and disaster recovery.
- RPO/RTO awareness.

### 11. Security in design

- Authentication (who are you?) vs authorization (what can you do?).
- OAuth2/OIDC/JWT awareness.
- RBAC/ABAC awareness.
- API keys and secrets.
- Input validation.
- Rate limiting and abuse protection.
- Audit logging.

### 12. Observability and operations

- Logs: structured logs, correlation IDs.
- Metrics: latency, error rate, saturation, traffic.
- Tracing: distributed request tracing.
- Alerts and SLOs.
- Dashboards.
- Runbooks.

### 13. Common system design building blocks

- Client (web/mobile).
- DNS/CDN.
- Load balancer / API gateway.
- Application servers.
- Cache.
- Database.
- Object storage.
- Queue/stream.
- Worker services.
- Search service.
- Monitoring stack.

### 14. Common design problems (practice)

- URL shortener.
- Rate limiter.
- Chat/messaging system.
- Notification system.
- File storage/sharing service.
- News feed.
- API gateway.
- Search autocomplete.
- Metrics/logging pipeline.

For each problem, practice:
- Requirements.
- API design.
- Data model.
- High-level diagram.
- Scaling.
- Bottlenecks and trade-offs.

### 15. Design trade-offs

| Trade-off | Tension |
|---|---|
| Consistency vs availability | CAP / product needs |
| Latency vs consistency | sync replication, global reads |
| SQL vs NoSQL | structure/transactions vs scale/flexibility |
| Sync vs async | simplicity vs resilience/scale |
| Cache vs freshness | speed vs stale data |
| Monolith vs microservices | simplicity vs independent scaling |
| Cost vs reliability | redundancy and capacity |

## Deliverables for a design

- Problem statement and assumptions.
- Functional/non-functional requirements.
- API endpoints/contracts.
- Data model/schema.
- High-level architecture.
- Component deep dive.
- Scaling and failure handling.
- Monitoring and security considerations.

## Checklist

- [ ] Can clarify requirements and estimate scale.
- [ ] Can design APIs and data models.
- [ ] Can explain caching, load balancing, and queues.
- [ ] Can choose SQL vs NoSQL with reasons.
- [ ] Can discuss replication, sharding, and consistency.
- [ ] Can identify bottlenecks and SPOFs.
- [ ] Can explain trade-offs clearly.

---

> [← Data Structure](../Phase1/Data%20Structure.md) | [↑ FDE Index](../README.md) | [System architecture →](System%20architecture.md)
