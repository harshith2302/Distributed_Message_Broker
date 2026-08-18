# Project Summary: Distributed Pub/Sub Message Broker with Load-Balanced Multi-Broker Architecture

**Type:** Self Project
**Language / Stack:** C, POSIX Sockets (TCP), pthreads, Bash, Makefile, Matplotlib (benchmarking)

---

## 1. One-line description

A distributed publish/subscribe messaging system in C, built from raw TCP sockets, with a dedicated load balancer that partitions topics across multiple broker nodes so the system can scale horizontally as publishers, subscribers, and topics grow.

---

## 2. What the system does

- **Brokers (`server.c`)** — multi-threaded TCP servers that maintain an in-memory topic table. Each broker accepts publisher and subscriber connections, routes `"topic:message"` payloads to every subscriber currently registered on that topic, and manages subscriber lifecycle (add / remove) safely under concurrent access.
- **Load Balancer (`load-balancer.c`)** — a standalone routing service that every client contacts first. It maps each topic to exactly one broker using a modulo-hash scheme (`broker = topic_index % num_brokers`), so topic ownership is spread evenly across all registered brokers, then hands the client the broker's `ip:port` to connect to directly.
- **Publisher client (`client-pub.c`)** — connects to the load balancer, resolves the broker for a topic, publishes randomly generated topic/message pairs at randomized intervals (simulating think-time), and **caches broker connections** so repeated topics don't re-trigger a load-balancer lookup or a new TCP handshake.
- **Subscriber client (`client-sub.c`)** — subscribes to a random subset of available topics, opens one connection per broker it needs, and spins up a dedicated listener thread per broker connection to receive and print messages asynchronously in real time.
- **Load generator (`loadgen.sh`, `loadgen-pub.sh`)** — Bash harness that spawns a configurable number of concurrent publisher and subscriber processes against the deployed brokers/load balancer and times the full run end-to-end.

The system was deployed and tested across multiple networked Linux machines (binaries copied and run remotely via SSH), validating that brokers, load balancer, and clients operate correctly as independent processes over a real network rather than just on localhost.

---

## 3. Architecture

```
Publishers / Subscribers
        |
        v
   Load Balancer  --- topic_index % num_brokers --->  routes to owning broker
        |
        v
   Broker 1   Broker 2   Broker 3   ...   (each owns a disjoint subset of topics)
   (mutex-protected topic/subscriber table, thread-per-connection)
```

- **Concurrency model:** thread-per-connection — every accepted socket (broker, load balancer) is handed to its own detached `pthread`, so each publisher/subscriber is served independently without blocking others.
- **Thread safety:** a single `pthread_mutex_t` guards the shared topic table (topic creation, subscriber add/remove, message fan-out) inside each broker, preventing race conditions under concurrent publish/subscribe traffic.
- **Scalability design:** topic ownership is statically partitioned across brokers via modulo hashing, so adding brokers increases aggregate topic-handling capacity without any single broker becoming a bottleneck for all topics.
- **Connection efficiency:** both client types cache resolved broker sockets per topic, avoiding redundant load-balancer round-trips and TCP handshakes on repeat publishes/subscribes to the same topic.

---

## 4. Scale the design supports

| Parameter | Configured limit |
|---|---|
| Concurrent broker nodes | up to 100 |
| Topics tracked per broker | up to 1,000 |
| Subscribers tracked per topic | up to 100,000 |
| Message/topic buffer size | 1 KB per message frame |

*(These are the fixed-size capacities the data structures were designed for; actual benchmark runs below used a smaller, measurable load to produce reliable timing data.)*

---

## 5. Benchmark results

Performance was measured with the custom Bash load generator, sweeping both the number of messages published per publisher (10–50) and the broker count (1 vs. 3 brokers), across two client-load profiles. Wall-clock completion time was captured with `time` for each run (see `plot1.png`, `plot2.png`).

**Profile A — 10 publishers / 10 subscribers**

| Messages per publisher | Total messages published | 1 broker (s) | 3 brokers (s) | Improvement |
|---:|---:|---:|---:|---:|
| 10 | 100 | ~7.2 | ~7.3 | ~0% |
| 20 | 200 | ~13.3 | ~13.2 | ~1% |
| 30 | 300 | ~21.0 | ~20.1 | ~4% |
| 40 | 400 | ~26.6 | ~26.0 | ~2% |
| 50 | 500 | ~30.2 | ~29.1 | ~4% |

**Profile B — 100 publishers / 100 subscribers (peak load tested)**

| Messages per publisher | Total messages published | 1 broker (s) | 3 brokers (s) | Improvement |
|---:|---:|---:|---:|---:|
| 10 | 1,000 | ~9.1 | ~9.1 | ~0% |
| 20 | 2,000 | ~14.5 | ~14.2 | ~2% |
| 30 | 3,000 | ~21.2 | ~22.5 | -6% |
| 40 | 4,000 | ~29.2 | ~27.1 | ~7% |
| 50 | 5,000 | ~34.8 | ~33.1 | ~5% |

**Key result:** at peak tested load — **200 concurrent client connections** (100 publishers + 100 subscribers) publishing **5,000 messages** in total, drawn from a catalog of **32 topics** and **60 sample message payloads**, with fan-out delivery to all matching subscribers — scaling from 1 broker to 3 brokers **reduced end-to-end completion time by up to ~7%**, confirming that topic-partitioned horizontal scaling improves throughput as load increases (gains were negligible at low message volumes, where per-connection setup dominates runtime).

*(Numbers above are read from the benchmark plots `plot1.png` / `plot2.png` generated during testing; treat as approximate.)*

---

## 6. Resume-ready bullet points

- Designed and built a distributed publish/subscribe messaging system in C using raw POSIX TCP sockets and `pthreads`, with a dedicated load balancer that partitions topics across broker nodes via modulo hashing for horizontal scalability.
- Implemented a thread-per-connection concurrency model with mutex-protected shared topic tables inside each broker, safely handling concurrent publish, subscribe, and message fan-out operations.
- Engineered publisher and subscriber client programs with automatic broker-connection caching, eliminating redundant load-balancer lookups and TCP handshakes on repeated topic access.
- Built a Bash-based load-generation harness to spawn and coordinate concurrent publisher/subscriber processes, and benchmarked the system end-to-end at up to 200 simultaneous client connections publishing 5,000 messages per run.
- Benchmarked 1-broker vs. 3-broker deployments across message volumes from 100 to 5,000 total published messages, showing up to a ~7% reduction in end-to-end completion time at peak load as brokers were added, validating the topic-partitioned scaling design.
- Deployed brokers, load balancer, and clients as independent processes across multiple networked machines (SSH-based multi-host deployment) to validate real network operation beyond localhost testing.

---

## 7. Tech stack

`C` · POSIX TCP Sockets (`socket`, `bind`, `listen`, `accept`, `connect`) · `pthreads` (thread-per-connection, mutexes) · Bash (load generation & orchestration) · `Makefile` build system · Matplotlib (Python) for benchmark visualization · Multi-machine Linux deployment over SSH
