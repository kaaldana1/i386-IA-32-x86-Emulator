# i386 Emulator and IA-32 → AArch64 Hybrid Binary Translator

This repository holds two related projects that share one IA-32 instruction decoder:

1. **Hybrid Binary Translator** (`hybrid_binary_translator/`): a small dynamic binary translator that turns IA-32 guest code into native AArch64 code at run time on Apple Silicon.
2. **i386 Emulator** (repository root): a C interpreter that models a subset of the Intel IA-32 architecture, with devices, interrupts and an ncurses UI. It is also the baseline the translator is benchmarked against.

---

## Hybrid Binary Translator

### Overview

The translator reads a raw IA-32 program, decodes it one basic block at a time with the emulator's own decoder (`src/core/internal/decoder.c`), emits AArch64 machine code for that block with [AsmJit](https://github.com/asmjit/asmjit), installs it in executable memory, and runs it natively. Translated blocks are kept in a translation cache keyed by guest EIP, so a loop is translated once and then re-run from the cache on every iteration.

"Hybrid" refers to how each block is routed:

- **Direct route:** a single-pass emitter that maps each guest instruction straight to AArch64 instructions. A block takes this route only when *every* instruction in it is direct-eligible: `mov r32, imm32` (EAX/ECX/EDX/EBX), `inc r32`, `jmp rel8/rel32`, `je rel8`, `jne rel8`.
- **IR route:** the block is lowered to a small intermediate representation with virtual registers, then emitted. This covers everything the direct route does not, such as register-to-register `add` and `cmp` and the `0x83` immediate group. An optional **dead-ZF elimination** pass removes zero-flag computations that are overwritten before anything reads them.

Guest registers and flags live in the emulator's `CPU` struct, which the generated code reads and writes through a pointer. When the program finishes, the translator prints the final guest state:

```
EAX=5 ECX=0 EIP=14 ZF=1
```

Only a deliberately small instruction subset is supported (no memory operands, prefixes or two-byte opcodes). A block containing anything else stops translation with a non-zero exit code.

### Dependencies

| Requirement | Notes |
|---|---|
| Apple Silicon Mac (arm64) | The generated code is AArch64, so it must run on an arm64 host. Verified on macOS 26 with an M-series MacBook Air. |
| Xcode Command Line Tools (Apple Clang) | C11 and C++20. Install with `xcode-select --install`. GCC is not supported (it rejects a declaration in `instruction.h`). |
| CMake ≥ 3.24 | `brew install cmake` |
| Git and an internet connection on first configure | CMake fetches AsmJit (pinned commit `677a10b`) automatically with `FetchContent`. Nothing needs to be installed globally. |
| Python 3.8+ | Only for the benchmark script. It uses the standard library only. |
| Perl | Only for the test runner's timeout. Preinstalled on macOS. |

### Installation and setup

```bash
git clone https://github.com/kaaldana1/i386-IA-32-x86-Emulator.git
cd i386-IA-32-x86-Emulator

# Configure (downloads AsmJit into the build folder) and build the translator
cmake -S hybrid_binary_translator -B hybrid_binary_translator/build-rc -DCMAKE_BUILD_TYPE=Release
cmake --build hybrid_binary_translator/build-rc -j
```

The executable is `hybrid_binary_translator/build-rc/hybrid_binary_translator`. The test and benchmark scripts look there by default.

To run the benchmarks against the interpreter, also build the emulator from the repository root (see [i386 Emulator → Build](#build) below):

```bash
make
```

### How to run

**Translate and run one program.** The input is a raw binary of IA-32 machine code (no headers), loaded at guest address 0. Execution ends when EIP reaches the end of the file.

```bash
hybrid_binary_translator/build-rc/hybrid_binary_translator [--force_ir | --optimize_ir] <guest-binary>
```

| Option | Effect |
|---|---|
| *(none)* | Hybrid mode: direct route where a block is eligible, IR route otherwise |
| `--force_ir` | Send every block through the IR route |
| `--optimize_ir` | IR route for every block, with the dead-ZF elimination pass |

Example:

```bash
hybrid_binary_translator/build-rc/hybrid_binary_translator hybrid_binary_translator/tests/cases/count_loop.bin
# EAX=5 ECX=0 EIP=14 ZF=1
```

The exit code is `0` when the program runs to its end. Other values come from `translator::Status`: `3` instruction not accepted, `6` translation error, `7` decode error, `8` invalid guest PC, `10` code installation error.

**Run the correctness tests.** Each `tests/cases/<name>.bin` is run and its output and exit code are compared with `<name>.expect`.

```bash
hybrid_binary_translator/tests/run_tests.sh                       # all tests
hybrid_binary_translator/tests/run_tests.sh <translator> <filter> # custom binary, only names containing <filter>
TIMEOUT=30 hybrid_binary_translator/tests/run_tests.sh            # per-test timeout in seconds (default 10)
```

**Run the benchmarks.** `bench_routes.py` times every test program on four routes: the interpreter (`./c --interp-only`), hybrid, forced IR, and optimized IR. Each run is paired with a run of an empty program, and that start-up cost is subtracted, so the reported time is the guest work alone. The median of the repetitions is written to a CSV.

```bash
python3 hybrid_binary_translator/tests/bench_routes.py --interleave --reps 50
```

| Option | Default | Effect |
|---|---|---|
| `--reps N` | 30 | Timed runs per program and route; the median is reported |
| `--interleave` | off | Cycle through the routes on every repetition instead of running all repetitions of one route in a row (reduces drift from thermal and frequency changes) |
| `--translator PATH` | `hybrid_binary_translator/build-rc/hybrid_binary_translator` | Translator binary |
| `--interp PATH` | `./c` | Interpreter binary |
| `--extra-interp NAME=PATH` | | Time another interpreter build as an extra column, e.g. `interp_O2=/path/to/c` |
| `--skip ROUTE,...` | | Leave routes blank, e.g. `interp,interp_O2` for long translator-only runs |
| `--cases DIR` | `tests/cases` | Folder of `.bin` programs to time |
| `--gen-loops N,N,...` | | Also time generated counting loops with these iteration counts |
| `--timeout SECONDS` | 60 | Per-run timeout |
| `--out CSV` / `--append CSV` | `tests/output/route_times.csv` | Write a new CSV, or append rows to an existing one |

### Repository contents (translator)

| Path | Contents |
|---|---|
| `hybrid_binary_translator/hybrid_binary_translator.cpp` | The whole translator: guest program loading, block decoding, direct and IR routes, the dead-ZF pass, the AArch64 emitter, the translation cache and dispatch loop |
| `hybrid_binary_translator/CMakeLists.txt` | Build file. Fetches AsmJit and compiles the translator together with the emulator's decoder and decode tables |
| `hybrid_binary_translator/tests/run_tests.sh` | Correctness test runner |
| `hybrid_binary_translator/tests/bench_routes.py` | Route benchmark harness |
| `hybrid_binary_translator/tests/cases/` | Test programs (`.bin`) and their expected output (`.expect`, with the guest assembly as a comment): single-instruction checks, rejection cases, loops, block-size and cold-code sweeps |
| `hybrid_binary_translator/tests/cases_mixed/` | Smaller benchmark sets taken from `cases/`: `cold/` (long straight-line programs that run once) and `loop/` (10M-iteration loops), for use with `bench_routes.py --cases` |

The translator reuses `src/core/internal/decoder.c`, `src/tables/decode_tables.c` and the headers in `include/` from the emulator below.

---

## i386 Emulator
![ScreenRecording2026-01-26001517-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/8099a9da-04b6-41da-847f-5a7d64c274ef)

### Overview
This project is an i386 Emulator that models a subset of the Intel IA-32 architecture. It follows
the standard pipeline--fetch, decode, execution-- and it also includes:
- memory access
- interrupt-driven I/O
- memory-mapped devices
- protected-mode segmentation
- a terminal-based UI for live visualization

An emphasis was made on behavior closely reflecting hardware and deterministic execution, allowing interactive programs and experimentation at a low level.

For more information, please view the documentation linked below:
[i386 Documentation](https://www.dropbox.com/scl/fi/vqe0mvkwmbr20an8nkyhh/i386-Documentation.pdf?rlkey=yp1v6flpy0obzvwiv8hspm0et&st=vm8mrros&dl=0)

### Dependencies
- C compiler with C11 support
  - macOS: Apple Clang via Xcode Command Line Tools
- ncurses (wide-character support is required). The UI uses wide-character drawing via ncurses; ensure that your terminal supports Unicode.

### Build and Run
#### To install ncurses:
> Native Windows is not supported. Windows users should use **WSL**

**WSL or Linux:**
```bash
sudo apt install libncursesw5-dev
```

**MAC:**
```bash
brew install ncurses
```

#### Build
From project root:
```bash
make
```

On some Linux systems `nanosleep` is hidden under strict C11. If the build fails there, run:
```bash
make CPPFLAGS="-Iinclude -D_DEFAULT_SOURCE"
```

#### Run
```bash
./c --program example_programs/tic_tac_toe.txt --ui
```

Programs are text files of hex bytes; see `example_programs/` for examples.

| Option | Effect |
|---|---|
| `--program <path>` | **Required.** Program file to load |
| `--ui` | Enable the ncurses UI (the default). Place it directly after `--program <path>` |
| `--delay <ms>` | Delay between instructions in UI mode (default: none). Place it directly after `--ui` |
| `--interp-only` | Run only the fetch/decode/execute loop: no UI, input polling, device interrupts or delay. Exits at the end of the program. This is the mode the translator benchmarks use |
| `-h`, `--help` | Print usage |

Example with a delay:
```bash
./c --program example_programs/tic_tac_toe.txt --ui --delay 50
```

In UI mode, press `q` or Ctrl-C to quit.

### Optional: Prebuilt Binaries
Binaries for both Linux/WSL and macOS are provided for convenience and can be found under GitHub Releases.

### Repository contents (emulator)

| Path | Contents |
|---|---|
| `src/main.c` | Command-line entry point |
| `src/core/` | CPU, ALU, clock, decoder (`internal/`) |
| `src/tables/` | Decode and execute tables |
| `src/hardware_sim/` | Bus, memory-mapped devices, interrupt controller and handlers |
| `src/machine/` | Boot, GDT setup, program loader |
| `src/ui/` | ncurses display |
| `include/` | Headers |
| `example_programs/` | Sample programs (per-instruction tests and tic-tac-toe) |
| `Makefile` | Builds the `c` executable |
