# Talven

**Version 5.0.0 · Windows x64** · [Русский](README.ru.md)

Talven is a statically typed programming language with a compact syntax, a bytecode VM, and native compilation. Talven Studio 1.4.0 is its lightweight Win32 IDE. Both are distributed in one Windows setup program.

## Get started

Install `TalvenStudio-Setup-1.4.0-Talven-5.0.0-x64.exe` from the release, then open Talven Studio from the Start menu. The installer is per-user and retains your projects and editor settings. It is unsigned. Native executable compilation needs LLVM or MSVC with the matching Windows tooling; DLL compilation uses LLVM clang++ and lld-link. The compiler can interpret bytecode without those tools.

```tvn
fn main():Int {
    let numbers = [1, 2, 3, 4, 5];
    println(int_buffer_sum(numbers));
    return 0;
}
```

Save as `main.tvn`. Use the IDE's Run command, or run the bundled `talven.exe` from its `bin` folder:

```powershell
talven run main.tvn
talven check main.tvn
talven native main.tvn -O3 -o main.exe
```

## Language and runtime

- Checked Int64 arithmetic; finite binary64 Float, Bool, String, typed buffers and value records.
- Modules, function defaults, loops, pattern matching, immutable bindings, and explicit conversions.
- Native x64 generation, optimizations O0–O4, SSE2 kernels, optional OpenCL VM vector addition, and bounded native scalar tasks.
- File I/O, HTTP/HTTPS GET and POST with OS TLS certificate validation, and local native DLL FFI.
- **Native interop:** export computation modules as Windows DLLs with C headers and import libraries. The 5.0 update accepts read-only borrowed byte, integer, and floating-point buffers without copying them.

Talven is an evolving implementation, not a drop-in replacement for C++, Rust, Python, Electron, or Qt. It does not modify existing executable processes. Benchmark results are workload-specific.

## Repository

- `compiler/` — compiler/runtime source, examples, SDK, smoke and ABI tests.
- `studio/` — native IDE source and resources.
- `installer/` — per-user installer build source.
- [Syntax reference](SYNTAX.md) · [Синтаксис](SYNTAX.ru.md)

### Build from source

Windows: use the appropriate C++ toolchain and `compiler/build.ps1`; Studio uses `studio/build.ps1` with Visual Studio C++/CMake/Ninja. For cross-compilation, set `TOOLCHAIN_BIN` to the bin folder of LLVM-MinGW and run the two `build-cross.sh` scripts. See the syntax reference for DLL interop. The bundled native SDK includes third-party notices in `compiler/native-sdk/LICENSE.TXT`.

### Verified checks

The 5.0 interop update passed 8,018 native Windows borrowed-buffer ABI cases and 2,000 concurrent calls, plus five rejection tests; scalar compatibility and VM/native execution were smoke-tested. Native code is still under active development; use isolated tests before deploying it in an application.
