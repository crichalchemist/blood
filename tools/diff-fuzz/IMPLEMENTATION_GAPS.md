# diff-fuzz implementation gaps

Branch-local record of confirmed implementation gaps. Keep entries small and evidence-based, and remove an entry in the same commit that completes its completion condition.

## Open

### GAP-001: Ownership mode accepts but ignores `--trap-pct`

- **Evidence:** `gen_case_single` and `gen_case_batch` in `src/main.blood` pass only `seed` and `fork_pct` to `gen_own_single` and `gen_own_batch`; the ownership generator has no trap-percentage input.
- **Impact:** `--ownership --trap-pct 100` accepts the option without adding intentional traps at the requested rate.
- **Done when:** ownership generation honors the percentage, or the CLI rejects the combination and its help states the restriction.

### GAP-002: Advisory deduplication still collapses non-value failure details

- **Evidence:** `outcome_signature` in `src/runner.blood` emits `failed`, `gap`, and `refused` without their detail or reason. `run_single_seed` in `src/main.blood` uses this signature to suppress later reproducers.
- **Impact:** unrelated failures, engine gaps, or refusals can share one key and lose their reproducer and advisory.
- **Done when:** the key preserves a stable normalized distinction between these outcomes, with regression coverage for two different details of each kind.

### GAP-003: Every generated export-unwind case has an expected skipped-defer leak

- **Evidence:** every fixture from `gen_export_unwind_fixture` creates an `FzHandle`, places its decrement in `defer`, and executes a trapping call. Traps skip defers by language definition. The real seed-1 run reports `ok=0` and `defer_skipped_leaks=1` with no serious hit.
- **Impact:** the expected-leak tally dominates the generated corpus, so the `ok` count cannot distinguish successful post-unwind probes and expected cleanup outcomes.
- **Done when:** the generator covers a trap-recovery family without a live deferred counter and the summary represents that family's successful probes as `ok`.

### GAP-004: Mutex handle retirement is printed but not judged

- **Evidence:** the generated C driver in `src/export_unwind.blood` accepts any nonzero post-trap `fz_mutex_step` result, prints `MUTEX_POST:retired` or `MUTEX_POST:poisoned`, and ignores the return from `fz_mutex_drop`. `classify_unwind_result` has no mutex-state verdict.
- **Impact:** loss of the hot-box handle or failure to destroy it can be reported as a successful recovery.
- **Done when:** the driver and classifier define and test the expected post-trap mutex state, including handle retirement and destruction failure.

### GAP-005: UAF and double-free classifications lack live calibration

- **Evidence:** calibration covers clean, skipped-defer leak, and hang fixtures only. `UAF_AFTER_UNWIND` and `DOUBLE_FREE_ON_UNWIND` have string-level classifier tests but no generated C-host calibration path.
- **Impact:** a harness regression can make those sanitizer/recovery classes unreachable without failing calibration.
- **Done when:** live calibration plants and detects both classes, or the unreachable classifications are removed until supported.

### GAP-006: README does not describe the new ownership and export-unwind modes

- **Evidence:** `README.md` lists neither `--ownership`, `--export-unwind`, `asan-dev`, `asan-rel`, nor `scrub`; its layout section omits `own_gen.blood` and `export_unwind.blood`.
- **Impact:** the documented CLI, examples, exit behavior, and source layout differ from the implementation.
- **Done when:** the README covers both modes, all accepted modes and flags, their exit semantics, and the new source owners.
