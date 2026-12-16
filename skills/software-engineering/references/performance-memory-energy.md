# High Performance, Memory Efficiency & Energy Engineering

## Contents
- [1. Authoritative Rubrics & Budgets](#1-authoritative-rubrics--budgets)
- [2. Four-Round Audit Methodology](#2-four-round-audit-methodology)
- [3. Algorithmic Complexity & Data-Structure Discipline](#3-algorithmic-complexity--data-structure-discipline)
- [4. Hardware, Cache, SIMD & Metal Patterns](#4-hardware-cache-simd--metal-patterns)
- [5. Memory Footprint, UMA & Leak Prevention](#5-memory-footprint-uma--leak-prevention)
- [6. Energy Efficiency, Wakeups & Thermal Adaptation](#6-energy-efficiency-wakeups--thermal-adaptation)
- [7. Reproducible Benchmarking Protocol](#7-reproducible-benchmarking-protocol)
- [8. Tail Latency & OS Jitter on macOS](#8-tail-latency--os-jitter-on-macos)

---

## 1. Authoritative Rubrics & Budgets

| Rubric / Authority | Pillar | Concrete Standard |
|---|---|---|
| **LMAX Mechanical Sympathy** | Latency & throughput | Zero-allocation hot paths, cache-line alignment (`64 B` x86/ARM, `128 B` Apple Silicon), single-writer/lock-free pipelines, ring buffers, zero false sharing, zero accidental CoW churn |
| **Gil Tene (HdrHistogram)** | Tail latency | Report `p50`, `p95`, `p99`, `p99.9`, max (never averages alone); eliminate coordinated omission and UI/event-loop stalls |
| **NASA JPL / RTCA DO-178C** | Determinism & WCET | Explicit input, depth, node, and memory caps; zero unbounded recursion or O(n²) blowups on large or adversarial inputs |
| **Brendan Gregg (USE / RED)** | OS & syscall health | Triage Utilization, Saturation, Errors across CPU, RAM, disk I/O, syscalls, context switches (`CSW`), page faults, lock contention |
| **SPEC** | Benchmark rigor | Cold vs warm separation, pinned versions, load-average recording, median + spread (never cherry-pick best run) |
| **ARM NEON / Agner Fog** | SIMD & microarch | Roofline bandwidth vs ALU analysis, SWAR short-run front-ends before SIMD dispatch, branchless inner loops, scalar reference parity |
| **Apple Platform / Metal / Energy & Green Software SCI** | Apple Silicon & battery | ProMotion 120 Hz budget **8.33 ms** (60 Hz: 16.67 ms); CLI cold start `< 50 ms`, TUI `< 100 ms`; **0 idle wakeups/s** (`< 1/s`); UMA `phys_footprint` minimization; reactive memory pressure; E-core QoS; Low Power Mode & thermal adaptation |

---

## 2. Four-Round Audit Methodology

Run all four rounds whenever auditing or optimizing so speedups never silently regress memory or battery:

1. **Round 1 — Latency, Throughput & Algorithms:** Measure cold start, warm throughput, and `p95`/`p99` on realistic large inputs. Hunt O(n²) loops (re-parsing streaming buffers from byte 0 instead of incremental editing, repeated `realpath`/`lstat` without directory-prefix caching, linear scans inside frame loops), main-thread SQLite/disk/crypto, runtime MSL shader compilation, and repeated `xcrun`/`sysctl` subprocess lookups.
2. **Round 2 — Physical Memory Footprint:** Measure `phys_footprint` / `footprint` (macOS) or `Max RSS` / `PSS` (Linux) at idle, realistic peak, and post-drain. Hunt unbounded caches/histories/scrollback/link tables, retained ASTs, full-res offscreen bitmaps/snapshots, per-pane duplicated GPU atlases, CoW copies across actors, missing memory-pressure eviction, and retain/FD leaks.
3. **Round 3 — Energy, Wakeups & Thermal:** Measure idle CPU%, idle wakeups (`IDLEW`), `CSW/s`, power assertions (`pmset -g assertions`), and timer/poll cadence (`top`, `sample`, Instruments Energy Log, `strace -c`). Hunt sub-10 ms spin-poll loops (100–500 Hz `usleep`/`Task.sleep`), unpaused `CADisplayLink`/shimmer/snapshots when occluded or unfocused, background work pinned to P-cores (`.userInitiated` instead of `.utility`/`.background`), and permanent `PRIO_DARWIN_ROLE_UI_FOCAL`.
4. **Round 4 — Isolated Dynamic Verification:** Measure strictly on isolated scratch copies in `-c release` builds. Refute, refine, or upgrade every static hypothesis with measured before/after numbers; explicitly tag any unmeasured claim `[static hypothesis — unmeasured]`.

---

## 3. Algorithmic Complexity & Data-Structure Discipline

- **Define `n` precisely** (and `m`, `k` for multi-dimensional workloads) before accepting any nested loop, non-O(1) call inside a loop, recursion, or growing collection.
- **Justify at realistic scale:** O(n²) at `n ≤ 100` may beat a hash map due to cache locality; at `n = 10⁶` or attacker-controlled `n`, it is a DoS vector.
- **No backtracking regexes on untrusted input:** use linear-time non-backtracking regex engines (RE2 / I-Regexp automata) with compile-time limits; never run backtracking regexes (`NSRegularExpression`) with dot-all quantifiers on untrusted XML/HTML/logs.
- **Iterative over recursive:** use an explicit stack for tree/AST/DOM/JSON/HTML walks; if recursion is strictly cleaner on a bounded tree, enforce an explicit `maxDepth` check and test `maxDepth + 1`.
- **Loop invariants & boundaries:** verify empty input, 1 element, full range, duplicates, and integer overflow on every index calculation.
- **Proof for greedy algorithms:** write the exchange argument; without one, label it a heuristic.

---

## 4. Hardware, Cache, SIMD & Metal Patterns

**Attack order (stop when the numeric budget is met):**
`1. Do not do the work (skip/cache/lazy/precompute) ≻ 2. Do less work (algorithm/batching) ≻ 3. Do it elsewhere/later (async/background) ≻ 4. Parallelize (check Amdahl ceiling) ≻ 5. Micro-optimize (layout/SIMD)`.

- **Cache lines & locality:** 128 B on Apple Silicon, 64 B on x86-64/most ARM. Prefer contiguous arrays (`ContiguousArray`, flat tapes, struct-of-arrays) over pointer-chasing trees/linked lists in hot loops. Order struct fields by decreasing alignment to minimize padding; verify with `MemoryLayout<T>.size` and `.stride`.
- **False sharing:** pad or align per-thread/per-core counters to 128 B on Apple Silicon when updated concurrently.
- **SWAR & NEON SIMD kernels:** handle short slices (< 16–32 B) with scalar/SWAR fast paths before entering NEON/SIMD loops; keep C kernels strictly bounds-checked, ASan/UBSan clean, and differentially tested against scalar reference implementations.
- **Metal & GPU efficiency:**
  - Precompile `.metal` to `.metallib` at build time (hundreds of milliseconds saved on first pane).
  - Share one `MTLDevice`, `MTLCommandQueue`, pipeline cache, and glyph/texture atlas across views; ring-buffer per-frame `MTLBuffer`s.
  - Replace thousands of micro-quads (e.g., curly underlines) with single-quad procedural fragment shaders; set unused attachment `storeAction = .dontCare`.
- **SQLite & persistence:** never run SQLite transactions on `@MainActor`; prepare and cache `sqlite3_stmt`s, batch writes in explicit transactions, enable WAL mode, and drop redundant indexes whose write amplification outweighs read gain.

---

## 5. Memory Footprint, UMA & Leak Prevention

On Apple Unified Memory Architecture (UMA), GPU textures, offscreen snapshots, and CPU buffers share the same physical RAM ceiling (`phys_footprint`).

- **Bound every growing structure:** cap scrollback, transcript history, finished job lists, link/cluster tables (add periodic compaction when entries drop off scrollback), LSP open-document maps, and thumbnail caches (`NSCache` with byte cost limits).
- **Avoid full-res offscreen snapshots:** capture thumbnails lazily (on tab leave/hover, never on a 2 s background timer), downscale at capture time (`snapshotWidth = 400`), and store compressed JPEG/HEIF in a bounded cache.
- **Release temporary build/compile spikes:** wrap bulk compilation or parsing loops (e.g., content-blocker rule compilation, large imports) in `autoreleasepool { ... }` on `.background` QoS so peak allocations return immediately.
- **React to OS memory pressure:** wire `DispatchSource.makeMemoryPressureSource` (warning/critical) to evict caches, purge unloaded tab snapshots, and compact tables automatically.
- **Prevent ARC & resource leaks:** run runtime leak tools (`leaks`, heap profilers) and static retain-cycle / resource-obligation analyzers on release binaries; close file descriptors in `defer`; avoid capturing `self` strongly in timers, notification observers, and async tasks.

---

## 6. Energy Efficiency, Wakeups & Thermal Adaptation

- **Zero idle work:** when the app or CLI is waiting for user input or external I/O, CPU usage must be `0.0%` and idle wakeups `0/s`.
- **Replace polling with events:** replace `usleep(2000)` / 1 Hz / 250 ms polling loops with `kqueue` / `DispatchSourceFileSystemObject`, `AsyncStream` continuations, `Process.terminationHandler`, or condition notifications.
- **Pause when invisible:** stop `CADisplayLink`, cursor blink (e.g., after 15 s idle), shimmer animations, and background tab snapshots when the window is occluded, minimized, or unfocused (`NSWindow.occlusionState`, `NSApp.isActive`).
- **QoS & E-cores:** run indexing, rule-list compilation, backups, and update staging at `.utility` or `.background` QoS so macOS schedules them on Efficiency cores; drop `PRIO_DARWIN_ROLE_UI_FOCAL` when unfocused.
- **Power & thermal awareness:** observe `ProcessInfo.processInfo.isLowPowerModeEnabled` and `thermalState` (`.serious` / `.critical`) to cap frame rates (120 Hz → 60 Hz), disable decorative EDR/blur/shimmer effects, and defer non-essential background work. Keep power assertions (`IOPMAssertion`) narrowly scoped so App Nap engages.

---

## 7. Reproducible Benchmarking Protocol

1. **Iterate in debug; measure only in release.** Keep release builds in a separate scratch path (`swift build -c release --scratch-path .build-release`) so debug and release builds never thrash `.build`.
2. **One release build per task:** where the old path can stay, put A and B behind a runtime switch in the **same binary** and interleave rounds (`ABABAB…`) so background load cancels out of the ratio.
3. **Rerun without rebuilding:** use `swift run -c release --scratch-path .build-release --skip-build ...` when sources did not change.
4. **Report full context:** always report **median + spread (p95 / min–max)**, sample count `N`, units, hardware model, build mode, and system load average. Prefer process CPU time and instruction/cycle counts (`/usr/bin/time -l`, `perf stat`) alongside wall time; reserve exclusive full-machine runs for final absolute budget verification (e.g., cold start, idle/active RSS, input delay, action-to-action latency over a PTY).
5. **Cross-pillar check:** every optimization report explicitly states whether RAM, tail latency, or energy/wakeups changed alongside throughput.

---

## 8. Tail Latency & OS Jitter on macOS

Low-latency trading teams remove OS noise before touching application code: isolate cores (`isolcpus`, `nohz_full`), disable deep C-states and frequency scaling, respect NUMA topology, and judge a run by p99.9 and max rather than the median. Linux has a knob for each. macOS has different knobs and lacks some of those, so port the goal, not the knob. The percentile and coordinated-omission method is `performance-engineering`'s; this section covers what the OS lets you control.

| Linux practice | macOS on Apple silicon (checked) | Use in Swift |
|---|---|---|
| Isolate cores, pin with `taskset` | No isolation, no tickless mode, no pinning. The SDK has no `pthread_setaffinity_np` or `sched_setaffinity`; `THREAD_AFFINITY_POLICY` (documented "experimental", an L2-sharing hint) returns `KERN_NOT_SUPPORTED` (46). | Change the thread's scheduling class instead: real-time band for a periodic deadline thread, `os_workgroup` for audio or frame-paced threads |
| `performance` governor, no C-states | No governor or C-state control. You control timer precision, power source, Low Power Mode, and thermal state. | Explicit timer tolerance; read `isLowPowerModeEnabled` and `thermalState`; `ProcessInfo.beginActivity(options: .latencyCritical)` only if measured to help (Apple: "very few applications should need" it) |
| Respect NUMA | Not applicable: one memory node (`hw.packages` is 1, no NUMA sysctls). The asymmetry is P versus E cores and clusters that share an L2 (M2 Pro: 3 P cores per L2, 4 E cores, 128 B lines), and QoS picks the core type. | A QoS class per task; keep latency-path work off `.utility` and `.background` |
| p99.9 and p99.99 from HDR histograms | Same rule. `latency(1)` needs root. | `ordo-one/package-benchmark` (Histogram-backed percentiles, HDR export, macOS and Linux) |

### What the knobs do (measured)

Mac14,9 (M2 Pro, 6 P + 4 E cores), macOS 27.2, AC power, Swift 6.4 toolchain `-O`. Each row is three interleaved rounds of 5-6 s of independent 1 ms wake-ups; lateness is the wake time minus the requested time, in microseconds. The machine was not quiet: `vm.loadavg` was 21-93 on 10 cores (other builds running), which is what a loaded developer Mac does to tails. One machine, one session.

| Thread configuration (`nanosleep`) | N | p50 | p99 | p99.9 | max |
|---|---|---|---|---|---|
| default | 12,836 | 258 | 4,033 | 7,171 | 16,823 |
| QoS `.userInteractive` | 14,010 | 257 | 865 | 7,012 | 15,014 |
| `beginActivity(.latencyCritical)` | 14,093 | 258 | 663 | 5,523 | 10,989 |
| QoS `.background` | 175 | 31,344 | 1,366,767 | 7,616,712 | 7,616,712 |
| busy-wait, never sleeps | 12,946 | - | 8,258 | 19,431 | 50,505 |
| real-time band (`THREAD_TIME_CONSTRAINT_POLICY`) | 17,940 | 3.4 | 6.7 | 9.3 | 19.0 |

| Timer API (1 ms) | N | p50 | p99 | p99.9 | max |
|---|---|---|---|---|---|
| `Task.sleep`, no tolerance | 8,827 | 747 | 2,038 | 4,386 | 11,036 |
| `Task.sleep`, `tolerance: .zero` | 11,648 | 273 | 1,531 | 7,329 | 22,111 |
| `DispatchSource` one-shot, 1 ms leeway | 8,502 | 652 | 2,491 | 6,812 | 13,027 |
| `DispatchSource` one-shot, `.strict`, 0 leeway | 13,548 | 28 | 1,008 | 3,562 | 6,788 |

- **The median is timer leeway.** A zero tolerance cut `Task.sleep` from 747 to 273 µs, and `.strict` with zero leeway cut `DispatchSource` from 652 to 28 µs. QoS `.userInteractive` did not change the `nanosleep` median (258 versus 257 µs).
- **The millisecond tail is scheduling.** For the default, QoS, `.latencyCritical`, and timer rows, p99.9 per round ranged from 0.95 to 10 ms with overlapping ranges, so none of them was separable from the default. Only the real-time band held microseconds (9-10 µs in all three rounds), at a load of 52-93.
- **Busy-waiting protects nothing without isolation.** The spinning thread was preempted for up to 50 ms, a worse tail than sleeping (its p50 is 0 by construction: it measures how late the loop noticed the deadline). Apple says to eliminate spin-waits on Apple silicon.
- **`.background` is not a latency class.** Median 31 ms. N=175 means its tail figure is a single sample.
- **Not measured:** an idle machine, a thread that does real work or overruns its computation budget, the energy cost of strict timers or the real-time band, other chips or macOS versions, Intel Macs.

### Rules

1. **Check the primitive exists before porting a Linux tuning.** Search the SDK headers and man pages, then call it and read the status (`thread_policy_set` returned 46 for affinity).
2. **Latency-path timers get an explicit tolerance** (`clock.sleep(for:tolerance:)`, `.strict` with zero leeway), only while the latency-critical activity runs. Idle polling stays event-driven (§6): precision costs wakeups.
3. **The real-time band is for one periodic thread with a known deadline and bounded work**, keep their number small, never for general responsiveness. For audio or frame-paced work, join the matching `os_workgroup` instead of hand-setting the policy. The header forces `computation` up to `constraint / 2`.
4. **Never spin-wait.** Block on `os_unfair_lock`, `Mutex`, a condition, or a semaphore; avoid `pthread_yield_np`.
5. **Never put latency-path work on `.utility` or `.background`**, and do not make a latency-path thread wait on work running at a lower QoS class.
6. **Compare tails only on a quiet machine.** Record `vm.loadavg`, AC power, Low Power Mode, and per-round p99.9. If load is at or above the core count, or rounds differ by more than 2x, repeat quiet or report the comparison as inconclusive. Interleave A and B in one binary (§7).
7. **Report p50, p99, p99.9, and max with N.** p99.9 needs at least 10,000 samples to mean anything; below 1,000 it is the max.

On Linux, pinning plus the `performance` governor removes most benchmark noise. A Mac has no equivalent, so the quiet-machine rule above is the substitute; do not quote a percentage from the Linux claim.

```swift
import Darwin

/// Puts the calling thread in the real-time band; returns the kernel's status (`KERN_SUCCESS` is 0).
func enterRealTimeBand(period: UInt64, computation: UInt64, constraint: UInt64) -> kern_return_t {
    var base = mach_timebase_info_data_t()
    unsafe _ = mach_timebase_info(&base)
    func ticks(_ nanoseconds: UInt64) -> UInt32 { UInt32(nanoseconds * UInt64(base.denom) / UInt64(base.numer)) }
    var policy = thread_time_constraint_policy_data_t(
        period: ticks(period), computation: ticks(computation), constraint: ticks(constraint), preemptible: 1)
    let count = mach_msg_type_number_t(MemoryLayout<thread_time_constraint_policy_data_t>.size / MemoryLayout<integer_t>.size)
    let thread = mach_thread_self()
    defer { unsafe _ = mach_port_deallocate(mach_task_self_, thread) }
    return withUnsafeMutablePointer(to: &policy) {
        unsafe $0.withMemoryRebound(to: integer_t.self, capacity: Int(count)) {
            unsafe thread_policy_set(thread, thread_policy_flavor_t(THREAD_TIME_CONSTRAINT_POLICY), $0, count)
        }
    }
}
```
