# Jev: adaptive storage policy plan

Status: **planning draft, nothing implemented.** Phase 0 (durability and
recovery) is done; compaction is Phase 1 and does not exist yet. This document
describes how the adaptive part of Plasticitree will be built and, just as
important, how we will tell whether it works. Treat everything below as a
proposal to revise as Phase 1 lands.

## The idea in one paragraph

An LSM engine makes recurring policy decisions: when to flush, when to compact,
which runs to merge, how aggressively to trade write amplification for read and
space amplification. Classic engines hard-code these or expose static knobs that
an operator tunes once. Jev is an experiment in letting a model observe workload
statistics and adjust those decisions while the engine runs. Jev is an LLM that
we call through OpenRouter's HTTP API; it is not trained or hosted by this
project.

## Ground rules

These are non-negotiable and exist so that the adaptive layer can never cost us
the guarantees Phase 0 already proves.

1. **Jev chooses policy, never correctness.** Every action Jev can request is an
   action the engine already supports and has tested as safe under any ordering
   (for example, "compact runs 3-5 now"). Jev cannot write data, edit the
   manifest, or bypass the publication protocol.
2. **The engine works without Jev.** A deterministic default policy is always
   present. Missing API key, network failure, timeout, rate limit, or an invalid
   response all fall back to it. No test in `cargo test` touches the network.
3. **Bounded, validated actions.** Jev responds with structured JSON. A validator
   rejects anything outside a fixed schema and clamps numeric knobs to safe
   ranges before the engine sees it. Rejections are logged, not retried blindly.
4. **The core crate stays dependency-light.** The HTTP client, JSON handling, and
   OpenRouter integration live outside `jev-storage` (a separate workspace crate
   or harness binary). The engine only exposes statistics and a policy interface.
5. **Every decision is recorded.** Prompt, raw response, parsed action, validator
   result, and the stats snapshot it was based on are logged, so any run can be
   audited and replayed without calling OpenRouter again.

## Prerequisites (in order)

Jev has nothing to tune until these exist. They are tracked as Phase 1 work, not
Jev work, but the Jev plan depends on them.

1. **Compaction mechanics** with manifest add/remove edits and safe reclamation.
   There must be more than one reasonable choice (e.g. tiered vs. leveled
   merging, a size-ratio or run-count trigger) or there is nothing to adapt.
2. **Instrumentation:** deterministic counters the engine maintains itself.
   - bytes written to WAL / SSTables (write amplification)
   - SSTables probed per `get`, records visited per `scan` (read amplification)
   - live bytes vs. on-disk bytes (space amplification)
   - operation mix and key-range distribution over a recent window
   - run count, run sizes, tombstone ratio
3. **A policy seam:** something like a `CompactionPolicy` trait the engine
   consults at defined decision points, with a static implementation as the
   default. Kept concrete and small; no trait-per-module.
4. **A workload and benchmark harness** that can replay the same seeded
   operation trace against different policies and report the counters above.

## Decision loop

```text
workload epoch (N ops) -> engine stats snapshot -> controller
controller -> proposed action (JSON) -> validator -> engine applies or rejects
```

- Decisions happen at **epoch boundaries** (every N operations or after each
  flush), not per operation. The engine is synchronous, so in the harness the
  workload pauses while Jev answers; model latency is reported separately and
  excluded from engine cost counters.
- The controller sends a compact summary, not raw keys: recent op mix, the
  amplification counters, current run layout, current knob values, and the last
  few decisions with their observed effect.
- The response schema is small, e.g.:

  ```json
  {
    "action": "set_policy",
    "compaction_trigger_runs": 6,
    "strategy": "tiered",
    "rationale": "write-heavy phase; reduce merge frequency"
  }
  ```

  The exact action set is an open question (below). Start with one or two knobs.

## Using OpenRouter

- API key comes from the `OPENROUTER_API_KEY` environment variable. It is never
  committed or written to logs.
- Pin an exact model slug per experiment and record it with the results. Pin the
  provider too where possible (OpenRouter's provider routing preferences), since
  the same model behind different providers can behave differently.
- Use temperature 0 and request JSON output, but still assume responses are
  nondeterministic: repeat each Jev experiment several times and report spread.
- Set a request timeout and a per-run budget (max calls / max tokens). Exceeding
  either falls back to the default policy for the rest of the run.
- **Record/replay:** a live run writes every request/response pair to a cassette
  file. A replay run reads the cassette instead of calling OpenRouter, which
  makes Jev runs reproducible, free to rerun, and usable in offline tests.

## How we test it

There are two separate questions: is the adaptive layer **safe**, and is it
**useful**. They are tested very differently.

### Safety (runs in `cargo test`, no network)

- **Chaos policy:** a policy that makes random but schema-valid decisions at every
  decision point. Run the existing seeded `BTreeMap` reference-model tests
  (`tests/model.rs`) with it across flushes, compactions, and reopens. If any
  sequence of allowed decisions can corrupt results, the action set is unsafe.
- **Validator tests:** malformed JSON, missing fields, out-of-range values, wrong
  types, unknown actions, oversized responses. All must be rejected without
  panicking and leave the current policy in place.
- **Fallback tests:** a fake controller that times out, errors, or returns
  garbage. The engine must keep running on the default policy.
- **Crash tests:** extend the existing fault-injection / subprocess crash tests so
  that crashes during a Jev-triggered compaction recover exactly like crashes
  during a default-policy compaction.
- **Replay tests:** a small checked-in cassette replayed through the harness must
  produce identical decisions and identical final engine state every run.

### Usefulness (benchmark harness, opt-in, may call OpenRouter)

Workloads, each a seeded trace so every policy sees identical operations:

| Workload | Purpose |
| --- | --- |
| Write-heavy (inserts/updates) | favors lazy compaction |
| Read-heavy point lookups | favors aggressive compaction |
| Scan-heavy ranges | sensitive to run count and overlap |
| Delete-heavy | tombstone accumulation and space amplification |
| **Phase-shifting** (write -> read -> scan -> ...) | the case adaptivity exists for |

Policies compared on every workload:

1. Never compact (Phase 0 behavior)
2. Each static policy at reasonable fixed settings
3. **Best static policy in hindsight** (grid search per workload); the bar to beat
4. A simple hand-written heuristic controller (e.g. switch strategy when the
   read/write ratio crosses a threshold). If Jev can't beat this, the model adds
   nothing
5. Jev, live and via replay

Metrics: write, read, and space amplification from the engine's counters (primary,
deterministic); wall-clock throughput and latency percentiles (secondary, noisy);
Jev call count, tokens, cost, latency, and rejection rate (reported alongside).

**What "effective" means**, to be fixed before running experiments so results
aren't rationalized afterward:

- On phase-shifting workloads, Jev's total cost (a stated weighted combination of
  amplification metrics) beats the best *single* static policy.
- On stationary workloads, Jev stays within a stated margin of the best static
  policy (it shouldn't make easy cases worse).
- Jev beats or matches the heuristic controller. If it only matches, that is a
  legitimate (negative) finding and gets written up as such.
- Results hold across repeated live runs, not just one lucky run.

## Milestones

| ID | Deliverable | Gate |
| --- | --- | --- |
| J0 | Engine counters + stats snapshot API | Counters checked by unit tests against hand-computed workloads |
| J1 | Policy seam, default static policy, chaos policy | Model tests pass under chaos policy across reopen |
| J2 | Workload generator + benchmark harness + baselines 1-3 | Repeatable reports from seeded traces |
| J3 | Heuristic controller (baseline 4) | Beats never-compact on phase-shifting workloads |
| J4 | Controller crate: OpenRouter client, prompt, validator, record/replay | Offline replay tests pass; live run completes within budget |
| J5 | Experiments and write-up | Results against the success criteria above, including negatives |

J0-J1 can start as soon as Phase 1 compaction exists. J4 is the first point that
needs network access or an API key.

## Open questions

- Which knobs first? Candidates: compaction trigger (run count / size ratio),
  tiered vs. leveled strategy, flush threshold once automatic flush exists,
  later sparse-index granularity or Bloom filter bits once those exist.
- Epoch length: fixed op count, per flush, or triggered by a detected shift in
  the op mix?
- How much history does Jev see, and does it get feedback on the effect of its
  previous decisions?
- Which model(s) on OpenRouter, and do we compare more than one?
- What weighting defines "total cost" for the success criteria?
- Should Jev ever act mid-epoch (e.g. an urgent compaction), or only at
  boundaries?
- Does the controller run in-process (harness links the engine) or as a separate
  process talking to the engine? In-process is simpler while the engine is
  single-threaded.
