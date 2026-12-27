# Argonaut — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures (durable);
> this file is **state** (volatile). Bumped at release time alongside
> `VERSION` and the CHANGELOG header.

## Version

**1.21.1** (`init_reap_services` no longer loses the exit of a service. It asks about each service's
own pid and then sweeps up every other child. A service that ended between the two was taken by the
sweep, which dropped its exit status: it was marked stopped, not returned, not audited and never
restarted. The sweep leaves the status with the process table now, and a stop after a direct call of
the sweep answers with it. `service_exits.tcyr` holds the
moment. The release's hardening pass is `docs/audit/2026-12-26-audit.md`; three MEDIUMs and ten LOWs
of it are open. No public function changes; the pins are 1.21.0's. 51 suites / 2,454 assertions.)

**1.21.0** (cyrius 6.7.24, and what the move uncovered.
- **What argonaut keeps between calls is off the `alloc()` heap:** its cached strings, buffers,
  reactor pools and process table, and patra's state under the persistent audit log. A caller that
  contained argonaut in an `alloc_push` scope and took the scope back left them pointing into
  memory that was no longer theirs. What a call adds to an audit log, a health tracker or a
  health history the caller already had outlives such a scope too. `alloc_scope.tcyr`.
- **A failed disk write no longer costs the persistent audit log.** The record that was not
  stored stayed on the chain, and the log did not open at the next boot. While the store cannot
  be read to settle it, further records are refused (0).
- **argonaut boots without an invariant TSC** (sakshi 2.7.1), so the qemu gates run under TCG too
  and CI never skips them.
- **The x86_64 binary is 327,264 B, from 779,800 B,** nearly all of it the toolchain's doing.
- agnos-init runs in BOOT_MINIMAL, before the console agnoshi.

50 suites / 2,124 assertions on x86_64 and under qemu-aarch64. The consumer floor rises
to cyrius 6.7.22 and libro 2.15.0; see CHANGELOG [1.21.0] Breaking.)

**1.20.0** (service identity. A `ServiceDefinition` carries a uid, a gid, supplementary groups and
cgroup delegation, and the default services use them: daimon 900:900 delegated, llm-gateway
901:901, aethersafha 900:900 with video and input, agnoshi 1000:1000. A registered pre-exec hook
applies them; with no hook the spawn child does, failing closed. `generate_unit` writes them.
See CHANGELOG [1.20.0] Breaking.)

**1.19.0** (the reactor spends nothing. kybernet's PID 1 never resets its arena, and every
event still took from it: 48 bytes per health probe, pass or fail, 384 per exit, and a builder
per state change. Past the first event of each kind, a health tick, an exit, a watchdog kill, a
stop and a restart now allocate nothing, and `reactor_spend.tcyr` requires exactly 0. A service with
a ready check is the exception: 48 bytes per start and 48 per attempt, open as D-10 of the 2026-12-26
audit.
`proc_table_reap`, `init_reap_services`, `init_check_watchdog`, `init_enforce_watchdog` and
`init_poll_health`'s results are valid until the next call; see CHANGELOG [1.19.0] Breaking.)

Earlier releases are in [CHANGELOG.md](../../CHANGELOG.md). The pinned release plan
from 1.17.0 on is in [roadmap.md](roadmap.md).

## Toolchain

- `cyrius = "6.7.24"` in `cyrius.cyml [package]` and `qemu/helpers/cyrius.cyml`.
  The manifest is the only pin source (no `.cyrius-toolchain`); CI and release
  read it, and install it with `scripts/ci-install-cyrius.sh`. That script takes the
  x86_64-linux or aarch64-linux tarball by host, and refuses one whose `SHA256SUMS` is not
  signed by the pinned cyrius release key.
- **What a consumer that compiles argonaut's `src/` needs:** cyrius ≥ 6.7.22
  (`sys_clock_gettime`, `sys_symlinkat`) and libro ≥ 2.15.0 (`patrastore_has`, and
  `chain_rewind` from 2.11.4). Measured at 1.21.0: the tree builds on 6.7.22 and 6.7.23, and
  6.7.21 refuses it with `undefined function 'sys_clock_gettime'`. A root manifest's own libro
  or sigil tag wins over argonaut's, so a consumer that names them moves them itself.
- **6.7.x language rules that bind argonaut's source:** `trait`, `const`, `true`,
  `false`, `do` and `dyn` are reserved; `!` is a real operator (it was silently
  dropped before 6.7.3); every forward call is arity-checked; an unmatched `}` at
  module scope is an error. The 1.16.0 audit found none of the silently changed
  shapes in the tree (CHANGELOG [1.16.0] Audited).
- **A `path` beside `git` / `tag` is a dev override** (6.7.6+), used only with
  `CYRIUS_LOCAL=<dep>` or `--local`; a `path`-only dependency is refused. To build
  a consumer against an argonaut working tree, keep `git` / `tag` and add the
  `path` line, then build with `CYRIUS_LOCAL=argonaut`.
- **`Result` is a `(tag, payload)` register pair** (6.6.0+). Bind both halves
  with `var t, v = f();` — `var r = f();` compiles and silently keeps only the
  tag, and there is no `t, v = f();` reassignment form, so a retry loop binds a
  fresh pair per iteration.
- **A dependency cannot overwrite a declared stdlib leaf** (6.5.39+). cyrius
  keeps the fold's copy and prints `refusing to overwrite stdlib leaf 'NAME'`.
  argonaut gets it for `patra` on every build, because libro resolves patra as a
  package — expected. `cyrius build --check-lib-sync` (CI + release) remains
  the guard against a stale `./lib/`.
- **`cyrius.lock`** is sorted (6.6.3+) and ends with a `cyrius <pin>` record
  (6.6.4+). A stdlib leaf that changes under an unchanged pin is refused until
  `cyrius deps --relock`. ⚠ From 6.6.20 a recorded commit pin survives later
  resolves, so after a dependency's tag moves the old pin stays beside the new
  one. `cyrius deps` also never deletes a stdlib file it no longer needs from
  `lib/`, and the lock hashes whatever is there. At a pin move, delete both `cyrius.lock` and
  `lib/`, then run `cyrius deps`.
- **A stdlib-only project gets a `cyrius.lock` on every resolve** (6.6.9+).
  `qemu/helpers/` writes one when it is re-cut. It is not tracked, because the
  helper's `lib/` is committed.
- **`streq(str_data(..), ..)` warns** (6.6.20+). `streq` reads to a NUL, and a
  Str's bytes are not NUL-terminated at its length. Compare a Str with
  `str_eq_cstr(s, "lit")` or `str_eq(a, b)`.
- **Every call to a redefined fn binds its last definition** (6.6.20+).
  - **Main build:** 15 fns are defined twice. `lib/sigil-argon2.cyr` repeats sigil's
    bank / TLS / once scaffolding (`_sigil_ensure_slot` … `_sigil_wipe64`), which
    `lib/sigil-mldsa.cyr` also defines. At sigil 3.14.10 all 15 bodies are identical, so
    the binding changes nothing. **Re-diff them at every sigil bump**; any build that
    includes both bundles (kybernet's does) prints the same set.
  - **Test and bench builds:** they also redefine eight `sakshi_*` fns as stubs (eight
    more warnings). Since 1.17.0 removed `notify_try_recv` / `notify_drain`, no test build
    prints a `#deprecated` warning.
- **`lib/bench.cyr`** (6.6.5+) takes min/max only from windows the clock
  resolves to 1 %, and otherwise reports the mean. On the dev host that is nearly
  every row, so compare `avg_us` only.
- `cyrius fmt <file>` rewrites in place; the CI gate uses
  `cyrius fmt <file> --check` (see the comment on the fmt step in
  `.github/workflows/ci.yml`).
- `freelist` is thread-safe, at a single-threaded alloc+free cost argonaut pays
  although it spawns no threads.
- **A caller can send `alloc()` to an arena of its own** (`alloc_push` / `alloc_pop`, 6.7.19+)
  and take that arena back. So what a global keeps between calls is static or comes from
  `fl_alloc`, never from `alloc()` (1.21.0; `alloc_scope.tcyr`).
  - A call into a dependency that keeps `alloc()` memory is wrapped in `_kept_begin()` /
    `_kept_end()` (`src/audit.cyr`), which send `alloc()` to `fl_alloc`. Of what argonaut calls,
    that is patra: `patra_init` and the first open. Re-check it at every bump.
  - What a call adds to a log, a health tracker or a health history is made the same way, because
    a caller may have it from before the scope.
  - cyrius nests sixteen scopes. A caller at sixteen leaves argonaut none, and the record's memory
    is then the caller's.
- **`fl_live_count()` counts only blocks taken in poison mode.** A test that measures the
  freelist calls `fl_poison_enable()` first, or it reads 0 whatever leaks.
- **`CYRIUS_DCE=1` drops the globals and literals only dead code reads** (6.7.21+), not only
  functions.
- **`alloc_init` maps its 256 MB first chunk `MAP_NORESERVE`** (6.6.8+), and
  falls back to a 16 MB grain if the kernel still refuses it. Under KVM,
  argonaut boots as PID 1 at `-m 256M`, `160M` and `128M`. At 1.16.3 it boots at
  `-m 96M` too, on the dev host's 7.2.11 kernel; an earlier kernel panicked there
  before argonaut ran.
- **argonaut reads two stdlib layouts directly; re-check both at every pin
  move.** `src/init.cyr` walks a hashmap's entries in place: `map_entries` /
  `map_cap`, 24-byte slots of key, value and state, with state 1 meaning live.
  Both hold at 6.7.24, where the stdlib offers `map_iter_ctx` (6.7.21) for such a walk and
  calls the slot layout its own to change.
  `src/health.cyr` empties a reused `str_builder` by zeroing its length at +8.
  If `lib/hashmap.cyr` or `lib/str.cyr` changes those layouts, these break
  silently. `stats_desktop` and the `p2-*` assertions in `harden_core.tcyr`
  would show the first, and `harden_net.tcyr`'s HTTP tests the second.
- The `cyrius build`/`test`/`bench` driver is the stable surface; the compiler
  is `cycc` (`cycc_aarch64` for the cross-build). Install layout is
  `~/.cyrius/versions/<V>/{bin,lib}`, symlinked from `~/.cyrius/{bin,lib}`.
  Some toolchain tarballs ship `cycc_aarch64` at the top level rather than
  under `bin/`; both workflows handle either.

## Binary

- **x86_64: 327,264 B**, a statically linked ELF, at 1.21.1, as at 1.21.0
  (`CYRIUS_DCE=1 cyrius build --check-lib-sync src/main.cyr build/argonaut`).
  3,222 fns are unreachable and 780,877 B of dead code is eliminated.
  - **−452,536 from 1.20.0's 779,800 B, and the toolchain is the cause.** The 1.20.0 tree with
    its own deps, built by each newer cyrius:

    | cyrius | Binary | `.rodata` | What changed |
    |---|---:|---:|---|
    | 6.7.18 | 779,800 B | 382,799 B | |
    | 6.7.19 | 538,680 B | 93,952 B | the Unicode tables shrink |
    | 6.7.20 | 404,672 B | 93,938 B | the code shrinks |
    | 6.7.21 | 310,784 B | 6,834 B | unused globals and literals are dropped |
    | 6.7.24 | 314,896 B | 6,834 B | |

    The new libro and sigil add 8,120 B to the last row, and this release's own changes 4,248 B.
  - **bayan's Unicode tables are gone.** argonaut never read them, and they were about 307 KB
    of the binary from 1.16.3 to 1.20.0. `.rodata` is 6,975 B.
- **aarch64: 1,384,032 B** at 1.21.1 (`CYRIUS_DCE=1 cyrius build --aarch64 src/main.cyr`), as at
  1.21.0, from 1.20.0's 2,188,552 B. The native compiler (the aarch64-linux tarball's `cycc`) emits the same bytes as
  this cross-build, which CI requires. 3,220 fns are unreachable and 961,716 B is NOPed. aarch64
  DCE fills dead code with NOPs instead of compacting.
- **L3 helper: 8,632 B** (15,080 B before), a static ELF (`qemu/helpers/l3-helper`), re-cut under
  6.7.24 with `CYRIUS_DCE=1`. It is bundled into the qemu harness initramfs as `/bin/l3-helper`.
  Its build is warning-free.
- **`cyrius capacity`** at 1.21.1: `fn_table` 4,177 / 131,072, `string_data`
  71,217 / 2,097,152 (382,751 at 1.19.0).

## Suites

- **x86_64: 51 `.tcyr` suites / 2,454 assertions**, 0 failures (cyrius 6.7.24). 1.21.0 had 50
  and 2,124. CI also runs `identity` as root, where the drop really happens.
- **qemu-user caveats the suites handle:** qemu drops a guest's `RLIMIT_AS`, and reports no
  `MSG_CTRUNC` for SCM_RIGHTS on a SO_PASSCRED socket. `spawn_rlimits` and `deferred_fixes`
  probe the platform for each and assert what it does.
- **aarch64 (qemu-user, `scripts/aarch64-sweep.sh`): 51 / 51, 2,454 assertions**,
  identical to x86_64, at 1.21.1. qemu-user 11.1 passes `pidfd_open` and `pidfd_send_signal`
  through, so the sweep runs the pidfd path, not the fallback.
- **aarch64 on hardware (CI):** `ci.yml`'s `aarch64-native` job runs every suite on a
  GitHub-hosted `ubuntu-26.04-arm` runner, after `cmp`-ing its native build with the
  cross-build. Green since its first run (1.17.2).
- **PID 1 in a pid namespace** (`unshare -Urpf --mount-proc ./build/argonaut`, no
  root needed): the quick check for the supervisor loop. At 1.17.0 it shows 0 idle
  wakeups in 3 s, reaps 300 simultaneous orphans with 0 zombies left, and shuts down
  cleanly on SIGTERM. Two orphans that end within 100 µs of each other can leave one zombie until the
  next signal: 17 of 2,000 rounds at 1.21.1 (open, D-6 of the 2026-12-26 audit).
- **qemu PID-1 harness** (`qemu/pid1-harness-test.sh`, `qemu/boot-test.sh`): at 1.21.1, M3 + L3
  end-to-end and the supervisor-loop smoke pass at the scripts' committed `-m 256M`, under KVM
  and under TCG; at 1.21.0 also under KVM without an invariant TSC. 1.20.0 could not start without one: sakshi
  exited at its first event, and init exiting is a kernel panic. At 1.16.3 the boot test also
  booted at `-m 128M` and `-m 96M`.
  - **In CI:** the `qemu-pid1` job runs both on `ubuntu-26.04`, on the runner's own kernel, with
    KVM when the runner has it and under TCG when it does not. It is never skipped (1.21.0).
- **Benches**: `src/bench_main.cyr` — 29 micros, the release gate
  (`scripts/bench-history.sh`); `tests/bcyr/argonaut.bcyr` carries the same 29,
  `tests/bcyr/api.bcyr` 8 more. History in `bench-history.csv`.

### Bench snapshot (1.21.1-reaping, 2026-12-26)

**Verdict: neutral.** 20 alternating rounds of the 1.21.0 and 1.21.1 bench binaries, pinned to one
core at load 5: every interquartile range of the 29 micros overlaps (`init_new_desktop` 16.96 → 16.92 µs,
`resolve_order_chain_100` 83.8 → 86.0, `generate_unit` 2.06 → 2.18, `audit_log_record` 2.18 → 2.18).
`init_reap_services`, which no micro drives, was timed by itself and costs what it did (CHANGELOG
[1.21.1] Performance). The label row was taken at load 5, pinned, and is the quietest since 1.19.0's (load 15).
**Next baseline:** compare with this row; `1.21.0-toolchain` was taken at load 55.

### Bench snapshot (1.21.0-toolchain, 2026-12-25)

**Verdict: faster, from the toolchain.** The label row was taken at load 55 from unrelated work. A
20-round A/B of the bench binaries, pinned to one core, lowered all 29 medians from 1.20.0 to 1.21.0,
by 9 to 64 % (`init_new_desktop` 52.6 → 27.5 µs, `resolve_order_chain_100` 529 → 190, `generate_unit`
9.5 → 4.7, `audit_log_record` 7.4 → 4.7). 1.20.0's source built by 6.7.24 has the whole gain, and
1.21.0's own changes are neutral, except `init_new_minimal` (5.5 → 7.5 µs): BOOT_MINIMAL has a third
service. **Next baseline:** still a quiet host.

### Bench snapshot (1.20.0-identity, 2026-11-02)

**Verdict: neutral.** The label row was taken at load 20 from unrelated work, so it is contention.
A 30-round A/B of the 1.19.0 and 1.20.0 bench binaries, pinned to one core, overlapped on every
interquartile range (`init_new_desktop` 71.0 → 66.0 µs, `init_new_minimal` 14.3 → 16.4,
`generate_unit` 8.97 → 8.90, `audit_log_record` 7.43 → 7.73). **Next baseline:** still a quiet
host; neither this row nor 1.19.0's is one.

### Bench snapshot (1.19.0-closeout, 2026-11-02)

**Verdict: neutral.** The host carried load 15 from unrelated work throughout, so the label row
is contention. A 30-round A/B of the 1.18.0 and 1.19.0 bench binaries, pinned to one core, gave
identical medians within noise (`on_service_crash` 0.152 → 0.152 µs, `audit_log_record` 6.984 →
7.037, `mark_all_steps_complete` 79.087 → 79.405) and every interquartile range overlaps. 16
rounds were not enough on this host: sub-µs micros read −33 % on one run and +196 % on the next.
No micro drives the reap or watchdog paths; what changed there is bytes, not time, and
`reactor_spend.tcyr` measures that. **Next baseline:** take a fresh one on a quiet host, because
the `1.19.0-closeout` row is not one.

Earlier snapshots are in the CHANGELOG's Performance sections; every row is in
`bench-history.csv`.

## Dependencies

- **stdlib (26 modules)**: `string fmt alloc vec str slice syscalls io fs
  process hashmap tagged args bayan fnptr freelist chrono ct keccak thread
  thread_local random assert bench sakshi patra`, resolved by `cyrius deps` into
  the gitignored `lib/`.
- **libro 2.15.0** (`modules = ["dist/libro.cyr"]`). It pins sigil 3.14.9 and patra
  **1.17.3**. libro, patra and the root's sigil are the three commit pins in `cyrius.lock`.
  - A streaming append is allocation-free: `audit_log_record` costs 16 B / ~4.2 µs.
  - ⚠ On a streaming chain, the head hash `chain_append_nokeep` returns (and
    `audit_log_record` passes through) is valid only until the second subsequent
    append. Every in-tree caller discards it.
  - libro's `dist/libro.deps` sidecar names only `hashmap`, so argonaut's own
    `[deps] stdlib` must list every leaf argonaut calls. It does.
  - **A failed `patrastore_append` does not say the entry is not stored** (2.15.0).
    `src/audit_ext.cyr` asks `patrastore_has` before it takes the entry off the chain, and while
    that answers -1 (the store cannot be read) it links nothing and refuses the record.
  - `patrastore_open` returns 0 if `patra_init()` has not run. argonaut runs
    `patra_init()` in `audit_ext_init` before it opens a store.
  - ⚠ **libro does not check every allocation.** Refused memory while a persistent log is opened or
    written can still end the process with SIGSEGV inside libro 2.15.0.
- **patra 1.17.3, sakshi 2.7.1 and bayan 1.11.7 come from the 6.7.24 fold.** patra
  and sakshi are byte-identical to their upstream `dist/` files. libro also resolves
  patra 1.17.3 as a package, and cyrius keeps the fold's copy (see Toolchain).
  - **patra on `audit_persist`** (default off): it runs WAL recovery before every
    statement, which is correct after a crashed writer; libro measured +5–7 % on appends.
    Failed `fdatasync`s are reported (1.16.2), and `patra_open` refuses before
    `patra_init` (1.16.1).
  - **sakshi ≥ 2.6.0** falls back to its reference clock on an x86_64 host without an
    invariant TSC. Before, it ended the process there.
  - **bayan:** argonaut calls no bayan function. The manifest names it for the test suites'
    JSON, and none of it is left in the binary.
- **sigil 3.14.10 — thin sub-bundles only.**
  - **Declared at the root** (`[deps.sigil]`, 1.16.2), so it resolves as one package. The
    block repeats libro's four modules and adds `dist/sigil-argon2.cyr`, for the
    emergency-shell credential.
  - **One patch above libro's pin.** libro 2.15.0 pins 3.14.9, so every resolve prints `sigil
    3.14.9 (wanted by libro) not used; 3.14.10 (the root) resolved first`. 3.14.10 changes
    Windows builds only: with either tag argonaut's x86_64 and aarch64 binaries are the same
    bytes.
  - **The bundles:** `lib/sigil-mldsa.cyr` (ed25519 + ML-DSA + hybrid + sha512),
    `lib/sigil_sha256.cyr`, `lib/sigil_sha_ni.cyr`, `lib/sigil_hex.cyr` and
    `lib/sigil-argon2.cyr`, 8,759 lines / 372,509 B of source. Argon2 is 1,404 lines /
    63,323 B of that.
  - ⚠ **Never name `"sigil"` in the stdlib array.** That pulls the monolith (x509, RSA,
    authenticode), which roughly doubles the x86_64 binary and prints hundreds of
    duplicate-fn warnings (measured on cyrius 6.6.6: 403,672 → 900,472 B). Test and bench
    files must not `include "lib/sigil.cyr"` either; that rule lives in
    `tests/test_header.cyr`.
- **`cyrius.lock`** — `cyrius deps --verify` → **64 verified, 0 failed**,
  3 commit-pinned (libro, sigil, patra), sorted, ending with `cyrius 6.7.24`.
  It equals the lock a fresh copy of the tree resolves from nothing.

## In-flight

### Open

Each item is pinned to a release in [roadmap.md](roadmap.md).

- **The next cyrius pin** has no release number; its target is open.
- **No release is pinned after 1.21.1.** The work left is the open findings of the 2026-12-26 audit
  (3 MEDIUM, 10 LOW; roadmap) and what is Gated.
- **Gated:**
  - the legacy SHA-256 emergency credential (still accepted beside v1 Argon2id), until
    kybernet migrates operators;
  - cgroup membership; WitnessAnchor; signing-key rotation;
  - kept inert by the 1.17.0 decision, until a design or a caller exists: `LogConfig`,
    socket activation, `capability_setpriv_cmd`, `is_localhost_target`.
- **Standing:** the re-audit trigger (see Audit cadence).

### Closed recently

- **1.21.1:** the exit of a service that ended between its own pid probe and the orphan sweep, found
  by kybernet 1.13.0; and two LOWs of the 2026-12-26 audit with it.
- **1.21.0:**
  - the cyrius pin move to 6.7.24, with libro 2.15.0 and sigil 3.14.10;
  - bayan's Unicode tables, out of the binary (they were Gated on cyrius or sigil);
  - globals that kept `alloc()` memory, logs and trackers used inside a caller's scope, and the
    persistent audit log a failed write broke;
  - the statements that a service always runs with PID 1's privileges when no hook is registered,
    wrong since 1.20.0;
  - the skipped CI harness on a runner without KVM or an invariant TSC;
  - agnos-init in BOOT_MINIMAL, for kybernet's console shell;
  - both closed issue files, moved to `docs/development/issues/archived/`.
- **1.20.0:** service identity (uid, gid, groups, delegation) on the definition and on the four
  AGNOS default services, for kybernet 1.12.0's non-root defaults.
- **1.19.0:** the reactor's per-event allocations, found by kybernet 1.10.0's reload gate;
  `reactor_spend.tcyr` holds them at 0.
- **1.18.0:**
  - pidfd process identity, with probe-then-signal as the fallback (ADR-016);
  - a service's command health and ready checks run under its spawn and hook (ADR-015);
  - a LOW found on the way: the watchdog's unprobed `SIGKILL`.
- **1.17.2:**
  - native aarch64 CI on a GitHub-hosted arm64 runner, and a required aarch64 artifact;
  - the qemu PID-1 harness in CI, green from its release commit on;
  - Ubuntu 26.04 and the latest stable actions, pinned by SHA, with a signature-verified
    toolchain install;
  - the CI bench fix, `scripts/version.sh` removed, and the doc-tree conformance.
  - Automating this file was dropped: it stays hand-written (roadmap Non-goals).
- **1.17.1:** the 101 `0 - N` literal sites in `src/` are `-N`, proven equivalent at the
  instruction level.
- **1.17.0:**
  - the deprecated notify receivers and `spawn_service` are removed;
  - resource limits, env files and service-name checks are wired (ADR-014);
  - a MEDIUM found on the way (a FIFO env file could hang PID 1) is fixed;
  - the consumer floor is corrected to 6.7.9.
- **1.16.3:** the cyrius pin move the roadmap had planned for 1.17.0 (6.7.18), and every
  dependency at its latest tag. Also a MEDIUM found by its review: `fork_exec_service`
  could start a service with stdin or stdout closed.
- **1.16.2:** every item the 2026-10-14 audit deferred, plus two LOWs found while
  fixing them: SCM_RIGHTS fds left open in PID 1, and an unaudited restart-limit
  refusal (`docs/audit/2026-10-14-audit.md`, "Fixed at 1.16.2").
- **1.16.1:** the 2026-10-14 audit's 13 MEDIUM and 18 LOW.
- **1.16.0:** `fcntl` and `sendto` on the stdlib; the `ag_` wrappers removed.

## Pending release

1.21.1 is the next to tag. No release is pinned after it; the work left is the open audit findings and what is Gated
([roadmap.md](roadmap.md)).

## Recent shipped

| Releases | Date | Headline |
|---|---|---|
| 1.21.1 | 2026-12-27 | `init_reap_services` no longer loses the exit of a service that ended between its own pid probe and the orphan sweep: it was never reported, and never restarted |
| 1.21.0 | 2026-12-24 | cyrius 6.7.24, libro 2.15.0, sigil 3.14.10; what argonaut keeps is off the `alloc()` heap; the persistent audit log survives a failed write; boots without an invariant TSC; x86_64 binary 779,800 → 327,264 B |
| 1.20.0 | 2026-11-02 | Service identity: uid, gid, groups and cgroup delegation on the definition; daimon, llm-gateway, aethersafha and agnoshi drop root |
| 1.19.0 | 2026-11-02 | The reactor spends nothing: health ticks, exits, watchdog kills, stops and restarts allocate 0 past their first event, except for a service with a ready check (D-10 of the 2026-12-26 audit) |
| 1.18.0 | 2026-10-30 | pidfd process identity (ADR-016); command health and ready checks under the service's spawn and hook (ADR-015); the watchdog's unprobed SIGKILL fixed (LOW) |
| 1.17.2 | 2026-10-30 | Native aarch64 CI and a required aarch64 artifact; qemu PID-1 harness in CI; Ubuntu 26.04, SHA-pinned actions, a verified toolchain install; doc-tree conformance |
| 1.17.1 | 2026-10-30 | `0 - N` → `-N` at 101 sites in `src/`; no functional change, proven instruction by instruction |
| 1.17.0 | 2026-10-29 | Deprecated APIs removed; resource limits, env files and name checks wired (ADR-014); FIFO env-file hang fixed (MEDIUM); consumer floor corrected to 6.7.9 |
| 1.16.3 | 2026-10-29 | cyrius 6.7.18, libro 2.11.3, sigil 3.13.15; services always get std fds (MEDIUM); the documentation sweep; binary +313 KB of bayan Unicode tables |
| 1.16.0 – 1.16.2 | 2026-10-14 | cyrius 6.7.9 and libro 2.11.0; the 2026-10-14 audit (13 MEDIUM, 26 LOW, 7 PERF fixed); ordered shutdown; Argon2id emergency credential |
| 1.15.2 – 1.15.6 | 2026-09-22 – 2026-10-14 | cyrius 6.6.6 → 6.6.20; agnostik enum lockstep; PID 1 bootable at 256 MB; deterministic startup order |
| 1.9.0 – 1.15.1 | 2026-08-24 – 2026-09-11 | A pre-exec hook; config-driven service definitions; kernel capability numbers; service environment injection; a cgroup-limit field; aarch64 syscall portability; a working edge-boot path; cyrius 6.6.2 |
| 1.8.6 | 2026-08-24 | The fourth P(-1) audit (9 MEDIUM, 6 LOW, 1 DOC). It corrected the docs: argonaut does not enforce seccomp / Landlock / capabilities. 1.9.0 then added the pre-exec hook that kybernet enforces through |

Everything else is in [CHANGELOG.md](../../CHANGELOG.md).

## Consumers

- **AGNOS boot** — PID 1 / systemd-delegate role
- **kybernet** (AGNOS's PID 1) uses argonaut's `src/` as a library for service
  orchestration. Its 1.13.0 pins argonaut **1.21.0** on cyrius 6.7.24.
  - **Taking 1.21.1 needs nothing else.** It can then hand the reaping of its services back
    (kybernet's roadmap): 1.13.0 does it itself, because `init_reap_services` lost exits.
  - **Against 1.21.1** (scratch copy of its 1.13.0 tree, `CYRIUS_LOCAL=argonaut`): it builds,
    565,816 B, and its unit suite passes, 1,179 / 1,179.
  - **It stays on sigil 3.14.8:** from 3.14.9 sigil's `sigil-mldsa` and `sigil-tpm` bundles both
    declare the constant `_SIGIL_LOG_MAX`, and a build that takes both, as kybernet's does, is
    refused.
  - **It enforces service policy.** Its pre-exec hook (`kyb_pre_exec`,
    `src/lib/service_sandbox.cyr`) applies cgroup placement, `no_new_privs`, Landlock,
    capabilities, the uid / gid drop and seccomp per service, through argonaut's
    `argonaut_set_pre_exec_hook` (1.9.0), for its services and, from 1.18.0, their command
    checks (ADR-015). argonaut applies resource limits and env files itself since 1.17.0
    (ADR-014). Of that policy it applies only the uid, gid and groups, and only when no hook is
    registered (1.20.0).

(Track downstream build status against this version when bumping minors.)

## Verification

- Linux x86_64 (Arch, kernel 7.3, AMD Ryzen 7 5800H, TSC clocksource) — primary dev host; CI on GitHub-hosted `ubuntu-26.04`
- aarch64 — cross-build + full `.tcyr` sweep under `qemu-aarch64` on the dev host: **51 / 51, 2,454 assertions at 1.21.1** (cyrius 6.7.24), identical to x86_64. CI builds natively and runs every suite on a GitHub-hosted `ubuntu-26.04-arm` runner, green since 1.17.2. Other hardware (RPi4, Apple Silicon, Graviton / Ampere) is checked by hand with `scripts/aarch64-pi-smoke.sh`. See `docs/architecture/001-cross-arch-aarch64.md` for the surface.
- qemu PID-1 harness under KVM and under TCG — passes at 1.21.1 at the scripts' committed `-m 256M`. In CI (`qemu-pid1`), green from 1.17.2's release commit on, and never skipped from 1.21.0.
- PID 1 of an unprivileged pid namespace (`unshare -Urpf`) — idle wakeups, orphan reaping and SIGTERM shutdown, at 1.17.0.

## Audit cadence

- `docs/audit/` — security audit reports, dated `YYYY-MM-DD-audit.md`
- Most recent: **`2026-12-26-audit.md` (hardening pass for 1.21.1)** — 0 CRITICAL / 0 HIGH / 3 MEDIUM / 12 LOW. Two LOWs are fixed at 1.21.1. Open: the 3 MEDIUMs, all library-only (D-1 to D-3), and 10 LOWs (D-6 to D-15), one in the shipped binary and five through kybernet's config. Each has a roadmap item. It covers every change since 1.16.2: releases 1.16.3 to 1.21.0 have no audit file.
- Before it: `2026-10-14-audit.md` (hardening and optimization pass for 1.16.1) — 0 CRITICAL / 0 HIGH / 13 MEDIUM / 18 LOW fixed at 1.16.1. Its 6 deferred LOWs and 1 PERF were fixed at 1.16.2, with 2 more LOWs found on the way. The TPM item is documented in architecture note 005. Nothing from the pass is open. Prior: `2026-08-24` (P(-1) for 1.8.6; 9 MEDIUM / 6 LOW / 1 DOC, all closed), `2026-05-11` (1.6.3 closeout), `2026-05-10` (1.5.5 closeout), `2026-04-26` (1.4.0).
- Both passes rate reachability three ways (shipped binary, kybernet config, library-only), since kybernet drives most of the lifecycle machinery from PID 1.
- **Re-audit trigger:** several severities (1.8.6, 2026-10-14 and 2026-12-26) are bounded by the fact that the shipped PID-1 loop does not call the service-lifecycle machinery (it is library surface for kybernet). **Re-rate them the day the supervisor loop is wired to `init_start_service` / `init_poll_health` / `init_notify_bind`.**
- A release's Security section in `CHANGELOG.md` cites its audit. The findings of 1.16.3 to 1.21.0
  are in their CHANGELOG entries.
