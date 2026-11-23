# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Requires Rust 1.89+ (edition 2024). Only runtime dependency is `crc32fast`; `tempfile` for tests.

```sh
cargo test --all-targets                      # full suite
cargo clippy --all-targets -- -D warnings     # lint; warnings are errors
cargo run --example basic [DIR]               # demo; defaults to ./demo-data

cargo test --test recovery                    # one integration test file (api, corruption, model, recovery)
cargo test --test recovery every_truncation   # one test by name substring
cargo test --lib engine::tests                # unit tests inside src/engine.rs (fault injection, crash tests)
```

`engine::tests::crash_worker` is `#[ignore]`d on purpose: it is a subprocess fixture that parent tests re-launch via `current_exe()` with `JEV_TEST_DB` / `JEV_TEST_POINT` env vars. Don't "fix" it by un-ignoring it.

## Architecture

Plasticitree (crate `jev-storage`): a single-threaded, synchronous LSM-style key-value engine (Phase 0). `Engine` (`src/engine.rs`) owns everything and every operation takes `&mut self`; there is no concurrency, background work, compaction, or WAL truncation by design.

**Write path:** `put`/`delete` → assign next sequence number → append + `sync` WAL → insert into memtable (`BTreeMap`). A tombstone (`value: None`) is distinct from an empty value.

**Read path:** memtable → SSTables newest-to-oldest. SSTables keep only a full key→offset index in memory; values are read from disk and re-checksummed on every read. `scan` materializes a merged `BTreeMap` over `[start, end)`.

**Flush (explicit only):** write `sst-{id:016}.tmp` → sync → rename to `.sst` → sync dir (Unix only) → open/validate reader → append `AddTable` to MANIFEST → install reader, clear memtable. The ordering is the crash-safety protocol; `faults::hit("...")` markers sit at each boundary and tests depend on those names.

**Recovery (`Engine::open`):** take OS file lock on `LOCK` → replay MANIFEST (list of tables + "persisted sequence" watermark) → open and fully validate each published SSTable → replay entire WAL, validating every record and requiring contiguous sequences, but only inserting sequences above the watermark into the memtable. Unpublished `.tmp`/orphan `.sst` files are ignored, but their IDs are skipped so they're never overwritten.

**Shared framing:** `src/journal.rs` implements the checksummed append-only frame format used by both WAL (`wal.rs`) and MANIFEST (`manifest.rs`); SSTables reuse the same frame layout. Frames have a separate CRC over the length field so a damaged-but-complete header (corruption → error) can be distinguished from an incomplete final frame (interrupted write → truncate and sync). Recovery never skips past damage. `src/record.rs` encodes the mutation payload shared by WAL and SSTables.

**Poisoning:** any uncertain IO failure (append, sync, publication, corrupt disk read) sets `poisoned`; all later operations return `RecoveryRequired` until the engine is dropped and reopened. Size-limit errors do not poison.

**Fault injection:** `src/faults.rs` is a thread-local hook compiled only under `#[cfg(test)]`, so fault-injection tests must live as unit tests inside the crate (see `engine::tests`). Integration tests in `tests/` instead corrupt or truncate files directly between opens. `tests/model.rs` compares seeded random workloads against a `BTreeMap` reference across flushes and restarts.

## Specs to keep in sync

- `docs/file-format.md` is the authoritative version-1 byte layout (WAL, MANIFEST, SSTable, mutation payload) and publication order. Changing any encoding, magic, or protocol step requires updating it; unsupported versions intentionally fail to open.
- `README.md` states the exact tested durability scope (process crash, not power loss; Windows has no directory sync). Don't broaden those claims without tests backing them.
- `docs/phase-0-plan.md` holds design rationale and the explicit non-goals for Phase 0 (no compaction, levels, Bloom filters, caches, concurrency). Phase 1 plans compaction/reclamation before any concurrency.
- `docs/jev-adaptive-policy.md` is the plan for Jev, the adaptive policy layer (an LLM called via OpenRouter). Nothing in it is implemented. Jev must never be on the correctness path, `cargo test` must never hit the network, and the OpenRouter client must live outside the `jev-storage` crate.
