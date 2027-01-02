---
layout: post
title: "Beyond the `go` Keyword: Inside the Go Scheduler (G-M-P)"
date: 2027-01-01
categories: [go, runtime, internals, concurrency]
tags: [go, runtime, internals, concurrency]
reading_time: "~12 min read"
---

Most developers learn Go concurrency at the surface level: put the `go` keyword in front of a function, pass values over a channel, and let the runtime handle the rest. That abstraction works remarkably well—until you hit tail-latency spikes, CPU throttling inside containers, lock contention on high-core servers, or thousands of goroutines silently stalling on syscalls.

To move past treating concurrency as a black box, we need to look inside `runtime/proc.go` and `runtime/runtime2.go` to understand how Go multiplexes millions of goroutines onto a handful of OS threads using the **G-M-P scheduler**.

## Contents

1. [The Three Core Entities: G, M, and P](#1-the-three-core-entities-g-m-and-p)
2. [G-M-P Architecture Diagram](#2-g-m-p-architecture-diagram)
3. [Goroutine Lifecycle & State Transitions](#3-goroutine-lifecycle--state-transitions)
4. [Run Queues, `runnext`, and the 1/61 Tick Rule](#4-run-queues-runnext-and-the-161-tick-rule)
5. [Work Stealing & Spinning Threads](#5-work-stealing--spinning-threads)
6. [Blocking: Netpoller vs. OS Syscall Handoff](#6-blocking-netpoller-vs-os-syscall-handoff)
7. [Preemption: From Cooperative to `SIGURG`](#7-preemption-from-cooperative-to-sigurg)
8. [`sysmon`: The Lock-Free Background Watchdog](#8-sysmon-the-lock-free-background-watchdog)
9. [Observing the Scheduler with `schedtrace`](#9-observing-the-scheduler-with-schedtrace)
10. [Production Takeaways](#10-production-takeaways)

## 1. The Three Core Entities: G, M, and P

Go implements an **M:N user-space scheduler**: it maps *M* goroutines onto *N* OS threads. Because scheduling happens in user space rather than the kernel, a goroutine context switch only needs to save/restore a handful of CPU registers (`SP`, `PC`, `BP`, etc.) inside `gobuf`—costing nanoseconds instead of microseconds.

- **G (Goroutine — `type g struct`):** A lightweight unit of execution. Starts with a **2 KB contiguous stack** (which doubles on demand via stack copying, up to 1 GB by default). Tracks its program counter/stack pointer in `sched gobuf`, its current atomic state (`atomicstatus`), the `m` executing it, and a `waitreason` if parked.
- **M (Machine — `type m struct`):** An actual OS thread created via `clone()`/`pthread_create()`. It holds a special system goroutine `g0` (which runs scheduler and runtime code on a larger OS stack so user goroutines don't overflow), a pointer to its attached `p`, and a `curg` pointer to the user goroutine currently executing.
- **P (Processor — `type p struct`):** A logical execution resource—think of it as a *ticket to execute Go code*. The count of **P**s equals `GOMAXPROCS`. Each **P** owns a lock-free **Local Run Queue (LRQ)** of size 256, a 1-slot priority cache (`runnext`), a per-P allocator cache (`mcache`), a local free list of dead `g` structs (`gFree`), and a heap of timers.

> **Why P exists:** Before Go 1.1, the runtime only had **G** and **M** sharing a single global run queue protected by a mutex. On multi-core machines, threads spent massive CPU time fighting over that lock and bouncing goroutines between cores (destroying L1/L2 cache locality). Introducing **P** gave each core its own queue and allocator cache, turning most hot paths lock-free.

## 2. G-M-P Architecture Diagram

<svg viewBox="0 0 760 320" width="100%" height="auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Go G-M-P Scheduler Architecture">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#00ADD8" />
    </marker>
  </defs>

  <!-- Global Run Queue -->
  <rect x="20" y="20" width="220" height="75" rx="8" fill="#0f172a" stroke="#00ADD8" stroke-width="2"/>
  <text x="130" y="45" fill="#38bdf8" font-size="13" font-weight="bold" text-anchor="middle">Global Run Queue (GRQ)</text>
  <rect x="38" y="57" width="38" height="24" rx="4" fill="#1e293b" stroke="#64748b"/>
  <text x="57" y="73" fill="#f8fafc" font-size="11" text-anchor="middle">G12</text>
  <rect x="84" y="57" width="38" height="24" rx="4" fill="#1e293b" stroke="#64748b"/>
  <text x="103" y="73" fill="#f8fafc" font-size="11" text-anchor="middle">G13</text>
  <rect x="130" y="57" width="38" height="24" rx="4" fill="#1e293b" stroke="#64748b"/>
  <text x="149" y="73" fill="#f8fafc" font-size="11" text-anchor="middle">G14</text>
  <rect x="176" y="57" width="46" height="24" rx="4" fill="#1e293b" stroke="#64748b"/>
  <text x="199" y="73" fill="#94a3b8" font-size="10" text-anchor="middle">mutex</text>

  <!-- Netpoller -->
  <rect x="520" y="20" width="220" height="75" rx="8" fill="#0f172a" stroke="#10b981" stroke-width="2"/>
  <text x="630" y="45" fill="#34d399" font-size="13" font-weight="bold" text-anchor="middle">Netpoller (epoll / kqueue)</text>
  <rect x="545" y="57" width="48" height="24" rx="4" fill="#064e3b" stroke="#10b981"/>
  <text x="569" y="73" fill="#ecfdf5" font-size="11" text-anchor="middle">G20</text>
  <rect x="605" y="57" width="48" height="24" rx="4" fill="#064e3b" stroke="#10b981"/>
  <text x="629" y="73" fill="#ecfdf5" font-size="11" text-anchor="middle">G21</text>
  <rect x="665" y="57" width="52" height="24" rx="4" fill="#064e3b" stroke="#10b981"/>
  <text x="691" y="73" fill="#ecfdf5" font-size="10" text-anchor="middle">I/O wait</text>

  <!-- P0 Box -->
  <rect x="40" y="135" width="280" height="105" rx="10" fill="#1e293b" stroke="#00ADD8" stroke-width="2"/>
  <text x="180" y="158" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">P0 (Logical Processor)</text>
  <text x="180" y="175" fill="#94a3b8" font-size="11" text-anchor="middle">LRQ [256] + runnext + mcache</text>
  <rect x="58" y="188" width="44" height="32" rx="5" fill="#00ADD8"/>
  <text x="80" y="208" fill="#0f172a" font-size="11" font-weight="bold" text-anchor="middle">G1</text>
  <rect x="110" y="188" width="44" height="32" rx="5" fill="#334155" stroke="#94a3b8"/>
  <text x="132" y="208" fill="#f8fafc" font-size="11" text-anchor="middle">G2</text>
  <rect x="162" y="188" width="44" height="32" rx="5" fill="#334155" stroke="#94a3b8"/>
  <text x="184" y="208" fill="#f8fafc" font-size="11" text-anchor="middle">G3</text>
  <rect x="214" y="188" width="90" height="32" rx="5" fill="#0c4a6e" stroke="#38bdf8"/>
  <text x="259" y="208" fill="#e0f2fe" font-size="10" text-anchor="middle">runnext: G4</text>

  <!-- P1 Box -->
  <rect x="440" y="135" width="280" height="105" rx="10" fill="#1e293b" stroke="#00ADD8" stroke-width="2"/>
  <text x="580" y="158" fill="#38bdf8" font-size="14" font-weight="bold" text-anchor="middle">P1 (Logical Processor)</text>
  <text x="580" y="175" fill="#94a3b8" font-size="11" text-anchor="middle">LRQ [256] + runnext + mcache</text>
  <rect x="458" y="188" width="44" height="32" rx="5" fill="#00ADD8"/>
  <text x="480" y="208" fill="#0f172a" font-size="11" font-weight="bold" text-anchor="middle">G5</text>
  <rect x="510" y="188" width="192" height="32" rx="5" fill="#0f172a" stroke="#475569" stroke-dasharray="4 3"/>
  <text x="606" y="208" fill="#94a3b8" font-size="11" text-anchor="middle">(empty — steals from P0)</text>

  <!-- M0 & M1 OS Threads -->
  <rect x="115" y="265" width="130" height="40" rx="6" fill="#334155" stroke="#f59e0b" stroke-width="2"/>
  <text x="180" y="289" fill="#fef3c7" font-size="12" font-weight="bold" text-anchor="middle">M0 (OS Thread)</text>

  <rect x="515" y="265" width="130" height="40" rx="6" fill="#334155" stroke="#f59e0b" stroke-width="2"/>
  <text x="580" y="289" fill="#fef3c7" font-size="12" font-weight="bold" text-anchor="middle">M1 (OS Thread)</text>

  <!-- Arrows -->
  <line x1="130" y1="95" x2="150" y2="132" stroke="#00ADD8" stroke-width="2" marker-end="url(#arrow)"/>
  <line x1="180" y1="240" x2="180" y2="262" stroke="#00ADD8" stroke-width="2" marker-end="url(#arrow)"/>
  <line x1="580" y1="240" x2="580" y2="262" stroke="#00ADD8" stroke-width="2" marker-end="url(#arrow)"/>
  <line x1="440" y1="188" x2="323" y2="188" stroke="#00ADD8" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#arrow)"/>
  <text x="380" y="180" fill="#38bdf8" font-size="10" font-weight="bold" text-anchor="middle">work stealing</text>
  <line x1="630" y1="95" x2="600" y2="132" stroke="#00ADD8" stroke-width="2" marker-end="url(#arrow)"/>
</svg>

*Figure 1: Relationship between the Global Run Queue (GRQ), Netpoller, Local Run Queues (LRQ), Logical Processors (P), and OS Threads (M).*

## 3. Goroutine Lifecycle & State Transitions

At any instant, a goroutine's `atomicstatus` field in `runtime/runtime2.go` is in one of these key states:

| State | Meaning | Typical Transition |
| :--- | :--- | :--- |
| `_Gidle` | Just allocated, not yet initialized. | Moves to `_Gdead` / `_Grunnable` on spawn. |
| `_Grunnable` | In a run queue (LRQ or GRQ), ready to execute, does not own a stack cursor currently executing. | Picked by `schedule()` → `_Grunning`. |
| `_Grunning` | Assigned to an **M** and a **P**, actively executing user Go code. | Yields, blocks, or preempted → `_Grunnable` / `_Gwaiting` / `_Gsyscall`. |
| `_Gsyscall` | Currently executing a blocking OS syscall (or Cgo call). | Returns from syscall → tries to reacquire **P** → `_Grunning` or `_Grunnable`. |
| `_Gwaiting` | Parked by the runtime (e.g., waiting on a channel, mutex, timer, or netpoller). | Event fires (`goready`) → `_Grunnable`. |
| `_Gdead` | Finished executing or sitting idle in `p.gFree` awaiting reuse. | Reused for a new `go fn()` call. |

## 4. Run Queues, `runnext`, and the 1/61 Tick Rule

When you execute `go fn()`, the runtime calls `newproc()`. Instead of pushing directly to the back of the LRQ, it places the newly created **G** into the current **P**'s single-slot `runnext` field (bumping any previous `runnext` occupant to the tail of the LRQ).

Why? In producer–consumer and channel ping-pong workloads, the newly spawned (or newly unblocked) goroutine is almost certainly the one that shares hot cache lines with the caller. Running it next dramatically reduces latency.

Whenever an **M** enters `schedule()` on its `g0` stack to pick the next runnable goroutine, `findRunnable()` executes in this priority order:

1. **Global Run Queue (every 61st tick):** If `p.schedtick % 61 == 0` and the GRQ is non-empty, pop **1** goroutine from the GRQ. (61 is a prime number chosen so it doesn't accidentally synchronize with periodic application timers.)
2. **Local Run Queue (`runqget`):** Atomically pop from `p.runnext` first; if empty, pop from the head of the circular 256-slot LRQ.
3. **Global Run Queue (batch pop):** If the LRQ is empty, lock the GRQ and pull up to `len(GRQ)/GOMAXPROCS + 1` (capped at 128) goroutines into the LRQ to amortize mutex overhead.
4. **Network Poller (`netpoll(0)`):** Non-blocking poll of ready network file descriptors.
5. **Work Stealing (`stealWork`):** Try stealing half of another **P**'s LRQ.

> **Warning — Overflow behavior:** If a **P**'s 256-slot LRQ is already full when a new **G** is queued, the runtime takes **half** of the LRQ (128 goroutines) plus the new **G**, shuffles them slightly, and pushes the whole batch into the GRQ in one locked operation.

## 5. Work Stealing & Spinning Threads

If a **P** runs dry, it doesn't immediately sleep its **M**. Instead, the **M** enters a *spinning* state (`m.spinning = true`) and attempts up to **4 randomized passes** over all other **P**s using a coprime stride so multiple stealers don't collide on the same victim **P**.

When it finds a busy **P**, it atomically grabs **half of the victim's LRQ** (`runqsteal`). To prevent wasting CPU when the entire program is mostly idle, Go caps the number of spinning threads to at most `GOMAXPROCS / 2`.

## 6. Blocking: Netpoller vs. OS Syscall Handoff

### Network I/O (Non-blocking via Netpoller)

Go opens network sockets with `O_NONBLOCK` and registers them with the OS event multiplexer (`epoll` on Linux, `kqueue` on macOS/BSD, `IOCP` on Windows). When a goroutine calls `conn.Read()` and gets `EAGAIN`:

- The **G** is parked via `gopark()` into `_Gwaiting`.
- The **M** and **P** never block and never detach; they immediately execute another goroutine.
- When the kernel signals readiness, the netpoller moves **G** back to `_Grunnable` via `goready()`.

### Blocking OS Syscalls & Cgo (Handoff via `entersyscall`)

Local disk I/O (e.g., `os.ReadFile` on most filesystems) and Cgo calls cannot use the netpoller. They physically block the OS thread:

- Before entering the kernel, the runtime runs `entersyscall()`: **G** becomes `_Gsyscall` and **M** detaches its `p` (storing it in `oldp`), marking the **P** as `_Psyscall`.
- If the syscall is fast and returns before `sysmon` notices, **M** simply reacquires `oldp` and keeps running with zero handoff cost.
- If the syscall blocks longer than **10ms** (or if the **P** has queued work and no idle **P**s exist), `sysmon` calls `handoffp()` to bind that **P** to an idle or newly spawned **M** so other goroutines in the LRQ don't stall.
- When the blocked syscall eventually returns, the original **M** calls `exitsyscall()`. If no **P** is free, it puts **G** on the GRQ and parks itself.

## 7. Preemption: From Cooperative to `SIGURG`

Prior to **Go 1.14**, preemption was strictly **cooperative**: the compiler injected stack-growth checks (`runtime.morestack`) into function prologues, which doubled as preemption checkpoints. A tight loop with no function calls (e.g., heavy math) could hog a **P** forever and even stall Garbage Collector Stop-The-World (STW) phases.

Starting in **Go 1.14**, the runtime added **asynchronous preemption**:

- `sysmon` checks every running **P**. If a **G** has executed continuously for **> 10ms**, it triggers preemption.
- On Unix/Linux, Go sends a **`SIGURG`** OS signal directly to the target **M** (`tgkill`).
- The signal handler (`doSigPreempt`) verifies the **G** is at a GC-safe instruction boundary, injects a call to `asyncPreempt()` by rewriting the saved instruction pointer in the signal context, and forces the **G** to save its registers and yield back to `schedule()`.

## 8. `sysmon`: The Lock-Free Background Watchdog

`sysmon` is a dedicated OS thread created at startup that runs **without a P** (so it never competes with user goroutines for `GOMAXPROCS` slots). It sleeps between **20µs and 10ms** in an adaptive loop and performs four critical jobs:

- **Preempt long-running goroutines** (the 10ms `forcePreemptNS` threshold).
- **Retake stalled `_Psyscall` processors** and trigger `handoffp()`.
- **Poll the netpoller** if no **P** has polled it in the last 10ms.
- **Force GC** if no garbage collection cycle has run for 2 minutes, and scavenge unused heap memory back to the OS.

## 9. Observing the Scheduler with `schedtrace`

You can watch the scheduler live on any Go binary with `GODEBUG=schedtrace=1000` (prints a summary every 1000ms). Add `scheddetail=1` for per-P/M/G state dumps.

```go
package main

import (
	"sync"
	"time"
)

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 8; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			end := time.Now().Add(2 * time.Second)
			for time.Now().Before(end) {
				// Tight loop to trigger async preemption (SIGURG)
			}
		}()
	}
	wg.Wait()
}
```

```bash
GODEBUG=schedtrace=1000 go run main.go
```

```text
SCHED 1002ms: gomaxprocs=8 idleprocs=0 threads=10 spinningthreads=0 idlethreads=1 runqueue=0 [0 0 0 0 0 0 0 0]
```

- `gomaxprocs=8`: Total logical processors (**P**).
- `idleprocs=0`: All 8 **P**s are actively running goroutines.
- `threads=10`: Total OS threads (**M**) spawned (includes `sysmon` and runtime workers).
- `spinningthreads=0`: Threads currently searching for work to steal.
- `runqueue=0`: Number of goroutines sitting in the **GRQ**.
- `[0 0 0 0 0 0 0 0]`: Queue depth of each **P**'s **LRQ**.

## 10. Production Takeaways

1. **Match `GOMAXPROCS` to container CPU quotas:** Running 64 **P**s inside a 2-vCPU Kubernetes pod causes excessive OS thread thrashing and tail-latency spikes.
2. **Bound your concurrency anyway:** Network-bound goroutines are cheap thanks to the netpoller, but unbounded spawning still consumes memory (2 KB+ stack each) and increases GC root-scanning time.
3. **Isolate or minimize Cgo:** Every Cgo call behaves like a blocking syscall—high Cgo volume can trigger **M** proliferation (`runtime: program exceeds 10000-thread limit`) and frequent **P** handoffs.
4. **Use execution traces for real latency bugs:** When `schedtrace` isn't enough, capture a trace with `go tool trace` to visualize exact goroutine wait reasons, preemption events, and STW pauses.

---

*Beyond Abstraction — Engineering notes on Go, systems internals, Linux, and security.*
