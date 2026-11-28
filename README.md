# winperfstat

`winperfstat` (v1.0.0) is a low-overhead hardware performance counter benchmarking tool for 64-bit Windows, modeled on Linux's `perf stat`. It pairs a user-mode command-line controller with a custom Windows kernel-mode WDM driver and an x64 MASM helper to program Intel x86-64 Performance Monitoring Unit (PMU) MSRs directly (`IA32_PERF_EVTSEL0`–`IA32_PERF_EVTSEL3`), execute a target 64-bit PE binary's entry point at elevated IRQL (`SYNCH_LEVEL`), and report exact hardware counter deltas via `RDPMC`.

## Project Structure

```text
winperfstat/
├── README.md
├── driver.c
├── lownoiserdpmc.asm
└── winperfstat.cpp
```

## Components

### `winperfstat.cpp` (User-Mode CLI Controller)

User-mode C++ executable (`winperfstat.exe`) responsible for driver installation/startup, target binary loading, memory locking, IOCTL dispatch, and printing results.

- **Inputs (CLI Arguments)**:
  - `/?` — Prints version (`winperfstat version 1.0.0`) and usage (`usage: winperfstat [executable] [event list]`).
  - `argv[1]` — Path or filename of a 64-bit Windows PE executable/DLL loaded via `LoadLibraryA`. Its `AddressOfEntryPoint` is invoked directly as a `void (*)()` function and must return cleanly without exiting the process.
  - `argv[2..argc-1]` — One or more space-separated hardware performance counter event names (matched case-insensitively by the driver).
- **Outputs**:
  - Prints a formatted table (`Performance Counter stats for <executable>:`) showing each requested event name and its 64-bit counter delta, followed by a note about batching in groups of 4 and using 1 counter for minimum noise.
  - On failure, outputs diagnostic messages such as `invalid usage, use /? for help`, `no events supplied to benchmark`, `invalid application`, `error<code>` (from driver installation/startup), or the SEH exception code and code-section offset if the user-mode dry run faults.
- **Key Operations**:
  1. Calls `InstallAndStartDriver()` to create registry entries under `HKLM\System\CurrentControlSet\Services\winperfstat`, install `winperfstat.sys` using `SetupOpenInfFile` / `SetupInstallFileW`, and register/start a `SERVICE_KERNEL_DRIVER` (`SERVICE_DEMAND_START`) service named `winperfstat`.
  2. Loads `argv[1]` with `LoadLibraryA`, parses its 64-bit PE optional header (`PIMAGE_NT_HEADERS64`) to locate `AddressOfEntryPoint`, and stores that pointer in `argv[0]`.
  3. Dry-runs the entry point in user mode inside a `__try` / `__except` SEH block to verify it returns without faulting.
  4. Locks the loaded PE image (`SizeOfImage`), `argv`, and the heap-allocated output buffer into RAM with `VirtualLock` to prevent page faults during elevated-IRQL execution.
  5. Opens `\\.\winperfstat` and sends `DeviceIoControl` with `BENCHMARK_DRV_IOCTL` (`CTL_CODE(FILE_DEVICE_UNKNOWN, 0x902, METHOD_NEITHER, FILE_ANY_ACCESS)`), then unlocks memory and cleans up handles.

### `driver.c` (Windows Kernel-Mode WDM Driver)

Kernel-mode WDM driver (compiled and linked with `lownoiserdpmc.asm` into `winperfstat.sys`) that maps event names to Intel PMU MSR encodings and performs hardware counter measurements.

- **Device Interface**:
  - Registers device `\Device\winperfstat` with DOS symbolic link `\??\winperfstat` (cleaned up as `\DosDevices\winperfstat` in `UnloadHandler`).
  - Implements `DriverEntry`, `UnloadHandler`, `CreateCloseDispatch`, `IoCtlDispatch`, `NotImplementedDispatch`, and `MeasureApp`.
- **Inputs (via `BENCHMARK_DRV_IOCTL`, `METHOD_NEITHER`)**:
  - `Type3InputBuffer`: Array of `numParams = InputBufferLength / sizeof(PVOID)` 64-bit entries:
    - Index `0`: Address of the target entry point (`void (*)()`).
    - Index `1`: Overwritten by the driver with the current `PIRP` pointer.
    - Indices `2..numParams-1`: Pointers to null-terminated ANSI event name strings.
- **Outputs**:
  - Copies `numParams` 64-bit unsigned integers to `Irp->UserBuffer`, where indices `2..numParams-1` hold the counter deltas (`after - before`) for matched events (unmatched events remain `0`).
- **Measurement Strategy (`MeasureApp`)**:
  - Runs in a dedicated kernel system thread attached to the caller's process (`PsCreateSystemThread` with `ZwCurrentProcess()`).
  - Locks its code section via `MmLockPagableCodeSection` and raises IRQL via `KeRaiseIrqlToSynchLevel()` to reduce scheduler preemption and interrupt noise.
  - Programs up to 4 programmable PMCs per pass (`IA32_PERF_EVTSEL(x)` at MSR `0x186 + x` for `x = 0..3`) using `BuildEvent(...)` with `USR=1`, `OS=1`, and `EN=1`.
  - Benchmarks full batches of 4 events using `__readpmc(0..3)` before and after calling `EntryPoint()`.
  - Handles remainders of 1, 2, or 3 events (`(numParams - 2) % 4`):
    - **1 remaining event**: Programs `IA32_PERF_EVTSEL(0)` and delegates to `_lownoiserdpmc` in `lownoiserdpmc.asm` for minimal instruction overhead.
    - **2 or 3 remaining events**: Programs `IA32_PERF_EVTSEL(0..1)` or `(0..2)` and brackets `EntryPoint()` with `__readpmc`.

### `lownoiserdpmc.asm` (x64 MASM Low-Noise PMC Helper)

Assembly routine (`PUBLIC _lownoiserdpmc`) linked into `winperfstat.sys` to measure a single event on PMC `0` with minimal instrumentation noise.

- **Inputs (Windows x64 ABI)**:
  - `rcx`: `EntryPoint` (`void (*)()`)
  - `rdx`: `numParams` (`unsigned long long`)
  - `r8`: `outputBuffer` (`unsigned long long*`)
  - `r9`: `countBuffer` (`unsigned long long*`)
- **Behavior**:
  - Preserves callee-saved registers (`rsi`, `rbx`, `r12`, `r13`), sets index `rbx = numParams - 1`, and selects PMC `0` (`xor ecx, ecx`).
  - Serializes with `lfence`, reads the start count with `rdpmc`, and keeps the 64-bit result in registers (`r12`/`r13`) to avoid memory writes before `call rsi`.
  - Immediately after `EntryPoint()` returns, executes `rdpmc` followed by `lfence`, packs both `edx:eax` pairs into 64-bit integers (`shl 20h` + `or`), and stores them.
- **Outputs**:
  - Writes the pre-call raw PMC0 count to `countBuffer[numParams - 1]` and the post-call raw PMC0 count to `outputBuffer[numParams - 1]`.

## Pipeline & Execution Order

### 1. Build the Kernel Driver (`winperfstat.sys`)

The repository tracks only the source files (no `.sln`, `.vcxproj`, or `.inf` files are included). Using Visual Studio with the Windows Driver Kit (WDK) targeting **x64**:

1. Create a WDM Kernel Mode Driver (x64) project containing `driver.c` and `lownoiserdpmc.asm` (assembled with MASM / `ml64.exe`).
2. Build `winperfstat.sys` and a matching `winperfstat.inf` driver package (test-signed or properly signed for x64 Windows).

### 2. Configure Paths & Build the User-Mode CLI (`winperfstat.exe`)

1. Edit `InstallAndStartDriver()` in `winperfstat.cpp` to update `InfFileName`, `SourcePathRoot`, and `DriverInstallPath` so they point to your built `winperfstat.inf` and `winperfstat.sys`.
2. Compile `winperfstat.cpp` as an **x64** console application linked with `setupapi.lib` (and standard Win32 libraries):
   ```bat
   cl /EHsc /O2 winperfstat.cpp /link setupapi.lib /out:winperfstat.exe
   ```

### 3. Enable Test Signing & Run

1. If using a test-signed driver, enable test signing in an elevated Command Prompt and reboot:
   ```bat
   bcdedit /set testsigning on
   ```
2. Run `winperfstat.exe` from an **elevated (Administrator)** Command Prompt against a self-contained 64-bit PE benchmark binary:
   ```bat
   :: Show version and usage
   winperfstat.exe /?

   :: Lowest-noise single-counter run (uses _lownoiserdpmc)
   winperfstat.exe benchmark.exe INST_RETIRED.ANY

   :: Multi-counter run (benchmarked in batches of 4)
   winperfstat.exe benchmark.exe INST_RETIRED.ANY UOPS_ISSUED.ANY BR_INST_RETIRED.ALL_BRANCHES BR_MISP_RETIRED.ALL_BRANCHES
   ```

### Runtime Data Flow

```text
winperfstat.exe (User Mode)
  │ 1. Install/start winperfstat.sys via Registry + SetupAPI + SCM
  │ 2. LoadLibraryA(target) -> resolve PE64 AddressOfEntryPoint -> SEH dry run -> VirtualLock
  │ 3. DeviceIoControl(\\.\winperfstat, BENCHMARK_DRV_IOCTL, argv, bufferOut)
  ▼
driver.c :: IoCtlDispatch (Kernel Mode)
  │ 4. Match event names against Events[95] -> EventMSRValues[95]
  │ 5. PsCreateSystemThread -> MeasureApp (in caller's process context)
  ▼
driver.c :: MeasureApp (+ lownoiserdpmc.asm for single-event remainder)
  │ 6. MmLockPagableCodeSection -> KeRaiseIrqlToSynchLevel
  │ 7. Program IA32_PERF_EVTSEL(0..3) -> read PMCs -> call EntryPoint() -> read PMCs
  │ 8. Compute (after - before) deltas -> KeLowerIrql -> copy to Irp->UserBuffer
  ▼
winperfstat.exe (User Mode)
  └ 9. Print counter deltas -> VirtualUnlock -> FreeLibrary -> CloseHandle
```

## Supported Performance Events

`driver.c` defines 95 `EventMSRValues` entries corresponding to Intel Core (Haswell/Broadwell/Skylake-era) PMU events, all configured with `USR=1`, `OS=1`, and `EN=1`. Event names are matched case-insensitively and span:

- **Instructions & Branches**: `INST_RETIRED.ANY`, `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.ALL_BRANCHES2`, `BR_INST_DECODED`, `BACLEARS.ANY`, `BACLEAR.BAD_TARGET`, `BACLEAR_FORCE_IQ`, `BPU_CLEARS.EARLY`, `BPU_CLEARS.LATE`.
- **Uops & Execution Ports**: `UOPS_ISSUED.*` (`ANY`, `STALL_CYCLES`, `VECTOR_WIDTH_MISMATCH`, `SLOW_LEA`, `FLAGS_MERGE`, `FUSED`), `UOPS_RETIRED.*` (`RETIRE_SLOTS`, `ALL`, `ACTIVE_CYCLES`, `STALL_CYCLES`, `MACRO_FUSION`, `FUSED`), `UOPS_EXECUTED.*` (`THREAD`, `CORE_CYCLES_NONE`, `CORE_CYCLES_GE_1`), `UOPS_DISPATCHED_PORT.PORT_0` through `PORT_7`.
- **Front-End & Decode**: `IDQ.*` (`DSB_UOPS`, `DSB_CYCLES`, `MITE_UOPS`, `MITE_CYCLES`, `MS_UOPS`, `MS_DSB_UOPS`, `MS_MITE_UOPS`, `MS_SWITCHES`, `MITE_ALL_UOPS`, `EMPTY`), `IDQ_UOPS_NOT_DELIVERED.CORE`, `LSD.UOPS`, `ICACHE.MISSES`, `ILD_STALL.*`, `MACRO_INSTS.*`.
- **Memory, Cache & TLB**: `L2_RQSTS.*` (demand data/RFO/code/prefetch hits, misses, and totals), `DTLB_LOAD_MISSES.*` (`MISS_CAUSES_A_WALK`, `WALK_COMPLETED`, `WALK_PENDING`, `WALK_ACTIVE`, `STLB_HIT`), `LD_BLOCKS.*`, `LD_BLOCKS_PARTIAL.ADDRESS_ALIAS`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.LOCAL_DRAM`.
- **Stalls, Assists & System**: `RESOURCE_STALLS.*` (`SCOREBOARD`, `RS`, `ROB_FULL`, `ANY`), `RAT_STALLS.*` (`REGISTERS`, `SCOREBOARD`, `FLAGS`, `ROB_READ_PORT`, `ANY`), `INT_MISC.*`, `ARITH.FPU_DIVIDER_ACTIVE`, `OTHER_ASSISTS.*`, `HW_INTERRUPTS.RECEIVED`, `THREAD_ACTIVE`.

See the `Events` and `EventMSRValues` arrays in `driver.c` for the exact list and bitfield encodings.

## Prerequisites & Dependencies

- **OS**: 64-bit Windows (x64) with Administrator privileges and Driver Test Signing enabled (or a valid kernel-mode code-signing certificate).
- **Hardware**: Intel x86-64 processor exposing at least 4 programmable general-purpose performance counters (`IA32_PERF_EVTSEL0`–`3`, MSRs `0x186`–`0x189`) and `RDPMC`.
- **Toolchain**:
  - Microsoft Visual Studio (MSVC x64 C/C++ compiler and MASM `ml64.exe`).
  - Windows SDK (`Windows.h`, `setupapi.h`, `setupapi.lib`).
  - Windows Driver Kit (WDK) (`ntddk.h`, `initguid.h`) for building `winperfstat.sys`.

## Notes & Caveats

- **Hardcoded Driver Paths**: `winperfstat.cpp` hardcodes `InfFileName`, `SourcePathRoot`, and `DriverInstallPath` to a local Visual Studio build output directory (`...\ConsoleApplication2\x64\Release\winperfstat.{inf,sys}`). Update these paths before building.
- **No Build Scripts or INF Included**: Only `driver.c`, `lownoiserdpmc.asm`, and `winperfstat.cpp` are tracked in this repository; you must supply your own WDK build configuration and `winperfstat.inf`.
- **Kernel-Mode Execution & SMEP Safety**: `MeasureApp` invokes the user-mode target binary's entry point directly from Ring 0 at `SYNCH_LEVEL` IRQL.
  - On modern CPUs with **SMEP** (Supervisor Mode Execution Prevention) enabled, executing user-mode pages from kernel mode causes a bugcheck (BSOD).
  - The target binary must be a self-contained routine that returns cleanly via `ret` without making Win32/CRT calls, invoking `ExitProcess`, or triggering page faults (which will crash or hang the system at elevated IRQL).
  - Use only in an isolated test environment / test machine.
- **Event Table Bug in `driver.c`**: A missing comma after `"IDQ_UOPS_NOT_DELIVERED.CORE"` (line 230 of `driver.c`) causes C string literal concatenation with `"INST_DECODED.DEC0"`, merging them into one string and shifting the final five event names (`RESOURCE_STALLS.ROB_FULL` through `UOPS_EXECUTED.CORE_CYCLES_GE_1`) by one slot relative to `EventMSRValues`. Inline comments in `driver.c` also note that a few events (`UOPS_RETIRED.FUSED`, `INST_DECODED.DEC0`, `RESOURCE_STALLS.ROB_FULL`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.LOCAL_DRAM`) either did not work or consistently returned `0` during development.
- **Multiple Runs for >4 Events**: Because only 4 general-purpose PMCs (`0`–`3`) are used per pass, supplying more than 4 events executes `EntryPoint()` once per batch of 4 (plus once for any remainder of 1–3).
- **PE Header Offset Assumption**: `winperfstat.cpp` reads the DOS header's `e_lfanew` field at offset `0x3c` as a single byte (`PBYTE`) rather than a 32-bit `LONG`, assuming the PE header offset is `< 256` bytes.
- **Service Persistence**: `winperfstat.exe` registers and starts the `winperfstat` kernel service automatically, but does not stop or delete it on exit. To unload it manually, run `sc stop winperfstat` and `sc delete winperfstat` from an elevated prompt.
- **Deprecated WDK API**: `driver.c` uses `ExAllocatePool` (deprecated in newer WDK versions in favor of `ExAllocatePool2`) and `METHOD_NEITHER` direct user-buffer pointers.
