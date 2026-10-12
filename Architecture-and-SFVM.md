# SFVM Architecture & Runtime

The **SacculusForge Virtual Machine (SFVM)** is the core runtime execution engine of MathventageSIMD. Unlike generic virtual machines that manage complex object graphs, SFVM is purpose-built for high-throughput mathematical tensors and branched SIMD execution streams.

---

## 🛩️ Flight Traffic Controller Analogy

SFVM operates like an advanced flight traffic controller managing three distinct runway surfaces:

1. **Motherline (Runway)**: The primary execution path where active compute objects are queued and executed.
   - **Egg Zone**: All newly allocated objects start in the Egg zone. These represent unoptimized or raw execution requests.
   - **Fledgling Zone**: Once verified or optimized by the *Yapbozcu* (JIT puzzle optimizer), objects graduate to the Fledgling zone.
2. **Pitstop Zone**: When an object requires an in-flight SIMD ISA upgrade (e.g. promoting from AVX2 to AVX10.2), it is temporarily diverted to the Pitstop.
   - **Empty-Box Protocol**: Instead of expensive heap compaction during excision, an empty placeholder box is written in-place. Once optimized, the object is written back to its original slot with zero memory fragmentation.
3. **Falline (Recycle Chains)**: Decommissioned object slots are tracked in linked falline chains for instantaneous $O(1)$ reuse.

---

## 🔒 The 4 Execution Topology Interlocks

SFVM enforces deterministic behavior across multi-threaded workloads through four specialized interlock points:

### 1. Safepoint (`sf_gc_safepoint_poll`)
Universal garbage collector coordination point. Allows sfGC worker threads to halt or synchronize execution threads during phase shifts without thread locks.

### 2. Hookpoint (`sf_vm_hookpoint_trigger`)
Enables the runtime optimizer (*Yapbozcu*) to inspect the live object header and its 8-slot branched SIMD instruction table, testing alternative hardware ladder levels.

### 3. Controlpoint (`sf_gc_controlpoint_check`)
Periodic runtime integrity audit verifying memory bounds, Brooks forwarding pointers, and detecting corrupted object references.

### 4. Pausepoint / Interruptpoint (`sf_gc_pausepoint_poll`)
Allows graceful pausing of background computation tasks, handling high-priority preemption and user-requested thread halts.

---

## 🧹 sfGC Generational Collector & RMRP

- **Generational Promotions**: Objects transition across `Young`, `Adolescent`, and `Senior` tiers.
- **Regions**: Memory is partitioned into `Demand`, `Middle`, `Tank`, and `Hotfield`.
- **RMRP Compaction**: *Reduce Memory Resident Propagation* prunes unused trailing allocations down to exact byte boundaries and returns unused space either via `Sequential` or `Plump` strategies.
- **Self-Healing Engine**: Automatically detects and repairs dangling pointers, memory corruption, and NaN/Inf divergence.
