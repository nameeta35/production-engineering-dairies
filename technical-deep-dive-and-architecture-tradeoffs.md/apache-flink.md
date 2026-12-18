# Apache Flink — Architecture, Stateful Stream Processing, and Fault Tolerance

These notes explore Flink from a distributed systems and production engineering perspective: how it partitions work, manages state at scale, handles failures, and provides consistent stream processing semantics.

## 1. What Problems does Flink solves

- Low-latency, high-throughput stream processing at scale.
- Stateful stream processing.
- Exactly-once state consistency and, with compatible sinks, end-to-end exactly-once processing.
- Event-time-aware processing and handling out-of-order events.

### When Flink may not be a good choice

- Small, simple batch jobs.
- Low-volume stateless processing tasks.
- Interactive querying or ad hoc analytics, where systems such as ClickHouse or BigQuery may be simpler to operate and query than Flink SQL.

## 2. Architecture

```mermaid
flowchart TD
    C[Client] --> JM[JobManager]
    JM --> TM1[TaskManager 1]
    JM --> TM2[TaskManager 2]
    JM --> TM3[TaskManager 3]
```

### JobManager

- Coordinates job execution and schedules subtasks on TaskManagers.
- Coordinates checkpointing, fault recovery, and rescaling.
- Maintains job metadata and execution graphs.

### TaskManager

- Executes subtasks.
- Manages local state for keyed operations.
- Communicates with the JobManager for checkpoint coordination and heartbeats.

### Other components

| Component | Responsibility |
| --- | --- |
| Client | Submits jobs to Flink. |
| Cluster manager (e.g., Kubernetes) | Provides resources for JobManagers and TaskManagers. |
| State backend | Manages working state, for example on the JVM heap or in embedded RocksDB. |
| Checkpoint storage | Persists state snapshots to durable storage such as S3 or HDFS. |

### Understanding Flink's processing model

A Flink job is a data processing pipeline represented as a directed graph. Data enters through a source, flows through transformations, and leaves through a sink. The JobManager coordinates execution of this graph, while TaskManagers execute its parallel units of work.

### Example: Ad click aggregation

Consider a pipeline that consumes click events from Kafka, partitions them by ad ID, aggregates them over five-minute windows, and writes results to PostgreSQL.

```mermaid
flowchart LR
    A[Kafka clicks topic] --> B[keyBy adId]
    B --> C[5-minute window aggregation]
    C --> D[(PostgreSQL)]
```

| Term | What it means | Ad-click example |
| --- | --- | --- |
| Event / record | An individual element of data processed by the pipeline. | A click containing `adId`, `userId`, and an event timestamp. |
| Source | A component that reads data from an external system and introduces it into Flink. | A Kafka source reads records from the clicks topic and tracks its reading position. |
| Stream | A sequence of records flowing between pipeline components. It can be bounded or unbounded. | A continuous flow of click events. |
| Transformation | An operation that changes, filters, groups, or redistributes a stream. | Filtering invalid clicks or grouping clicks by ad ID. |
| Operator | A processing component that executes logic on records, potentially maintaining state. Sources and sinks are also represented as operators in the execution pipeline. | A window aggregation operator maintains click counts per ad. |
| Sink | A component that delivers processed results to an external destination. | A JDBC sink writes aggregated counts to PostgreSQL. |
| State | Information retained across records to support ongoing computation. | The running click count for an ad within a window. |
| Window | A logical grouping of stream records, often based on time or count. | A five-minute event-time interval. |
| Job | The complete processing pipeline submitted to Flink. | The entire click aggregation pipeline. |
| Subtask | One parallel instance of an operator or chained task. | One of four parallel Kafka source readers. |
| Parallelism | The number of parallel instances of a processing stage. | Four source subtasks and two aggregation subtasks. |
| Task slot | A resource allocation unit within a TaskManager used to schedule tasks. | Two slots on each of two TaskManagers. |

## 3. Parallelism and task execution

A subtask is a unit of parallel work. A TaskManager is a worker process (JVM) that can execute multiple subtasks using task slots.

Within a single Kafka source, each Kafka partition is assigned to at most one source subtask at a time. A source subtask can read multiple Kafka partitions.

Consider a Kafka topic with four partitions and a Flink source with parallelism of four:

| Kafka partition | Source subtask |
| --- | --- |
| P0 | S0 |
| P1 | S1 |
| P2 | S2 |
| P3 | S3 |

One possible placement across two TaskManagers:

```mermaid
flowchart TD
    subgraph TM1[TaskManager 1]
        S0[Slot 1: Subtask 0]
        S1[Slot 2: Subtask 1]
    end
    subgraph TM2[TaskManager 2]
        S2[Slot 1: Subtask 2]
        S3[Slot 2: Subtask 3]
    end
    P0[Kafka P0] --> S0
    P1[Kafka P1] --> S1
    P2[Kafka P2] --> S2
    P3[Kafka P3] --> S3
```

This is a simplified placement example. With slot sharing, a slot can contain subtasks from different operators of the same job.

### Source parallelism vs. downstream parallelism

Kafka partitions limit the effective parallelism of the Kafka source, not necessarily the parallelism of downstream operators.

If Kafka has four partitions and Flink has ten source subtasks, only four source subtasks can actively read partitions; the remaining six have no partitions assigned.

After reading events, Flink can redistribute them using `keyBy()`. For example, camera events can be partitioned by `cameraId` and sent to stateful aggregation subtasks.

```mermaid
flowchart TD
    P0[Kafka P0] --> S0[Source S0]
    P1[Kafka P1] --> S1[Source S1]
    P2[Kafka P2] --> S2[Source S2]
    P3[Kafka P3] --> S3[Source S3]
    S0 --> K[keyBy cameraId: logical shuffle]
    S1 --> K
    S2 --> K
    S3 --> K
    K --> A[Aggregation subtask A]
    K --> B[Aggregation subtask B]
    A --> D[(DB or Kafka sink)]
    B --> D
```

The shuffle is a logical redistribution across downstream subtasks, not a centralized processing component. Records may cross the network when subtasks are on different TaskManagers.

## 4. How does Flink handle stateful operations at scale?

### 4.1 Partitioning state by key

`keyBy()` hash-partitions records so that all records for a given key are routed to the same downstream subtask at a given parallelism.

For example:

```text
User 1 -> Subtask A
User 2 -> Subtask B
```

Each subtask owns the keyed state assigned to it. This enables parallel processing without requiring shared mutable state across subtasks.

### 4.2 Local state management

Each subtask maintains its own working state locally when using heap or embedded RocksDB state backends. Normal state access does not require a remote database call.

| State backend | Characteristics |
| --- | --- |
| HashMapStateBackend (heap) | Suitable for relatively small state; low-latency access, constrained by JVM heap capacity. |
| EmbeddedRocksDBStateBackend | Suitable for large state, potentially GBs or TBs across a deployment; disk-backed, with caching and serialization overhead. |

RocksDB is an embedded key-value store running within the TaskManager process, rather than an external database service.

### 4.3 Checkpointing for fault tolerance

Subtasks snapshot their state and persist it to durable storage such as S3 or HDFS. Checkpointing is distributed across subtasks, allowing jobs to scale to thousands of subtasks, subject to resource and coordination limits.

### 4.4 State sharding and redistribution

When scaling up, scaling down, or recovering from failure, Flink can reassign keyed state to subtasks using **key groups**.

Suppose `maxParallelism = 128`. There are 128 key groups, numbered 0 through 127.

```text
keyGroup = hash(key) % maxParallelism
```

This is a conceptual formula; Flink uses a normalized MurmurHash of the key's hash code for key-group assignment.

Maximum parallelism determines the number of key groups and the upper bound on keyed operator parallelism. It should be planned before deployment because ordinary stateful rescaling does not change it.

Initial mapping with four subtasks, followed by rescaling to eight:

| Subtask | Parallelism = 4 | Parallelism = 8 |
| --- | --- | --- |
| 0 | 0–31 | 0–15 |
| 1 | 32–63 | 16–31 |
| 2 | 64–95 | 32–47 |
| 3 | 96–127 | 48–63 |
| 4 | — | 64–79 |
| 5 | — | 80–95 |
| 6 | — | 96–111 |
| 7 | — | 112–127 |

During rescaling, key groups are redistributed rather than independently rehashing every key against the new parallelism.

Benefits:

- Deterministic state restoration.
- Efficient redistribution of state at key-group granularity.
- Stable key-to-key-group mapping during ordinary rescaling.
- All events for a key continue to be routed to its assigned subtask.

Key grouping does not guarantee global event-time ordering or ordering across multiple upstream channels. It also does not guarantee minimum possible physical state movement during rescaling.

A very large number of key groups can increase metadata and checkpoint overhead.

### 4.5 Memory and performance optimizations

- Incremental checkpoints with RocksDB.
- State TTL to expire old keyed state where supported.
- Compression to reduce storage or transfer costs, at the expense of CPU.
- Operator chaining to reduce serialization and network overhead between compatible operators.
- Increasing parallelism can reduce the amount of state per subtask and distribute recovery work, assuming reasonably balanced keys. The trade-off is increased resource and coordination overhead.

## 5. Checkpointing and fault tolerance

Flink periodically creates consistent distributed checkpoints, asynchronously persisting state to durable storage such as S3.

Checkpoint frequency is configurable. For example, a job might use an interval of 5–30 seconds, depending on its state size, throughput, and recovery requirements. This is an illustrative range, not a universal recommendation or default.

```mermaid
flowchart LR
    A[Event arrives] --> B[Local RocksDB state update]
    B --> C[Checkpoint triggered]
    C --> D[RocksDB snapshot]
    D --> E[(S3 or HDFS)]
```

### What if a TaskManager fails before the next checkpoint completes?

- Local RocksDB state may be lost if the worker or its disk is lost.
- Flink restores state from the latest successfully completed checkpoint.
- Events processed after the restored source position are replayed from a replayable source such as Kafka and aggregated again.

### Checkpoint interval trade-offs

| Shorter interval | Longer interval |
| --- | --- |
| More frequent checkpoint overhead | Less frequent checkpoint overhead |
| Typically less work to replay after failure | Potentially more events to replay after failure |
| More frequent snapshot-related I/O and CPU activity | Less frequent snapshot-related I/O and CPU activity |

With durable checkpoints and sufficient source retention, a longer interval does not inherently cause data loss; it increases potential replay work.

### How does Flink reduce recovery time and checkpoint overhead?

**Incremental checkpoints:** RocksDB checkpoints reuse previously persisted immutable SST files and upload newly required files instead of uploading the entire state each time. Large working state can remain on local disk. This reduces checkpoint upload overhead, but does not necessarily make restoration faster.

**Local recovery:** Where enabled and local files survive, Flink can reuse local state files to reduce remote downloads during recovery.

**Unaligned checkpoints:** Traditional aligned checkpoints wait for checkpoint barriers to align across input channels, which can delay checkpoint completion under backpressure. Unaligned checkpoints include in-flight buffers in the snapshot, reducing the need to wait for alignment. The trade-off is potentially larger checkpoints and additional restore work.

## 6. How does Flink guarantee exactly-once semantics?

Flink combines consistent checkpoints, source replay, and compatible transactional or idempotent sinks to provide end-to-end exactly-once effects.

Consider a Kafka-to-Flink-to-Kafka pipeline using a transactional Kafka sink configured for exactly-once delivery.

```mermaid
flowchart LR
    K[Kafka input P0] --> S[Source]
    S --> O[Stateful operator]
    O --> T[Transactional sink]
    T --> Q[Kafka output topic]
    S -. Source offsets .-> C[Checkpoint 1]
    O -. Operator state .-> C
    T -. Transaction metadata .-> C
```

### Example: Kafka offsets 100, 101, 102

| Input offset | Processing |
| --- | --- |
| 100 | Process event, update state, write output to TXN-1. |
| 101 | Process event, update state, write output to TXN-1. |
| 102 | Next event to read at the checkpoint boundary. |

1. Flink updates operator state and writes output to TXN-1. The transaction is still open; its records are not visible to Kafka consumers configured with `read_committed`.
2. Flink checkpoints source offsets, operator state, and the sink's pending transaction metadata.
3. After the checkpoint completes successfully, Flink instructs the sink to commit TXN-1.
4. The committed output becomes visible to `read_committed` consumers. The checkpoint and sink commit protocol maintain consistency between source progress, state, and output.

### What happens if a TaskManager fails?

If checkpoint 1 completed, Flink restores:

- The next source offset (102 in this example).
- Operator state.
- Pending sink transaction metadata, as applicable.

Kafka consumption resumes from offset 102.

| Failure scenario | Recovery behavior |
| --- | --- |
| TXN-1 already committed | The completed checkpoint prevents replay of offsets 100 and 101; recovery resolves the recorded transaction without writing those outputs again. |
| Checkpoint completed but TXN-1 not yet committed | The sink recovers and completes the pending transaction, subject to transaction validity. |
| Failure before checkpoint completion | Flink restores an earlier completed checkpoint, discards or aborts uncommitted output as appropriate, and replays the corresponding events into a new transaction. |

Exactly-once does not mean that an event is physically executed only once. Events can be replayed; the guarantee concerns consistent state and committed output. Kafka transaction IDs alone do not deduplicate arbitrary application events. Correct connector configuration, transaction timeouts, source retention, and consumer isolation are necessary for the end-to-end guarantee.

## 7. How does Flink handle out-of-order events?

Flink uses event time and watermarks to track progress through a stream even when events arrive out of order.

Consider bounded out-of-orderness of five minutes.

```text
watermark ≈ maximumEventTimeSeen - 5 minutes
```

This is a simplified formula. Flink's bounded-out-of-orderness generator also accounts for timestamp boundary semantics, and downstream watermarks depend on upstream watermark progress.

| Arrival order | Event time | Illustrative watermark |
| --- | --- | --- |
| Event 1 | 10:01 | 09:56 |
| Event 2 | 10:04 | 09:59 |
| Event 3 | 10:02 | 09:59 |

Event 3 arrives out of order but its timestamp (10:02) is ahead of the watermark (09:59), so it can be included in its event-time window.

### Bounded out-of-orderness vs. allowed lateness

These are separate settings:

- Bounded out-of-orderness controls how far the watermark trails the maximum observed event timestamp.
- Allowed lateness controls how long an event-time window remains eligible for updates after its initial firing.

### When would the 10:02 event be dropped?

Assume a five-minute tumbling window covering `[10:00, 10:05)`.

When the watermark reaches approximately 10:02, the event is behind the watermark, but its window has not yet closed. It can still be accepted.

| Allowed lateness | Approximate watermark at window cleanup |
| --- | --- |
| 0 minutes (default) | 10:05 |
| 5 minutes | 10:10 |

With five minutes of bounded out-of-orderness, these watermarks correspond approximately to maximum observed event times of 10:10 and 10:15, respectively, assuming a single active input and timely watermark emission.

### What happens to events arriving after allowed lateness?

Once the watermark reaches the window cleanup threshold (the window's maximum timestamp plus allowed lateness):

- Flink drops events that can no longer be assigned to a retained window by default.
- If a late-data side output is configured, those events can be routed to it instead.

Window state is cleaned up after the window ends and its allowed lateness expires. Keeping a large allowed-lateness interval increases potential state size and may produce updated window results that downstream sinks need to handle.

## 8. How does Flink handle partitioning?

The following are the three partitioning strategies covered in these notes; Flink also supports other distribution strategies.

### Rebalance (round-robin)

```text
Subtask 0 <- C1
Subtask 1 <- C2
Subtask 2 <- C1
Subtask 3 <- C3
```

Records are distributed in round-robin fashion across downstream subtasks. Events with the same camera ID may be sent to different subtasks.

Use cases: stateless processing and load balancing.

### keyBy (hash partitioning)

```text
keyGroup = normalizedHash(cameraId) % maxParallelism
targetSubtask = floor(keyGroup * parallelism / maxParallelism)
```

- All events for the same key go to the same downstream subtask at a given parallelism.
- Enables keyed stateful processing.
- Can create hot partitions when some keys receive significantly more traffic than others.

### Broadcast

The same data is sent to every downstream subtask. Useful for distributing rules, configuration, or model updates to parallel processing operators.

## 9. Handling hot keys and data skew

A hot key can overload a single stateful subtask even when the other subtasks have spare capacity.

- **Composite keys:** For example, `userId + timeBucket`, where the application's aggregation semantics permit it.
- **Key splitting / salting:** Distribute a busy key across multiple logical shards.
- **Two-stage aggregation:** Aggregate locally by salted key, then merge partial results globally by the original key.
- **Asynchronous external I/O:** Use async I/O when events require external calls, reducing blocking on external services. This addresses I/O bottlenecks rather than directly resolving hot-key skew.

```mermaid
flowchart TD
    H[Hot key] --> A[Shard 0]
    H --> B[Shard 1]
    H --> C[Shard 2]
    A --> D[Merge partial aggregates by original key]
    B --> D
    C --> D
```

Key splitting and two-stage aggregation require operations that can be correctly combined, such as counts and sums. They may not preserve semantics for order-dependent operations.

## 10. Flink windows

A window groups elements in a stream by time or count for processing and aggregation.

| Window type | Characteristics |
| --- | --- |
| Tumbling | Fixed-size, non-overlapping windows. |
| Sliding | Fixed-size windows that overlap when the slide interval is smaller than the window size. |

## 11. Production engineering trade-offs

| Design consideration | Trade-off |
| --- | --- |
| Operational complexity | Distributed job execution, state management, monitoring, and recovery introduce operational overhead. |
| Source parallelism | Kafka partition count limits active Kafka source readers. |
| Checkpointing | Snapshot overhead can reduce throughput; checkpoint frequency affects replay work. |
| Stateful processing | Heap or RocksDB state consumes memory, disk, and checkpoint storage resources. |
| Increasing parallelism | Can distribute state and recovery work but increases coordination and resource overhead. |
| Allowed lateness | Accommodates delayed events but increases window state retention. |
| Key partitioning | Enables local state ownership but can introduce hot keys and uneven workloads. |

## References for technical verification

- [Flink architecture](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/flink-architecture/)
- [Stateful stream processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/)
- [State backends](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/)
- [Checkpointing](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/checkpointing/)
- [Windows](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/)
- [Kafka connector](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/)
