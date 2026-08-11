# System Design Paradigms of Hyperscale Data Infrastructures: A Comparative Technical Analysis

## Data Ingestion and Distributed Change Data Capture (CDC)

Industrial data infrastructures require ingestion networks capable of writing petabytes of telemetry and transactional mutations daily while ensuring zero data loss and minimal latency. High-performance engineering organizations solve this by separating the ingestion path from core compute resources, standardizing serialization formats, and implementing distributed Change Data Capture (CDC) pipelines.

Ingestion Network Topology:+-------------------+      +---------------------+      +---------------------+| Ingestion Proxies | ---> |  Tulip Serialization | ---> | Scribe Storage Nodes |+-------------------+      +---------------------+      +---------------------+                                                                   |                                                                   v+-------------------+      +---------------------+      +---------------------+|   Database Shards  | ---> |   Brooklin CDC Hub  | ---> |   Apache Kafka Log  |+-------------------+      +---------------------+      +---------------------+

### Decoupled Write-Path Ingestion Architectures

Meta utilizes Scribe, a highly scalable, multi-tenant message queue designed to transport arbitrarily large data streams from local generation nodes to downstream processing locations1. Scribe ingests over 15 TB/s of telemetry and serves more than 110 TB/s to downstream consumers1.

To optimize write availability, Scribe uses a multi-hop routing protocol combined with opportunistic data placement1. Ingestion proxies do not block on synchronous replication or partition-leader availability1.

Instead, writes are routed to locally available storage nodes, isolating the ingestion path from downstream consumer lag and localized broker failures1. This architecture decouples logging from analytical applications and batch-processing frameworks2.

Netflix routes operational metrics and event streams through its Keystone pipeline, which directs data into either Amazon S3 cold storage or real-time processing platforms like Mantis and Apache Flink3.

Uber utilizes a custom-built, lightweight ingestion framework called StorageTapper (Marmot) to replicate database mutations directly to Apache Kafka, minimizing write amplification on upstream transactional databases5.

### Binary Serialization and Schema Evolution

At exabyte scale, serialization format design directly impacts network bandwidth, memory pressure, and CPU utilization7. Meta transitioned its logging layer from positional formats (Hive Text Delimited) and JSON to Tulip, a self-documenting binary serialization protocol7.

Position-dependent serialization models suffer from structural brittleness; changing a schema field often causes silent data corruption or downstream parsing errors7. Tulip solves this through a centralized serialization schema repository that tracks field histories and unique field IDs7.

Tulip achieves safe forward and backward schema compatibility by separating the logical logging schema from the on-wire serialization layout7. It reduces serialization footprints by  to  and uses  to  fewer CPU cycles than JSON and text-delimited alternatives7.

Tulip Serialization Format:+---------------+---------------+--------------------+------------------+| Field ID (1B) | Type Info (1B)| Length Prefix (2B) | Payload Bytes    |+---------------+---------------+--------------------+------------------+

### High-Throughput Change Data Capture

To capture database modifications without impacting transactional performance, systems must read transaction logs asynchronously rather than query tables directly.

LinkedIn replaced its legacy MySQL replication with Databus, which was later evolved into Brooklin, a distributed, source-agnostic CDC system8. Brooklin reads the transaction commit logs of online databases like Espresso (LinkedIn's primary document store) and writes these mutations directly to Apache Kafka as change event streams10.

Brooklin manages partition mappings dynamically, switching from high-level consumer abstractions to manual partition assignment APIs to reduce replication latency variance across heterogeneous database nodes10.

To route data downstream, LinkedIn utilizes Gobblin, an integrated execution framework that ingests continuous Kafka streams and outputs aggregated, formatted datasets directly to HDFS and Hadoop storage for offline analytics8.

## High-Scale Stream Processing and Real-Time Event-Driven Pipelines

Stream processing systems must evaluate complex stateful computations over infinite data streams while maintaining low latency, handling out-of-order event arrivals, and enforcing exactly-once processing semantics.

Mantis Microservice-Style Stream Processing:                              +--------------------------+                              |   Mantis Source Job      |                              +--------------------------+                                     /             \                      (Filtered MQL) /               \ (Filtered MQL)                                    v                 v                       +-------------------+   +-------------------+                       | Downstream Job A  |   | Downstream Job B  |                       +-------------------+   +-------------------+

### Microservice-Style Stream Topologies

Netflix’s Mantis deviates from monolithic stream-processing engines by structuring event processing as a decoupled network of streaming microservices13. Stream topologies are modeled as Mantis Jobs, composed of three main architectural primitives:

Source: Connects directly to external event systems like Zuul or Scribe, streaming raw data via Netty and RxNetty13.

Processing Stages: Perform functional transformations (such as windowed reductions and filtering) using RxJava operators14.

Sink: Exposes computed metrics as an in-memory stream via Server-Sent Events (SSE) or WebSockets13.

Mantis enables Job Chaining, which allows downstream jobs to discover upstream sinks using a service-discovery layer13. Users can query upstream job sinks using the Mantis Query Language (MQL), dynamically pulling only the relevant subset of an active stream13.

By pushing dynamic filters upstream into the source job, Mantis eliminates redundant processing and disk writes, enabling cost-effective operational stream processing13.

### Distributed Real-Time Streaming and Low-Latency Ingestion

Uber designed AthenaX to simplify streaming analytics, allowing developers to deploy stateful Apache Flink jobs using structured SQL queries5. LinkedIn uses Apache Samza to process real-time event streams, relying on Apache Kafka as both the transportation backbone and a state-backup mechanism8.

To recover from local node crashes or disk failures, Samza streams its local state changes to log-compacted Kafka changelog topics, enabling quick partition recovery without replaying the entire stream history10.

Meta’s streaming ecosystem is composed of three interconnected real-time systems:

Puma: An aggregation pipeline designed to compute user activity metrics (such as page clicks and ad interactions) within  of generation, processing over 2.

Swift: A routing and filtering layer that allows developers to write stateless business logic over incoming Scribe streams1.

Stylus: A stateful stream processing engine built on top of Scribe that handles complex windowing, event-time joins, and sliding aggregations1.

### Stream-Table Duality, Stateful Operators, and Out-of-Order Execution

Managing infinite streams requires frameworks to reconcile real-time updates with point-in-time state queries. This challenge is addressed through the stream-table duality18.

Confluent explicitly models this duality using the Kafka Streams API through two core abstractions:

KStream: An append-only log representing a continuous stream of events18.

KTable: A changelog stream that represents the current state of a dataset, where incoming events are interpreted as upserts or tombstones18.

Stream-Table Duality:KStream (Event Log):  [K1, V1] ---------> [K1, V2] ---------> [K2, V3]                                |                |                |                                v                v                vKTable (Latest State): {K1: V1} -------> {K1: V2} -------> {K1: V2, K2: V3}

Stateful operations like aggregations and joins are evaluated based on record timestamps18. For example, a stream-stream join uses the maximum of the two input record timestamps () to preserve temporal ordering18.

To handle out-of-order events caused by network partitioning, systems employ punctuations and watermarks1. Punctuations act as markers in the event stream that represent logical boundaries1.

This allows stateful operators to emit windowed aggregates and safely purge historical state once the system clock advances past a punctuation threshold1.

## Storage Infrastructures, Lakehouse Formats, and Versioning

Modern storage systems have transitioned from monolithic filesystems to disaggregated cloud-native lakehouses. These formats utilize standardized metadata protocols and columnar layouts to deliver high-throughput, transactional reads and writes over object storage.

Lakehouse Architecture layers:+-----------------------------------------------------------------+|                        SQL Execution Engine                     |+-----------------------------------------------------------------+                                  |                                  v+-----------------------------------------------------------------+|   Lakehouse Metadata Layer (e.g., Delta Lake / _delta_log)      |+-----------------------------------------------------------------+                                  |                                  v+-----------------------------------------------------------------+|       PAX Columnar Parquet Files (AWS S3 / Cloud Storage)        |+-----------------------------------------------------------------+

### Decoupled Compute and Cloud-Native Storage

The separation of compute resources from persistent storage is a core design pattern in modern data platforms23. In this model, high-throughput engines execute queries on stateless compute workers while persistent data is stored in cloud object stores like Amazon S33.

Because cloud object storage lacks native file append, POSIX directory renaming, and locking operations, platforms use structured database engines and metadata transaction logs to coordinate updates23.

### Lakehouse Table Formats and Transaction Protocols

Databricks Delta Lake implements a decentralized lakehouse transaction protocol directly on top of open Parquet storage files25. Delta Lake wraps raw columnar Parquet data in an append-only transaction log located in the table subdirectory under _delta_log25.

Transactions commit by writing sequential JSON files (e.g., 000000.json) containing metadata information about added or removed files, schemas, and partition changes25.

Delta Lake Table Directory Layout:├── _delta_log/│   ├── 000000.json (Inception Schema & File Additions)│   ├── 000001.json (Transactional Commit: File Swaps)│   └── 000001.checkpoint.parquet (Periodic Consolidated State)├── part-0000.c000.snappy.parquet└── part-0001.c000.snappy.parquet

This append-only transaction log provides:

ACID Transactions: Multiple writers coordinate updates using optimistic concurrency control, resolving write conflicts without centralized table-level locks25.

Time Travel (Versioning): Users can query historical table snapshots by reading the transaction log up to a specific commit version25.

Schema Enforcement: Prevents table write executions from committing if the input data schema violates the schema defined in the transaction log25.

### Vectorized Execution and Cache Optimization

To bypass the latency of remote cloud object storage, platforms implement specialized execution engines and local cache management strategies24:

Snowflake Micro-partitions: Snowflake stores tables as immutable, columnar micro-partitions formatted using a PAX-style layout24. Each partition spans  uncompressed (compressing down to approximately )24. Micro-partitions maintain embedded zone maps (storing min/max boundaries and distinct value counts) to allow query pruning during compilation24. Snowflake query execution nodes maintain a local SSD cache24. Query tasks are assigned to nodes using consistent hashing, which ensures that tasks accessing the same micro-partitions are routed to the same node to maximize cache hit rates24.

Databricks Photon Engine: Photon is a vectorized query engine written in C++ to eliminate JVM-related performance limitations27. Photon operates directly on memory-aligned columnar batches, leveraging SIMD instruction sets to evaluate projections and filters27. It uses an NVMe-backed caching layer that sits between the execution engine and cloud storage, automatically transcoding raw Parquet data into a CPU-efficient layout during ingestion to optimize sequential scans29.

### KRaft and Tiered Log Storage

Confluent evolved Apache Kafka’s storage model to support long-term log retention without incurring high local disk costs31. Under this tiered storage architecture, partitions are split into:

Hotset Tier: Active partition segments are replicated across local brokers to support low-latency reads for tailing consumers33.

Cold Tier: Inactive or cold segments are asynchronously copied to cloud object storage (such as Amazon S3)33. This tiered model allows consumers to read historical logs from object storage while preserving the Kafka wire protocol31.

To scale metadata operations, Kafka replaced its dependency on Apache ZooKeeper with KRaft, an internal Raft-based consensus protocol31. KRaft routes cluster metadata changes through an active controller quorum, improving cluster scalability and reducing partition rebalancing latency after broker failures33.

## Metadata Cataloging and Schema Governance

Metadata catalogs act as the central source of truth for distributed data platforms, tracking dataset schemas, managing object permissions, and coordinating transactions across disparate query clusters.

Snowflake Database Engine Layers:+-----------------------------------------------------------------+|                   Stateless Virtual Warehouses                  |+-----------------------------------------------------------------+                                  | (Read/Write Catalog Metadata)                                  v+-----------------------------------------------------------------+|       Snowflake Metadata Layer (FoundationDB Cluster)           ||  - Table Schemas  - Micro-partition Maps  - Lock-Free ACID Logs |+-----------------------------------------------------------------+

### High-Scale Transactional Metadata Catalogs

Snowflake's multi-tenant metadata catalog is built on FoundationDB, an ordered distributed key-value store that supports strict serializability23. FoundationDB adopts an unbundled architecture, separating its stateless commit-routing transaction subsystem from its storage and logging engines23.

It manages data consistency using optimistic concurrency control (OCC) and multi-version concurrency control (MVCC)23. To maintain low transactional latency, FoundationDB enforces a strict five-second transaction limit23.

This design fits Snowflake’s transactional metadata requirements, such as checking user privileges, tracking micro-partition locations, and planning query execution trees23.

Similarly, Apple utilizes a specialized Record Layer built on top of FoundationDB to provide structured record semantics and schema validations for CloudKit data syncs23.

### Centralized Data Governance and Lineage Tracking

Databricks uses Unity Catalog as a unified governance layer to manage access controls, auditing, and data searchability25. Unity Catalog captures runtime data lineage automatically by parsing Spark DataFrame query execution plans as they compile37.

It tracks relationships down to the column level, logging table-to-table dependencies directly into system tables such as system.access.column_lineage38.

This automated tracking captures column lineages across SQL, Python, R, and Scala without manual code instrumentation39.

Query Compilation Pipeline:[ Raw SQL / PySpark ] ---> ( Compiler Parser ) ---> ( Lineage Hook ) ---> [ Column-Lineage Map ]                                                                                   |                                                                                   v                                                                        [ Unity Catalog Database ]

Palantir Foundry uses the Ontology Metadata Service (OMS) to define structural mappings (nouns and verbs) over datasets, managing permissions at the semantic layer41. Netflix built Metacat to unify table schemas across Hive, Cassandra, and RDS, while relying on the Netflix Data Catalog (NDC) to track asset ownership and compute precise storage-cost attributions3.

## Advanced Machine Learning Feature Stores

Machine learning pipelines require feature stores to provide consistent access to computed features. This requires satisfying two divergent performance profiles: high-throughput analytical scans for offline training, and low-latency point reads for online inference.

Unified Machine Learning Feature Store:                              +---------------------------+                              |   Hadoop / Spark Hive     | (Offline Feature Store)                              +---------------------------+                                            |                                            v (Asynchronous Replication)                              +---------------------------+                              |   RocksDB Da Vinci Client | (Online Feature Store)                              +---------------------------+

### Michelangelo Palette and Airbnb Zipline

Uber’s Michelangelo Palette implements a dual-store topology to bridge the offline and online feature worlds44.

Features are authored using a domain-specific language (DSL) that compiles into Apache Spark (for historical batch execution) and Apache Flink (for real-time feature generation)45.

Offline features are persisted in Apache Hive for model training, while online features are synchronized with Apache Cassandra and Redis to support real-time inference requests45.

Similarly, Airbnb designed Zipline as a centralized feature store to unify offline training and online serving pipelines47.

### Stream-Oriented Serving and In-Process Caching

LinkedIn utilizes Venice as the stateful storage backend for its Feathr feature store48. Venice decouples ingestion from query execution by routing all write operations (batch pushes from Hadoop or real-time streaming updates from Samza) through Apache Kafka11.

This pattern allows Venice to process continuous updates without impacting online read latencies11.

Venice optimizes online read performance by offering graduated client topologies:

| Client Type | Architectural Topology | Network Hops | Latency (P99​) | Use-Case Suitability |
|---|---|---|---|---|
| Thin Client | Stateless query forwarding to Venice Routers48. | 2 Hops | [cite: 48] | General operational reads48. |
| Fast Client | Partition-aware client routing directly to storage nodes48. | 1 Hop | [cite: 48] | High-concurrency point queries48. |
| Da Vinci Client | Stateful, in-process cache reading from local SSDs/RAM48. | 0 Hops | [cite: 48] | Low-latency inference engines48. |

The stateful Da Vinci Client embeds RocksDB directly into the application process, pulling assigned partitions from Kafka to serve queries locally with minimal network overhead19.

To minimize payload sizes, Venice supports server-side read computations, including vector projections, dot products, and cosine similarity calculations48.

## Search, Indexing, and Enterprise Graph Systems

Retrieving relational and semantic data at scale requires search and indexing layers that can evaluate complex permissions and multi-hop graph traversals without incurring high latency.

Relation-Based Access Control (ReBAC) Architecture:                              +--------------------------+                              |  Zanzibar / Himeji Server |                              +--------------------------+                                     /             \                      (Read Tuples) /               \ (Write Tuple / Watch API)                                   v                 v                       +-------------------+   +-------------------+                       | Spanner DB Shard  |   | Change-Log Shard  |                       +-------------------+   +-------------------+

### Relation-Based Access Control (ReBAC) and Authorization Indices

Evaluating permissions across highly interconnected entities is a core requirement for collaborative search engines. Airbnb designed Himeji to serve as its centralized authorization engine, adopting Google’s Zanzibar Zanzibar-inspired Relation-Based Access Control (ReBAC) model50. Himeji represents authorization rules as relationship tuples mapping a subject to an object via a relation (e.g., <user_101, is_editor, document_999>)50.

Himeji’s storage architecture is built on Google Spanner, which stores relation tuples across distributed database shards to guarantee global transactional consistency50. To minimize the latency of authorization checks (which can require evaluating a tree of nested group relationships), Himeji implements server-level caching, parallel query evaluation, and prefetching50.

It uses opaque consistency tokens called "zookies" to ensure that permission queries are evaluated against a snapshot version at least as recent as the object being accessed, preventing causal ordering anomalies across geographically distributed clusters50.

For search indexing, Airbnb joins its transactional databases with Himeji's user-group mappings53. It denormalizes these relationships into Elasticsearch documents to enable permission-aware search indexing, bypassing the need for post-query filtering53.

### Operational Ontologies and Distributed Graph Engines

Graph databases must evaluate multi-hop relationship traversals quickly to serve real-time network interactions.

Meta TAO: TAO is Meta's read-optimized graph service, presenting a unified graph API (nodes and edges) over distributed MySQL database shards54. TAO hides sharding complexity by caching the social graph in a distributed memory tier, routing reads to local caches and orchestrating writes asynchronously back to the underlying databases54.

LinkedIn Liquid & Meta Unicorn: LinkedIn’s Liquid is a homegrown graph database designed to evaluate real-time traversals of its economic network11. Meta uses Unicorn as a search indexing engine to evaluate set-based queries over the social graph, enabling real-time document retrieval and indexing54.

Uber H3 Grid System: Uber indexes geospatial databases using H3, a hexagonal hierarchical spatial index55. H3 partitions the Earth's surface into a hexagonal grid, mapping GPS telemetry to unique hexagonal cells55. This spatial index allows Uber’s marketplace systems to evaluate real-time pricing and driver matching using hexagonal cell coordinates, bypassing the computational overhead of complex polygon queries55.

Palantir Foundry Ontology: Palantir’s Ontology provides an operational twin of the enterprise by structuring datasets into linked objects41. Its architecture relies on a specialized microservices backend42:

Foundry Ontology Write-and-Index Path:+--------------+      +------------------+      +------------------+| User Action  | ---> | Actions Service  | ---> | Funnel (OSS)     |+--------------+      +------------------+      +------------------+                                                         |                                                         v+--------------+      +------------------+      +------------------+| OMS Catalog  | <--- | Object Databases | <--- | Elasticsearch DB |+--------------+      +------------------+      +------------------+

OMS (Ontology Metadata Service): The central catalog that defines the structural schemas of object types and their associations42.

Object Databases: Persist the physical instances of indexed semantic data42.

OSS (Object Set Service): Evaluates set-based queries, filters, and aggregations for user interfaces42.

Actions: Governs transactional updates, applying validation rules and writing state modifications back to underlying systems42.

Funnel: An ingestion pipeline that processes change events from underlying datasets and user actions, continuously indexing updates into the Object Databases42.

## Observability, Data Lineage, and System Telemetry

Operating distributed information systems requires real-time telemetry architectures to monitor cluster performance, track dataset dependencies, and optimize storage footprints.

### Operational Telemetry and Time-Series Compression

To monitor infrastructure metrics across large machine fleets, platforms require high-throughput time-series databases. Netflix built Atlas, a telemetry platform that processes millions of operational metrics3.

Meta developed Gorilla, an in-memory time-series database designed to compress floating-point telemetry streams54. Gorilla uses a delta-of-delta timestamp compression algorithm and an XOR floating-point encoding scheme to achieve a  reduction in the memory footprint of telemetry data54:

Uber developed M3 to serve as its centralized telemetry platform, using M3DB as its persistent storage engine55. M3DB uses M3TSZ, a Go-based implementation of Gorilla's delta-of-delta and XOR compression schemes59.

To prevent memory allocation overhead and avoid garbage collection thrashing under high write workloads, M3DB pre-allocates block structures using a spilloverPool allocation strategy61.

Write requests are buffered in memory and written to append-only commit logs, while background threads periodically flush compressed metrics to immutable fileset files on disk59.

### Automated Column-Level Data Lineage

Tracking data dependencies across continuous pipelines is critical for impact analysis, schema migrations, and compliance.

Lineage Extraction Flow:[ Spark DataFrame Query ] ---> ( Catalyst Parser ) ---> [ Execution Plan Tree ]                                                               |                                                               v[ Catalog Lineage Graph ] <--- ( Lineage System Tables ) <--- ( Runtime Analyzer )

Databricks' Unity Catalog automatically tracks table- and column-level lineage at runtime37. When queries run, Unity Catalog's runtime parser analyzes the logical and physical execution plans within Spark DataFrames or Databricks SQL, bypassing the limitations of static code analysis39.

The parser records input-to-output column transformations and writes these dependencies directly into system logs, such as system.access.column_lineage38.

This automated tracking maps lineage across all supported execution languages (including Python, Scala, SQL, and R)39.

Similarly, Palantir Foundry’s Monocle matches runtime query profiles with Ontology schemas, allowing developers to trace data lineages from source APIs through to downstream interactive dashboards62.

## Scalability, Fault Tolerance, and Failure Recovery Strategies

Distributed systems must be resilient to hardware failures, network partitions, and software exceptions. Designing for resilience requires deterministic testing, automated system balancing, and consensus protocols.

Distributed Consensus Models:+-------------------+      +---------------------+      +---------------------+| ZooKeeper Leader  | ---> |   Follower Node A   | ---> |   Follower Node B   |+-------------------+      +---------------------+      +---------------------+                                                                   |                                                                   v+-------------------+      +---------------------+      +---------------------+| KRaft Controller  | <--->|  Metadata Log Quorum| <--->|  Stateless Broker   |+-------------------+      +---------------------+      +---------------------+

### Architectural consensus and active-active replication

To maintain high availability across regions, systems use active-active replication paired with conflict-resolution strategies. LinkedIn's Venice replicates dataset versions across regions, using Conflict-Free Replicated Data Types (CRDTs) to resolve concurrent updates without requiring cross-region locks48.

Confluent replaced its external ZooKeeper coordinator dependency with the KRaft consensus protocol, routing metadata transactions directly through an internal controller quorum31.

This change limits metadata replication overhead and improves recovery performance, allowing clusters to scale to millions of active partitions33.

### Deterministic Simulation and Fault Recovery

Databases require testing methodologies to guarantee transactional consistency under real-world hardware failures.

FoundationDB validates its ACID guarantees using a deterministic simulation framework built on Flow, a custom C++ concurrency library23.

The Flow compiler virtualizes I/O, network communications, and system time23. This virtualization allows the simulation engine to run deterministic tests that simulate network partitions, node crashes, and disk corruption, validating the recovery behaviors of transaction logs and resolver tiers before code enters production23.

For resource isolation and worker recovery, Netflix’s Mantis operates its master-worker topology on top of Apache Mesos, using Fenzo to bin-pack worker containers across EC2 instances13.

If a streaming worker fails, the master coordinates with Mesos to spawn a replacement worker with the same index, resuming stateful stream execution with minimal downtime13.

## Comparative Evaluation of Architectural Attributes

The structural trade-offs of modern data platforms are guided by their primary target workloads. No single architecture optimizes for ingestion throughput, transactional isolation, and analytical query performance simultaneously.

### Distributed Ingestion and Stream Processing Pipelines

These platforms are optimized to process continuous event streams with minimal propagation latency.

| Architectural Platform | Ingestion Core Mechanism | Target Ingestion Throughput | State Management Architecture | Fault Recovery Protocol | Out-of-Order Execution Strategy |
|---|---|---|---|---|---|
| Meta Scribe | Multi-hop write paths and opportunistic data routing1. | (Ingestion)1 | Decoupled client buffers; ephemeral broker caches1. | Adaptive replica placement and downstream re-routing1. | Position-agnostic client streaming1. |
| Netflix Mantis | Event-driven Netty proxies13. | Millions of events/sec64 | Stateful memory window buffers; ephemeral local disks14. | Mesos-directed worker replacement via Fenzo13. | Reactive stream transformations with RxJava14. |
| Confluent Platform | Replicated commit-logs and partitioned brokers9. | Millions of events/sec66 | Local RocksDB state caches synced to Kafka19. | KRaft active controller consensus quorum31. | Event-time timestamp tracking and watermarks18. |
| Google Cloud Pub/Sub | Globally replicated serverless routing proxies50. | [cite: 66] | Fully managed, abstracted message state pools66. | Automated zone replication and failovers66. | Ordering keys paired with delivery tokens66. |

### Storage Architectures, Lakehouse Formats, and Metadata Catalogs

These platforms are designed to organize massive, structured datasets, using metadata catalogs to support ACID transactions and optimize analytical queries over cloud storage.

| Architectural Platform | Primary Table Storage Layout | Metadata Transaction Subsystem | Query Engine Acceleration | Governance & Access Control Model | Time Travel & Versioning Mechanism |
|---|---|---|---|---|---|
| Snowflake | Pax-style immutable columnar micro-partitions24. | FoundationDB transactional keyspace23. | Cascades-style optimizer; local NVMe caches24. | Enforced relational constraints; role-based access30. | Snapshot isolation backed by FDB transaction logs34. |
| Databricks | Cloud-agnostic Parquet tables25. | Decentralized files in _delta_log directory25. | C++ Photon vectorized execution engine27. | Unity Catalog; table- and row-level controls25. | Chronological commit files inside _delta_log25. |
| Palantir Foundry | Datasets, virtual tables, and Parquet/Iceberg files41. | Ontology Metadata Service (OMS Catalog)42. | OSS set-based queries; Spark executions8. | Multi-datasource object security policies43. | Ingestion branch management inside Monocle62. |

### Specialized Serving Stores, Feature Engines, and Graph Ontologies

These databases are optimized to serve low-latency operational queries, evaluate complex relationship traversals, and support real-time machine learning inference.

| Architectural Platform | Graph/Relationship Representation | Ingestion Acceleration Architecture | Read Latency Strategy (P99​) | Indexing Model | Access Authorization Mechanism |
|---|---|---|---|---|---|
| LinkedIn Venice | Stateful ML feature representations48. | Asynchronous Kafka queue pipelines10. | Da Vinci Client in-process memory caching48. | Partition-aware network client maps48. | Decentralized client permissions |
| Meta TAO | Sharded graph abstraction (nodes and edges)54. | Write-through cache updates to MySQL54. | Multi-tier cache optimization54. | Sharded database indices54. | Graph-edge connectivity verification |
| Airbnb Himeji | Relation-Based Access Control (ReBAC) tuples50. | Synchronous dual commits to Spanner shards52. | Cache prefetching paired with consistency zookies50. | Spanner index lookup keys52. | Zanzibar-inspired relationship paths50. |
| Uber H3 & M3 | Geospatial grid indexing55; metrics59. | Append-only commit logs59; real-time Flink45. | In-memory fileset buffers59; spillover pools61. | Hexagonal grids55; inverted indexes60. | User roles managed at proxy tiers |

## Recurring Design Patterns and Engineering Principles

Across these diverse systems, several architectural design patterns and engineering principles recur, demonstrating standard solutions for managing data at scale.

### 1. Unbundling the Database Engine

Historically, databases bundled storage, execution, transaction management, and catalog metadata into a single server process.

Modern hyperscale architectures unbundle these concerns into decoupled services23:

FoundationDB acts as Snowflake's metadata and transaction coordinator, leaving virtual warehouses stateless and dedicated entirely to query processing23.

Delta Lake decouples transactional metadata from compute by logging table commits as JSON files directly on S3 storage, allowing any Spark or Photon worker to evaluate transactions independently25.

### 2. Log-Structured Appends and Background Compaction

To sustain high write throughput over distributed disks and object storage, systems avoid physical in-place updates.

Instead, writes are handled as append-only log updates, deferring structural optimization to background processes:

M3DB buffers metric writes in sequential, append-only commit logs before writing compressed segments to disk59.

Delta Lake records modifications as log updates, relying on asynchronous compaction to merge small files and optimize query scanning performance25.

UFK (Ursa for Kafka) aggregates incoming topic streams into sequential Write-Ahead Logs (WAL) on object storage before background workers transcode them into queryable Parquet files31.

### 3. Dual-Storage Topologies for Hybrid Latencies

No single physical storage layout can optimize for both low-latency point operations and high-throughput analytical scans.

Modern architectures maintain synchronized, dual representations of data to serve both access patterns:

Snowflake Unistore directs point writes to an operational row store that enforces relational integrity constraints, while asynchronously copying updates to columnar PAX micro-partitions to support analytical queries30.

Michelangelo Palette saves features to Cassandra for real-time serving, and asynchronously updates Hive storage tables for offline model training44.

### 4. Non-Blocking Concurrency via MVCC and OCC

Traditional locking mechanisms do not scale across thousands of distributed compute nodes, as managing lock tables introduces high network overhead and operational bottlenecks.

Distributed architectures use Multi-Version Concurrency Control (MVCC) and Optimistic Concurrency Control (OCC) to achieve non-blocking execution23:

FoundationDB tracks transaction read and write key ranges, checking for conflicts at commit time to avoid row-level locks23.

Delta Lake uses optimistic concurrency protocols to evaluate concurrent table writes, allowing operations to proceed and only retrying if a commit collision is detected25.

### 5. Unified Representation via Semantic Ontologies

As data estates grow to encompass thousands of disparate physical databases and file locations, engineering teams face significant translation overhead when connecting physical schemas to operational logic41.

Hyperscale architectures use operational ontologies to bridge this gap:

Palantir Foundry unifies unstructured and structured datasets into an intuitive representation of "nouns" (objects) and "verbs" (actions)41. By mapping database schemas to a semantic layer, developers can configure transactional actions and validate logic without writing custom pipeline code42.

## Architectural Proposal: The Ideal Decision Intelligence Data Platform (DIDP)

The Decision Intelligence Data Platform (DIDP) is designed to unify real-time streaming, transactional execution, and semantic modeling into a cohesive architecture. It addresses the operational complexities of fragmented enterprise data estates, such as synchronization lags between transaction processing and analytics engines, the management overhead of redundant streaming and batch pipelines, and the lack of automated, column-level governance.

+-----------------------------------------------------------------------------------+|                                  DIDP CLIENT TIER                                 ||         Applications (Workshop SDK)  |  AI Agents  |  BI & Analytics APIs         |+-----------------------------------------------------------------------------------+                                         |                                         v+-----------------------------------------------------------------------------------+|                             SEMANTIC / KINETIC LAYER                              ||   +---------------------------------------------------------------------------+   ||   |                  Ontology Metadata Service (OMS Catalog)                  |   ||   +---------------------------------------------------------------------------+   ||   |         Object Model (Nouns)        |          Link Relationships         |   ||   +---------------------------------------------------------------------------+   ||   |                     Action Validation & Side Effects (Verbs)              |   ||   +---------------------------------------------------------------------------+   ||   |        Google Zanzibar Relation-Based Authorization Service (ReBAC)       |   ||   +---------------------------------------------------------------------------+   |+-----------------------------------------------------------------------------------+                                         |                                         v+-----------------------------------------------------------------------------------+|                             UNIFIED EXECUTION ENGINE                              ||   +---------------------------------------------------------------------------+   ||   |                     C++ Vectorized Core Execution Engine                  |   ||   |     - Native PAX Formats   - Code Kernels   - MVCC Conflict Resolvers     |   ||   +---------------------------------------------------------------------------+   ||   |                Automatic Runtime Column Data Lineage Parser               |   ||   +---------------------------------------------------------------------------+   |+-----------------------------------------------------------------------------------+                     |                                           |                     v (Point Operations)                        v (Analytical Scans)+------------------------------------------+   +------------------------------------+|            TRANSACTIONAL TIER            |   |          ANALYTICAL TIER           ||  +------------------------------------+  |   |  +------------------------------+  ||  |     Multi-Master Memory Row Store  |  |   |  |   Shared Storage Lakehouse   |  ||  |     - Row-Level Locking            |  |   |  |   - PAX Compaction Files     |  ||  |     - Strict Relational Integrity  |  |   |  |   - Columnar Micro-partitions|  ||  +------------------------------------+  |   |  +------------------------------+  ||                    |                     |   |                 ^                  ||                    +---------------------+---+-----------------+                  ||                               (Asynchronous Commit Log Sync)                      |+-----------------------------------------------------------------------------------+                                         |                                         v+-----------------------------------------------------------------------------------+|                             UNIFORM PERSISTENCE LAYER                             ||          Hot Tier: Replicated NVMe  |  Cold Tier: Cloud Object Storage (S3)       |+-----------------------------------------------------------------------------------+

### 1. Unified Ingestion Infrastructure (Scribe + Tulip + Brooklin)

The DIDP ingestion tier unifies event streaming and transactional change-data capture into a single log pipeline:

Serialization Engine: Telemetry, clickstreams, and database updates are serialized via the Tulip binary protocol to guarantee safe schema evolution with low CPU and memory overhead7.

Dynamic Replicator: Database mutations are asynchronously captured using a Brooklin-style CDC engine that reads database commit logs directly, bypassing the need to query active tables9.

Ingestion Proxy Queue: Serialized events are written to a decentralized, multi-hop Scribe-style logging queue1.

This logging queue uses opportunistic routing and write-path caching to decouple ingestion from downstream consumer lag, guaranteeing  write availability1.

### 2. Consolidated Hybrid Engine (Snowflake Unistore + Databricks Photon)

The execution layer unifies operational and analytical workloads by deploying stateless compute nodes that run on top of a dual-storage substrate:

Stateless Compute Clusters: Queries are executed in the cloud services layer across virtual warehouses that can scale out dynamically based on workload demands24.

C++ Vectorized Processing: Core operations are evaluated by a native, C++ vectorized execution engine inspired by Databricks Photon27. This engine processes columnar batches using pre-compiled kernels to optimize CPU caches and eliminate memory management overhead28.

Dual-Storage Format: Writes (point inserts, updates, and deletes) are directed to a low-latency row store that supports row-level locking and enforces transactional integrity constraints30.

The row-store log is asynchronously serialized and copied to cloud object storage as columnar PAX micro-partitions24.

The query optimizer compiles incoming queries and routes point lookups to the row store, while directing large-scale scans and aggregations to the PAX micro-partitions24.

### 3. Centralized Transactional Catalog (FoundationDB + Unity Catalog)

Platform metadata, access controls, and table transaction logs are governed by a centralized transactional catalog:

Transactional Catalog Storage: The catalog is built on a distributed FoundationDB cluster, which utilizes optimistic concurrency control (OCC) to guarantee ACID compliance without database locks23.

Central Data Catalog: Physical table schemas, micro-partition maps, and version snapshot lists are persisted as ordered key-value pairs inside FoundationDB23.

Self-Contained Logs: Tables maintain inline, chronological transaction records in delta formats (similar to Delta Lake's _delta_log), allowing external query engines to query the same cloud-storage files directly25.

### 4. Operational Ontology (Palantir Ontology + Himeji)

The DIDP exposes raw physical storage assets as a semantic business model to simplify application development:

OMS Core: An Ontology Metadata Service (OMS) defines valid object types (nouns), relationship links, and action types (verbs)42.

Kinetic Execution Layer: Changes to business entities are executed as governed Ontology Actions41. These actions are validated against the OMS schema and committed directly to the low-latency row store30.

Fine-Grained ReBAC Access Controls: Permissions are managed using a Zanzibar-inspired, relation-based access control (ReBAC) system50. Himeji-style relationship tuples are stored across globally consistent Spanner shards50.

Query execution tasks validate authorization paths using cache prefetching and consistency zookies, protecting sensitive assets at runtime50.

### 5. Operational Analytics and Serving Tier (Venice Da Vinci)

To serve computed metrics and feature stores to client applications, the DIDP implements a multi-tier read routing model:

Asynchronous Updates: Real-time analytical outputs and batch execution datasets are pushed to Venice serving nodes via Apache Kafka11.

In-Process Cache Serving: Low-latency AI inference engines and operational APIs connect using the Da Vinci Client48. This client embeds RocksDB directly into the application process and pulls assigned partitions from Kafka, serving features locally with sub-millisecond read performance19.

### 6. Automated Governance and System Telemetry (Unity Catalog Lineage + Gorilla + M3)

Observability, dataset tracking, and storage optimization are automated across the ecosystem:

Runtime Lineage Parsing: Stateless query workers analyze Spark and SQL physical execution plans during compilation, tracking table- and column-level lineages in real time37. This lineage data is written directly to the transactional catalog, ensuring that access policies and classification markers are automatically propagated downstream39.

Usage-Driven TTL Management: An automated storage optimization engine profiles partition access patterns by matching S3 Access Logs with Metacat table definitions3. It computes precise resource-cost attributions per asset, assigning usage-driven Time-to-Live (TTL) parameters to prune unused partitions and control cloud storage costs3.

High-Scale System Metrics Engine: Telemetry streams are processed by an integrated M3-style metrics engine55.

System metrics are compressed using Gorilla's delta-of-delta and XOR encoding schemes to minimize the telemetry storage footprint, while worker nodes manage memory allocations using pre-allocated spillover pools to bypass GC limits54.

### 7. Resilient Infrastructure substrate (Apollo + Flow Simulation)

To guarantee execution stability across different cloud environments, the DIDP incorporates an automated testing and deployment substrate:

Deterministic Simulation Validation: Core transactional modules are tested using FoundationDB’s Flow simulation framework, virtualizing I/O and network operations to catch recovery bugs before production deployment23.

Autonomous Multi-Cloud Deployment: The platform is packaged as a set of containerized services deployed using Palantir Apollo41. Apollo automates multi-cloud deployments, managing container upgrades and rollback procedures across AWS and Azure environments41.

This unified design addresses the operational complexities of legacy architectures. By consolidating ingestion, storage, semantic modeling, and automated governance into a single platform, the Decision Intelligence Data Platform eliminates the need for separate operational and analytical systems, helping enterprise organizations act on real-time data with confidence.

#### Alıntılanan çalışmalar

Scribe: How Meta Transports Terabytes per Second in Real Time - ResearchGate, https://www.researchgate.net/publication/395552819_Scribe_How_Meta_Transports_Terabytes_per_Second_in_Real_Time

Scribe: Improving Reliability One Nine at a Time | At Scale Conferences, https://atscaleconference.com/scribe-improving-reliability-one-nine-at-a-time/

COPTR vs. Cloudability: Key Features Comparison | PDF | Metadata | Data - Scribd, https://www.scribd.com/document/744071906/Product-Strategy-Document-VS

Byte Down: Making Netflix's Data Infrastructure Cost-Effective | by Netflix Technology Blog, https://netflixtechblog.com/byte-down-making-netflixs-data-infrastructure-cost-effective-fee7b3235032

jiayunz/Work-Rhythms-in-Software-Development - GitHub, https://github.com/jiayunz/Work-Rhythms-in-Software-Development

Thomas Pötter, iT architect: AI, big data, cloud, apps,enterprise - Malt, https://www.malt.de/profile/thomaspoetter

Tulip: Schematizing Meta's data platform, https://engineering.fb.com/2022/11/09/developer-tools/tulip-schematizing-metas-data-platform/

Grokking TechTalk #29: Building Realtime Metrics Platform at LinkedIn | PDF - Slideshare, https://www.slideshare.net/slideshow/grokking-techtalk-29-building-realtime-metrics-platform-at-linkedin/120200772

平台和工具 - 架构师, https://architect.pub/book/export/html/36

How LinkedIn uses Apache Kafka in production | Factor House, https://factorhouse.io/articles/linkedin-kafka-architecture/

On Data Infrastructure at LinkedIn. Q&A with Kartik Paramasivam - ODBMS.org, https://www.odbms.org/2023/08/on-data-infrastructure-at-linkedin-qa-with-kartik-paramasivam/

Storage Infrastructure - LinkedIn Engineering, https://engineering.linkedin.com/teams/data/data-infrastructure/storage-infra

Mantis Concepts - Netflix, https://netflix.github.io/mantis/getting-started/concepts/

The Past and Present of Stream Processing (Part 9): Netflix's Custom-Built Mantis, https://taogang.medium.com/the-past-and-present-of-stream-processing-part-9-netflixs-custom-built-mantis-7b2ea3cbc2ec

Infrastructure Overview - Mantis - Netflix, https://netflix.github.io/mantis/internals/infrastructure-overview/

Stream-processing with Mantis - Netflix TechBlog, https://netflixtechblog.com/stream-processing-with-mantis-78af913f51a6

Introduction to Netflix Mantis | Baeldung, https://www.baeldung.com/java-netflix-mantis

Kafka Streams Basics for Confluent Platform, https://docs.confluent.io/platform/current/streams/concepts.html

Materialized Views in ksqlDB for Confluent Platform, https://docs.confluent.io/platform/current/ksqldb/concepts/materialized-views.html

Discretized Streams: Fault-Tolerant Streaming Computation at Scale - acm sigops, https://sigops.org/s/conferences/sosp/2013/papers/p423-zaharia.pdf

Realtime Data Processing at Facebook - ResearchGate, https://www.researchgate.net/publication/304021438_Realtime_Data_Processing_at_Facebook

Streaming Essentials: Types, Architectures, and Best Practices | by Dr. Yaroslav Zhbankov, https://medium.com/@yaroslavzhbankov/streaming-essentials-types-architectures-and-best-practices-47137df8b9e3

FoundationDB: The Ordered Key-Value Store Powering Apple and Snowflake - JusDB, https://www.jusdb.com/blog/foundationdb-ordered-key-value-store

CMU SCS 15-721 (Spring 2023) :: Snowflake, https://15721.courses.cs.cmu.edu/spring2023/slides/21-snowflake.pdf

What Is Databricks? Architecture, Use Cases, and How It Fits - Dawiso, https://www.dawiso.com/glossary/what-is-databricks-complete-guide-for-2025

Comprehensive Guide to Optimize Databricks, Spark and Delta Lake Workloads, https://www.databricks.com/discover/pages/optimize-data-workloads-guide

Data engineering with Databricks, https://docs.databricks.com/aws/en/data-engineering/

What is Photon in Databricks and, Why should you use it? - SunnyData, https://www.sunnydata.ai/blog/what-is-databricks-photon-and-why-use-it

Introducing Photon Engine for Delta Lake | Databricks Blog, https://www.databricks.com/blog/2020/06/24/introducing-photon-engine.html

Hybrid tables - Snowflake Documentation, https://docs.snowflake.com/en/user-guide/tables-hybrid

Ursa-For-Kafka Deep Dive: Write Path, Read Path, and Data Compaction | StreamNative, https://streamnative.io/blog/ursa-for-kafka-deep-dive-write-path-read-path-and-data-compaction

Ursa-For-Kafka Deep Dive: The Kafka Problem and Ursa's Storage & Leaderless Architecture | StreamNative, https://streamnative.io/blog/ursa-for-kafka-deep-dive-the-kafka-problem-and-ursas-storage-leaderless-architecture

What is Apache Kafka and how does it work? | by Stanislav Kozlovski - Medium, https://stanislavkozlovski.medium.com/what-is-apache-kafka-and-how-does-it-work-16023aa2efee

TreeCat: Standalone Catalog Engine for Large Data Systems - arXiv, https://arxiv.org/html/2503.02956v1

FoundationDB: Key Technologies | CrackingWalnuts, https://crackingwalnuts.com/key-technologies/foundationdb

A Distributed Unbundled Transactional Key Value Store - FoundationDB, https://www.foundationdb.org/files/fdb-paper.pdf

Lineage in Unity Catalog | Databricks on AWS, https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage

Lineage in Unity Catalog - Azure Databricks - Microsoft Learn, https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage

Unity Catalog Lineage: Lineage That Just Works - Databricks Community, https://community.databricks.com/t5/community-articles/unity-catalog-lineage-lineage-that-just-works/td-p/141855

Databricks Unity Catalog: Supported transformation details, https://productresources.collibra.com/docs/collibra/latest/Content/CollibraDataLineage/DataSources/DatabricksUnityCatalog/ref_databricks-supported-transformations.htm

Overview • Architecture center - Palantir, https://palantir.com/docs/foundry/architecture-center/overview/

Palantir Ontology: Architecture & Benefits - PuppyGraph, https://www.puppygraph.com/blog/palantir-ontology

Ontology architecture - Palantir, https://palantir.com/docs/foundry/object-backend/overview/

Feature Stores: The CEO's Guide - Scribble Data, https://www.scribbledata.io/blog/feature-stores-the-ceos-guide/

Feature Stores - A Hierarchy of Needs - ApplyingML, https://applyingml.com/resources/feature-stores/

Feature Store For ML, https://www.featurestore.org/

Search Results for “russia” – Robohub, https://robohub.org/search/russia/feed/rss2/

architecture-overview.md - linkedin/venice · GitHub, https://github.com/linkedin/venice/blob/main/docs/getting-started/learn-venice/architecture-overview.md

GitHub - linkedin/venice: Venice, Derived Data Platform for Planet-Scale Workloads., https://github.com/linkedin/venice

Google Zanzibar - Wikipedia, https://en.wikipedia.org/wiki/Google_Zanzibar

Zanzibar-Inspired Permissions Systems: A Landscape Review | AuthZed.com, https://authzed.com/blog/zanzibar-implementations

The Google Zanzibar Paper, annotated by AuthZed, https://authzed.com/zanzibar/2IsqbhEn3a:0:B

How Airbnb Supports Co-Hosting - by Angeline Rao - Medium, https://medium.com/airbnb-engineering/how-airbnb-supports-co-hosting-edfb11d88575

Building a Large-Scale ERP: Lessons from Facebook, LinkedIn, and Instagram - ClefinCode, https://clefincode.com/blog/global-digital-vibes/en/building-a-large-scale-erp-lessons-from-facebook-linkedin-and-instagram

Preview 7 Open Source Projects from the Uber Open Summit, https://www.uber.com/us/en/blog/uber-open-source-overview-2018/

Overview • Ontology - Palantir, https://palantir.com/docs/foundry/ontology/overview/

Palantir Calls It an Ontology. Academics Disagree. Both Are Right. Conceptual Comparison and 40 Years of Evolution - Pebblous, https://blog.pebblous.ai/project/CURK/ontology/palantir-vs-classic-ontology/en/

The Architecture of Time - Modeling, Efficiency, and ... - IRIS Unimore, https://iris.unimore.it/retrieve/fa304ad1-e85c-4847-92fa-47121c9300a1/Guiduzzi%20Giacomo%20-%20Latest.pdf

M3 vs OpenTSDB - InfluxDB, https://www.influxdata.com/comparison/m3-vs-tsdb/

M3: Open Source Metrics Engine, https://m3db.io/

Go and Uber's time series database m3 | PDF - Slideshare, https://www.slideshare.net/slideshow/go-and-ubers-time-series-database-m3/61588786

Graphs • Explore data lineage - Palantir, https://palantir.com/docs/foundry/data-lineage/explore-lineage/

Why we built it: Solution Designer & AIP Architect - Palantir Developer Community, https://community.palantir.com/t/why-we-built-it-solution-designer-aip-architect/2666

Presentation: Mantis: Netflix's Event Stream Processing System - QCon San Francisco, https://qconsf.com/sf2014/presentation/mantis-netflixs-event-stream-processing-system-0.html

Design a Pub/Sub System: The Complete Guide (2026), https://www.systemdesignhandbook.com/guides/design-a-pub-sub-system/

Kafka Vs Pub/Sub - Key Differences - Airbyte, https://airbyte.com/data-engineering-resources/kafka-vs-pubsub

Message Queues vs Pub/Sub - Which Pattern to Use for Your Backend - Encore Cloud, https://encore.dev/articles/message-queues-vs-pubsub

Snowflake Hybrid Tables: What It Is & How It Works - Kanerika, https://kanerika.com/blogs/snowflake-hybrid-tables/

Getting Started with Hybrid Tables - Snowflake, https://www.snowflake.com/en/developers/guides/getting-started-with-hybrid-tables/

Database Engineering - Snowflake Careers, https://careers.snowflake.com/us/en/database-engineering

Migrating metrics from InfluxDB to M3 - The Stack Overflow Blog, https://stackoverflow.blog/2021/12/01/migrating-metrics-from-influxdb-to-m3/

S-1/A - SEC.gov, https://www.sec.gov/Archives/edgar/data/1321655/000119312520250103/d904406ds1a.htm


====================================================================
PROJECT UPDATE (integration record — added 2026-07-22, Bible v0.2)
====================================================================
- Source: "Enterprise Data Infrastructure Architecture.docx". Survey of Meta (Scribe/Tulip/TAO/Gorilla), LinkedIn (Brooklin/Samza/Venice), Netflix (Mantis/Keystone/Atlas/Metacat), Uber (Michelangelo/M3/H3), Snowflake (FoundationDB catalog, micro-partitions), Databricks (Delta/Photon/Unity), Confluent (KRaft/tiered storage), Palantir (OMS/OSS/Funnel/Apollo), Google Zanzibar/Airbnb Himeji — culminating in a proposed Decision Intelligence Data Platform (DIDP).
- Key Discoveries (recurring timeless patterns): unbundled database engines; log-structured append + background compaction; dual-storage topologies for hybrid latency; MVCC/OCC non-blocking concurrency; semantic ontology as unifying layer; runtime (not static) column-level lineage; deterministic simulation testing (FoundationDB Flow); ReBAC authorization.
- Architecture Impact: DIDP becomes the provisional physical substrate for the ontology layers of R2 (Content Layer <-> append-only log + object storage; Assertion Layer <-> transactional catalog + lakehouse; lineage <-> provenance). ReBAC noted as the access-control model.
- New Open Questions: how the 4-layer ontology maps onto DIDP tiers; whether an off-the-shelf graph store can host the Assertion Layer at scale (-> Phase 5 R35).
- Confidence: High for the survey portions (well-documented production systems); Medium for the DIDP synthesis (untested composition).
- Recommended Next: Phase 5 research should stress-test DIDP against the knowledge-representation decisions of Phase 2 rather than treating it as fixed.
