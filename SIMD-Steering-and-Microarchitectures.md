# SIMD Steering & Microarchitectures

MathventageSIMD adapts its execution strategy dynamically to the host processor's capabilities, routing execution through a 18-tier ranked ladder (Levels 0 through 17).

---

## 🪜 Dispatch Ladder Hierarchy

| Level | ISA / Target | Description |
|---|---|---|
| **Level 17** | **AVX10.2 / Converged 512** | Intel Nova Lake / Diamond Rapids full 512-bit vector width |
| **Level 16** | **AVX10.2 / 256** | Intel Nova Lake / Diamond Rapids 256-bit vector width |
| **Level 15** | **AVX10.1 / 512** | Intel Granite Rapids / Clearwater Forest |
| **Level 14** | **AVX-512 + APX + AMX** | Advanced Matrix Extensions & 32 GPR register file |
| **Level 13** | **AVX-512 (Skylake-X / Ice Lake / Zen 4 / Zen 5)** | Dual 512-bit FPU pipelines |
| **Level 12** | **RISC-V Vector (RVV 1.0)** | VLEN=128/256/512 scalable vectors |
| **Level 11** | **ARM SVE2 (256/512)** | Scalable Vector Extension 2 (e.g. Neoverse V1/V2, Fujitsu A64FX) |
| **Level 10** | **ARM NEON** | 128-bit vector execution (Apple Silicon M1–M4, Cortex-A) |
| **Level 8** | **AVX2 + FMA** | Haswell through Raptor Lake / Zen 1 through Zen 3 |
| **Level 4** | **SSE4.2** | Legacy 128-bit baseline |
| **Level 0** | **Scalar Fallback** | Universal pure C++ portable implementation |

---

## 🎯 Execution Focus Scheduling

To extract maximum IPC across varying CPU architectures, SFVM provides three execution focus modes:

### 1. `SF_FOCUS_SCP` (Single-Core Performance)
- **Target**: Low core-count systems ($\le 8$ cores, laptops, ultra-high clock desktop gaming chips).
- **Behavior**: Pins execution to the highest-frequency Turbo P-core, bypasses multi-thread sync overhead, pre-warms L1/L2 SRAM caches, and schedules GC passes during idle intervals.

### 2. `SF_FOCUS_MCP` (Multi-Core Performance)
- **Target**: High core-count servers and workstations ($\ge 64$ cores, e.g. AMD EPYC, Threadripper, Ampere Altra).
- **Behavior**: Divides tensors into parallel chunks across NUMA domains, uses non-temporal streaming stores (`_mm_stream_si128`) to prevent L3 thrashing, and executes parallel GC sweeps.

### 3. `SF_FOCUS_HYBRID_DUAL` (Asymmetric P+E Performance)
- **Target**: Hybrid CPUs up to 56 cores (Intel Core i9 13900K/14900K, Core Ultra 9 285K, Xeon Max).
- **Behavior**: 
  - **P-Cores**: Dedicated to latency-critical SIMD kernel dispatch and priority tasks (`priority >= 8`).
  - **E-Cores**: Handle background sfGC sweeping, ColdLog flushing, and JIT bitcode compilation.
