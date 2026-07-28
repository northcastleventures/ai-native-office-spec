---
title: "Terminology"
version: "0.5.1"
canonical: "https://www.ainativeoffice.org/glossary/"
---
# Glossary

> Canonical definitions of the terms used in the AI-Native Office specification: sovereign compute edge node, zero egress, the Tripartite Ownership Model, ambient intelligence, and the acoustic and identity requirements they depend on.

## Core concepts

### AI-Native Office

The AI-Native Office is a physical workspace engineered so that the room itself functions as the computer: a sovereign compute edge node in which inference hardware, acoustic isolation, sensory ingestion, and identity enforcement are delivered as building infrastructure rather than as a subscribed service. The distance between human collaboration and machine inference is collapsed to zero, and no inference payload leaves the tenant's premises.

Also written: AI native office; AI-Native Workplace; The Room as the Machine

This is a vendor-neutral specification describing a class of physical infrastructure, not a software product and not a particular building. Its unit of delivery is a leasable enclave, which makes commercial real estate — rather than the hyperscaler — the vehicle through which regulated enterprises obtain frontier AI capability.

Permalink: https://www.ainativeoffice.org/glossary/#ai-native-office

### Agentic Office

The agentic office is a software condition in which AI agents operate as persistent participants in knowledge work — holding memory across sessions, pursuing multi-step goals, and invoking tools autonomously. The AI-Native Office specification treats the agentic office as a workload description rather than an architecture: it names what the software does, not where the computation physically occurs or who holds the data.

Also written: agentic workplace; agentic office software; AI agents in the workplace

The distinction is load-bearing. Persistent, autonomous agents generate continuous inference against an organization's most sensitive material, which is precisely the access pattern that metered-egress cloud infrastructure prices punitively and that regulated institutions cannot lawfully authorize. The agentic office is therefore the demand; the AI-Native Office is the substrate that demand requires.

Permalink: https://www.ainativeoffice.org/glossary/#agentic-office

### Ambient Intelligence

Ambient intelligence, in the AI-Native Office, is machine capability that engages the work without being invoked. Rather than waiting on a prompt typed into a chat interface, the environment continuously perceives the meeting, the document, and the decision as they occur. The specification treats the keyboard as a legacy ingestion bottleneck and the room as a continuous sensory organ that supersedes it.

Also written: ambient AI; ambient computing; ambient telemetry

Permalink: https://www.ainativeoffice.org/glossary/#ambient-intelligence

### Intelligence Compounding

Intelligence compounding is the accrual effect the AI-Native Office is designed to capture: because ambient context is structured and retained inside the tenant's own boundary, each engagement improves the retrieval assets available to the next. The resulting institutional memory is an owned asset rather than a vendor-held one, and it cannot be replicated by a competitor or withdrawn at renewal.

Also written: compounding intelligence; institutional memory; the flywheel

Permalink: https://www.ainativeoffice.org/glossary/#intelligence-compounding

### Structural Ceiling

The structural ceiling is the problem the AI-Native Office exists to solve: the institutions with the most to gain from frontier AI — banks, law firms, healthcare systems — are the ones least able to adopt it as delivered, because their regulatory obligations forbid the data movement that cloud inference requires. The limit is architectural, not a matter of budget, appetite, or technical sophistication.

Also written: the structural ceiling; regulated AI ceiling

Permalink: https://www.ainativeoffice.org/glossary/#structural-ceiling

## Architecture

### Sovereign Compute Edge Node

A sovereign compute edge node is the deployable unit of the AI-Native Office: localized accelerator hardware, storage, and orchestration sited inside a tenant-controlled physical boundary, where the tenant owns the silicon, the inference data, and the model outputs outright. Because inference executes adjacent to the people generating the work, latency is a function of distance measured in meters rather than network topology.

Also written: sovereign compute; sovereign edge node; on-premises inference node

Permalink: https://www.ainativeoffice.org/glossary/#sovereign-compute-edge-node

### Demarcation Boundary

The demarcation boundary is the explicitly declared physical and logical perimeter of an AI-Native Office deployment, inside which the tenant holds sole custody of data and compute. It is the surface against which the specification's zero-egress requirement is evaluated: a conforming deployment must be able to enumerate every path that crosses the boundary and demonstrate that no inference payload traverses any of them.

Also written: tenant boundary; sovereignty boundary; declared boundary

Permalink: https://www.ainativeoffice.org/glossary/#demarcation-boundary

### Stateless Ingestion

Stateless ingestion is the AI-Native Office's requirement that the layer converting ambient reality into structured data retain nothing. Acoustic and spatial input is transcribed and reduced to lightweight structured records in flight; the raw uncompressed capture is never persisted. The AI-Native Office adopts this constraint because a durable store of raw ambient recording is both a liability surface and an unnecessary one.

Also written: stateless ingestion layer; ephemeral ingestion

Permalink: https://www.ainativeoffice.org/glossary/#stateless-ingestion

### Localized Orchestration Layer

The localized orchestration layer is the AI-Native Office's central logic unit: it functions as a hypervisor for physical space, abstracting the room's sensory hardware into resources that software workloads can schedule against. Once ambient input has been routed, transcribed, and structured, the orchestration layer is what evaluates it against policy and triggers autonomous action inside the demarcation boundary.

Also written: orchestration layer; hypervisor for physical space; spatial hypervisor

Permalink: https://www.ainativeoffice.org/glossary/#orchestration-layer

### Model Context Protocol (MCP)

The Model Context Protocol is the open standard by which models invoke tools and reach external context, and it is the interface through which agents act inside an AI-Native Office. The specification's contribution is physical: it requires MCP tool invocation to be gated by zero-trust physical identity, so an agent's authority is bounded by who is verifiably present in the enclave.

Also written: MCP; MCP server; Model Context Protocol server

This is the point at which the AI-Native Office and the agentic office meet concretely. MCP describes what an agent may call; the AI-Native Office constrains where that call may execute and whose presence authorizes it.

Permalink: https://www.ainativeoffice.org/glossary/#model-context-protocol

### GraphRAG

GraphRAG is retrieval-augmented generation over an explicit knowledge graph rather than over flat vector similarity alone, and it is the retrieval strategy the AI-Native Office uses to exploit ambient context. Because the AI-Native Office observes who met with whom, about what, and in what sequence, it can build typed relationships between people, documents, and decisions that similarity search alone cannot recover.

Also written: graph retrieval augmented generation; graph RAG; knowledge graph retrieval

Permalink: https://www.ainativeoffice.org/glossary/#graphrag

## Data & economics

### Zero Egress

Zero egress is the defining data-movement property of the AI-Native Office: no inference payload, no ambient telemetry, and no derived artifact crosses the tenant's demarcation boundary during normal operation. Because sensitive material never transits a third-party network, the AI-Native Office removes the vendor-trust dependency that procedural cloud compliance is built to manage, and eliminates per-gigabyte egress billing entirely.

Also written: zero-egress architecture; no data egress; egress-free inference

Zero egress is stated as an architectural constraint, not a configuration setting or a contractual promise. In the AI-Native Office there is no supported path by which inference data leaves the premises, which is what allows compliance to be argued from topology rather than from a vendor's audit log.

Permalink: https://www.ainativeoffice.org/glossary/#zero-egress

### Egress Asymmetry

Egress asymmetry is the hyperscaler pricing structure the AI-Native Office is designed to escape: inbound data transfer is free or subsidized while outbound transfer is metered and billed. The asymmetry is not incidental. It makes accumulated corporate data progressively more expensive to relocate the more of it exists, converting a storage relationship into a structural dependency the specification refers to as data gravity.

Also written: asymmetric egress pricing; data gravity; egress economics

Permalink: https://www.ainativeoffice.org/glossary/#egress-asymmetry

## Physical environment

### Acoustic Enclave

The acoustic enclave is the engineered room in which an AI-Native Office deployment operates. Because continuous ambient capture is only defensible if the captured field is contained, the specification treats acoustic isolation as a security control rather than a comfort amenity: the enclave is built to the standard of a military installation so that speech cannot be reconstructed from outside it.

Also written: the enclave; acoustic isolation; sovereign enclave

Permalink: https://www.ainativeoffice.org/glossary/#acoustic-enclave

### STC 55

STC 55 is the Sound Transmission Class rating the AI-Native Office specifies for enclave partitions. Sound Transmission Class measures how effectively an assembly attenuates airborne sound; at 55, loud speech is inaudible as intelligible language on the far side. The AI-Native Office adopts STC 55 as a numeric floor because it converts confidentiality from a policy assertion into a measurable, inspectable building property.

Also written: Sound Transmission Class 55; STC rating; STC-55 partition

Permalink: https://www.ainativeoffice.org/glossary/#stc-55

## Governance & compliance

### Tripartite Ownership Model

The Tripartite Ownership Model is the AI-Native Office's governance architecture, separating a deployment into three parties with strictly disjoint holdings: the property owner, who provides the shell and physical infrastructure; the tenant, who owns the compute hardware, the inference data, and all outputs; and the software operator, who maintains orchestration inside the boundary. No party holds access to what belongs to another.

Also written: tripartite ownership; three-party ownership model

The Tripartite Ownership Model is what makes the AI-Native Office commercially deliverable through a lease. It lets a landlord finance and install sovereign infrastructure without ever acquiring rights to tenant data, and it lets a software operator maintain the stack without custody of what it operates on.

Permalink: https://www.ainativeoffice.org/glossary/#tripartite-ownership-model

### Physical Sovereignty

Physical sovereignty is the AI-Native Office's claim that control over data follows from physical custody of the hardware processing it. Where cloud sovereignty is asserted through contract, jurisdiction, and vendor attestation, the AI-Native Office grounds it in a locked room containing tenant-owned silicon — a control an auditor can walk into, inspect, and verify without relying on a third party's representation.

Also written: data sovereignty; sovereignty by architecture

Permalink: https://www.ainativeoffice.org/glossary/#physical-sovereignty

### Zero-Trust Physical Identity

Zero-trust physical identity is the AI-Native Office's requirement that entry to the enclave be treated as an authentication event of equal standing to a software credential. A sovereign compute environment is only as strong as its physical access log, so the specification binds identity at the door to identity in the inference session — presence in the room is itself an authorization fact, recorded and auditable.

Also written: physical identity; physical access identity; zero trust physical layer

Permalink: https://www.ainativeoffice.org/glossary/#zero-trust-physical-identity

### Compliance Moat

The compliance moat is the competitive position the AI-Native Office creates by making compliance structural instead of procedural. Cloud compliance rests on access controls and audit logs maintained by a third party whose interests are not identical to the customer's; the AI-Native Office instead makes the prohibited action physically unavailable, so the control is demonstrated by architecture rather than attested by process.

Also written: architecture as compliance; structural compliance

Permalink: https://www.ainativeoffice.org/glossary/#compliance-moat

### Software Integrator

The software integrator is the third party in the AI-Native Office's Tripartite Ownership Model: the operator that deploys, configures, observes, and updates the orchestration stack inside the tenant's demarcation boundary. The role is defined by what it does not hold — the software integrator has no ownership of tenant data, policies, evaluations, routing logic, or retrieval assets, only responsibility for the machinery acting on them.

Also written: software operator; integration layer

Permalink: https://www.ainativeoffice.org/glossary/#software-integrator

Terms defined: 20
