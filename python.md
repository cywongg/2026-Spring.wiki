~~~
Complete Prep Guide by Category
CATEGORY 1: Python Deep Dive

Background knowledge you need:

Python's memory model and garbage collection (reference counting + cyclic GC). The GIL — what it is, why it exists, when it matters, when it doesn't. The difference between multiprocessing, multithreading, and asyncio — when to use each. Python's data model (dunder methods, descriptors, metaclasses at a conceptual level). Generators and iterators (lazy evaluation, memory efficiency). Context managers and resource management. Decorators (including functools.wraps, decorator factories). Type hints and their role in large codebases. Python packaging and dependency management. Profiling and optimization (cProfile, line_profiler, memory_profiler).

Questions to prep:

Explain the GIL. When does it matter? When doesn't it? How do you achieve true parallelism in Python?

The GIL (Global Interpreter Lock) is a mutex in CPython that allows only one thread to execute Python bytecode at a time. It matters for CPU-bound work (threads won't parallelize computation). It doesn't matter for I/O-bound work (threads release the GIL during I/O operations like network calls, file reads). For true parallelism: use multiprocessing (separate processes, separate GILs), or use C extensions that release the GIL, or use asyncio for I/O-bound concurrency.
What's the difference between threading, multiprocessing, and asyncio? When would you use each?

Threading: I/O-bound tasks where you need concurrent waiting (e.g., multiple API calls). Limited by GIL for CPU work. Multiprocessing: CPU-bound tasks needing true parallelism (e.g., data processing). Higher memory overhead (separate memory spaces). Asyncio: High-concurrency I/O-bound tasks (e.g., thousands of network connections). Single-threaded, cooperative multitasking. Lower overhead than threading for massive concurrency.
How does Python's garbage collector work?

Two mechanisms: (1) Reference counting — each object has a count of references to it; when it hits zero, memory is freed immediately. (2) Cyclic garbage collector — periodically detects and collects reference cycles (objects that reference each other but are unreachable). The cyclic GC uses generational collection (gen0, gen1, gen2) — newer objects are collected more frequently.
Write a thread-safe singleton in Python.

Use threading.Lock in new or use a module-level instance (modules are singletons in Python). Discuss double-checked locking pattern and why Python's GIL makes some patterns simpler but you still need locks for correctness.
Explain Python decorators. Write a decorator that retries a function N times with exponential backoff.

Decorators are functions that take a function and return a modified function. For retry with backoff: use functools.wraps, accept parameters via decorator factory pattern, implement sleep with 2^attempt * base_delay, catch specific exceptions.
What are generators? Why are they useful for processing large datasets?

Generators are lazy iterators that yield values one at a time instead of materializing entire sequences in memory. Useful for processing large files/datasets that don't fit in memory — you process one chunk at a time. Also useful for infinite sequences and pipeline-style processing.
Explain context managers. How would you implement one? When would you write a custom one?

Context managers handle setup/teardown via enter/exit (or @contextmanager decorator). Custom ones for: database connections, file locks, temporary state changes, timing blocks, resource pools. The key value is guaranteed cleanup even if exceptions occur.
What's the difference between deepcopy and copy? When does this matter in production systems?

copy creates a new object but references the same nested objects (shallow). deepcopy recursively copies everything. Matters when you have mutable nested structures (lists of dicts, etc.) and need to modify a copy without affecting the original — common in trading systems where you might snapshot a state.
How would you profile a slow Python application? Walk me through your approach.

Start with cProfile for function-level timing. Use line_profiler for line-by-line analysis of hot functions. Use memory_profiler if memory is the concern. For production: use sampling profilers (py-spy) that don't require code modification. Look at algorithm complexity first, then optimize hot paths. Consider whether the bottleneck is CPU, I/O, or memory.
Explain Python's __slots__. When and why would you use them?

slots replaces the per-instance dict with a fixed set of attributes. Reduces memory usage significantly when creating millions of instances (e.g., market data tick objects). Also slightly faster attribute access. Trade-off: no dynamic attribute addition, complications with inheritance.
How would you design a Python application that needs to handle 10,000 concurrent WebSocket connections?

asyncio with an async WebSocket library (websockets or aiohttp). Single event loop handles all connections cooperatively. Key considerations: backpressure handling, connection lifecycle management, graceful degradation under load, monitoring connection health.
What's the difference between is and ==? When can this cause bugs?

is checks identity (same object in memory), == checks equality (same value). Bugs: Python interns small integers (-5 to 256) and short strings, so is works coincidentally for these but fails for larger values. Never use is for value comparison except with None/True/False/singletons.
Explain Python's descriptor protocol. How do properties work under the hood?

Descriptors implement get, set, and/or delete. They control attribute access on classes. property() is a descriptor — it defines getter/setter/deleter methods that are called when you access/assign the attribute. This is how ORMs, validation, and lazy loading work.
How would you implement a connection pool in Python?

Use a thread-safe queue (queue.Queue) to hold connections. acquire() blocks until a connection is available (or times out). release() returns connection to pool. Handle stale connections (health check on acquire), maximum pool size, connection creation on demand vs. pre-created. Consider using contextmanager for automatic release.
What are the performance implications of Python exception handling? Should you use exceptions for flow control?

Try blocks are cheap if no exception occurs (near-zero cost). Raising/catching exceptions is expensive (stack unwinding, traceback creation). In Python, EAFP (Easier to Ask Forgiveness than Permission) is idiomatic — using try/except for expected conditions (like KeyError on dict access) is acceptable and often faster than checking first. But don't use exceptions for high-frequency expected paths in hot loops.
CATEGORY 2: Linux/UNIX Systems

Background knowledge:

Process lifecycle (fork, exec, wait, signals). File descriptors, pipes, sockets. Virtual memory, page faults, swapping. Filesystem hierarchy, inodes, file permissions. Systemd (service management, journalctl). Cgroups and namespaces (foundation of containers). Network stack (TCP/IP, routing, iptables/nftables). Performance tools: top/htop, vmstat, iostat, sar, perf, strace, ltrace. /proc and /sys filesystems. Signals (SIGTERM, SIGKILL, SIGHUP, SIGUSR1).

Questions:

A process is consuming 100% CPU. Walk me through how you'd diagnose it.

top/htop to identify the process. strace -p PID to see what syscalls it's making. perf top -p PID for CPU profiling (which functions are hot). Check if it's stuck in a loop (strace shows repetitive pattern). For Java/Python: thread dump or py-spy to see what code is executing. Check if it's a legitimate workload spike or a bug (infinite loop, busy-wait).
Explain the difference between a process and a thread from the Linux kernel's perspective.

In Linux, both are tasks (task_struct). Threads share memory space, file descriptors, and signal handlers with other threads in the same process. Processes have separate memory spaces. Under the hood, clone() system call creates both — the flags determine what's shared. Threads are "lightweight processes" that share more resources.
What happens when you type ./program and press Enter? Describe the full lifecycle.

Shell forks a child process (fork()). Child calls execve("./program") — kernel loads the ELF binary, sets up memory mappings (text, data, BSS, heap, stack), links dynamic libraries (ld-linux.so), sets instruction pointer to entry point. Program runs. On exit, calls exit() syscall, kernel cleans up resources, parent is notified via SIGCHLD/wait().
A service is responding slowly. How do you determine if it's CPU-bound, I/O-bound, or network-bound?

top: check CPU% vs wait%. High CPU% = CPU-bound. High wa% = I/O-bound. iostat: check disk utilization and await times. ss/netstat: check connection states, send/receive queues. strace with timing (-T flag): see which syscalls are slow. vmstat: check for swapping (si/so columns). If network: tcpdump/wireshark to check latency, retransmissions.
Explain virtual memory. What's a page fault? What's the difference between minor and major page faults?

Virtual memory: each process has its own address space mapped to physical memory by the MMU via page tables. A page fault occurs when a process accesses a page not currently in physical memory. Minor fault: page is in memory (just not in page table) — e.g., first access to mmap'd file already in page cache. Major fault: page must be read from disk (swap or file) — expensive, causes process to block.
How does TCP work? Explain the three-way handshake, flow control, and congestion control.

Three-way handshake: SYN → SYN-ACK → ACK establishes connection. Flow control: receiver advertises window size (how much data it can buffer); sender doesn't exceed it. Congestion control: sender maintains congestion window (cwnd); starts small (slow start), doubles each RTT until packet loss detected, then reduces (congestion avoidance). Algorithms: Reno, Cubic, BBR.
What's the difference between TCP and UDP? When would you use UDP in a trading system?

TCP: reliable, ordered, connection-oriented. UDP: unreliable, unordered, connectionless, lower latency. In trading: UDP for market data multicast (one sender, many receivers; if you miss a packet, the next update supersedes it anyway). Also for internal low-latency communication where application-level sequencing handles lost packets faster than TCP retransmission.
Explain what happens at the OS level when a Python script opens a file and reads it.

open() → syscall to kernel → kernel checks permissions, creates file descriptor entry in process's fd table, opens inode. read() → kernel checks page cache; if data is cached, copies to user buffer (minor fault or no fault). If not cached, issues I/O request to block device driver, process sleeps until data arrives, then data goes to page cache and user buffer. File descriptor is an integer index into the process's open file table.
How do cgroups work? How does Kubernetes use them?

Cgroups (control groups) are a Linux kernel feature that limits, accounts for, and isolates resource usage (CPU, memory, I/O, network) of process groups. Kubernetes uses cgroups to enforce resource requests/limits on pods — when you set memory limit 512Mi, kubelet configures the container's cgroup to OOM-kill the process if it exceeds 512MB.
What tools would you use to debug network connectivity issues between two services?

ping (basic connectivity), traceroute (path), ss/netstat (connection state, queues), tcpdump/tshark (packet capture), curl with timing (-w), dig/nslookup (DNS), iptables -L (firewall rules), /proc/net/tcp (kernel connection table). For Kubernetes: check service/endpoint objects, DNS resolution within pods, network policies.
Explain Linux signals. What's the difference between SIGTERM and SIGKILL? How should a production service handle SIGTERM?

SIGTERM: graceful termination request, can be caught/handled. SIGKILL: immediate termination, cannot be caught. A production service should catch SIGTERM, stop accepting new requests, drain existing requests (finish in-flight work), close connections cleanly, flush buffers/logs, then exit. This is critical for zero-downtime deployments in Kubernetes (pod receives SIGTERM before being killed).
A machine is running out of memory. How do you investigate? What's the OOM killer?

Check: free -m (overall memory), top sorted by %MEM (which processes), /proc/meminfo (detailed breakdown), smem (per-process PSS/USS). The OOM killer is the kernel's last resort when memory is exhausted — it scores processes by memory usage and kills the highest-scored one. Check dmesg/journalctl for OOM killer messages. Investigate: memory leaks (growing RSS over time), unexpected caching, too many processes.
CATEGORY 3: Observability & Monitoring

Background knowledge:

The three pillars: metrics (time-series numerical data), logs (discrete events), traces (request flow across services). Prometheus architecture (pull model, TSDB, PromQL, alertmanager). Grafana for visualization. ELK/EFK stack (Elasticsearch, Logstash/Fluentd, Kibana). Distributed tracing concepts (spans, traces, context propagation) — Jaeger, Zipkin, OpenTelemetry. SLI/SLO/SLA concepts. Alert design (avoiding alert fatigue, actionable alerts). RED method (Rate, Errors, Duration) for services. USE method (Utilization, Saturation, Errors) for resources.

Questions:

Design an observability stack for a trading platform. What would you monitor?

Metrics: Prometheus scraping application metrics (order latency, fill rates, message queue depth, connection status to exchanges) + infrastructure metrics (CPU, memory, network, disk). Logs: structured JSON logs shipped via Fluentd to Elasticsearch, queryable via Kibana. Traces: OpenTelemetry instrumentation for order flow (from signal generation through execution). Dashboards: Grafana with separate views for trading ops (latency, PnL impact), platform health (resource utilization), and SLO tracking. Alerts: PagerDuty integration, severity-tiered.
What's the difference between monitoring and observability?

Monitoring tells you when something is wrong (predefined checks, thresholds, dashboards). Observability tells you WHY something is wrong — it's the ability to understand internal system state from external outputs. Observability requires high-cardinality data (traces with full context, structured logs with request IDs) that lets you ask arbitrary questions about system behavior without having predicted the question in advance.
How would you design alerts that don't cause alert fatigue?

Alert on symptoms (user-facing impact) not causes. Use SLO-based alerting (burn rate alerts — "at this rate, we'll exhaust our error budget in 6 hours"). Severity levels: page-worthy (revenue impact, data loss) vs. ticket-worthy (degraded but functional). Every alert must be actionable — if you can't do anything about it at 3am, it shouldn't page you. Regular alert review: delete alerts no one acts on. Multi-window, multi-burn-rate approach from Google SRE book.
Explain how Prometheus works. What are its limitations?

Prometheus: pull-based metric collection. Scrapes HTTP endpoints (/metrics) at configured intervals. Stores in local TSDB (time-series database). PromQL for querying. Alertmanager for routing alerts. Limitations: single-node (not natively distributed), limited long-term storage (typically 15-30 days), pull model struggles with short-lived jobs (use pushgateway), high cardinality labels cause memory/performance issues, no native log/trace support.
What metrics would you track for a market data feed?

Latency: end-to-end from exchange to application (p50, p95, p99). Throughput: messages/second, updates/second per instrument. Gaps: sequence number gaps indicating missed messages. Staleness: time since last update per instrument (detect stale feeds). Connection health: TCP state, reconnection count, heartbeat latency. Queue depth: backpressure in internal processing pipeline. Error rates: malformed messages, parsing failures. Compare against exchange-reported sequence numbers for completeness.
How does distributed tracing work? How would you implement it across microservices?

Each request gets a unique trace ID. As it crosses service boundaries, the trace ID is propagated (via HTTP headers, message metadata). Each service creates spans (start time, end time, metadata) linked to the trace. Spans have parent-child relationships showing the call graph. Implementation: use OpenTelemetry SDK — auto-instrumentation for common frameworks, manual instrumentation for custom logic. Export spans to Jaeger/Tempo for visualization. Critical for debugging latency in multi-service trading systems.
A dashboard shows latency spike at 9:30 AM every day. How do you investigate?

9:30 AM = market open. Correlate with: message volume spike (market data flood at open), CPU utilization, GC pauses, connection pool exhaustion, queue depth buildup. Check if it's consistent (same duration each day) or worsening. Look at: which specific operations are slow (traces), whether it resolves naturally (system catches up) or requires intervention. Solutions might include: pre-warming caches before open, scaling up resources during open, optimizing hot paths, adding circuit breakers.
CATEGORY 4: System Design

Background knowledge:

CAP theorem, consistency models (strong, eventual, causal). Load balancing strategies. Caching strategies (write-through, write-back, cache-aside). Message queues (Kafka, RabbitMQ) — when to use each. Database choices (relational vs. NoSQL vs. time-series). Horizontal vs. vertical scaling. Circuit breakers, bulkheads, retries with backoff. Rate limiting. Idempotency. Event-driven architecture. Microservices vs. monolith trade-offs.

Questions:

Design a system that collects, processes, and distributes market data to 50 internal applications with sub-millisecond latency.

Feed handlers connect to exchanges (one per exchange). Normalize data into internal format. Publish to shared memory or multicast for lowest latency (avoid serialization overhead). For applications tolerating slightly higher latency: Kafka or custom pub/sub. Tiered architecture: L1 (shared memory, nanoseconds, co-located apps), L2 (network multicast, microseconds, same datacenter), L3 (TCP, milliseconds, remote). Conflict resolution: sequence numbers from exchange. Monitoring: gap detection, latency measurement at each tier.
How would you design a deployment system for trading applications that can't afford downtime?

Blue-green or canary deployments. Trading-specific considerations: can only deploy outside market hours for critical path systems, so implement change windows. For non-critical: rolling deployments with health checks. Pre-deployment: automated testing against replay of historical market data. Rollback: instant (keep previous version hot, switch traffic). Feature flags for gradual rollout. Deployment automation: Jenkins/GitLab CI → container build → push to registry → Kubernetes rolling update with readiness probes. Audit trail: who deployed what, when, with what approval.
Design a log aggregation system that handles 100,000 events/second from 200 services.

Sources: structured JSON logs from each service. Collection: Fluentd/Filebeat sidecar per pod (in K8s) → Kafka (buffer, handles bursts, decouples producers from consumers). Processing: Kafka consumer (Logstash or custom) → enrichment (add metadata, parse fields) → Elasticsearch for indexing. Retention: hot/warm/cold architecture in Elasticsearch (recent data on SSD, older on HDD, oldest to S3). Query: Kibana for exploration, Grafana for dashboards. Scaling: Kafka partitioning by service, Elasticsearch sharding. Handle backpressure: if Elasticsearch is slow, Kafka buffers. Alert on ingestion lag.
You're designing an automation system for incident response. What would you build?

Detection: Prometheus alerts → Alertmanager → PagerDuty/Slack. Automated diagnostics: when alert fires, trigger runbook automation that collects relevant data (thread dumps, recent logs, metrics snapshot, connection states). Auto-remediation for known issues: restart hung processes, scale up under load, failover to backup, circuit-break degraded dependencies. Escalation: if auto-remediation fails, page human with pre-collected diagnostics. Post-incident: automated timeline generation from alert/action logs. Track MTTR, recurrence.
How would you design a system that monitors and automatically restarts failed trading processes across 100 servers?

Health check agent on each server: check process alive (pid file + /proc), check process responsive (send heartbeat request, expect response within timeout), check process functional (basic sanity check — e.g., can it respond to a test query). Central orchestrator: receives health reports, maintains desired state (which processes should run where). If failure detected: attempt restart (with backoff), if repeated failures: alert + potentially failover to standby. Consul or etcd for service discovery and health tracking. Critical: avoid split-brain scenarios where two instances of a trading process run simultaneously.
CATEGORY 5: Kubernetes & Containers

Background knowledge:

Pod lifecycle, ReplicaSets, Deployments, StatefulSets, DaemonSets. Services (ClusterIP, NodePort, LoadBalancer). Ingress controllers. ConfigMaps and Secrets. Resource requests and limits. Liveness, readiness, and startup probes. Horizontal Pod Autoscaler. Pod Disruption Budgets. Network policies. RBAC. Helm charts. Debugging: kubectl logs, exec, describe, events. Container networking (CNI plugins). Persistent volumes.

Questions:

A pod keeps restarting (CrashLoopBackOff). How do you debug it?

kubectl describe pod (check events, exit codes, reason). kubectl logs --previous (see logs from crashed container). Common causes: OOMKilled (check resource limits vs actual usage), application error on startup (check dependencies — DB, config), liveness probe failing (probe too aggressive, app slow to start — use startup probe), missing config/secrets. Exit code 137 = OOMKilled or SIGKILL. Exit code 1 = application error.
Explain the difference between liveness and readiness probes. When would you use each?

Liveness: "Is this container alive?" If it fails, Kubernetes restarts the container. Use for detecting deadlocks/hangs. Readiness: "Can this container serve traffic?" If it fails, pod is removed from service endpoints (no traffic routed to it). Use during startup, during dependency outages, during graceful shutdown. Critical distinction: a pod can be alive but not ready (e.g., warming cache, waiting for DB connection). Don't make liveness probe dependent on external services — that causes cascading restarts.
How do resource requests and limits work? What happens when a pod exceeds its memory limit?

Requests: what the scheduler uses for placement (guaranteed minimum). Limits: maximum allowed. CPU: throttled (not killed) when exceeding limit. Memory: OOMKilled when exceeding limit (hard boundary enforced by cgroups). Best practice: set requests based on normal usage, limits based on peak. Don't set CPU limits too tight (causes throttling, increases latency). Memory limits are critical for preventing noisy neighbors.
How would you implement zero-downtime deployments in Kubernetes?

Rolling update strategy with maxUnavailable=0, maxSurge=1+. Readiness probe that only passes when app is fully initialized. PreStop hook with sleep (allows time for endpoints to update before SIGTERM). Pod Disruption Budget (ensure minimum available during voluntary disruptions). Graceful shutdown handling (catch SIGTERM, drain connections, finish in-flight requests). For stateful apps: more complex — consider blue-green with traffic switching.
Design a Kubernetes deployment strategy for trading applications that must be stable during market hours.

Deploy only outside market hours (automated change freeze during 9:00-16:30). Pre-market deployment window with automated smoke tests (replay historical data, verify responses). Canary deployments for platform components (route 5% traffic first, monitor for 15 min). Rollback automation triggered by SLO violations. During market hours: only emergency hotfixes with dual sign-off. Pod Disruption Budgets preventing voluntary evictions during trading. Anti-affinity rules for HA across nodes/zones.
CATEGORY 6: CI/CD & Automation

Questions:

Design a CI/CD pipeline for a Python trading platform application.

Trigger: PR/merge to main. Steps: lint (flake8/ruff), type check (mypy), unit tests (pytest), integration tests (against test environment), security scan (bandit, dependency check), build container image, push to registry, deploy to staging, run smoke tests against staging, deploy to production (outside market hours, with approval gate). Key: fast feedback (parallel stages), reproducible builds (pinned dependencies, deterministic Docker builds), artifact versioning.
How would you automate the deployment of configuration changes to 50 services?

GitOps approach: configs in Git repo. Changes via PR (review, approval). Merge triggers automation: validate config (schema validation, dry-run), deploy to staging, run integration tests, deploy to production (rolling or canary). Tools: ArgoCD/Flux for Kubernetes, Ansible for non-containerized. Key: audit trail (who changed what), rollback capability (revert Git commit), validation before deployment (prevent bad configs from reaching production).
What's the difference between Ansible and Puppet? When would you use each?

Ansible: agentless, push-based, procedural (imperative). Great for orchestration, ad-hoc tasks, and environments where you can't install agents. Puppet: agent-based, pull-based, declarative. Better for maintaining desired state across large fleets over time. In practice at a trading firm: Ansible for initial provisioning and one-off automation, Puppet/Salt for ongoing configuration management of bare-metal servers. In Kubernetes-native environments: both are less relevant (replaced by Helm/Kustomize + GitOps).
CATEGORY 7: Trading Domain Knowledge

Background knowledge:

Order types (market, limit, stop, IOC, FOK). Order book (bids, asks, spread, depth). Market data levels (L1 = top of book, L2 = depth). FIX protocol (tag-value format, common message types: NewOrderSingle, ExecutionReport, MarketDataRequest). Exchange connectivity (direct market access, colocation). Asset classes (equities, futures, options, FX). Greek letters (delta, gamma, theta, vega) — at conceptual level. Market microstructure basics. Settlement cycles (T+1, T+2). Corporate actions (splits, dividends, mergers). Market hours across regions.

Questions:

What happens when a trading system goes down for 5 minutes during market hours?

Immediate impact: can't execute new orders, can't adjust hedges, existing limit orders may fill without the system tracking them (position reconciliation problem). Risk: unhedged exposure (if market moves against existing positions), missed opportunities, potential regulatory issues (failure to meet obligations). Recovery: reconcile positions with exchange/broker records, check for fills during downtime, recalculate risk, resume trading only after confirmed accurate state. Business impact: potentially millions in losses depending on portfolio size and market volatility.
Explain market data and why latency matters.

Market data = real-time price/volume information from exchanges. In systematic trading: strategies make decisions based on market data. If your market data is 1ms stale while a competitor's is current, they trade on better information. For market making: stale prices mean you're showing quotes based on outdated information — you get adversely selected (people trade against you when your quotes are wrong). Even for longer-term strategies: accurate real-time data is needed for proper risk management and execution.
What is the FIX protocol?

FIX (Financial Information eXchange) is the standard protocol for electronic trading communication. Tag=Value format delimited by SOH character. Common messages: 35=D (New Order Single), 35=8 (Execution Report), 35=0 (Heartbeat). Session layer (logon, sequence numbers, resend requests) + application layer (orders, executions, market data). Most broker/exchange connectivity uses FIX. Understanding sequence number gaps and message replay is critical for reliability.
What are the key differences between supporting a trading system vs. a regular web application?

Time sensitivity: market hours are sacred — downtime costs real money immediately. No "we'll fix it tomorrow." State complexity: positions, PnL, risk are all real-time stateful calculations. Correctness matters: a bug can cause massive financial loss or regulatory violation. Determinism: you need to be able to replay and reproduce issues. Regulatory requirements: audit trails, data retention. Recovery: you can't just restart fresh — you need to reconcile with external state (exchange, broker). Market-specific timing: overnight batch processing, pre-market checks, market-hours stability.
What are corporate actions and why do they matter for trading systems?

Corporate actions are events initiated by a company that affect its securities: stock splits, dividends, mergers, spin-offs, rights issues. They matter because they change reference data (price adjustment, share count, ticker changes) and affect positions (a 2:1 split doubles your share count but halves the price). If your system doesn't process them correctly: wrong position sizes, wrong PnL, wrong risk calculations, wrong trading signals. Automation is critical because there are thousands of corporate actions daily across global markets.
CATEGORY 8: Distributed Systems Concepts

Questions:

Explain the CAP theorem. What trade-offs do trading systems typically make?

CAP: Consistency, Availability, Partition tolerance — pick two (in reality, you must handle partitions, so you choose between C and A during partitions). Trading systems typically prioritize consistency for critical data (positions, orders — you can't have two systems disagreeing on your position) and availability for less critical paths (market data can tolerate brief staleness). In practice: use CP systems (consensus-based) for order state, AP systems for cached market data. Many internal systems use single-leader replication where the leader is the source of truth.
What is eventual consistency? Give an example where it's acceptable and one where it's not.

Eventual consistency: given no new updates, all replicas will converge to the same value. Acceptable: market data distribution (latest price will eventually propagate; brief staleness is tolerable). Not acceptable: position tracking (if two systems disagree on your position, you might accidentally double-trade or breach risk limits). Also not acceptable for order sequencing (must process in exact order).
How do you handle a "split brain" scenario in a distributed trading system?

Split brain: two nodes both think they're the leader, potentially making conflicting decisions. Prevention: use consensus protocols (Raft/Paxos), fencing tokens, leader leases with TTL. In trading context: catastrophic if two instances of a strategy both send orders (double exposure). Solutions: external consensus service (ZooKeeper/etcd) for leader election, "stonith" (shoot the other node in the head — forcibly kill the other before proceeding), require quorum for any action.
What's the difference between Kafka and RabbitMQ? When would you use each?

Kafka: distributed log, messages are persisted and can be replayed, consumers pull, partitioned for parallelism, high throughput, ordered within partition. Good for: event sourcing, stream processing, high-throughput market data distribution, audit logs. RabbitMQ: traditional message broker, messages consumed and deleted, push-based, routing flexibility (exchanges, queues, bindings), lower latency for single messages. Good for: task queues, RPC patterns, lower-volume business events with complex routing needs.
CATEGORY 9: Coding Questions (Practical)

Questions to practice:

Implement a rate limiter (token bucket or sliding window).
Implement a simple in-memory cache with TTL and LRU eviction.
Write a script that monitors a process and restarts it if it dies, with exponential backoff.
Parse and process a large log file (multi-GB) efficiently in Python.
Implement a pub/sub system in Python.
Write a connection pool with configurable max connections and timeout.
Implement a circuit breaker pattern.
Write a function that detects and reports gaps in a sequence of market data messages.
Implement a simple task scheduler that executes tasks at specified intervals.
Write a decorator that measures and logs function execution time, with configurable threshold for alerting.
For each of these, practice writing clean, production-quality Python with proper error handling, logging, and testability.

CATEGORY 10: Behavioral / Situational

Questions:

Tell me about a time you debugged a critical production issue under time pressure.

Use your L3 support experience at SocGen. Structure: situation (what broke, business impact), action (how you diagnosed, what tools you used, how you communicated), result (resolution time, prevention measures).
How do you prioritize when multiple systems need attention simultaneously?

Framework: business impact (revenue-generating systems first), blast radius (how many users/functions affected), urgency vs. importance. In trading: anything affecting live trading > anything affecting pre-trade analytics > anything affecting post-trade reporting. Communicate status to stakeholders.
Describe a system you designed from scratch. What trade-offs did you make?

Use your CI/CD automation service or the market intelligence platform. Discuss: why you chose the architecture, what alternatives you considered, what you'd do differently now.
How do you work with non-technical stakeholders (traders, quants)?

From your experience at SocGen. Key: translate technical concepts into business impact, understand their priorities (make money, manage risk), be responsive during market hours, propose solutions not just problems.
Tell me about a time you improved a system's reliability.

Your market data connector reliability improvement is perfect for this. Quantify the improvement.
Summary: Your Prep Priority Order
Given your background and the role, prioritize in this order:

Python deep dive (most likely to be tested heavily — they want "strong Python skills")
System design for trading infrastructure (this is the meat of the role)
Linux/systems debugging (you'll be asked to troubleshoot scenarios)
Observability (they specifically mention owning the observability stack)
Trading domain (you already have this from SocGen — just be able to articulate it)
Kubernetes (you have experience, just refresh)
Behavioral (prep 4-5 strong stories from SocGen)
You're in a strong position. Your SocGen experience maps almost 1:1 to this role. The main gap to close is demonstrating Python depth (since your day-to-day is more Java/C#) and being able to discuss observability/monitoring architecture at a design level rather than just as a user. Good luck.

~~~