# Building & Verification

MathventageSIMD enforces strict build hygiene and automated regression testing.

---

## 🛠️ Prerequisites

- **Compiler**: Clang-CL / LLVM 22.1.5 or newer (`cl.exe` is strictly forbidden).
- **Generator**: Ninja
- **Build System**: CMake 3.25+
- **Scripting**: Python 3.12+

---

## 🏗️ Build Commands

### Configure & Build
```powershell
cmake -B build -G Ninja -DCMAKE_CXX_COMPILER="clang-cl" -DCMAKE_C_COMPILER="clang-cl"
cmake --build build --target mathvantage sf_verification_test
```

### Running Test Suites
```powershell
./build/sf_verification_test.exe
```

All 22 test suites must exit with code `0`.
