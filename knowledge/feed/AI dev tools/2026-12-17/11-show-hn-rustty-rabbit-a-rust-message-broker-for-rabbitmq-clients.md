---
title: "Show HN: Rustty Rabbit – a Rust message broker for RabbitMQ clients"
source: "Hacker News Show HN"
url: "https://rmq.digitalxero.dev/"
date: "2026-12-17"
topic: "AI dev tools"
type: "article"
read: false
summary: "I built Rustty Rabbit, an open-source AMQP 0-9-1 broker in Rust because Broadcom. At my job, we kept running into Raft commit latency issues with the official RabbitMQ: one node would end up with slow Raft commits on a very hot queue because RMQ has a shared WAL. This then causes cascading failures across other nodes as the queue backs up because it canno... (Local summary fallback used.)"
---

I built Rustty Rabbit, an open-source AMQP 0-9-1 broker in Rust because Broadcom. At my job, we kept running into Raft commit latency issues with the official RabbitMQ: one node would end up with slow Raft commits on a very hot queue because RMQ has a shared WAL. This then causes cascading failures across other nodes as the queue backs up because it cannot deliver messages as fast as they come in, since it has to wait on a Raft commit across the quorum before a message can go to the consumer. Broadcom told us, "Try the updated release.", ok fine, we did, but we had the same issue; then basically said, "Oh, well, you can pay $$$$$ for support, and we can get to this in about 6 months." Thought that was stupid, so I created a Rust implementation that eliminates the shared WAL bottleneck we were running into. Rustty Rabbit gives each queue its own storage log, which doubles as its Raft log; supports queue anti-affinity so you can keep hot queues on separate nodes; and offers advanced diagnostics to spot contention before your cluster falls on its face. https://rmq.digitalxero.dev/#diagnostics
