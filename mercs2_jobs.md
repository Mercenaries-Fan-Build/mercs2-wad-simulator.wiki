# mercs2_jobs

A faithful reimplementation of Mercenaries 2's in-house **"Pimp"** job system — the per-CPU worker pool and the critical-section-guarded job ring that were the engine's parallel-work spine.

**Kind:** library. **Maturity:** mature — small but complete, with a full test suite and no stubs or `todo!()`; every constant and drain rule traces to a recovered exe address. **Depends on:** [mercs2_core](mercs2_core), [mercs2_formats](mercs2_formats) (both light — the crate itself pulls in nothing from `crates.io`).

## What it is / why it exists

Pandemic's **Pimp** multi-CPU job library (Xbox source path `d:\mainline\mercs2\pimp\`) was a *"true novel system"* — **100% string-only on the Xbox build**, zero decomp hits. The PC build keeps the real architecture, and that is what this crate recovers. On the 360 the queue was a lock-free VMX **"a64"** structure; on x86 it **degraded to a `CRITICAL_SECTION`-guarded ring**, and the completion fence became the *only* Interlocked op left in the whole system.

The crate is deliberately small — three moving parts:

- **`WorkerPool`** — the per-CPU worker pool. Owns two priority rings (high / low) and the recovered worker count (`pimp_num_cpus()`, the portable stand-in for the exe's `GetProcessAffinityMask` popcount). Its drain policy is the engine's *asymmetric* one: the high-priority queue is drained **fully**, then **exactly one** low-priority entry is serviced, per worker iteration.
- **`JobRing`** — a bounded FIFO of 96-byte-stride job slots. Pushing into a full ring **rejects and hands the job back** (`Err(job)`) rather than dropping it, and counts the rejection.
- **`Job` + `CompletionFence`** — one work item (Jobtype hash + optional fence + bound `handler(arg)` closure) and the fork/join done-counter. `Job::run()` performs the engine's exact two-step: call the handler, then increment the fence.

The reimpl render loop is single-threaded, so the crate models the **job-graph / ordering semantics** — the load-bearing value — rather than spawning OS threads. Exclusive `&mut` access *is* the critical section; with one producer in flight the exe's multi-producer reservation spin is a no-op. Where the exe's N workers would interleave nondeterministically, the `CompletionFence` is how a submitter recovers an ordering guarantee, so it is modeled first-class.

## Where it fits

Section: **Engine — core & hosts.** In the exe the Pimp workers run **continuously, parallel to `RunFrame`** — the sim submits jobs while it ticks (e.g. the streaming LOD-budget notify `FUN_0084ae70` fired inside the master update `FUN_004c14f0`, and the `0x724xxx` **AnimCpu\*Job** trio forked during animation). The master tick itself is [mercs2_core](mercs2_core)'s `frame::LayerStack` (the 5-layer 0→4 climb); this crate depends on `mercs2_core` for that timebase and on [mercs2_formats](mercs2_formats).

- **Depends on:** [mercs2_core](mercs2_core), [mercs2_formats](mercs2_formats).
- **Depended on by:** nobody yet — the crate is **not wired into the engine**. It provides the mechanism; submitting jobs from the frame is the integration layer's job. The recovered Jobtype handlers are `FUN_` bodies that belong to the animation/streaming crates ([mercs2_anim](mercs2_anim), [mercs2_population](mercs2_population)), which would register work under the authentic Jobtype hashes.

## Usage

```rust
use mercs2_jobs::{CompletionFence, Job, Priority, WorkerPool};
use std::cell::RefCell;
use std::rc::Rc;

// One worker per usable CPU (pimpGetNumCpus), or WorkerPool::with_workers(n).
let mut pool = WorkerPool::new();

// Fork N jobs onto a shared fence under an authentic Jobtype hash (0xcd4a518c = an
// AnimCpu*Job candidate; pass 0 for an ad-hoc closure).
let fence = CompletionFence::new();
let sum = Rc::new(RefCell::new(0u32));
for i in 1..=5u32 {
    let s = sum.clone();
    pool.fork(Priority::High, 0xcd4a518c, &fence, move || *s.borrow_mut() += i).unwrap();
}

// A fire-and-forget low-pri job alongside the batch (no fence).
pool.submit(Priority::Low, Job::from_fn(|| {})).unwrap();

assert_eq!(fence.count(), 0);   // nothing has run yet
pool.run_all();                 // the fork/join point: drain both rings
assert_eq!(fence.count(), 5);   // the join sees all 5 forked jobs complete
assert_eq!(*sum.borrow(), 15);
assert!(pool.is_idle());
```

Key public surface:

| item | role |
|---|---|
| `WorkerPool::new()` / `with_workers(n)` | pool sized to `pimp_num_cpus()`, or an explicit worker count (≥ 1). Ring capacities are fixed to the recovered values regardless of worker count. |
| `pool.submit(priority, job)` | enqueue a fully-built `Job`; returns `Err(job)` (backpressure) if that ring is full. |
| `pool.fork(priority, jobtype, &fence, work)` | convenience for the "fork N, join on a fence" pattern. |
| `pool.run_worker_iteration()` | one worker atom: drain **all** high, then **one** low. Returns jobs run. |
| `pool.run_all()` | deterministic full drain (repeat the iteration until idle) — the fork/join point. |
| `pool.pending()` / `is_idle()` / `num_workers()` | queue introspection. |
| `Job::new(jobtype, fence, work)` / `Job::from_fn(work)` | a work item; `from_fn` is fire-and-forget (jobtype 0, no fence). |
| `CompletionFence::new()` / `signal()` / `count()` | the fork/join done-counter (`InterlockedExchangeAdd`). |
| `JobRing` + `RING_CAP_INIT` / `RING_CAP_WORKER_ITER` / `RING_CAP_WORKER_DRAIN` | the bounded FIFO and its recovered capacities. |
| `REGISTERED_JOBTYPES` / `JOB_ELEM_SIZE` | the 7 recovered Jobtype hashes and the `0x60` element stride. |

To reproduce the engine's per-worker drain policy exactly (high fully, then *one* low), call `pool.run_worker_iteration()` in a loop instead of `run_all()`.

## Key concepts / gotchas

- **Asymmetric drain, not fair drain.** One worker iteration drains the **entire** high-priority queue, then services **exactly one** low-priority entry (`FUN_00876400`, §1). If you submit 3 high + 2 low, one iteration runs 4 jobs (3 high + 1 low) and leaves one low for the next iteration. `run_all()` linearizes this to all-high-FIFO then all-low-FIFO — deterministic where the exe's N workers would interleave.
- **Backpressure, not blocking.** A push into a full ring returns `Err(job)`, handing the work back so nothing is silently lost. The exe's in-CS producer would spin-wait for a slot; the caller here must decide to retry or drop.
- **The handler/arg split is collapsed.** The exe keeps the handler (in a per-CPU handler table keyed by Jobtype index) separate from its `+0x08` context pointer, then calls `handler(arg)`. In a single address space that indirection buys nothing, so handler and arg are bound into one `Box<dyn FnOnce()>` at enqueue time. The Jobtype hash is retained on the job for identity/routing.
- **The Jobtype handlers are not reimplemented.** `REGISTERED_JOBTYPES` records the 7 hashes only (including the `0x724xxx` AnimCpu\*Job trio) — the handlers are engine `FUN_` bodies that belong to other crates. A caller registers its own work under the authentic hash.
- **The completion fence is the last atomic.** Everything else the CS guarded; the fence is the only place a real memory fence survives (`InterlockedExchangeAdd(fence, 1)`). A job with no fence (`+0x04 == NULL`) is fire-and-forget.
- **Not wired into the engine — that is by design.** In the single-threaded model the contract maps to: **submit during the tick → `run_all()` at the fork/join point → the fence reads back complete.** The crate supplies the mechanism; the integration is left to callers.

## Status

The recovered mechanism is **complete and mature** — worker pool, both priority rings, the asymmetric drain, fork/join fence, backpressure, and every recovered constant are implemented and tested. What is **deliberately not built** (the code map marks these unrecovered / *confirm-live*):

- The worker `CreateThread` spawn site and the per-CPU control-block alloc loop live in the **SecuROM-relocated `pimpInit`** island (see [securom_unwrap](securom_unwrap)). The crate models the pool *shape* the spawn produces, not the relocated spawn code — so the default drain is a deterministic single-thread linearization, not a real N-thread fan-out. (A true parallel pool would fan the same rings out to `num_workers` threads with identical fence semantics.)
- The per-CPU **RootTimer profiler** node struct and the PC profiler-zone table global + `SyncCPUGPU` fence have their name strings **stripped**, so no profiler tree is invented here.

**Seams against other crates:** the `Jobtype hash → handler` boundary (`REGISTERED_JOBTYPES`) is the integration seam — animation/streaming crates would supply the real handler bodies; the `CompletionFence` is the fork/join contract a submitter joins on; and `mercs2_core::frame::LayerStack` is the tick that would drive submit-then-drain.

**Provenance:** code map `docs/reverse_engineer/pimp_job_system_code_map.md`; Xbox oracle `docs/mercs2-pdb-analysis/jobs-threading.md`.

## See also

- [mercs2_core](mercs2_core) — the master tick (`frame::LayerStack`) that drives submit-then-drain.
- [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game) — the hosts that would own a live pool.
- [mercs2_anim](mercs2_anim), [mercs2_population](mercs2_population) — home of the AnimCpu\*Job / streaming Jobtype handlers.
- [securom_unwrap](securom_unwrap) — the relocated `pimpInit` island where the real thread spawn lives.
- [Architecture](Architecture) — how the engine crates fit together.
