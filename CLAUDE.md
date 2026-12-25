# Argonaut — Claude Code Instructions

> **Core rule**: this file is **preferences, process, and procedures** — durable rules that change rarely. Volatile state (current version, binary sizes, test counts, in-flight work, consumers, verification hosts) lives in [`docs/development/state.md`](docs/development/state.md), bumped every release. Do not inline state here — inlined state rots within a minor.

---

## Project Identity

**Argonaut** (Greek: sailors of the Argo — one letter off from AGNOS) — Init system and service manager for AGNOS: boot sequencing, service lifecycle (simple/forking/oneshot), dependency resolution (Kahn's algorithm), health checks (HTTP/TCP/command/process-alive), watchdog enforcement, shutdown orchestration, runlevel switching, edge boot (dm-verity/LUKS/read-only rootfs), security *policy modelling* (seccomp/Landlock/capabilities — see below), sd_notify protocol, systemd unit generation, tmpfiles setup, cryptographic audit chain.

- **Type**: Cyrius application (ported from a Rust crate; rust-old removed at v0.96.1)
- **License**: GPL-3.0-only
- **Language**: Cyrius (toolchain pinned in `cyrius.cyml [package].cyrius`)
- **Version**: `VERSION` at the project root is the source of truth — do not inline the number here
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Not enforced by argonaut**: seccomp / Landlock / capability configs are **modelled and rendered, not applied**. `src/security.cyr` makes no enforcement syscalls, and argonaut's spawn path does not read those fields. By design, enforcement belongs to the consumer (ADR-013). `fork_exec_service`, and a service's command health and ready checks (1.18.0, ADR-015), pass each definition to a fail-closed pre-exec hook (`argonaut_set_pre_exec_hook`, 1.9.0), and kybernet's hook applies the policy. With no hook registered none of that policy applies: the spawn child sets the uid, gid and groups the definition names (1.20.0, `_apply_identity`, which fails closed with 126), and a service that names none runs with PID 1's full root privileges. Do not describe argonaut itself as sandboxing services.
- **Philosophy**: [AGNOS Philosophy & Intention](https://github.com/MacCracken/agnosticos/blob/main/docs/philosophy.md)
- **Standards**: [First-Party Standards](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-standards.md) · [First-Party Documentation](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-documentation.md)
- **Shared crates**: [shared-crates.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/shared-crates.md)
- **Recipes**: [zugot](https://github.com/MacCracken/zugot) — takumi build recipes

## Goal

Own PID 1 for AGNOS. Boot sequencing, service lifecycle, and shutdown orchestration in pure Cyrius — no systemd dependency, no shell, no scripting language at runtime. Every operation measurable, auditable (libro chain), and traceable. The binary is the spec.

## Current State

> Volatile state lives in [`docs/development/state.md`](docs/development/state.md) —
> current version, binary size (DCE), test/assertion counts, benchmark snapshot,
> dep pins (libro / patra / sigil), consumers, verification hosts. Refreshed
> every release.
> Historical release narrative lives in [`CHANGELOG.md`](CHANGELOG.md).

This file (`CLAUDE.md`) is durable rules.

## Quick Start

```bash
cyrius build src/main.cyr build/argonaut         # build (auto-resolves deps from cyrius.cyml)
cyrius test tests/tcyr/<suite>.tcyr              # one suite
for t in tests/tcyr/*.tcyr; do cyrius test "$t"; done   # full sweep
cyrius bench tests/bcyr/argonaut.bcyr            # benchmarks
./scripts/bench-history.sh "<label>"             # bench → bench-history.csv (DCE build)
cyrius lint src/*.cyr                            # static checks
cyrius fmt <file> --check                        # format check
cyrius vet src/main.cyr                          # vet
cyrius deps --verify                             # verify cyrius.lock hashes
CYRIUS_DCE=1 cyrius build --check-lib-sync src/main.cyr build/argonaut    # release build
cyrius capacity src/main.cyr                     # compiler-table headroom
```

## Key Principles

- **Correctness is the optimum sovereignty** — if it's wrong, you don't own it; the bugs own you
- **Own the stack** — if an AGNOS crate wraps a primitive, depend on the AGNOS crate (libro for audit, sigil for SHA-256, patra for storage)
- **No magic** — every operation measurable, auditable, traceable. The audit chain is the truth
- **Tests + benchmarks are the way** — every behavior change earns a `.tcyr` regression test; every perf claim earns a `.bcyr` bench number
- **Vec arena over HashMap** — when indices are known, direct access beats hashing
- **str_builder over string concat** — avoid temporary allocations on the hot path
- **Packed Result** — zero-alloc on success, heap on the cold-path error
- **SafeCommand for all process execution** — never shell strings; explicit argv only
- **Build with `cyrius build`** — never pipe a file into raw `cycc`; the manifest auto-resolves deps and prepends includes
- **Source files only need project includes** — stdlib + external deps auto-resolve from `cyrius.cyml [deps]`
- **Cyrius language reference**: `vidya/content/cyrius/` is canonical for syntax, idioms, gotchas

## Rules (Hard Constraints)

- **Read the genesis repo's CLAUDE.md first** — [agnosticos/CLAUDE.md](https://github.com/MacCracken/agnosticos/blob/main/CLAUDE.md)
- **Do not commit or push** — the user handles all git operations (commit, tag, push)
- **NEVER use `gh` CLI** — use `curl` to the GitHub API if needed
- Do not add unnecessary dependencies — keep it lean
- Do not skip tests / benchmarks before claiming a change works
- **Do not bump `VERSION` without a benchmark delta check** — every release (patch, minor, *and* major) runs `./scripts/bench-history.sh "<version>-<label>"` against the prior label in `bench-history.csv`. Inspect the deltas, flag any regression, and record the result (win, neutral, or regression-with-justification) in the CHANGELOG entry and `state.md` bench snapshot. A regression ships only with an explicit written reason. See [Mandatory Benchmark Gate](#mandatory-benchmark-gate-every-release)
- Do not commit `build/` (compiled binaries)
- Do not add Cyrius stdlib includes in individual src files — the manifest resolves them
- Do not hardcode toolchain versions in CI YAML — `cyrius = "X.Y.Z"` in `cyrius.cyml` is the only source of truth (no separate `.cyrius-toolchain` file)
- Prefer `str_builder` over stdlib `json_build/1` for flat JSON on the hot path
- Do not use `break` in `while` loops with `var` declarations — flag + `continue`
- Do not write negative literals as `(0 - N)` — `-N` works since cyrius 3.10.3, and unary minus works on a variable or enum name too (`-pid`, `-AG_ESRCH`)
- Do not mix `&&` / `||` in one expression — nest `if` blocks instead
- Do not use a reserved word (`match`, `trait`, `const`, `true`, `false`, `do`, `dyn`) as a name
- Do not use `return;` without a value — always `return 0;`
- Do not use `sys_system()` with unsanitized input — command injection
- Do not trust external data (file content, network, args) without validation

## Process

### P(-1): Scaffold / Project Hardening (before any new features)

1. **Read** roadmap, CHANGELOG, open issues — know what was intended before auditing what was built
2. **Cleanliness** — `cyrius build`, `cyrius lint`, full test sweep; all green
3. **Benchmark baseline** — `./scripts/bench-history.sh "<label>-baseline"`
4. **Internal deep review** — gaps, optimizations, correctness, edge cases, stale comments
5. **External research** — domain CVEs / 0days, best practices, prior incidents (websearch + vendor advisories)
6. **Security audit** — input handling, syscall usage, buffer sizes, pointer validation. File findings in `docs/audit/YYYY-MM-DD-audit.md` with severity tags
7. **Regression tests for findings** — every MEDIUM+ gets a failing test BEFORE the fix (per the regression-tests-over-docs rule)
8. **Additional benchmarks** from findings if perf-relevant
9. **Post-audit benchmarks** — prove the wins (or document neutrality) against step 3
10. **Documentation audit** — ADRs for non-obvious decisions, source citations for any new algorithms, update `docs/development/state.md`
11. **Repeat if heavy** — keep drilling until clean

### Work Loop (continuous)

1. **Work phase** — features, roadmap items, bug fixes
2. **Build check** — `cyrius build src/main.cyr build/argonaut`
3. **Test + benchmark additions** for new code
4. **Internal review** — performance, memory, correctness, edge cases
5. **Security check** — any new syscall usage, user input handling, buffer allocation
6. **Documentation** — update CHANGELOG, roadmap, `docs/development/state.md`, any ADR the change earned
7. **Version check** — `VERSION`, `cyrius.cyml` (via `${file:VERSION}`), CHANGELOG header in sync
8. **Benchmark gate** — on any `VERSION` bump, run the [Mandatory Benchmark Gate](#mandatory-benchmark-gate-every-release): bench delta vs the prior label, classify, record. Release-blocking on an unexplained regression
9. **Return to step 1**

### Security Hardening (before every release)

Per [first-party-standards § Security Hardening](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-standards.md#security-hardening-new--required-before-every-release):

1. **Input validation** — every fn accepting external data validates bounds, types, ranges
2. **Buffer safety** — every `var buf[N]` verified; N is **bytes**, max access < N, no adjacent-variable overflow
3. **Syscall review** — every syscall validated: args checked, returns handled, error paths complete
4. **Pointer validation** — no raw deref of untrusted input without bounds check
5. **No command injection** — `safe_cmd_*` API only; never `sys_system()` with user input
6. **No path traversal** — file paths from external input validated; no `../` escape
7. **Constant-time comparisons** for secrets — `constant_time_eq_str` (libro, over the stdlib's `ct_eq_bytes_lens`), never `str_eq` for auth tokens
8. **Known-CVE sweep** — websearch for current init/service-manager/systemd CVEs and 2025-2026 0days; map to argonaut's surface
9. **Document findings** — `docs/audit/YYYY-MM-DD-audit.md`

Severity: **CRITICAL** (remote / privilege escalation), **HIGH** (moderate effort), **MEDIUM** (specific conditions), **LOW** (defense-in-depth).

### Closeout Pass (before every minor/major bump)

Run before tagging `X.Y.0` or `X.0.0`. Ship as the last patch of the prior minor where applicable.

1. **Full test suite** — all `.tcyr` pass, zero failures
2. **Benchmark snapshot** — compare against prior closeout label in `bench-history.csv`
3. **Dead code audit** — the DCE build's `note: N unreachable fns (B bytes …)` floor recorded in CHANGELOG
4. **Refactor pass** — consolidate parallel codepaths added during the minor
5. **Code review pass** — diffs end-to-end for missed guards, ABI leaks, off-by-ones, silently-ignored errors
6. **Cleanup sweep** — stale comments, dead `#ifdef` branches, unused includes, orphaned files
7. **Security re-scan** — quick grep for new `sys_system`, unchecked writes, unsanitized input, buffer size mismatches
8. **Downstream check** — kybernet (and any consumer in `state.md`) builds and tests against the new version
9. **Doc sync** — CHANGELOG, roadmap, `docs/development/state.md`, CLAUDE.md (if durable content changed)
10. **Version verify** — `VERSION`, `cyrius.cyml`, CHANGELOG header, intended git tag all match
11. **Full clean build** — `rm -rf build lib && cyrius deps && CYRIUS_DCE=1 cyrius build --check-lib-sync` passes clean (`cyrius deps` never deletes a stale `lib/` file, so `lib/` goes too)

### Mandatory Benchmark Gate (every release)

**Non-negotiable, runs for every `VERSION` bump — patch, minor, and major.** A release is not done until the bench delta is checked and recorded.

1. **Run** — `./scripts/bench-history.sh "<version>-<label>"` (DCE build) appends a fresh row to `bench-history.csv`. Use a descriptive label (e.g. `1.8.0-toolchain-6.0.26`).
2. **Compare** — diff every micro against the prior release's label. The closeout-label series is the canonical baseline; for a patch, compare against the most recent label.
3. **Classify** the result:
   - **Win / neutral** (within ±2 µs noise, or faster) — record the snapshot table in `state.md` and note it in the CHANGELOG entry.
   - **Regression** (a micro slower beyond noise) — do **not** ship silently. Either fix it, or ship with an explicit written justification in the CHANGELOG (`### Performance`) naming the bench, the delta, and why it's acceptable.
4. **Record** — update the `state.md` "Bench snapshot" table to the new label and reference `bench-history.csv` for the full series.

Rationale: argonaut is PID 1 — boot sequencing, dependency resolution, and health-check latency are user-visible. Every release proves its perf posture against the prior one; an unexplained regression is a release blocker. See the `VERSION`-bump hard constraint in [Rules](#rules-hard-constraints).

### Task Sizing

- **Low/Medium effort**: batch freely — multiple items per work loop cycle
- **Large effort**: small bites only — break into sub-tasks, verify each before moving on
- **If unsure**: treat it as large

### Refactoring Policy

- Refactor when the code tells you to — duplication, unclear boundaries, measured bottlenecks
- Never refactor speculatively. Wait for the third instance
- Every refactor passes the same test + bench gates as new code
- 3 failed attempts = defer and document — don't burn time in a rabbit hole

## Cyrius Conventions

- All struct fields are 8 bytes (`i64`), accessed via `load64` / `store64` with offset (or `#derive(accessors)` getters/setters where adopted)
- Heap allocation via `fl_alloc()` / `fl_free()` (freelist) for data with individual lifetimes
- Bump allocation via `alloc()` for long-lived data (vec, str internals)
- What a global keeps between calls is static or from `fl_alloc()`, never from `alloc()`: a caller may scope or reset that heap (1.21.0, `_proc_table_clear` in `src/process_mgmt.cyr`; `tests/tcyr/alloc_scope.tcyr`). What a call adds to a log or a health tracker is allocated between `_kept_begin()` and `_kept_end()` (`src/audit.cyr`) for the same reason
- Enum values for constants: they are const-folded and take no initialized-global slot
- Heap-allocate large buffers — `var buf[N]` inside a function is **static data** (not stack), bloats the binary, and consecutive calls clobber any returned Str/buf-borrowing values. The build's "large static data (N bytes)" warning is the upstream tell
- 5.x stdlib lookup helpers (`toml_get`, `toml_get_sections`, …) take **cstr keys**; passing `str_from("…")` silently returns 0. JSON helpers (`json_get`) still take `Str`
- `break` in while loops with `var` declarations is unreliable — flag + `continue`
- `match`, `trait`, `const`, `true`, `false`, `do` and `dyn` are reserved words; `return;` without value is invalid (use `return 0;`); all `var` declarations are function-scoped
- `!` is a real operator (cyrius 6.7.3+; earlier toolchains silently dropped a lone `!`). argonaut spells negation `== 0`, so a lone `!` in this tree is new code, not a carry-over
- Compiler tables are large on 6.6.9+ (the old 4,096-initializer and 1,024-function caps are gone); check headroom with `cyrius capacity src/main.cyr`. See the cyrius guide's **Global Initializers** section (`docs/guides/cyrius-guide.md` in the cyrius repo)
- **Module-level `var X[N]` is N *slots*, not N bytes** — a top-level `var buf[N]` reserves N eight-byte slots (8N bytes of static data); only a *function-local* `var buf[N]` is N bytes. Measured upstream in sigil 3.12.9, whose de-banking freed 9,994,240 bytes = 1,249,280 declared units x 8, exactly. Size every module-level buffer as 8N when auditing static footprint

## CI / Release

- **Toolchain pin**: `cyrius = "X.Y.Z"` field in `cyrius.cyml [package]`. **No separate `.cyrius-toolchain`.** CI and release both read this; no hardcoded version strings in YAML
- **Toolchain install**: `scripts/ci-install-cyrius.sh`, the one install path for every job. It verifies the release's `SHA256SUMS.sig` against a pinned cyrius key before trusting the tarball's checksum, and picks the x86_64 or aarch64 tarball by host
- **Runners and actions**: GitHub-hosted only, never self-hosted: `ubuntu-26.04`, plus `ubuntu-26.04-arm` for the native aarch64 job. Every action is pinned to a full commit SHA with its release tag in a comment; bump both together, to the latest stable release
- **Lockfile gate**: `cyrius.lock` checked in; CI runs `cyrius deps --verify`
- **Dead code elimination**: every `cyrius build` in CI/release runs with `CYRIUS_DCE=1`. Binary size is a release metric — track in `state.md`
- **Tag filter**: release workflow accepts both `v[0-9]+.[0-9]+.[0-9]+` and `[0-9]+.[0-9]+.[0-9]+` shapes; semver shape verified before build
- **Version-verify gate**: release asserts `VERSION == git tag` (semver shape checked) before building; the manifest reads `${file:VERSION}`, and CI's docs job checks that VERSION appears in the CHANGELOG. Mismatch fails the run
- **Lint / fmt sweep**: CI auto-discovers `src/*.cyr` + `tests/tcyr/*.tcyr` + `tests/bcyr/*.bcyr` + `docs/examples/*.cyr`; `cyrius lint` warnings are blocking; `cyrius fmt <file> --check` drift is blocking
- **ELF magic check**: every CI build verifies the produced binary starts with `7f 45 4c 46` (with `od`; the 26.04 images have no `xxd`)
- **aarch64 is required**: the release ships the x86_64-hosted cross-build, and CI's `aarch64-native` job requires the native arm64 build to be byte-identical to it before running every suite on hardware. The release rebuilds both binaries from the tag and `cmp`s them against the bytes CI tested
- **Workflow layout**:
  - `.github/workflows/ci.yml` — `build` job: toolchain install → deps resolve + verify → lint → fmt → vet → DCE build (`--check-lib-sync`) → ELF check → smoke → aarch64 cross-build → upload both binaries → every tcyr suite → the identity suite again as root → docs examples → bench (`bash`; numbers recorded, not gated). `aarch64-native` (arm64 runner): native build → `cmp` with the cross-build → smoke → every tcyr suite → the identity suite again as root. `qemu-pid1`: boot test + PID-1 harness, under KVM where the runner has it and under TCG where it does not; never skipped. Plus a `security` pattern scan and a `docs` job (required files, VERSION in CHANGELOG). Read-only token; reusable via `workflow_call`
  - `.github/workflows/release.yml` — CI gate → version verify → deps resolve + verify → DCE build → aarch64 cross-build → `cmp` both against the CI gate's binaries → tests → smoke → archives (source tarball, x86_64 and aarch64 binaries, SHA256SUMS, cyrius.lock) → GitHub release (the only job with `contents: write`)
- **Concurrency**: CI uses `cancel-in-progress: true` keyed on workflow + ref — only the latest push is tested
- **State sync**: every release bumps `docs/development/state.md` by hand, as part of the release work. It is not automated, and must not be: no generator, CI gate or workflow commit. Outside a release, state.md should not need editing

## Docs

- [`docs/adrs/`](docs/adrs/) — architecture decision records. *Why X over Y?* Indexed in its `README.md`
- [`docs/architecture/`](docs/architecture/) — non-obvious constraints and quirks. Indexed in its `README.md`
- [`docs/guides/`](docs/guides/) — task-oriented how-tos
- [`docs/examples/`](docs/examples/) — runnable examples (`cyrius run docs/examples/<x>.cyr`); CI runs each one
- [`docs/development/roadmap.md`](docs/development/roadmap.md) — the pinned release plan, gated work, non-goals
- [`docs/development/state.md`](docs/development/state.md) — **live state snapshot, refreshed every release**
- [`docs/audit/`](docs/audit/) — security audit reports (`YYYY-MM-DD-audit.md`)
- [`CHANGELOG.md`](CHANGELOG.md) — source of truth for all changes

New quirks land in `docs/architecture/` as numbered items (`NNN-kebab-case.md`); new decisions in `docs/adrs/` using `000-template.md`. **Never renumber either series.**

**A toolchain pin bump or a dependency refresh does not earn a numbered doc.** It is routine maintenance: the CHANGELOG entry is the record, and a comment next to the code the constraint actually binds (`cyrius.cyml` for manifest shape, the CI workflow for a gate, `tests/test_header.cyr` for an include rule) states only the rule in force, in the present tense. Version narratives, dates and measurements never go in those comments — history belongs in the CHANGELOG, current figures in `state.md`. **`cyrius.cyml` is a manifest, not a ledger.** A third copy in `docs/architecture/` is a place to forget to update, not a place to look. Reserve the numbered series for argonaut's *own* surface — the aarch64 artifact matrix (001), the qemu PID-1 harness (002), the edge-boot TPM key-release policy argonaut depends on but does not enforce (005). Both `003` and `004` were toolchain quirk refs and were deleted at 1.8.5; their numbers are not reused.

Full doc-tree convention: [first-party-documentation.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-documentation.md).

## Documentation Structure

```
Root files (required):
  README.md, CHANGELOG.md, CLAUDE.md, CONTRIBUTING.md,
  SECURITY.md, CODE_OF_CONDUCT.md, LICENSE,
  VERSION, cyrius.cyml, cyrius.lock

docs/ (minimum):
  adr/ — architectural decision records (README + template.md + NNNN-*.md)
  architecture/ — non-obvious invariants (README + NNN-*.md)
  guides/ — task-oriented how-tos
  examples/ — runnable examples
  development/
    roadmap.md — completed, backlog, future
    state.md — live state snapshot (volatile; bumped every release)

docs/ (when earned):
  audit/ — security audit reports (YYYY-MM-DD-audit.md)
  sources.md — algorithm/citation references
  proposals/ — pre-ADR design drafts
  api/ — curated public-surface reference
  benchmarks.md — perf history narrative
```

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/). Performance claims **must** include benchmark numbers. Breaking changes get a **Breaking** section with migration guide. Security fixes get a **Security** section with severity (CRITICAL/HIGH/MEDIUM/LOW) and reference the audit report. See [first-party-documentation § CHANGELOG](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-documentation.md#changelog) for the full conventions.
