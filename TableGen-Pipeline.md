# TableGen Pipeline & Codegen

MathventageSIMD uses LLVM TableGen (`llvm-tblgen`) as the foundation of its code generation and instruction selection pipeline.

---

## 🏛️ The TableGen Holy Trinity

```
        src/rules/Mathematics-Rules.td
        (MSC2020 math rules, stencils, waves)
                       │
                       ▼
        src/rules/Machines-Rules.td
        (Silicon hardware profiles, ladders, ISAs)
                       │
                       ▼
          src/rules/Assembler.td
          (Cartesian cross-product binder)
                       │
                       ▼
            llvm-tblgen AST dump
                       │
                       ▼
             src/codegen/codegen.py
                       │
         ┌─────────────┴─────────────┐
         ▼                           ▼
include/MathventageSIMD.h    src/MathventageSIMD_Derived.cpp
                                     │
                                     ▼
                            Clang-CL (-emit-llvm)
                                     │
                                     ▼
                           build/Mathventory.bc
```

### 1. `Mathematics-Rules.td`
Defines mathematical domains following the MSC2020 classification:
- Harmonic analysis, wave mechanics, and orthogonal polynomials.
- Stencils: acoustic FDTD 3D, Maxwell-Yee 3D, Dirac 4-spinor, KdV, Sine-Gordon.
- Multi-limb numeric type expansion (F8 through F256, I/U8 through U256).

### 2. `Machines-Rules.td`
Encodes detailed hardware execution models:
- Microarchitectures: Intel Nova Lake, Diamond Rapids, Arrow Lake, Lunar Lake, AMD Zen 5, Apple Silicon M1–M4, AmpereOne, ARM Neoverse, RISC-V.
- Execution port contention rules, cache hierarchy parameters, and latency ladders (Levels 0–17).

### 3. `Assembler.td`
A lightweight, declarative Cartesian binder (100–300 lines). It pairs every mathematical rule with every valid target microarchitecture to generate concrete dispatch records.

---

## ⚙️ Compilation to Bitcode

1. `llvm-tblgen` processes `Assembler.td` and dumps the AST JSON.
2. `codegen.py` reads the JSON, verifies precision and vectorization constraints, and emits `MathventageSIMD_Derived.cpp`.
3. Clang compiles `MathventageSIMD_Derived.cpp` into LLVM Bitcode (`Mathventory.bc`), which is statically embedded into `libmathvantage.dll` for dynamic runtime optimization via LLVM ORCJIT v2.
