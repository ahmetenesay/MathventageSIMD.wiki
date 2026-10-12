# Multi-Limb Emulation

Modern commodity CPUs natively support 32-bit and 64-bit floating point hardware. For extended precision requirements (scientific simulation, quantum mechanics, cryptographic algebra), MathventageSIMD provides software-emulated multi-limb arithmetic.

---

## 🧮 Supported Data Formats

### Floating-Point Emulations
- **Mini-floats**: F8, F16 (bfloat16 and IEEE 754 half)
- **Standard hardware**: F32 (single precision), F64 (double precision)
- **Extended multi-limb**:
  - `2 * 16-bit`: 32-bit paired
  - `4 * 16-bit`: 64-bit quad-half
  - `2 * 32-bit`: Double-single (64-bit)
  - `2 * 64-bit`: Double-double (128-bit IEEE 754 quad equivalent)
  - `4 * 32-bit`: Quad-single (128-bit)
  - `4 * 64-bit`: Quad-double (256-bit octuple equivalent)
  - `8 * 32-bit`: Oct-single (256-bit)

### Integer Multi-Limb Types
- Signed: `I8`, `I16`, `I32`, `I64`, `I128`, `I256`
- Unsigned: `U8`, `U16`, `U32`, `U64`, `U128`, `U256`

---

## 🔬 Fixed-Point Whole / Fractional Partitioning

For deterministic embedded and real-time execution where floating-point rounding is unacceptable, MathventageSIMD allows defining variable integer/fraction bit splits:
- `Q16.16`: 16 bits integer, 16 bits fraction
- `Q32.32`: 32 bits integer, 32 bits fraction
- `Q64.64`: 64 bits integer, 64 bits fraction
- `Q128.128`: 128 bits integer, 128 bits fraction

Every operation is verified for overflow, underflow, and NaN avoidance using TableGen static assertions.
