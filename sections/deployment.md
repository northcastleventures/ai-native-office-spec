---
title: "System Mandate: Bare-Metal PCIe Node Deployment Protocol"
version: "0.5.1"
canonical: "https://www.ainativeoffice.org/sections/deployment/"
---
# System Mandate: Bare-Metal PCIe Node Deployment Protocol

> From *The Room as the Machine* — Version 0.5.1 — RFC. Canonical URL: https://www.ainativeoffice.org/sections/deployment/

Deploying the Software Integrator is less an installation than a fusing of silicon and telemetry.

Deploying the Software Integrator is less an installation than a fusing of silicon and telemetry. The software executes directly above the bare-metal Linux kernel and requires uncompromising control over PCIe lanes, IOMMU groups, and CPU-core isolation to guarantee deterministic, sub-millisecond execution. To deploy the localized orchestration layer onto a tenant node equipped with NVIDIA L40S PCIe accelerators, the following sequence is executed precisely.

### I. GRUB Kernel Parameter Configuration

The host operating system is partitioned at the kernel boot level to reserve dedicated resources for the orchestration-layer components and to isolate the GPU hardware for Data Plane Development Kit (DPDK) and Virtual Function I/O (VFIO) mapping. The /etc/default/grub configuration appends the following parameters to the GRUB_CMDLINE_LINUX_DEFAULT string.95

*/etc/default/grub — GRUB_CMDLINE_LINUX_DEFAULT*

```
# GRUB configuration requirements
intel_iommu=on iommu=pt
pci=realloc
noats
vfio-pci.ids=10de:26f5,10de:22ba
isolcpus=2-15
```

- IOMMU activation (intel_iommu=on iommu=pt): hardware-assisted I/O memory management is enabled and set to passthrough (pt), letting PCIe devices bypass host-OS DMA translation and granting the orchestration layer the direct memory access required for zero-copy telemetry transfer from the ConnectX NIC to the L40S.
- PCIe resource reallocation (pci=realloc): forces the kernel to reallocate PCI bridge resources, which is required to accommodate the 48 GB BAR memory window of the NVIDIA L40S and to ensure contiguous allocation for GPUDirect RDMA. If the BIOS allocation is too small for the child devices, the kernel resizes the BAR dynamically.96
- Address Translation Services disablement (noats): disables PCIe ATS (Address Translation Services) and the IOMMU device IOTLB.97 ATS introduces variable latency in translation lookaside buffers; for deterministic edge processing of live audio and video, memory translation must be statically pinned.
- Hardware binding to VFIO (vfio-pci.ids=10de:26f5,10de:22ba): example device IDs for the L40S GPU and its associated HD-audio endpoint.95 This unbinds the NVIDIA GPUs from the default nouveau or proprietary driver during boot, capturing the devices with the vfio-pci stub driver.95 The orchestration layer then asserts control over them from userspace via DPDK.
- CPU-core isolation (isolcpus=2-15): removes the specified logical cores from the kernel's Symmetric Multiprocessing (SMP) balancing and scheduler.96 These cores are dedicated to the LiveKit SFU routing threads, the Asterisk ExternalMedia event loops, and the DPDK polling drivers, guaranteeing zero context-switching interruptions during telemetry ingestion.

### II. Execution Environment Initialization

After the kernel parameters are configured and grub-mkconfig regenerates the bootloader, the system reboots and initializes the localized orchestration-layer runtime.95

*Stateless tmpfs mount*

```
# tmpfs mount for stateless execution
mount -t tmpfs -o size=1G,mode=1777 tmpfs /dev/shm
```

- Memory provisioning: the volatile tmpfs file system is mounted strictly for audio-pipeline ingestion, satisfying the stateless-processing mandate. This provides the 1 GB ephemeral ring buffer required by the whisper.cpp inference engine and guarantees that no audio data is ever written to non-volatile block storage.70
- DPDK binding: using the dpdk-devbind.py utility, the local ConnectX network interfaces are bound to the vfio-pci driver, detaching the NICs from the Linux kernel TCP/IP stack so the PMD can assume control.
- Daemon invocation: the orchestration daemon is initialized within the Trusted Execution Environment. It establishes the local WebSocket listener for the Asterisk PBX, initializes the LiveKit SFU for WebRTC traffic, and mounts the Memgraph and Qdrant GraphRAG connections.64

*Once the initialization sequence completes, the node transitions into a fully air-gapped, stateless orchestration state. The ambient reality of the physical room is mapped directly onto localized silicon, governed by cryptographic isolation and operating without dependency on external cloud architecture. The gain is structural rather than incremental: when inference sits adjacent to the sensor, latency, custody, and compliance resolve together rather than in tension.*

### III. In-Memory Graph Ontology Execution (Memgraph)

The architectural standard mandates Memgraph, a native C++ in-memory graph engine, deployed directly on the bare-metal Class 1 node.

### Memgraph Configuration Parameters

The daemon configuration explicitly disables external network binding and defines hard memory ceilings to protect GDDR6 VRAM transfers.

*/etc/memgraph/memgraph.conf*

```
--host=127.0.0.1
--port=7687
--telemetry-enabled=false
--send-telemetry=false
--memory-limit=65536
--memory-warning-threshold=80
--data-directory=/var/lib/memgraph
```

### Systemd Daemon and NUMA Topology

To achieve sub-millisecond GraphRAG traversal without CPU cache misses, Memgraph must not span Non-Uniform Memory Access (NUMA) nodes.

*/etc/systemd/system/memgraph.service*

```
[Unit]
Description=Memgraph In-Memory Edge Ontology
After=network.target

[Service]
Type=simple
User=memgraph
ExecStart=/usr/bin/numactl --cpunodebind=0 --membind=0 --physcpubind=16-23 /usr/lib/memgraph/memgraph --config=/etc/memgraph/memgraph.conf
LimitNOFILE=65535
LimitMEMLOCK=infinity
OOMScoreAdjust=-500
NoNewPrivileges=yes
ProtectSystem=full
PrivateTmp=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```
