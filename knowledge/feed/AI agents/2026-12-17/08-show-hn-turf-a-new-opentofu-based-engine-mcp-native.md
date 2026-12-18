---
title: "Show HN: Turf – a new OpenTofu-based engine, MCP-native"
source: "Hacker News Top + Show HN"
url: "https://turf.build/get-started/"
date: "2026-12-17"
topic: "AI agents"
type: "article"
read: false
summary: "Hi, let me introduce Turf, a new IaC tool derived from OpenTofu and designed to power autonomous infrastructure agents. Turf provides: - an MCP-native interface for planning and applying HCL configurations - a new TF engine built upon a durable execution framework (restate.dev) - functionality rivaling HCP Terraform incl. continuous drift detection, multi... (Local summary fallback used.)"
---

Hi, let me introduce Turf, a new IaC tool derived from OpenTofu and designed to power autonomous infrastructure agents. Turf provides: - an MCP-native interface for planning and applying HCL configurations - a new TF engine built upon a durable execution framework (restate.dev) - functionality rivaling HCP Terraform incl. continuous drift detection, multi-round applies, workload identity, and a real-time user interface. Turf is self-hosted commercial software, not a cloud service, and free within limits. Connect it to your favorite state backend. Here's why I built Turf. While at Pulumi, I learned a secret about the Terraform provider protocol, a latent feature called "deferral". It allows a provider to tell the TF engine that a given resource cannot be planned , such as when the provider cannot obtain schema from a not-yet-created cluster. It improves the UX and enables more complex stacks to be operated uniformly. Neither Terraform nor OpenTofu use deferral today, except in HCP Terraform Stacks. OpenTofu also doesn't support "actions", which in Turf is how an agent sets interaction points in the apply graph. Since I was implementing a new engine, I adopted a different architecture based on Restate. Turf's engine is a restate service that scales out the planning logic, the apply logic, and the provider CRUD across your control plane. It's durable (rocksdb), so you can pause mid-plan or mid-apply indefinitely. It auto-scales to zero when idle (knative). My question to readers is, do you automate Terraform applies and what do you think of having an agent review each plan and supervise the rollout, e.g. to reduce risk?
