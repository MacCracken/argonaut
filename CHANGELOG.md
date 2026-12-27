# Changelog

All notable changes to this project will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.21.1] — 2026-12-27

**A service that ended at the wrong moment stayed down for good, whatever its restart policy, and
was never reported. It is restarted now like any other.**

`init_reap_services` asks about each service's own pid first, and then takes every other child that
has ended with `waitpid(-1)`. A service that ended between the two was taken by the second step, which
threw its exit status away. The service was marked stopped. The call did not return its exit, so
nobody asked its restart policy, and neither the audit chain nor the trace said that it had ended.

- **How often:** it takes a service that ends while the call runs. With `/bin/false` started 500 times
  and reaped in a tight loop, 1.21.0 lost 133, 150 and 148 of the exits in three runs. 1.21.1 lost none
  in three. A real supervisor calls it far less: of 422 boots of kybernet with a service that fails
  over and over, two lost it that way.
- **Who is reached:** every consumer that calls `init_reap_services`. kybernet did up to 1.12.0. Its
  1.13.0 reaps its services itself, because of this fault.
- **Nothing to migrate.** No public function is added, and none changes its signature.

51 suites / 2,454 assertions, 0 failures, on x86_64 and under qemu-aarch64. The pins are those of
1.21.0.

The security-hardening pass of this release is
`docs/audit/2026-12-26-audit.md`: 0 CRITICAL, 0 HIGH, 3 MEDIUM,
12 LOW. Two LOWs belong to this repair and are fixed here. The other thirteen findings are open
(see Security).

### Fixed

- **`init_reap_services` returns an exit that the sweep took,** with the exit code (-1 when a signal
  ended the service) and what the restart policy says. It is audited, as `Stopped(0)` or
  `CrashDetected`, and a service that failed is left `STATE_FAILED`. It was left `STATE_STOPPED`, with
  no record. A run of ten seconds or more clears the restart count here too.
- **A service whose record names another process than the one argonaut started:** the end of the named
  process was lost every time, not only at the wrong moment. A consumer that takes a service's
  `MAINPID=` into the record with `managed_svc_set_pid` has such services; argonaut itself does not
  act on `MAINPID=`. The end of either process is returned now, and only one per call.
  - **When the named process ends, argonaut ends the one that it tracks for the service, too,** with
    its process group, by SIGKILL. Left alive, it would run beside the copy that the restart policy
    starts, and no stop, watchdog or shutdown would reach it. 1.21.0 let it go as well, but started no
    other.
  - **Only when it is argonaut's own child,** as for every stop. A forking service is tracked by what
    its pid file named. A daemon that has left its parent is argonaut's child by then. When the file is
    stale and names a process that is not, that one gets no signal.
- **`proc_table_reap_orphans` and `proc_table_reap_orphans_into` keep the status of a tracked process
  they take.** The next `proc_table_reap` or `proc_table_stop_all` returns it with its exit code.
  `proc_table_reap` returned -1 for it, so a clean end read as a crash, and without a pidfd (Linux
  before 5.3) it never returned the process at all. `proc_table_stop_all` returned -1.
- **`init_stop_service`, `init_stop_all` and `init_execute_shutdown` read that status too.** They
  answered -1 for a service that a direct call of the sweep had taken, and audited a clean end as
  `Stopped(fail)`. They answer what they answer for a service nobody had reaped: its exit code, or
  128 + the signal.

`init_last_orphan_count()` counts what it always did: all that the sweep took. A service that ended at
that moment is in the count as well as in the results, and 256 still means that the sweep was full and
has to be called again.

### Security

| Finding | Severity | State |
|---|---|---|
| D-4: a second copy of a service whose named process ended | LOW | Fixed (above). The prepared 1.21.1 brought it in; no release had it |
| D-5: a stop after a direct sweep lost the exit code | LOW | Fixed (above) |

**Open, with an item each in `docs/development/roadmap.md`.**
None is new in this release, and none above LOW is reached by the shipped binary or by kybernet's calls
into argonaut:
- **MEDIUM, library only:**
  - the edge-boot unlock takes a successful `cryptsetup open` as proof of encryption, and a LUKS2
    header that someone changed on the disk makes it succeed on a volume that stores plaintext (D-1);
  - a NUL byte in a description, an argument or an environment value injects directives into a
    generated systemd unit (D-2);
  - a running service can grow PID 1's memory through its notify datagrams, by 36 KB for each of
    1 KB (D-3).
- **LOW, in the shipped binary:** the PID-1 loop can sleep beside a zombie until the next signal (D-6).
- **LOW, through kybernet's config:** a command check that leaves a process behind adds one on every
  probe (D-7); a NUL in a command check shortens the command (D-8); the HTTP check's request write has
  no deadline (D-9); a ready check allocates on every start (D-10); a forking service whose pid file is
  refused is FAILED while its daemon runs on (D-11).
- **LOW, library only:** D-12 to D-15.

**Known-CVE sweep:** 2025 and 2026, above all since 2026-10-14. argonaut shares the class of three: the
LUKS2 header (CVE-2025-59054 and its like, D-1), the small message that costs a privileged parser much
memory (systemd GHSA-5rm9-cc37-35gq, D-3) and the probe that leaves a child behind (CVE-2026-53495,
D-7). Use cryptsetup 2.8.9 or later: it fixes how cryptsetup itself reads a crafted LUKS2 header.

### Tests

**50 → 51 suites, 2,124 → 2,454 assertions.**
- **`service_exits.tcyr` (new, 329).** It does not race for the moment, it holds it: the suite's own
  `sys_waitpid` ends the processes when the sweep begins, after every pid was asked about, and waits
  until each can be reaped. So a clean end, a failure and a kill are lost on 1.21.0 on every run, with
  pidfds and without. Beside that:
  - a long run and a short one at the restart limit, a service with two processes, and 260 orphans
    with one service in the sweep's 256 and one behind them;
  - when a service's named process ends: the one argonaut started ends with its process group, a
    restart leaves one copy, and a number that may be someone else's by now gets no signal;
  - the same for a forking service: its daemon ends, and a process that a stale pid file names lives on;
  - a caller of `proc_table_reap` and `proc_table_reap_orphans_into`, and a stop, by itself or with
    all the others, after such a call;
  - what a tick costs: no memory for an exit at the sweep, and one `waitpid` more for an orphan, not
    one per service;
  - `/bin/false` started 300 times with nothing held, and every exit counted.
  - Against 1.21.0's source, 110 of its assertions fail.
- **`harden_core` (+1):** the C-7 group calls the code that took the place of
  `_init_clear_reaped_pids`, and checks that a pid number met twice in one sweep is one exit.
- **Mutation-checked:** 51 mutants of the new code, one change each. 45 fail a suite. The other six
  drop a precaution that no test can tell is gone: clearing a buffer the kernel fills, skipping the
  empty slots of a map, a null check, or a test that saves a walk when the sweep took nothing.
  - The check that only argonaut's own child is ended came after them, with 13 mutants of the function
    that holds it: 12 fail. The other lets pid 1 past the first test, and the next one refuses it.
- **kybernet:** its 1.13.0 tree, built against this source, passes its suite, 1,179 / 1,179.

### Performance

**The reap path costs what it did.** 12 alternating runs of 1.21.0 and 1.21.1, pinned to one core, with
20 services running (µs per call, median):

| `init_reap_services` with | 1.21.0 | 1.21.1 |
|---|---:|---:|
| nothing ended | 37.1 | 35.8 |
| one service ended | 78.3 | 79.4 |
| one orphan ended | 59.0 | 59.0 |
| 255 orphans ended | 1,307 | 1,319 |

These runs came before the two repairs of the security pass, whose code none of the four rows reaches.
A shorter run with them (seven alternating rounds, the first three rows) shows no difference from
1.21.0 either.

**The bench gate: neutral.** None of the 29 micros drives the reap path. In 20 alternating rounds of the
1.21.0 and 1.21.1 bench binaries, pinned to one core at load 5, every interquartile range overlaps
(`init_new_desktop` 16.96 → 16.92 µs, `resolve_order_chain_100` 83.8 → 86.0, `generate_unit` 2.06 → 2.18,
`audit_log_record` 2.18 → 2.18). The row is `1.21.1-reaping` in `bench-history.csv`. It reads far below
`1.21.0-toolchain`, which was taken at load 55.

### Binary

- **The same size on both:** x86_64 327,264 B and aarch64 1,384,032 B. The new code fits in the padding
  after the code segment, which runs to the next 4 KB boundary on x86_64 and the next 64 KB boundary
  on aarch64.

### Documentation

- **What kybernet pins** is corrected in `state.md` and the roadmap: 1.21.0, since kybernet 1.13.0.
  `SECURITY.md` named an older pin and names none now.
- **ADR-016** says what argonaut's own sweep leaves in the process table, and which calls read it.
- **`SECURITY.md`** says which signals go to argonaut's own children only. It said that of every signal,
  but the watchdog kills the process that argonaut tracks, child or not.
- **`SECURITY.md`, `docs/security/posture.md`, architecture note 005 and ADR-004** name the open
  findings where they had claimed the case was covered. `README.md` no longer calls the unit escaping
  injection-safe.
- **`state.md`:** 1.19.0's statement that a restart allocates nothing holds for a service without a
  ready check.

---

## [1.21.0] — 2026-12-24

**cyrius 6.7.18 → 6.7.24, libro 2.11.3 → 2.15.0 and sigil 3.13.15 → 3.14.10, and the faults the move
brought to light.**
- **What argonaut keeps between calls no longer lives on the caller's `alloc()` heap** (LOW, see
  Security). cyrius 6.7.19 lets a caller contain a library's allocations and take them back, and
  argonaut's process table was one of the things it could take. What a call adds to an audit log or a
  health tracker the caller already had outlives such a scope too.
- **A failed disk write no longer costs the whole persistent audit log** (MEDIUM, see Security).
- **argonaut boots without an invariant TSC**, so CI's PID-1 harness is never skipped any more.
- **On a minimal board, agnos-init runs before the console agnoshi.**

50 suites / 2,124 assertions, 0 failures, on x86_64 and under qemu-aarch64. The x86_64 binary
shrinks 779,800 → 327,264 B, and most benchmarks take about half the time. Both are the
toolchain's doing (see Binary and Performance).

| | 1.20.0 | 1.21.0 | via |
|---|---|---|---|
| cyrius | 6.7.18 | **6.7.24** | `[package].cyrius` |
| libro | 2.11.3 | **2.15.0** | `[deps.libro]` |
| sigil | 3.13.15 | **3.14.10** | `[deps.sigil]` |
| patra | 1.16.6 | **1.17.3** | stdlib fold (and libro's pin) |
| sakshi | 2.5.10 | **2.7.1** | stdlib fold |
| bayan | 1.11.1 | **1.11.7** | stdlib fold |

### Breaking

- **A consumer that compiles argonaut's `src/` needs cyrius ≥ 6.7.22 and libro ≥ 2.15.0.** 1.20.0
  needed cyrius 6.7.9. argonaut now calls `sys_clock_gettime` and `sys_symlinkat` (cyrius 6.7.22),
  and libro's `chain_rewind` (2.11.4) and `patrastore_has` (2.15.0). Migration: move both pins. A
  root manifest's own libro tag wins over argonaut's, so one that names libro has to move it itself.
  Measured: the tree builds on 6.7.22 and 6.7.23, and 6.7.21 refuses it with
  `undefined function 'sys_clock_gettime'`.
- **Behaviour: a persistent audit record the disk refused leaves the in-memory chain when the next
  record is made.** `audit_log_record_persistent` still returns 0 for it. The chain carried it for
  good before.
- **Behaviour: after a refused record, `audit_log_record_persistent` also returns 0 while the store
  cannot be read,** and so does its `_with_agent` form. Until it can be, argonaut does not know which
  entry the next one must link to.
- **Behaviour, from libro:**
  - `audit_log_export_jsonl` and `audit_log_export_csv` return -1 at the first write that fails, and
    stop there. They always returned 0.
  - `audit_log_keygen`, `_mldsa` and `_hybrid` return 0 when the kernel gives them no random bytes.
    They returned a key made of whatever was on the stack, which others could make too.
    `audit_log_sign_snapshot` answers 0 for a key of 0, so a caller that signs with it sees the
    refusal.

### Security

| Finding | Severity | Fix |
|---|---|---|
| A refused write lost the persistent audit log at the next boot | MEDIUM | `src/audit_ext.cyr` |
| Kept state lived on the caller's heap | LOW | static storage or `fl_alloc`, throughout |

**A refused write lost the persistent audit log.** `audit_persist` is off by default.
- **What happened:** when the store refused a record, on a full disk for one, the entry stayed on the
  in-memory chain. The next record that did reach the disk was linked to it. So the file held an
  entry whose predecessor was not there, and at the next boot `audit_log_open_persistent` failed the
  chain check and returned 0, and `argonaut_init_new` fell back to an in-memory log. Shown on 1.20.0:
  store one record, refuse one, store one, and the log does not open again.
- **Fixed:** before a new record is linked, an entry the store does not hold is taken off the chain.
  A failed append does not say the entry is missing (its row can be written and only the sync fail),
  so argonaut asks the store, and only a clear no takes the entry off.
- **While the store cannot be read either,** there is no clear answer, and nothing is linked: the entry
  stays pending, the new record is refused with 0 and an error on the trace, and the next one asks
  again. When the store answers, the log goes on from the last entry it holds.

**Kept state lived on the caller's heap.** cyrius 6.7.19 added `alloc_push`: a caller sends `alloc()`
to an arena of its own, runs a library, and takes the arena back. argonaut keeps strings, buffers,
pools and the process table between calls, and it took all of them from `alloc()`.
- **What happened:** whatever the first call inside such a scope created was a pointer into the arena
  afterwards. With the arena reused, 1.20.0 crashes in a command check, an HTTP check, an audit record,
  the process table and the reactor. It gives wrong health messages, and it writes received datagrams
  and `/etc/hosts` into memory that belongs to someone else. The process table holds the pids that
  PID 1 waits for and signals.
- **Reach:** no caller in this tree or in kybernet scopes the heap, hence LOW.
- **Fixed:** the strings and fixed buffers are static, and the process table, the reactor's pools and
  the HTTP request builder come from `fl_alloc`, which neither a scope nor `alloc_reset()` touches. The
  process table is also cleared, not replaced, when it is started again.
- **patra's own state** is kept the same way: its locks, spare pages and file table come from `alloc()`,
  at `audit_ext_init` and at the first open. When either ran inside a scope that was taken back, the
  next persistent log did not open, or the open waited for ever on a lock whose memory was somebody
  else's. argonaut now makes both calls with `alloc()` sent to `fl_alloc`. An init that patra refused is
  also tried again at the next call; it counted as done before.
- **A log, a tracker or a history the caller already had.** Used inside a scope, what the call added
  went with the scope: an entry of an in-memory log that retains or of a persistent one, the hash the
  next record links to, the grown table of a health tracker or of a health history. With that memory
  reused, 1.20.0 crashes at the next use of a log or a tracker, and a history loses its results and
  writes into memory that belongs to someone else. These additions come from `fl_alloc` now, with a
  copy of the service and agent names. The object itself stays where the caller made it, and so does
  what the caller hands over: the Str of `audit_log_record_str`, a service's definition, a result
  given to a history.
- **At sixteen nested scopes,** the most cyrius allows, argonaut cannot open the one it uses for this,
  and a record's memory is the caller's again.
- **Out of memory** for the process table, a pool or the request builder ends the process with a message
  and exit 1, as `vec_push` and `map_set` do.

**Also from the dependencies:**
- **Entry ids do not wait for the kernel's random pool** (libro 2.11.4). They are drawn with
  `GRND_INSECURE`, and libro no longer exits 74 when the draw fails, which in PID 1 is a panic.
- **An entry stamped on 29 February carries that date** (libro 2.15.0). It said `03-00`.
- **A database whose `audit_entries` table is not libro's is refused** (libro 2.15.0). libro 2.14 and
  earlier crashed on one, and `audit_log_open_persistent` runs at boot.

### Changed

- **`default_services(BOOT_MINIMAL)`: daimon and agnoshi → daimon, agnos-init and agnoshi**, and the
  console agnoshi `depends_on` agnos-init, as the desktop one does through aethersafha. The minimal
  waves are `agnos-init,daimon | agnoshi`.
  - **Why:** nothing owns the terminal. agnoshi 2.1.2 runs a session started with `/dev/null` on its
    stdio on `/dev/console`, which it opens itself with `O_NOCTTY`. As 1000:1000 it needs the console
    granted to its group, and kybernet's agnos-init does that (kybernet, after its 1.12.0).
    `default_services` ran agnos-init in BOOT_DESKTOP only, so on a BOOT_MINIMAL board nothing granted
    the console, and agnoshi exited 1 with EACCES.
  - ⚠ **If agnos-init fails, the minimal agnoshi is not started**, as the compositor is not on a
    desktop board. agnos-init fails only when it cannot make its directory layout; a device it cannot
    grant is reported, not a failure. Before agnoshi 2.1.2, the minimal agnoshi read EOF at its first
    prompt and exited, so no working shell is lost.
  - **agnos-init is built by one helper, `_agnos_init_service(mode)`**, for both modes. The desktop
    set, its order and its waves are unchanged; `resolve_order` still pins them.
- **argonaut boots on a machine without an invariant TSC.** sakshi before 2.6 ended the process at its
  first event there, and init exiting is a kernel panic. That is every guest under qemu's TCG, and any
  virtual machine that does not pass the bit through. sakshi now reads its reference clock instead.
  The 1.20.0 initramfs panics under KVM with `-invtsc` and under TCG; this one passes the harness in
  both.
- **`ag_sys_clock_gettime` and `ag_sys_symlinkat` forward to the stdlib's `sys_clock_gettime` and
  `sys_symlinkat`**, and argonaut calls those itself. `qemu -strace` shows the same system calls with
  the same arguments, on x86_64 and aarch64. 6.7.24 still wraps none of `getsockopt`, `getsid`,
  `setpgid`, `prlimit64` and `pidfd_send_signal`, so those stay in `src/syscall_compat.cyr`.
- **The pins:** `cyrius.cyml` and `qemu/helpers/cyrius.cyml`. Every resolved library equals its
  upstream tag byte for byte. sigil is one patch above libro's pin (3.14.9): 3.14.10 changes Windows
  builds only, and with either tag argonaut's x86_64 and aarch64 binaries are the same bytes. Every
  resolve prints a note that says which one it took.
- **`cyrius.lock`, regenerated from scratch**, 69 → 64 files: `lib/alloc_scope.cyr` and `lib/cpuid.cyr`
  are new, and bayan's seven `lib/unicode/` files are gone.
- **Duplicate-fn warnings in the main build: 23 → 15.** `sigil-argon2` and `sigil-mldsa` both carry
  sigil's scaffolding. All 15 bodies are identical at 3.14.10, so the binding changes nothing.
- **The qemu L3 helper is re-cut under 6.7.24:** 15,080 → 8,632 B. Its vendored `qemu/helpers/lib/`
  follows, with one new file, `alloc_scope.cyr`.
- **`LICENSE`'s notice says "version 3 of the License only"**, as the manifest (`GPL-3.0-only`) always
  did. It said "or (at your option) any later version".

### Audited — the 6.7.19–6.7.24 changes that alter what already-compiling code computes

The changes in cyrius's migration notes were listed, and `src/`, `tests/`, `docs/examples/` and
`qemu/helpers/` scanned for each shape, with comments and string literals stripped.

| Change | argonaut |
|---|---|
| `alloc_push` can move a library's `alloc()` to the caller's arena | The finding above |
| `vec_push_a`, `map_set_a` and builders free the buffer they outgrow, through the allocator they are given | 1.20.0 called no `_a` form. The kept tables grow only through the allocator that made them |
| A vec can grow in place | Nothing compares a vec's data pointer to detect growth |
| `fl_alloc` can hand out used memory above 4 KB too | Every field of a kept record is written before it is read; five suites now run with the freelist's poison mode on |
| `alloc_used()` reads lower for the same work | Only tests use it, for differences |
| A malformed document makes `json_parse` return 0 | Only `serde.tcyr` parses JSON, and its inputs are well formed |
| `argv(n)` past the end is 0; thread handles end at the join; `f64_min` with a NaN; float operands; regex group numbers; `iso8601_parse`; `str_replace_all`; `str_join`; `chan_new`; `mutex_lock(0)`; `proc_kill_tree(1)` | None is used |
| New public stdlib names | argonaut defines none of them |

### Tests

**49 → 50 suites, 1,964 → 2,124 assertions.**
- **`alloc_scope.tcyr` (new, 112), 16 groups.**
  - Ten use something argonaut keeps inside a scope, nearly all of them for the first time, take the
    scope back, fill its memory with other data and use argonaut again. The answer has to be right
    and the memory untouched. One of the ten does it across `alloc_reset()`. The persistent log's
    group runs each of its six cases in a process of its own, because patra's state is made once.
  - Four start with a log, a tracker, a history or an init that is there before the scope, use it
    inside, and use it again after.
  - Against 1.20.0's source, built by 6.7.24, these fourteen all fail, nine of them with SIGSEGV.
  - One refuses the blocks of the process table, the reactor's pools and the HTTP request, one after
    the other: the process has to end with the message and exit 1, never crash. One checks that
    argonaut closes only the scopes it opened.
- **`audit_findings` (+37):** the refused record three ways: one the store does not hold, one it holds
  although the append reported failure, and records refused while the store can be neither written nor
  read, after which the log goes on and opens again.
- **`audit_extended` (+5):** an export to `/dev/full` answers -1.
- **The allocation gates count both heaps.** `reactor_spend`, `harden_core`, `harden_net` and
  `health_exec` require that a path spends nothing, by `alloc_used()`. That does not see `fl_alloc`,
  where the kept state is now, so they use `heap_spent` (`tests/test_header.cyr`), which adds the
  freelist's live blocks. `reactor_spend` checks that the count works (+1).
- **types_b, identity, resolve_order:** the minimal set is 3 services, agnos-init is in it as a oneshot
  that stays root, the minimal agnoshi depends on it, and the minimal waves are pinned (+5).
- **Three suites ended in a literal `syscall(60, …)`**, which is `exit` on x86_64 only. They use
  `SYS_EXIT`.
- **Mutation-checked, in two rounds:** 57 mutants, then 32 of the code the review below added, each built
  to a binary that differs, and every one fails a suite. Nine of the first round passed the first
  version of the tests, and each is held by an assertion now.
- **`spawn_env_files` removes its last fixture.** It left one file in `/tmp` on every run.

### CI

- **The `qemu-pid1` job is never skipped.** It ran only where the runner had KVM and an invariant TSC.
  Now both scripts use KVM when `/dev/kvm` is usable and TCG when it is not, with a longer timeout,
  and the job fails if either script does. Checked here with KVM, and in a sandbox without `/dev/kvm`.
- **A suite with ten failures no longer counts as passed.** The loops over the suites looked for
  `0 failed` in the summary line, which `10 failed` holds as well. They look for `, 0 failed` now, in
  `ci.yml`, `release.yml` and `scripts/aarch64-sweep.sh`.
- **`qemu/pid1-harness-test.sh` no longer misses a marker that is there.** It searched with
  `echo … | grep -q` under `pipefail`: grep ends at the match, `echo` can then end on SIGPIPE, and the
  test came out false. A good run could fail that way, now and then on a busy machine and every time
  with a long log. A bad run could not pass.

### Performance

**The bench gate: faster, and the toolchain is the cause.** The host carried load 45 to 90 from unrelated
work, so `1.21.0-toolchain` in `bench-history.csv` is not a quiet baseline. A 20-round alternating A/B
of three bench binaries, pinned to one core. The middle column is 1.20.0's source and dependencies built
by 6.7.24:

| Bench (µs, median) | 1.20.0 | 1.20.0 on 6.7.24 | 1.21.0 |
|---|---:|---:|---:|
| init_new_desktop | 52.639 | 26.724 | 27.453 |
| init_new_minimal | 16.622 | 5.511 | 7.456 |
| init_new_edge | 13.419 | 5.028 | 5.440 |
| resolve_order_chain_50 | 261.076 | 99.084 | 93.229 |
| resolve_order_chain_100 | 528.832 | 194.481 | 189.550 |
| resolve_waves_desktop | 33.736 | 13.146 | 12.317 |
| plan_shutdown_reboot | 38.352 | 15.997 | 15.489 |
| generate_unit | 9.527 | 4.616 | 4.696 |
| mark_all_steps_complete | 62.355 | 36.131 | 35.078 |
| audit_log_record | 7.379 | 4.871 | 4.745 |

- All 29 medians fall from 1.20.0 to 1.21.0, by 9 to 64 %.
- **1.21.0's own changes are neutral:** from the middle column to the last, every interquartile range
  overlaps but one. `init_new_minimal` goes from 5.5 to 7.5 µs, because BOOT_MINIMAL has a third
  service now.
- **What keeping a record past the caller's scope costs** (25 alternating runs, minima): a failure
  counted by a health tracker takes 63 ns (1.20.0: 104), and a record into an in-memory log that
  retains 4.8 µs (6.3), 0.8 µs of it for the freelist and the copy of the name. A streaming log, the
  default, does not pay it.
- The micros below 1 µs move more with the host's load than with the code. Take the next baseline on a
  quiet host.

### Binary

- **x86_64: 779,800 → 327,264 B** (−58 %). The 1.20.0 tree with its own dependencies, built by each
  newer cyrius, gives 538,680 B at 6.7.19 (bayan's Unicode tables shrink), 404,672 at 6.7.20 (the
  code shrinks), 310,784 at 6.7.21 (globals and literals that only dead code reads are dropped) and
  314,896 at 6.7.24. The new libro and sigil add 8,120 B, and argonaut's own changes 4,248. Each step
  includes padding to a 4 KB page.
- **aarch64: 2,188,552 → 1,384,032 B.** The native compiler, run under qemu, emits the same bytes as
  the cross-build.
- **bayan's Unicode tables are out of the binary.** 1.16.3 took on about 307 KB of them, which the
  roadmap had as gated on sigil or cyrius.
- **Dead-code floor:** 3,226 unreachable fns and 780,920 B eliminated on x86_64; 3,224 and 961,852 B
  NOPed on aarch64.
- **`cyrius capacity`:** `fn_table` 4,167 / 131,072, `string_data` 71,217 / 2,097,152.

### Documentation

- **Both closed issue files moved to `docs/development/issues/archived/`:** `cc3-readfile-cap.md`, from
  `docs/issues/`, and `2026-05-11-edgebootconfig-deployment-paths.md`. No issue is open.
- **Architecture note 002** describes KVM and TCG as they now are, and **note 005** says that kybernet
  measures and caps PCR 15 since its 1.11.0.
- **The roadmap** drops the Unicode-tables item and kybernet's two finished ones, and its pin checklist
  has the new floor.
- **CONTRIBUTING and CLAUDE.md** have the rule for what a global may keep.
- **What happens with no pre-exec hook** is described as it has been since 1.20.0: the spawn child sets
  the uid, gid and groups the definition names, and exits 126 if it cannot. The README, SECURITY,
  CLAUDE.md, the security posture, the compliance table, the roadmap and three ADRs said that every
  service ran with PID 1's privileges, or as root, and the feature-gap table that argonaut had no uid
  field. ADR-013 has an amendment.
- **SECURITY's table of supported versions** names 1.21.x. It stopped at 1.17.x, and said that kybernet
  pins 1.15.6; its 1.12.0 pins 1.20.0.
- **The quickstart and the overview** no longer say that argonaut declares sigil at libro's tag, and
  **CLAUDE.md** no longer says that CI skips the PID-1 harness.

### Closeout pass (CLAUDE.md, before a minor)

- **Full test suite:** 50 / 50 and 2,124 assertions, on x86_64 and under qemu-aarch64.
- **Benchmark snapshot, dead-code floor:** above.
- **Refactor pass:** one set of helpers (`_kept_vec`, `_kept_push`, `_kept_map_set`, `_kept_records`)
  for what the supervisor keeps.
- **Code review** of the whole diff, twice.
  - The first found a fault in its own tests: `fl_live_count()` counts only blocks taken in the
    freelist's poison mode, so the first version of the leak checks compared 0 with 0. A mutant that
    leaked a table on every start survived, which is what showed it.
  - The second found the first repairs incomplete: two records refused while the store could not be read
    still lost the log, and patra's state, a log and a tracker used inside a scope still went with it.
- **Cleanup sweep:** comments that named allocations that are gone, and two that called sigil's
  allocating Argon2 wrapper unsafe for PID 1, which sigil has since repaired.
- **Security re-scan:** no new system call and no new input surface.
- **Clean build:** `rm -rf build lib && cyrius deps && CYRIUS_DCE=1 cyrius build --check-lib-sync`.
  `qemu/boot-test.sh` and `qemu/pid1-harness-test.sh` pass.

### Downstream: kybernet

A scratch copy of kybernet's tree (1.12.0 and its unreleased work), on cyrius 6.7.24 with libro 2.15.0
and agnostik 2.0.1, builds against this tree (561,352 B), and its unit suite passes, 1,098 / 1,098.
- ⚠ **That run used sigil 3.14.8.** From 3.14.9, sigil's `sigil-mldsa` and `sigil-tpm` bundles both
  declare the constant `_SIGIL_LOG_MAX`, and cyrius refuses a build that includes both, as kybernet's
  does. argonaut includes only the first.
- kybernet's boot gates were not run.

## [1.20.0] — 2026-11-02

**Service identity.** A `ServiceDefinition` can now say who a service runs as: a uid, a gid,
supplementary groups, and whether its cgroup is delegated to it. The default services use it, so on
an AGNOS board daimon, llm-gateway, aethersafha and agnoshi no longer run as root.

49 suites / 1,964 assertions, 0 failures, on x86_64 and under qemu-aarch64, and `identity.tcyr`
again as root. Bench gate: neutral, by a 30-round A/B; see Performance.

### Breaking

- **Behaviour: four default services drop root.** Migration: none for kybernet ≥ 1.12.0, whose
  pre-exec hook applies the identity. Another consumer must do the same, or register no hook (see
  below).

  | Service | uid:gid | groups | delegated |
  |---|---|---|---|
  | daimon (every mode it runs in) | 900:900 (agnos) | none | yes |
  | llm-gateway | 901:901 (agnos-llm) | none | no |
  | aethersafha | 900:900 | 44 (video), 104 (input) | no |
  | agnoshi (minimal and desktop) | 1000:1000 (the interactive user) | none | no |

  The numbers are agnosticos's, and numeric because the supervisor reads no `/etc/passwd`. They
  are the `AgnosIdentity` enum in `src/services.cyr`. agnos-init (kybernet) owns the runtime paths
  and grants the device nodes these services need by the same numbers, and kybernet's
  `test_agnos_identity_contract` fails if the two sides drift. postgres, redis and ifran stay
  root: agnosticos defines no user for them yet. agnos-init stays root, because it makes the layout.
- **Behaviour: with no pre-exec hook, the spawn child applies the identity itself.**
  `_apply_identity` runs setgroups, then setgid, then setuid, and checks each took. It fails
  closed with exit 126, as a refusing hook does. So a standalone argonaut not run as root cannot
  start the four services above. That is deliberate: the alternative is running a service
  declared non-root as root. A uid without a gid is refused before any id changes (it would keep
  gid 0), and so is a group list longer than the child's buffer (64).
- **Layout: `ServiceDefinition` grew from 184 to 216 bytes**, four fields at the end. Every
  existing offset is unchanged. A consumer that allocates the struct itself instead of calling
  `svc_def_new` must allocate `sizeof(ServiceDefinition)` and set `uid` and `gid` to -1, since
  0 means root.

### Added

- **`svc_def_uid`, `svc_def_gid`, `svc_def_groups`, `svc_def_delegate`, `svc_def_set_ids`,
  `svc_def_set_groups`, `svc_def_set_delegate`** (`src/types.cyr`). -1 is unset for both ids,
  never 0. `groups` is a vec of gids or 0, and replaces the list rather than adding to it.
  Unlike seccomp and landlock, these are not opaque: argonaut owns what they mean.
- **The pre-exec hook contract names the identity.** A registered hook owns it and applies it in
  its own order, because a seccomp filter installed first would refuse the id calls, and
  capabilities kept across a uid change need steps only the hook knows.
- **`delegate`** asks the supervisor to hand the service its cgroup's `cgroup.procs`,
  `cgroup.threads` and `cgroup.subtree_control`, as systemd's `Delegate=yes` does. daimon needs
  it: it contains each agent in a cgroup below its own, and without the delegation it runs them
  uncontained and says so. argonaut creates no cgroups, so this is data for the consumer.
- **`generate_unit` writes the identity**: `User=`, `Group=`, `SupplementaryGroups=` (numeric,
  which systemd accepts) and `Delegate=yes`. Without them a generated unit would run a non-root
  definition as root.

### Tests

- **1,922 → 1,964 assertions (+42), and a 49th suite.** `identity.tcyr` checks the defaults
  (-1 is not 0), the default services' identities in every boot mode, the no-hook drop, a hook
  owning it, and the generated unit.
- **The drop is checked as root too.** As the runner user, the spawn child can only be refused.
  As root, the suite checks the child is exactly 12345:12345 with group 44, by running `id` inside
  it, and that a uid without a gid is refused before any id changes. Both CI jobs, x86 and native
  arm64, now run `identity.tcyr` again under `sudo`.
- **Mutation-checked.** Three defects in `_apply_identity`, put back one at a time:

  | Defect | As the runner user | As root |
  |---|---|---|
  | The no-hook child applies nothing | 3 failed | 4 failed |
  | A uid without a gid allowed | 0 failed | 2 failed |
  | The group list replaced by an empty one | 0 failed | 1 failed |

  Two of the three are invisible without root, which is why CI's root step exists.

### Performance

**The bench gate: neutral.** `1.20.0-identity` was taken at load 20 from unrelated work, so the row
is contention: micros this release does not touch read up to +205 %. A 30-round A/B of the 1.19.0
and 1.20.0 bench binaries, pinned to one core, settled it. Every interquartile range overlaps, and
the largest median moves are on untouched code, both ways (`health_history_record` −48 %,
`init_new_minimal` +15 %). `init_new_*` builds the default services, which now set ids and
allocate one two-entry vec for aethersafha's groups.

| Bench (µs, median) | 1.19.0 | 1.20.0 |
|---|---:|---:|
| init_new_desktop | 71.016 | 65.984 |
| init_new_minimal | 14.262 | 16.370 |
| init_new_edge | 11.948 | 11.848 |
| generate_unit | 8.974 | 8.896 |
| mark_all_steps_complete | 80.620 | 85.488 |
| audit_log_record | 7.431 | 7.731 |

### Binary

- **x86_64: 779,800 B**, +4,448 over 1.19.0's 775,352: the drop in the spawn child, the unit
  lines, and the defaults' ids. 2,997 fns unreachable, 1,119,504 B of dead code eliminated.
- **aarch64: 2,188,552 B**, +352.

### Downstream

kybernet 1.12.0 builds and tests against this tree: its hook applies the identity, its config
parser writes it here (`security.uid`, `gid`, `groups`, `delegate`), and both of its boot gates
check it from inside the services.

---

## [1.19.0] — 2026-11-02

**The reactor spends nothing.** kybernet's PID 1 never resets its arena, and the idle ticks were
fixed long ago, but every event still took from it: 48 bytes per health probe, pass or fail, 384 per
exit, and a builder per state change. A healthy service probed every 5 s cost 830 KB a day, and a
flapping one more. Past the first event of each kind, a health tick, an exit, a watchdog kill, a stop
and a restart now allocate nothing.

48 suites / 1,922 assertions, 0 failures, on x86_64 and under qemu-aarch64. Bench gate: neutral, by a
30-round A/B; see Performance.

### Breaking

- **Behaviour: more results are reused until the next call.** `proc_table_reap`,
  `init_reap_services`, `init_check_watchdog` and `init_enforce_watchdog` now follow the rule
  `init_poll_health`'s vec has had since 1.16.1, and `init_poll_health`'s results now do too: the vec
  and the records in it are refilled in place. **Migration:** read a result before the next call of
  the same function, and copy anything you keep. Two things stay safe to keep: a `ReapResult`'s
  `name` and a watchdog vec's entries are the service definition's own `Str`, and a
  `CRASH_GIVE_UP` reason is built per give-up. `execute_health_check`, `on_service_crash` and every
  other entry point still return a value that is the caller's. kybernet needs no change: it consumes
  each result at once and keeps only name cstrs, which live in the definitions.

### Changed

- **A health tick reuses its results.** `init_poll_health` draws `HealthCheckResult`s from a pool
  (`_hc_pool_*`, `src/health.cyr`) that holds one per probe in a tick. Outside a tick a result is
  allocated as before, so `health_history_record` keeps what it is given.
- **A reap reuses its records.** `proc_table_reap` and `init_reap_services` keep one vec each and a
  pool of records, one per exit in a sweep. `on_service_crash_into` fills a `CrashAction` the caller
  owns. It clears `delay_ms` and `reason` first, because `CRASH_IGNORE` writes only the type.
- **The watchdog pushes the definition's name.** It boxed a new `Str` per kill.
- **`argonaut_init_new` sizes all of it** (`_reactor_reserve`), from the service count: a service
  exits once per sweep and is probed once per tick, so `n` services can never need more. Grown on
  demand, a pool settled on whichever tick first had the most probes due, which is timing, and a
  consumer could not tell that from a leak: kybernet's aarch64 gate read 48 bytes on a last failed
  probe under TCG. The reactor also cannot fail on memory for any of it now. ⚠ These are global
  pointers, so a test or bench that rewinds the arena must call `_reactor_reserve` before it marks.
  `bench_main` does.
- **The idle paths lost their special case.** `_reap_empty_vec` and `_wd_empty_vec` are gone: an idle
  sweep returns the same reused vec, truncated, so there is one vec per function and not two.
- **A state change composes its trace line in one fixed buffer** (`_init_trace_state`) and not a
  builder. A name past 400 bytes is cut short there; the audit chain carries it whole.
- **An env file value holding a NUL is refused.** `_env_files_merge` returns -3, as it does for a bad
  name, so `load_env_files` returns 0 and a spawn exits 126. execve stops at a NUL, so the child got
  part of a value it was configured with, and nothing said so. kybernet refused this until its
  1.10.0 moved the read here.

### Tests

- **1,835 → 1,922 assertions (+87).** `reactor_spend.tcyr` (84, new) and `spawn_env_files` (+3).
- **`reactor_spend` drives the real paths with real processes** and requires
  exactly 0 bytes past the lazy caches, over 20 crash-and-restart cycles, 20 watchdog kills, 20 stops
  and starts, and 100 ticks of a pass and a failure each. The other half checks that reuse did not mix
  results up: two exits in one sweep stay two, and a reused action holds this event's fields.
- **Mutation-checked.** 32 defects put back one at a time, and all 32 now fail. Six survived on the
  way there: a stale `reason` and a stale `delay_ms`, which only `CRASH_IGNORE` can show; the pool
  left on after a tick, which clobbers a kept result only on a later, busier tick; and three in the
  reservation, because `vec_new` starts with room for 16 and the suite had 10 services, so it now has
  18.
- **Four assertions got stricter.** `harden_core` and `shutdown_audit` subtracted the probe's own 48
  bytes from a tick's cost. A tick now costs 0, and they assert that.

### Performance

What changed is bytes, not time. Past the first event of each kind, on a real PID 1 (kybernet's
reactor pass, per handler) and in `reactor_spend`:

| Event | 1.18.0 | 1.19.0 |
|---|---:|---:|
| A health probe, pass or fail | 48 B | 0 |
| An exit (`proc_table_reap` + `init_reap_services`) | 384 B | 0 |
| A state change | a `str_builder` | 0 |
| A watchdog kill | 168 B | 0 |

A service probed every 5 s cost 830 KB a day, and it now costs nothing. A restart-looping service
paid for both its exit and its restart, for as long as it looped.

**The bench gate: neutral.** The host carried load 15 from unrelated work throughout, so
`1.19.0-closeout` against `1.18.0-closeout` is contention: `state_transition_check`, which this release
did not touch, read +430 %. A 30-round A/B of the two bench binaries, pinned to one core, settled it:

| Bench (µs, median) | 1.18.0 | 1.19.0 |
|---|---:|---:|
| on_service_crash | 0.152 | 0.152 |
| state_transition_check | 0.112 | 0.113 |
| health_history_record | 0.116 | 0.107 |
| backoff_delay_compute | 0.204 | 0.199 |
| health_tracker_record | 0.317 | 0.331 |
| audit_log_record | 6.984 | 7.037 |
| mark_all_steps_complete | 79.087 | 79.405 |

Every interquartile range overlaps. ⚠ 16 rounds were not enough on this host: those same sub-µs micros
read −33 % on one run and +196 % on the next, on code this release did not touch. No micro drives the
reap or watchdog paths. `bench_main` reserves ahead of its first mark, so `init_new_*` measures what
it did. Take the next baseline on a quiet host: this row is not one.

### Binary

- **x86_64:** 774,768 → **775,352 B** (+584).
- **aarch64:** 2,187,640 → **2,188,200 B** (+560).
- **Dead-code floor:** 3,001 unreachable fns on both arches; 1,119,120 B eliminated on x86_64, 1,325,136
  B NOPed on aarch64.
- **`cyrius capacity`:** `fn_table` 3,781 / 131,072, `string_data` 382,751 / 2,097,152.

### Closeout pass (CLAUDE.md, before a minor)

- **Full test suite:** 48 / 48 and 1,922 assertions, on x86_64 and under qemu-aarch64.
- **Benchmark snapshot:** above.
- **Dead-code floor:** above.
- **Refactor pass:** one reused vec per reactor function, so the memoized empties are gone.
- **Code review:** reading the first version of the test against the diff found three defects it
  could not see, each now asserted: a stale `reason`, the view `Str`'s length, and the trace buffer's
  contents and bound. kybernet's aarch64 boot gate then showed the pools growing with timing, which
  is what `_reactor_reserve` removes.
- **Cleanup sweep:** the comments that said a tick's results were fresh, and one line over 120.
- **Security re-scan:** no new syscall or input surface. `_TRACE_MSG` is bounded and tested with a
  1,000-byte name, and `reactor_spend` keeps a canary on its last byte.
- **Clean build:** `rm -rf build lib && cyrius deps && CYRIUS_DCE=1 cyrius build --check-lib-sync`.
  `qemu/boot-test.sh` and `qemu/pid1-harness-test.sh` pass.

### Downstream: kybernet

kybernet consumes each result at once, and the name cstrs it keeps live in the definitions, so it
needs no change for Breaking. Against this tree with `CYRIUS_LOCAL=argonaut`, its unit suite and both
boot gates pass, and those gates now require that the last exit, failed probe and restart of a reactor
pass each spend nothing. Reactor bytes were the last item that reload gate turned up: 1.10.0 measured
what a SIGHUP spends, and what it had left over pointed here.

---

## [1.18.0] — 2026-10-30

**The roadmap's 1.18.0: process identity, and the exec paths.**
- **pidfd identity (ADR-016).** Every tracked process has a pidfd, and every signal goes
  through it. A process reaped behind argonaut's back is never probed, waited on or
  signalled by its old number. Without a pidfd (Linux < 5.3), argonaut falls back to
  1.16.1's probe-then-signal (B-7).
- **Command checks run under the service's spawn (ADR-015).** A service's `HC_COMMAND`
  health or ready check gets the service's environment, env files and resource limits, and
  runs under its pre-exec hook. Until now it ran unconfined, as PID 1's root.
- **Found on the way:** the watchdog sent `SIGKILL` to a pid it had not probed (LOW, below).

Both decisions were the maintainer's: fall back to B-7 rather than refusing to start, and
run checks under the service's spawn rather than documenting an unconfined run.

47 suites / 1,835 assertions, 0 failures, on x86_64 and under qemu-aarch64. Bench gate
neutral. New: ADR-015, ADR-016.

### Breaking

- **Behaviour: a service's command checks run under its spawn.** This applies to
  `init_poll_health`'s health checks and `init_start_simple`'s ready checks, through the new
  `execute_service_health_check` / `execute_service_ready_check`.
  - **The check runs** with the service's environment map and env files, its resource
    limits, and the pre-exec hook, with stdio on `/dev/null`. It used to have only PATH,
    and inherited PID 1's stdout.
  - **Under kybernet's hook** it runs in the service's cgroup, as the service's uid, under
    its Landlock ruleset and seccomp filter. A check binary the policy does not allow, or a
    check that needed root, now fails: the service reads unhealthy and can trip the
    watchdog.
  - **Migration:** allow the check in the service's policy, or have the hook treat
    `argonaut_exec_kind() == EXEC_HEALTH_CHECK` differently.
  - **Unchanged:** the name-only `execute_health_check`, `execute_ready_check` and
    `check_command`. With no definition there is no service policy, so they keep the
    pre-1.18.0 behaviour.
- **Behaviour: the hook also runs for checks.** A hook registered with
  `argonaut_set_pre_exec_hook` is now called for a service's command checks too, with the
  same definition. `argonaut_exec_kind()` tells it which image is about to exec.
- **Behaviour: the watchdog probes.** Without a pidfd, `init_enforce_watchdog` signals only
  a running child (B-7). It used to send `SIGKILL` to the number unprobed. With a pidfd it
  kills through it, including a forking service's daemon that is not argonaut's child.
- **Behaviour: `proc_table_reap` ends an entry reaped elsewhere.** When an entry's pidfd
  shows its process was reaped by someone else, `proc_table_reap` reports it as exited,
  with code -1 (status lost), and drops it. It used to keep probing the number forever, and
  could reap a different child that had been given it.
- **Consumer floor: unchanged** (cyrius 6.7.9). `sys_pidfd_open` is in the stdlib from
  6.4.36. Linux 5.3 is needed for pidfds; older kernels take the fallback.

### Added

- **pidfd process identity** (`src/process_mgmt.cyr`, ADR-016):
  - `proc_table_insert` opens a pidfd for the pid (`O_CLOEXEC`, so no service inherits it).
    `proc_table_remove`, `proc_table_reap`, `proc_table_stop_all`, a re-insert and
    `proc_table_init` close it. The map is allocated on the first insert that opens one;
  - `proc_pidfd_gone(fd)`: 1 once the pidfd's process has been reaped. Every stop path asks
    it before probing a number: `process_stop_fd`, `proc_table_stop_all`, `proc_table_reap`
    and the ordered shutdown's waves;
  - `proc_send_signal(fd, pid, sig)`: through the pidfd, or by number in the fallback, and
    never to a pid ≤ 1;
  - while a pidfd says its process exists, its number cannot be reused, so the B-7 probe
    and the process-group kill (`kill(-pid)`, which no pidfd can express) stay exact;
  - **New API:** `process_stop_fd`, `proc_table_pidfd`, `proc_pidfd_gone`, `proc_send_signal`,
    `argonaut_set_pidfd_enabled` / `argonaut_pidfd_enabled`, and `ag_sys_pidfd_send_signal`
    (424 on x86_64 and aarch64; both read back under `qemu-x86_64 -strace` and
    `qemu-aarch64 -strace`, with `pidfd_open` as 434).
- **Health and ready checks under the service's spawn** (ADR-015):
  - `run_check_as(sd, cmd, timeout)` forks a child that leads its own process group, puts
    stdio on `/dev/null` and ends in `_exec_service_image`. `fork_exec_service`'s child now
    ends there too, so a service and its checks are spawned by the same code;
  - `argonaut_exec_kind()` and `ExecKind`: `EXEC_SERVICE` or `EXEC_HEALTH_CHECK` in a spawn
    child, `EXEC_NONE` everywhere else;
  - **New API:** `run_check_as`, `check_command_as`, `check_process_alive_as`,
    `execute_service_health_check`, `execute_service_ready_check`, `argonaut_exec_kind`;
  - **Refactored, same behaviour:** `fork_exec_service`'s child setup became
    `_child_stdio_devnull` and `_exec_service_image`. `run_safe_cmd_timeout`'s bounded wait
    became `_wait_cmd_bounded`.
- **`HC_PROCESS_ALIVE` asks the pidfd** for a service (`check_process_alive_as`), so a
  reaped service whose number now names another process reads dead.
- **ADR-015** and **ADR-016**. ADR-013 is narrowed by ADR-015.

### Security

| Finding | Severity | Fix |
|---|---|---|
| A confined service's command check ran unconfined, as PID 1's root | MEDIUM (roadmap) | Runs under the service's spawn (ADR-015) |
| A tracked pid reaped elsewhere could be signalled after reuse | LOW (roadmap) | pidfd identity (ADR-016) |
| The watchdog sent `SIGKILL` to a pid it never probed | LOW | Probes, or kills through the pidfd |

**The health-check gap (MEDIUM).** The rating is the one `docs/security/posture.md`'s Known
Gaps gave it when the roadmap pinned it, not an audit finding. A confined service's check
ran with every privilege its policy removed from the service.
- **Reach:** kybernet, wherever an operator configured both confinement and an
  `HC_COMMAND` check. The shipped binary runs no health checks.
- **Fixed:** the check is confined as its service is, and a refusal fails it closed (126).

**pidfd identity (LOW).** The B-7 probe was exact while argonaut was the only reaper of its
children.
- **Where it was not:** a consumer's own `waitpid(-1)`, or a caller of `proc_table_*`, could
  reap a tracked process. Its number could then name another process, even another child
  of argonaut's, which the probe cannot tell apart. A stop then sent `SIGTERM` to it.
- **Fixed:** every signal goes through the pidfd, and a reaped process's number is never
  used.

**The watchdog (LOW).** `init_enforce_watchdog` sent `SIGKILL` to the proc table's number with
no probe at all.
- **Reach:** library consumers that are not PID 1 or a subreaper, for a forking service's
  daemon whose number was reused after it exited. kybernet is PID 1, so its daemons are
  its own children.
- **Found by:** this release's review (no audit report).
- **Fixed:** with a pidfd the kill goes through it; without one, the B-7 probe runs first.

**Checked:**
- the new syscall's return is handled everywhere it decides anything;
- pidfds are `O_CLOEXEC` and closed on every path that drops an entry;
- the check spawn allocates nothing in the parent;
- every `sakshi_*` literal length matches its string.

**Known-CVE sweep:** 1.17.1's, the same day. Nothing new for argonaut's surface.

### Tests

**45 → 47 suites, 1,760 → 1,835 assertions (+75).** Every new suite was mutation-checked:
each mutation, applied alone, fails it.

| Suite | Assertions | Mutation | Fails |
|---|---:|---|---:|
| `pidfd` (new) | 49 | no identity gate | 6 |
| | | signals by number, ignoring the pidfd | 1 |
| | | the watchdog kills unprobed (1.17.x) | 1 |
| | | insert opens no pidfd | 18 |
| | | pidfds never closed | 3 |
| | | `proc_table_reap` probes a gone pidfd's number | 3 |
| `health_spawn` (new) | 26 | checks run as in 1.17.x (no definition) | 13 |
| | | the exec kind never set | 2 |
| | | `init_poll_health` calls the name-only form | 2 |
| | | `init_start_simple` calls the name-only ready check | 1 |

- **`pidfd`:**
  - the wrapper, and one pidfd per entry (opened, close-on-exec, closed on remove, reap,
    re-insert and stop-all, with no fd leaked);
  - **a recycled pid is never signalled.** Process A is tracked, then reaped outside the
    table, and the table's number is rewritten to B, a live child of ours. Through stop,
    reap, stop-all, the watchdog and the ordered shutdown, B is never signalled or reaped,
    and the process-alive check reads the service dead;
  - the watchdog kills a non-child through its pidfd;
  - the fallback still stops a real child, and its watchdog leaves a non-child alone.
- **`health_spawn`:**
  - **with a denying hook, a service's command check is refused, and never runs.** A check
    that would create a marker file leaves none, for health and ready checks alike;
  - the name-only form is unchanged;
  - `argonaut_exec_kind()` separates a check from the service;
  - the service's environment map, env file and resource limit reach the check;
  - a limit the kernel refuses fails it closed;
  - `init_poll_health` and `init_start_service` run checks under the hook.
- **A mutation that survived**, and was removed rather than tested: `run_check_as` had a
  parent-side env-file preflight. The child's refusal already fails the check, so it cost a
  stat per poll for nothing.

### Performance

The gate ran `./scripts/bench-history.sh "1.18.0-closeout"` against `1.17.0-closeout` (the
last closeout) and `1.17.1-negative-literals` (the last clean row; 1.17.2's was taken under
load). A 24-round A/B of the 1.17.2 and 1.18.0 bench binaries, pinned to one core, ran under
the same load (average 2–4, from unrelated processes).

| bench | 1.17.0 closeout | 1.17.1 | 1.18.0 gate | A/B medians 1.17.2 → 1.18.0 |
|---|---:|---:|---:|---|
| init_new_desktop | 25.769 | 25.537 | 26.431 | 25.505 → 25.355 (−0.15 µs) |
| init_new_minimal | 5.842 | 5.724 | 6.172 | 5.997 → 5.973 (−0.02 µs) |
| init_new_edge | 4.914 | 4.854 | 5.345 | 5.149 → 5.226 (+0.08 µs) |
| resolve_order_chain_50 ⚠ | 89.470 | 112.001 | 97.848 | 108.507 → 107.814 (−0.6 %) |
| resolve_order_chain_100 ⚠ | 205.105 | 214.581 | 203.177 | 221.774 → 219.474 (−1.0 %) |
| resolve_waves_chain_20 ⚠ | 32.460 | 32.076 | 34.590 | 33.357 → 32.163 (−3.6 %) |
| mark_all_steps_complete | 48.945 | 48.093 | 50.150 | 49.448 → 49.162 (−0.29 µs) |
| audit_log_record | 4.146 | 3.947 | 4.208 | 4.087 → 4.118 (+0.8 %) |

**Verdict: neutral, no regression.**
- **`init_new_*` is flat, after a fix.** The first gate (`1.18.0-pidfd-health-spawn`) and its
  A/B read +0.6–0.7 µs on all three. A variant without the pidfd map in `proc_table_init`
  measured the same as 1.17.2, so the cost was that eager `map_new()`. The map is now
  allocated on the first insert that opens a pidfd.
- **The rows beyond ±2 µs in the gate** are the chain series and `mark_all_steps_complete`.
  In the A/B every one is flat or faster, with overlapping interquartile ranges. No code
  they run changed. ⚠ Noise-bound, as at every release since 1.15.2.
- **Every other micro** is within ±0.7 µs in the A/B. The new work is on spawn and signal
  paths no micro runs.

### Binary

- **x86_64:** 770,560 → **774,768 B** (+4,208). The pidfd and check-spawn code; the shipped
  binary reaches the spawn path through the qemu harness's L3 case.
- **aarch64:** 2,187,512 → **2,187,640 B** (+128). aarch64 DCE NOP-fills dead code in place,
  so most of the new code shows as NOPs, not file size.
- **Dead-code floor:**
  - x86_64: 2,998 unreachable fns, 1,118,648 B eliminated;
  - aarch64: 2,998 fns, 1,324,520 B NOPed.
- **`cyrius capacity`:** `fn_table` 3,768 / 131,072, `string_data` 382,751 / 2,097,152.

### Closeout pass (CLAUDE.md, before a minor)

- **Full test suite:** 47 / 47 and 1,835 assertions, on x86_64 and under qemu-aarch64.
- **Benchmark snapshot:** above, against `1.17.0-closeout` and the last clean label,
  `1.17.1-negative-literals`.
- **Dead-code floor:** above.
- **Refactor pass:** the spawn child is one function for a service and its checks
  (`_exec_service_image`), and the bounded command wait is one (`_wait_cmd_bounded`). The two
  remaining `0 - pid` process-group kills are `-pid`, as the new code writes it.
- **Code review** of the whole diff turned up two things, each fixed above:
  - a shutdown straggler whose pidfd showed it already reaped was still marked "killed",
    and so audited as `EVT_TIMEOUT_KILLED`. It is now marked only when argonaut signals;
  - the eager pidfd map cost every `argonaut_init_new` 0.6–0.7 µs. It is now lazy.
- **Cleanup sweep:**
  - **Stale docs:** `feature-gaps.md` still called the notify receivers deprecated (they were
    removed at 1.17.0), and the security posture listed resource limits as not applied
    (they have been since 1.17.0). Both are corrected.
  - **Also updated:** the posture's and the feature-gap list's 1.18.0 rows.
- **Security re-scan:** above.
- **Downstream check:** below.
- **Doc sync:**
  - CHANGELOG, roadmap and `state.md`;
  - ADR-015 and ADR-016, ADR-013's status, the ADR index;
  - `docs/security/posture.md`, `docs/architecture/feature-gaps.md` and the quickstart's hook
    section;
  - CLAUDE.md: the "not enforced" paragraph now covers checks, and unary minus is noted
    for names.
- **Version verify:** `VERSION` reads 1.18.0; `cyrius.cyml` reads it through
  `${file:VERSION}`.
- **Full clean build:** `rm -rf build lib && cyrius deps && CYRIUS_DCE=1 cyrius build
  --check-lib-sync` passes and gives the same 774,768 B binary; `cyrius.lock` is unchanged.

### Verification

- **Tests:** 47 / 47 and 1,835 assertions on x86_64, and under qemu-aarch64
  (`scripts/aarch64-sweep.sh`).
- **Gates:** lint, `fmt --check` and `cyrius vet` are clean on every file CI gates.
  `cyrius deps --verify`: 69 verified. Both pidfd syscalls read back under `qemu -strace` on
  both arches.
- **qemu under KVM:** the PID-1 harness passes at `-m 256M` (`m3 ok`, `l3 ok`, `done`). Its L3
  case spawns through the refactored `_exec_service_image`. The boot test reaches `pid1 loop
  ready`.
- **Not re-run:** the unprivileged pid-namespace check (idle wakeups, 300 orphans). It
  exercises the reap loop, which 1.18.0 changes only for entries whose pidfd shows a foreign
  reap.

### Downstream: kybernet

kybernet pins argonaut 1.15.6 on cyrius 6.6.20. Built from a scratch copy on 6.7.18 against
this tree (`path` override, `CYRIUS_LOCAL=argonaut`):

| Against | Result |
|---|---|
| argonaut 1.17.0 (at 1.17.0) | builds, 1,102,008 B, **888 / 890** |
| this tree | builds, 1,106,216 B, **888 / 890** |

- **The two failures are unchanged:** kybernet's own `test_emergency_auth` assertions, which
  pin the open `emergency_shell_default()` that 1.16.2 closed.
- **What kybernet will notice when it takes 1.18.0:**
  - `kyb_pre_exec` now runs for its services' command checks. It joins the check to the
    service's cgroup, and confines it as the service is;
  - its watchdog kills go through pidfds.
  - It calls none of the changed signatures.

---

## [1.17.2] — 2026-10-30

**The roadmap's 1.17.2: CI runs on arm64 hardware, and the aarch64 release binary is required.**
- **Native aarch64 CI** on a GitHub-hosted `ubuntu-26.04-arm` runner: a native build that must
  be byte-identical to the shipped cross-build, then the smoke test and every suite.
- **The qemu PID-1 harness runs in CI** under KVM.
- **The aarch64 artifact is required** in CI and the release. The release `cmp`s both
  binaries against the bytes CI tested.
- **Every workflow** runs on Ubuntu 26.04, with the latest stable actions pinned by commit SHA.
  A verified toolchain installer replaces three copies of an unverified one.
- **Also from the roadmap:** the CI bench step runs under `bash`, `scripts/version.sh` is
  deleted, and the doc tree conforms to the first-party standard.
- **Dropped, by decision:** automating `docs/development/state.md`. It stays a hand-written
  part of every release (roadmap Non-goals).

No change to `src/`. Both binaries are byte-identical to 1.17.1's. 45 suites / 1,760
assertions. Bench gate neutral.

### Changed — CI and release

- **Runners:** every job moves from `ubuntu-latest` (24.04) to `ubuntu-26.04`. The native job
  runs on `ubuntu-26.04-arm`. All are GitHub-hosted.
- **Actions, the latest stable releases, each pinned to its commit SHA** with the tag in a
  comment:

  | Action | Was | Now |
  |---|---|---|
  | `actions/checkout` | v4 | v7.0.1 |
  | `actions/upload-artifact` | v4 | v7.0.2 |
  | `actions/download-artifact` | v4 | v8.0.2 |
  | `softprops/action-gh-release` | v2 | v3.0.3 |

  - **None of their breaking changes reach argonaut's use.** The new majors run on Node 24.
  - **`download-artifact` v8 now fails on a digest mismatch,** where v4 only warned.
  - **v5's path change applies to downloads by ID,** and argonaut downloads by name.
- **Hardening:**
  - **Tokens:** every workflow's token is `contents: read`. Only the release's publish job gets
    `contents: write`.
  - **Checkouts** don't persist git credentials.
  - **Timeouts:** every job has one.
- **`scripts/ci-install-cyrius.sh`, the one toolchain install path** for every job. It replaces
  an inline block repeated in `ci.yml` and `release.yml`, which checked nothing it downloaded.
  - **The signature:** it verifies `SHA256SUMS.sig` against a pinned cyrius release key, then
    the tarball against `SHA256SUMS`, and fails closed before unpacking anything.
  - **Where it comes from:** agnostik's script of the same name, extended to pick the
    x86_64-linux or aarch64-linux tarball by host.
  - **The key:** the same in the release asset, the cyrius repo's `keys/` and its
    `install.sh`.
  - **Checked:** a wrong pinned key is refused, and nothing is installed.
- **The ELF-magic checks use `od`.** The 26.04 images do not ship `xxd`, which the old check
  needed.

### Added — CI jobs

- **`aarch64-native`** (`ubuntu-26.04-arm`):
  - it installs cyrius's aarch64-linux tarball, a native `cycc` and `cyrius`;
  - it builds `src/main.cyr` and `cmp`s the result with the x86_64 job's cross-build;
  - it runs the smoke test and every `.tcyr` suite.
  - **Checked before relying on it:** the 6.7.18 native `cycc`, run under `qemu-aarch64`
    through `cyrius build --aarch64`, emits the byte-identical 2,187,512 B binary the cross
    compiler does.
- **`qemu-pid1`** (`ubuntu-26.04`): the boot test and the M3 + L3 harness, against the CI
  build of the x86_64 binary.
  - It boots the runner's own kernel, and opens `/dev/kvm` to the runner user with `chmod`.
    A udev rule, the first cut, failed its first CI run: `udevadm trigger` returns before udev
    applies the mode, and the check 80 ms later still saw the old one.
  - It installs `qemu-system-x86`, `busybox-static` and `libarchive-tools` (for `bsdcpio`).
  - **Skipped with a warning** where the runner has no `/dev/kvm`, or its CPU reports no
    invariant TSC (`nonstop_tsc`). The harness needs both (arch note 002). Anywhere else, a
    failure fails CI.
- **Run the docs examples:** the build job runs every `docs/examples/*.cyr`, and lint and fmt
  cover them.

### Changed — required aarch64

- **CI:** the cross-build is no longer best-effort. A toolchain without `cycc_aarch64`, or a
  failed build, fails CI. The build also gains `--check-lib-sync`, with the same output.
- **Release:**
  - it ships `argonaut-<VER>-aarch64-linux` every time;
  - before packaging, it downloads the CI gate's binaries and `cmp`s its own rebuilds against
    them, so both shipped binaries are the bytes CI tested.
- **Removed:** the qemu-user aarch64 smoke in the build job. The native job runs the same
  smoke on hardware.

### Fixed

- **The CI bench step never ran.** `sh scripts/bench-history.sh` ran a bash script under dash,
  and `|| true` plus `continue-on-error` hid the failure. It now runs under `bash`.
  - **What fails the step now:** a bench that fails to build, or a run that yields no rows.
  - **What doesn't:** the numbers, which are recorded, not gated.

### Removed

- **`scripts/version.sh`.** It edited a Rust-era `Cargo.toml`, failed under `set -e`, and
  nothing called it. The manifest reads `${file:VERSION}`.

### Documentation

- **New:**
  - `CODE_OF_CONDUCT.md`, in the ecosystem's form (Contributor Covenant v2.1,
    `conduct@agnos.dev`);
  - `docs/adrs/README.md`, the conventions and an index of ADRs 001–014 with their status;
  - `docs/architecture/README.md`, an index of notes 001, 002 and 005 with what each affects;
  - `docs/examples/`, with `boot-plan.cyr`: startup waves and order for three services, and a
    refused cycle, spawning nothing.
- **CI's required-files check** adds `CODE_OF_CONDUCT.md`, `cyrius.lock`, the three new READMEs,
  `roadmap.md` and `state.md`.
- **Updated:**
  - arch notes 001 (aarch64: required, natively tested, native = cross) and 002 (the harness
    in CI);
  - the headers of `scripts/aarch64-sweep.sh` and `scripts/aarch64-pi-smoke.sh`;
  - CLAUDE.md's CI / Release rules, including state sync by hand;
  - the roadmap: 1.17.2 removed, a Non-goal added, and two checks in the pin-move checklist
    (both tarballs and a signed `SHA256SUMS`; native = cross).

### Security

- **The toolchain download is authenticated.** CI and the release used to install whatever
  the release URL served, unchecked. That toolchain builds the binary every release ships.
  The installer now refuses a tarball whose `SHA256SUMS` is not signed by the pinned cyrius
  key.
- **Least-privilege workflows:**
  - **Tokens:** read-only everywhere except the publish job.
  - **Credentials:** checkouts don't persist them.
  - **Actions:** pinned to commit SHAs, so a moved tag cannot change what runs.
- **No change to `src/`,** so the binary's attack surface is 1.17.1's. The known-CVE sweep is
  1.17.1's, from the same day.

### Performance

The gate ran `./scripts/bench-history.sh "1.17.2-ci-native-aarch64"` against
`1.17.1-negative-literals`.

**Verdict: neutral.**
- **The bench binary is byte-identical to 1.17.1's** (`cmp`), so no code moved.
- **The gate read 0.1–37 µs slower across the board** (`resolve_order_chain_100` +37.0,
  `resolve_waves_chain_20` +6.2, `mark_all_steps_complete` +5.1). The host was busy: load
  average 8–12, with unrelated processes each holding a core.
- **Under that same load, an 8-round interleaved run of the 1.17.1 and 1.17.2 bench binaries**
  reads the same elevated numbers (`mark_all_steps_complete` 53.7 vs 53.4 µs,
  `resolve_order_chain_100` 241.8 vs 240.4). The differences between the two identical
  binaries, up to ±5 µs, are that load's noise floor.
- **The next gate compares against `1.17.1-negative-literals`,** measured on a quiet host from
  the same bytes, not against this row.

### Binary

Unchanged: x86_64 770,560 B and aarch64 2,187,512 B, each byte-identical to 1.17.1's. The
dead-code floor is 1.17.1's.

### Verification

- **Tests:** 45 / 45 and 1,760 assertions on x86_64, through the same loop CI runs. Lint,
  `fmt --check` (now including `docs/examples/`) and `cyrius vet` are clean.
  `cyrius deps --verify`: 69 verified.
- **Workflows:** both parse as YAML. Every one of their 39 `run:` scripts passes `bash -n`.
  `actionlint` was not run.
- **The installer:** run here for both arches, it verifies and installs 6.7.18. The aarch64
  `cycc` it installs is the one shown to match the cross compiler. A wrong pinned key is
  refused.
- **The first CI run on GitHub** (run 41093406250, commit `d690852`):
  - **`aarch64-native` passed every step on its first run.** The native build was
    byte-identical to the cross-build, and the smoke test and every suite passed on arm64
    hardware. Build & Test (bench step included), Security Scan and Documentation passed too.
  - **`qemu-pid1` failed in its preparation step,** before qemu ran. The runner has
    `/dev/kvm`, but the udev rule had not applied when the job checked it (fixed above,
    under Added). The harness itself has not run in CI yet. Whether the runner's CPU reports
    an invariant TSC, and its kernel boots the harness, is settled by the next run.

---

## [1.17.1] — 2026-10-30

**The roadmap's 1.17.1: the 101 `0 - N` literal sites in `src/` are written `-N`, and nothing
else changes.**
- **The binary is not byte-identical, as expected.** cyrius computes `0 - N` at run time but
  loads `-N` as one immediate, so each site compiles shorter and the code after it moves.
- **It is proven equivalent instead.** A lock-step walk of the before and after disassemblies
  explains every differing byte, on both arches, with DCE on and off (Proof, below).
- **Binary size is unchanged** on both arches; the shorter `.text` stays inside the same
  page-aligned segment.

45 suites / 1,760 assertions, 0 failures, on x86_64 and under qemu-aarch64. Bench gate neutral.

### Changed

- **`0 - N` → `-N` at 101 sites in nine files:** `process_mgmt.cyr` 32, `init.cyr` 28,
  `resolver.cyr` 19, `notify.cyr` 9, `health.cyr` 5, `types.cyr` 3, `main.cyr` 2,
  `pid1_harness.cyr` 2, `tmpfiles.cyr` 1.
  - **The values:** 97 × `-1`, 2 × `-4` (`EINTR`), one `-115` (`EINPROGRESS`) and one `-8`
    (the cmsg alignment mask).
  - **Two lose their parentheses:** `ret == (0 - 115)` becomes `ret == -115`, and
    `& (0 - 8)` becomes `& -8`.
- **Kept:** `sys_kill(0 - pid, …)` (twice) and `sys_kill(0 - kp, …)`. They negate a variable to
  name a process group, and CLAUDE.md's rule is about literals.
- **`tests/` is untouched,** so the same 45 suites check the rewritten source. It has 74
  `0 - N` literal sites of its own.

### Proof: no functional change

**Why the bytes differ.** cyrius does not fold `0 - N`; it emits the subtraction. `-N` is one
immediate load. Both leave the same 64-bit value in the result register.

| | `0 - N` | `-N` |
|---|---|---|
| x86_64 | `xor eax,eax; push rax; mov eax,N; mov rcx,rax; pop rax; sub rax,rcx`: 15 B | `movabs rax,-N`: 10 B |
| aarch64 | `mov x0,#0; str x0,[sp,#-16]!; mov x0,#N; mov x1,x0; ldr x0,[sp],#16; sub x0,x0,x1`: 24 B | `mov` + 3 × `movk`: 16 B |

**The check.** A script walked each pair of `.text` disassemblies (objdump) in lock step:
- every instruction must match once code addresses are abstracted, except where the old
  sequence above meets the new load of the same value;
- every branch target, call target and function-pointer immediate must name the remapped
  address of the one before, using the address map the walk builds (aarch64 `mov`/`movk`
  chains are fused into one value first);
- every byte outside `.text` must be identical, except the ELF size fields that track `.text`,
  and `.text`'s zero tail.

It rejects a tampered binary: a changed immediate, a call retargeted by 5 bytes and one flipped
`.rodata` byte each failed it.

| Build | Sites substituted | `.text` | Address operands remapped |
|---|---|---:|---:|
| x86_64, no DCE | 101 | −505 B | 42,581 |
| aarch64, no DCE | 101 | −808 B | 42,735 |
| x86_64, DCE (the release binary) | 9 live; the other 92 are in eliminated fns | −48 B | 9,970 |
| aarch64, DCE | 9 live, 92 in NOPed fns | −808 B | 10,065 |

- **The values match the source** on both no-DCE builds: 97 × −1, 2 × −4, −115 and −8.
- **x86_64 DCE:** 1,115,653 → 1,115,193 B eliminated, the 92 dead sites × 5 B. Live code is
  45 B shorter. `.text`'s zero tail goes from 9 B to 6 B, because DCE sizes `.text` as the
  no-DCE size minus the eliminated bytes, rounded up to 8.
- **aarch64 DCE:** 1,321,368 → 1,320,632 B NOPed, the 92 dead sites × 8 B. A dead fn is NOPed
  in place, so the walk matches NOP runs and counts each 2-instruction shortfall as a site.
- **What else the old sequence wrote:** it left N in `rcx` / `x1`, and on x86_64 it set the
  flags. At all 101 sites, on both arches, the code that follows does one of three things before
  reading either. It writes `rcx` / `x1`, or it calls with fewer register arguments than would
  pass one, or it returns. Every flag reader has its own `cmp` or `test` first, and aarch64's
  `sub` sets no flags.

### Security

- **No new syscall, input path or buffer.** The proof above covers the hardening pass for this
  diff: no instruction outside the 101 sites changed.
- **Known-CVE sweep (2026-10-30):** nothing new for argonaut's surface since the 2026-10-14
  audit. The systemd CVEs it found (CVE-2026-29111, -40227, -4105, -40226) are in that audit's
  table already, as surfaces argonaut does not have.

### Performance

The gate ran `./scripts/bench-history.sh "1.17.1-negative-literals"` against
`1.17.0-closeout`, with a 24-round A/B of the 1.17.0 and 1.17.1 bench binaries pinned to one core.

| bench | 1.17.0 gate | 1.17.1 gate | A/B medians |
|---|---:|---:|---|
| resolve_order_chain_50 ⚠ | 89.470 | 112.001 | 95.963 → 95.570 (−0.4 %) |
| resolve_order_chain_100 ⚠ | 205.105 | 214.581 | 210.031 → 209.100 (−0.4 %) |
| resolve_order_chain_10 ⚠ | 12.701 | 10.264 | 11.669 → 11.782 (+0.11 µs) |
| resolve_waves_wide_20 | 14.379 | 13.134 | 13.117 → 12.686 (−0.43 µs) |
| init_new_desktop | 25.769 | 25.537 | 25.697 → 25.738 (+0.04 µs) |
| mark_all_steps_complete | 48.945 | 48.093 | 47.915 → 48.133 (+0.22 µs) |
| audit_log_record | 4.146 | 3.947 | 3.953 → 3.959 (+0.2 %) |

**Verdict: neutral, no regression.**
- **The two gate reads beyond +2 µs, `resolve_order_chain_50` (+22.5) and `_100` (+9.5),**
  are noise. In the A/B both are 0.4 % faster, and each gate read falls inside both binaries'
  ranges (chain_50: 86.7–125.5 µs before, 80.5–116.1 after).
- **Nor can they be the change.** The bench binary differs from 1.17.0's at one live site, a
  `-1` outside the resolver. `resolve_service_order` and the 79 fns it can reach, by call, tail
  call or function pointer, all lie below that site. So they are the same bytes at the same
  addresses in both binaries. Only the bench loop around them moved, by 5 bytes.
- **Every other micro** is within ±0.5 µs in the A/B. `state_transition_check` reads
  0.044 → 0.083 µs, a 39 ns difference on a sub-0.1 µs micro, far below the HPET clock's
  ~2.3 µs error.

### Binary

- **x86_64: 770,560 B,** unchanged. `.text` is 48 B shorter. Dead-code floor: 2,982
  unreachable fns, 1,115,193 B eliminated.
- **aarch64: 2,187,512 B,** unchanged. `.text` is 808 B shorter. Dead-code floor: 2,982 fns,
  1,320,632 B NOPed.

### Verification

- **Tests:** 45 / 45 and 1,760 assertions on x86_64, and under qemu-aarch64
  (`scripts/aarch64-sweep.sh`).
- **Gates:** lint, `fmt --check` and `cyrius vet` are clean on every file CI gates.
  `cyrius deps --verify`: 69 verified. CI's security-pattern scan and version check pass
  locally.
- **Build:** `CYRIUS_DCE=1 cyrius build --check-lib-sync` gives 770,560 B with ELF magic intact,
  byte-identical to the binary the proof checked. The smoke run prints `all systems nominal`
  on x86_64 and under qemu-aarch64. `cyrius capacity` is unchanged (`fn_table` 3,745 / 131,072).
- **qemu under KVM** at `-m 256M`: the PID-1 harness passes (`m3 ok`, `l3 ok`, `done`), and the
  boot test reaches `pid1 loop ready`.
- **Not re-run:** the unprivileged pid-namespace check and the kybernet build. Neither is
  required for a patch, and the proof shows the code they would exercise is unchanged.

---

## [1.17.0] — 2026-10-29

**The roadmap's 1.17.0: the three deprecated APIs are removed, and three inert helpers are
wired instead of removed.**
- **Removed:** the unauthenticated notify receivers, and `spawn_service`.
- **Wired:**
  - a service's resource limits are applied in its spawn child;
  - its env files are loaded into its environment;
  - its name is checked when it is registered.
- **Kept as they are,** by decision: `LogConfig`, socket activation, `capability_setpriv_cmd`
  and `is_localhost_target`.
- **Fixed on the way:** an env file that is a FIFO could hang PID 1 (MEDIUM).
- **The real consumer floor is cyrius 6.7.9,** not the 6.6.8 that 1.16.1–1.16.3 stated.

45 suites / 1,760 assertions, 0 failures, on x86_64 and under qemu-aarch64. Bench gate
neutral. New: ADR-014.

### Breaking

- **Removed: `notify_try_recv` and `notify_drain`** (deprecated at 1.16.2). Neither checked
  the sender, so any local process that could reach the socket could claim `READY=1`,
  `WATCHDOG=1` or `MAINPID=` for a service. **Migration:** call
  `notify_try_recv_authenticated(fd, expected_pids)`. To drain, loop until
  `notify_recv_outcome()` is `NOTIFY_RECV_EMPTY`, as `init_poll_health` does.
- **Removed: `spawn_service`** (deprecated at 1.16.2, a forwarder). **Migration:** call
  `fork_exec_service`, which takes the same argument.
- **Behaviour: `fork_exec_service` applies a service's resource limits.** A `ResourceLimits`
  in `svc_def_rlimits` now takes effect:
  - each field that is set becomes the soft and the hard limit;
  - a limit the kernel refuses makes the child exit **126** before exec.
- **Behaviour: `fork_exec_service` loads a service's env files.**
  - **Before fork,** a path that is missing, too large (over 8 KiB), not absolute or not a
    regular file makes it return **-1**.
  - **In the child,** a file it cannot load, or one naming an invalid variable, makes it
    exit **126**.
- **Behaviour: `argonaut_init_new` refuses names `validate_service_name` refuses.** That is a
  name outside `[A-Za-z0-9._-]`, an empty name, a bare `.` (newly refused) or one holding
  `..`. Such a service is not registered, and the refusal is audited.
- **Behaviour: 126 has three causes now:** the pre-exec hook refused, a resource limit was
  refused, or the environment could not be built. All three mean the start failed closed
  before exec.
- **Behaviour: `load_env_files` fails closed.** It returns 0 when any file fails or names an
  invalid variable; it used to ignore the failure and return what it had.
- **Behaviour: `load_env_file`.**
  - An empty file is now an empty environment (0), not -1.
  - A FIFO, device or directory is -1 at once (see Security).
  - kybernet skips empty files before calling, so the first change does not reach it.
- **Audit: a new event, `EVT_REGISTRATION_REFUSED`** ("RegistrationRefused", error
  severity), appended after `EVT_RESTART_LIMIT`. Every earlier value is unchanged.
- **Consumer floor: cyrius 6.7.9, and it has been since 1.16.1.** `ag_sys_poll` calls the
  stdlib's `sys_ppoll`, which first ships in 6.7.9 (CHANGELOG [1.16.1]). 1.16.1–1.16.3
  said 6.6.8. Measured: a kybernet on its 6.6.20 pin fails to build argonaut at this tree
  with `undefined function 'sys_ppoll'`. On 6.7.9 (with libro 2.11.0 and sigil 3.13.12),
  the tree builds, and the four new and changed spawn and registration suites pass.
  **Migration:** raise the consumer's `cyrius` pin to 6.7.9 or later.

### Added

- **Resource limits, applied** (`src/process_mgmt.cyr`, ADR-014). `_apply_rlimits` runs in
  the spawn child, after argv and envp are built and before the pre-exec hook. It sets
  NOFILE, AS and NPROC when > 0, and CORE when >= 0, through `ag_sys_prlimit64`.
  - **New API:**
    - `svc_rlimits_new(nofile, address_space, nproc, core)`;
    - `svc_def_set_rlimits(sd, rl)`;
    - the `AG_RLIMIT_*` numbers;
    - `ag_sys_prlimit64` (x86_64 302 / aarch64 261, both read back under
      `qemu -d strace`).
  - **Names:** they avoid agnostik's `resource_limits_new` and `rlimit_*`, which a
    same-named argonaut fn would have rebound in kybernet's build.
- **Env files, loaded.** `build_service_envp` merges the service's `environment` map and
  then its `env_files` in order (`_service_env_map`); a later entry overrides an earlier
  one, and a file entry replaces a default of the same name. `fork_exec_service`
  preflights the paths in the parent without allocating, and the child reads them.
  **New API:** `svc_def_set_env_files(sd, paths)` and `env_name_is_valid(name)`.
- **Service names, checked at registration** (`src/init.cyr`). Each refused name gets a
  sakshi warning and an `EVT_REGISTRATION_REFUSED` record, once the chain exists.
  `validate_service_name` also refuses a bare `.`, and scans for `..` in its one pass
  instead of allocating a Str per call.
- **ADR-014**, "argonaut applies resource limits and env files at spawn, and checks names
  at registration". It supersedes ADR-010 and narrows ADR-013's resource-limit part.
  Security policy (seccomp, Landlock, capabilities, cgroups) stays the consumer's.

### Security

| Finding | Severity | Fix |
|---|---|---|
| An env file that is a FIFO blocked its reader in `open(2)` | MEDIUM | Opened `O_NONBLOCK`, regular files only (below) |
| `load_env_files` dropped failed files silently | LOW | Fails closed |
| Unauthenticated notify receive (A-9 class) | — | Removed (deprecated 1.16.2) |
| Service names unchecked | LOW | Checked at registration and audited |

**An env file that is a FIFO could hang PID 1.**
- **What it did:** `load_env_file` opened the file with a plain `open(O_RDONLY)`, which
  blocks on a FIFO until a writer appears. kybernet calls it in PID 1 at config load, for
  its own `env_files` key. So anyone who can write the directory an env file lives in
  could swap the file for a FIFO and park kybernet's PID 1 at its next boot.
- **And the new path would have too:** the new parent-side preflight runs in PID 1 on
  every start.
- **Fixed:** both now go through `_env_file_open`. It opens with
  `O_NONBLOCK | O_NOCTTY | O_CLOEXEC` and refuses anything that is not a regular file
  (`S_ISREG`), the 2026-10-14 audit's B-1 rule for PID files.
- **Also fixed:** `load_env_file` reads the size from `fstat` on the fd it then reads.
  Before, it reopened the file by path, so a swap between the size check and the read went
  unseen.
- **Followed:** a symlink still is, as systemd's EnvironmentFile= follows one.
- **Found by:** this release's review (no audit report).
- **kybernet:** it gets the fix by taking this release; its call is unchanged.

The other three:
- **`load_env_files`:** it now fails closed, so a service never starts without part of its
  environment. It had no caller before, so nothing was exposed.
- **The unauthenticated notify receive:** removed (Breaking).
- **Service names:** checked when a service is registered. argonaut puts no name into a
  filesystem path itself; kybernet puts it into a cgroup path, behind its own check.

**What was not changed:** `run_safe_cmd_timeout` (command health checks) still runs without
the hook, and so without a service's limits or env files. That is roadmap 1.18.0, whose item
names the hook; limits and env files join it.

### Tests

**42 → 45 suites, 1,670 → 1,760 assertions (+90).** Every new suite was mutation-checked:
each mutation, applied alone, fails it.

| Suite | Assertions | Mutation | Fails |
|---|---:|---|---:|
| `spawn_rlimits` (new) | 14 | limits not applied | 4 |
| `spawn_env_files` (new) | 52 | env files ignored | 6 |
| | | `load_env_files` ignores errors | 2 |
| | | no parent preflight | 1 |
| | | a blocking `open` (the FIFO bug) | 3, each bounded to 3 s (no hang) |
| `register_names` (new) | 22 | no registration gate | 5 |
| | | a bare `.` accepted | 4 |

- **`spawn_rlimits`:** the pre-exec hook runs after the limits, reads each back with
  `prlimit64` and reports any difference through its exit code.
  - **Under qemu-user:** qemu accepts a guest's `RLIMIT_AS` and drops it, because applying
    it would limit qemu itself. So the test probes whether the platform applies AS, and
    expects the inherited value where it does not. `qemu -d strace` shows the set is still
    issued.
- **`spawn_env_files`:**
  - `env_name_is_valid`, plus quotes, comments and empty files;
  - file order and override;
  - PATH replacement;
  - the preflight's refusals, and a FIFO, a directory and a null path;
  - end to end, a `/bin/sh -c 'test …'` service that sees the merged environment.
- **`register_names`:** the predicate, registration through `argonaut_init_new`, the
  audited refusals, and that no default service is refused.
- **`deferred_fixes`:** section 1 asserted the removed receivers' 1.16.2 hardening; it now
  asserts the same through `notify_try_recv_authenticated`. That is truncation, the drain
  stepping past a dropped datagram, and a zero-length datagram.
  - **SCM_RIGHTS on a SO_PASSCRED socket:** the test now asserts argonaut's verdict, which
    is to refuse exactly when the kernel reports `MSG_CTRUNC`. It probes the platform
    first, because qemu-user reports none.
  - 116 → 119 assertions.
- **`harden_proc`:** the B-9 `spawn_service` check goes with the function (106 → 105).
  **`notify`:** the empty-socket checks use the authenticated receive.
- **No `0 - N`:** new and rewritten code uses `-N`, per CLAUDE.md. 101 pre-existing sites
  remain for 1.17.1, down from 104.

### Performance

The gate ran `./scripts/bench-history.sh "1.17.0-closeout"` against `1.16.3-cyrius-6.7.18`,
with a 24-round A/B of the two bench binaries pinned to one core. An earlier run with the
helpers wired is recorded as `1.17.0-wired-helpers`.

| bench | 1.16.3 gate | 1.17.0 gate | A/B medians |
|---|---:|---:|---|
| init_new_desktop | 25.086 | 25.769 | 25.026 → 25.709 (+0.68 µs, +2.7 %) |
| init_new_minimal | 5.940 | 5.842 | 5.575 → 5.754 (+0.18 µs) |
| resolve_order_chain_100 ⚠ | 230.147 | 205.105 | 212.147 → 213.359 (+0.6 %) |
| resolve_order_chain_50 ⚠ | 105.663 | 89.470 | 97.106 → 98.120 (+1.0 %) |
| resolve_waves_chain_20 ⚠ | 36.200 | 32.460 | 30.674 → 31.062 (+1.3 %) |
| mark_all_steps_complete | 47.385 | 48.945 | 47.371 → 48.118 (+0.75 µs) |
| audit_log_record | 3.962 | 4.146 | 3.947 → 3.959 (+0.3 %) |

**Verdict: neutral, no regression.**
- **`init_new_*` is the name check at registration:** about 0.08 µs per default service,
  eight in the desktop profile.
  - **First cut:** it read +1.3 µs, while `validate_service_name` still allocated
    `str_from("..")` on every call.
  - **Now:** the `..` scan runs in the same pass and allocates nothing.
- **The three chain rows beyond ±2 µs** read faster in the gate and flat in the A/B, with
  overlapping ranges. ⚠ Noise-bound, as at every release since 1.15.2.
- **Everything else** is within ±0.75 µs in the A/B. `mark_all_steps_complete` is on no
  changed path.

### Binary

- **x86_64:** 761,960 → **770,560 B** (+8,600). The new code is in `fork_exec_service`,
  which the shipped binary reaches through the qemu harness's L3 path.
- **aarch64:** 2,183,024 → **2,187,512 B** (+4,488).
- **Dead-code floor:**
  - x86_64: 2,982 unreachable fns, 1,115,653 B eliminated;
  - aarch64: 2,982 fns, 1,321,368 B NOPed.

### Closeout pass (CLAUDE.md, before a minor)

- **Full test suite:** 45 / 45 and 1,760 assertions, on x86_64 and under qemu-aarch64.
- **Benchmark snapshot:** above, against `1.16.3-cyrius-6.7.18`. The last closeout label,
  `1.8.0-closeout`, is too old to compare against.
- **Dead-code floor:** above.
- **Refactor pass:** one consolidation. The parent preflight and `load_env_file` used to
  open each file their own way; both now go through `_env_file_open`.
  `_append_service_env` is now a wrapper over `_append_env_map`, kept because two
  `process.tcyr` cases call it.
- **Code review** of the whole diff turned up four things, each fixed above:
  - the FIFO open;
  - the reopen between size check and read;
  - a null entry in an env-file vec, which was dereferenced;
  - three `sakshi_warn` literal lengths, one byte too long (libro 2.11.3's defect class).
  After the fix, every `sakshi_*` literal in `src/` matches its length.
- **Cleanup sweep:** no TODO or FIXME, and no reference to a removed API outside the comment
  recording its removal.
- **Security re-scan:**
  - no `sys_system`, and no raw `execve` outside `process_mgmt`;
  - the new buffers (`_ENVF_PATH`: 512 slots = 4,096 B for at most 4,095 + NUL;
    `st[STAT_BUFSZ]`; `lim[16]`; `szb[8]`) are each sized for their largest write;
  - the one new syscall, `prlimit64`, has its return checked.
- **Downstream check:** below.
- **Doc sync:**
  - CHANGELOG, roadmap and `state.md`;
  - ADR-014, plus the ADR-010 and ADR-013 statuses;
  - `docs/architecture/feature-gaps.md` and `docs/security/posture.md`.
- **Version verify:** `VERSION` reads 1.17.0; `cyrius.cyml` reads it through
  `${file:VERSION}`.
- **Full clean build:** `rm -rf build lib && cyrius deps && CYRIUS_DCE=1 cyrius build
  --check-lib-sync` passes and gives the same 770,560 B binary.

### Verification

- **Tests:** 45 / 45 and 1,760 assertions on x86_64, and under qemu-aarch64. Lint,
  `fmt --check` and `cyrius vet` are clean on every file CI gates.
- **qemu under KVM:** the PID-1 harness passes at `-m 256M`, and its L3 case spawns through
  the new code. The boot test reaches `pid1 loop ready`.
- **PID 1 of an unprivileged pid namespace:** 0 idle wakeups in 3 s, 300 orphans reaped with
  0 zombies, and a clean SIGTERM shutdown.

### Downstream: kybernet

kybernet 1.7.11 pins argonaut 1.15.6 on cyrius 6.6.20. Built from scratch copies:

| kybernet toolchain | Against | Result |
|---|---|---|
| 6.6.20 (its pin) | argonaut 1.15.6 (its pin) | builds, 751,544 B, **890 / 890** |
| 6.6.20 | this tree (`path` dep) | **build fails:** `undefined function 'sys_ppoll'`, the consumer floor above |
| 6.7.18 | this tree (`CYRIUS_LOCAL=argonaut`) | builds, 1,102,008 B, **888 / 890** |

- **The two failures** are kybernet's own `test_emergency_auth` assertions
  (`src/test.cyr:1391-1393`). They pin the open `emergency_shell_default()` that 1.16.2
  closed, and `state.md` has listed them since.
- **Vendored modules:** every one in that build is byte-identical to this tree's `src/`.
- **kybernet calls none of the removed functions.**
- **What reaches kybernet:**
  - its `load_env_file` call gets the FIFO fix;
  - a service name it accepts but argonaut refuses (`a..b`; kybernet refuses only `.` and
    `..`) is no longer registered.
  - It sets neither `svc_def_rlimits` nor `svc_def_env_files`, so its services start as
    before.
- **Known build warning:** `struct 'ResourceLimits' redefined with a different layout`, the
  agnostik twin kybernet documents. It is present with argonaut 1.15.6 too.

## [1.16.3] — 2026-10-29

**Toolchain cyrius 6.7.9 → 6.7.18, libro 2.11.0 → 2.11.3 and sigil 3.13.12 → 3.13.15. Every
dependency is now at its latest published tag.** The bump itself needed no `src/` change, and one
test file moves off two names bayan 1.11 deprecated. The review of the bump found one older bug,
fixed here: **`fork_exec_service` could start a service with stdin or stdout closed** (MEDIUM,
see Security). 42 suites / 1,670 assertions, 0 failures, on x86_64 and under qemu-aarch64. Bench
gate neutral. ⚠ **The x86_64 binary grows 448,448 → 761,960 B (+70 %).**
Nearly all of it is read-only Unicode data that bayan, reaching every build through
sigil-mldsa, now carries and DCE cannot remove (see Binary). This release also ships the
documentation sweep below.

| | 1.16.2 | 1.16.3 | via |
|---|---|---|---|
| cyrius | 6.7.9 | **6.7.18** | `[package].cyrius` |
| libro | 2.11.0 | **2.11.3** | `[deps.libro]` |
| sigil | 3.13.12 | **3.13.15** | `[deps.sigil]`, at libro's pin |
| patra | 1.16.0 | **1.16.6** | stdlib fold (and libro's pin) |
| sakshi | 2.5.8 | **2.5.10** | stdlib fold |
| bayan | 1.5.13 | **1.11.1** | stdlib fold |

No Breaking section. argonaut's own calls still need cyrius 6.6.8 or later, so the consumer floor
is unchanged.

### Changed

- **`[package].cyrius` `6.7.9` → `6.7.18`** in `cyrius.cyml` and `qemu/helpers/cyrius.cyml`.
- **`[deps.libro]` `2.11.0` → `2.11.3`; `[deps.sigil]` `3.13.12` → `3.13.15`**, the sigil tag
  libro 2.11.3 pins. Every resolved library equals its upstream release byte for byte:
  - `lib/libro.cyr` is libro 2.11.3's `dist/libro.cyr`.
  - The five `lib/sigil*.cyr` files are sigil 3.13.15's.
  - `lib/patra.cyr` is patra 1.16.6's `dist/`, and also the 6.7.18 fold.
  - `lib/sakshi.cyr` is sakshi 2.5.10's.
  - Every stdlib leaf equals the 6.7.18 install's.
- **`cyrius.lock`, regenerated from scratch:** both it and `lib/` were deleted before `cyrius deps`.
  - **61 → 69 entries.** The new leaves are `lib/math.cyr` and the seven `lib/unicode/` files,
    which bayan now includes. 40 leaves change content.
  - **Commit pins:** libro 2.11.3, patra 1.16.6 and sigil 3.13.15. The lock ends with
    `cyrius 6.7.18`.
  - **Reproducible:** a fresh copy of the tree resolves the same lock and builds a
    byte-identical binary.
- **Duplicate-fn warnings in the main build: 14 → 23.**
  - **The new nine:** sigil 3.13.14's lane pool (CYRIUS-2026-0040) adds nine scaffolding fns that
    `sigil-argon2` and `sigil-mldsa` both define: `_crypto_slot_get`, `_crypto_lane_claim`,
    `_crypto_lane_release`, `crypto_lane_enter`, `crypto_lane_leave`, `_crypto_lane_held`,
    `_crypto_lane`, `_crypto_lane_refuse` and `_crypto_lane_alias`.
  - **Harmless:** re-diffed body by body at 3.13.15, all 23 are identical, so last-definition
    binding changes nothing.
- **`tests/tcyr/serde.tcyr`:** `json_get_int` / `json_get` → `bayan_json_get_int_by_cstr` /
  `bayan_json_get_by_cstr` (21 calls).
  - **Why:** bayan 1.11.0 deprecated the old names, which took a Str key without saying so, and
    every call warned.
  - **Same lookups:** the keys are literals, so the C-string form fits. Still 39 / 39.
- **The two stdlib layouts argonaut reads directly are unchanged.**
  - `lib/hashmap.cyr` is byte-identical to 6.7.9's.
  - `str_builder` keeps its length at +8. `lib/str.cyr` only gains JSON helpers and types the
    `Str_*` methods' parameters, and argonaut makes no method calls.
- **`src/syscall_compat.cyr` is unchanged.** 6.7.18 still wraps none of `getsockopt`, `poll`,
  `clock_gettime`, `setpgid`, `symlinkat` or `getsid`.
- **The qemu L3 helper is re-cut under 6.7.18**, with `CYRIUS_DCE=1` as `qemu/build-initramfs.sh`
  builds it. It stays 15,080 B with different bytes. Eleven vendored files in `qemu/helpers/lib/`
  change; the file set is the same.

### Audited — the 6.7.10–6.7.18 changes that alter what already-compiling code computes

cyrius's migration notes for 6.7.10 through 6.7.18 were read in full. `src/`, `tests/tcyr/`,
`tests/bcyr/`, `tests/test_header.cyr` and `qemu/helpers/` were scanned for every affected shape,
with comments and string literals stripped. Nearly every silent change in the range needs a type
annotation: narrow or typed fields, struct-typed values, `Str` methods, generics, closures,
vectors, `: stack` pairs. argonaut's only annotations are `: i64` returns, on the six `ag_sys_*`
wrappers and `_svc_name_cmp`.

| Change | Before | argonaut |
|---|---|---|
| Narrow struct fields packed at their width (6.7.10); narrow params, locals, globals and derefs narrowed (6.7.13, 6.7.16) | Every field and value a word | No narrow or typed annotation; every struct field is an untyped 8-byte field |
| `Str` methods on a literal operand (6.7.14) | `x.eq("lit")` read garbage | No method-call syntax |
| A constant-initialized global no longer re-stored at startup after an earlier `var r = f();` (6.7.14) | `f` could overwrite it | `var r = main();` is always a file's last declaration |
| Redeclared top-level `var`s: warn (6.7.12), fold to the last (6.7.16) | Silent | No duplicates in any unit |
| A value builtin as a statement is an error (6.7.17) | `load8(p);` compiled | None |
| Multi-value binds checked for arity (6.7.11) | — | The 2-name binds in `enum_parse.tcyr` and `notify_semantics.tcyr` compile unchanged |
| A redefined fn is typed by its last definition (6.7.16) | First definition | The `sakshi_*` test stubs and the sigil scaffolding are `: i64` on both sides |
| aarch64 `sys_dup2(fd, fd)` returns `fd` (6.7.15) | `-EINVAL` | `fork_exec_service` ignored the return value, and since the std-fd fix (Security) it never dup's an fd onto itself |
| bayan 1.11.1 refuses duplicate JSON keys and leading-zero numbers (6.7.18) | Accepted | Only `serde.tcyr` parses JSON, and its inputs have neither |

The DCE fixes (6.7.14, and 6.7.18's past 512 rounds) and the restored tail call (6.7.17) change code
layout only. Built under 6.7.9 and under 6.7.18, the suite gives identical per-suite counts on both
architectures, and `cyrius lint` and `cyrius fmt --check` print identical output.

### Security

| Finding | Severity | Fix |
|---|---|---|
| `fork_exec_service` closed a service's own std fd | MEDIUM | Found by this release's migration review (no audit report). Detail below |

**`fork_exec_service` closed the fd it had just set up.**
- **What it did:** the child redirects 0, 1 and 2 to `/dev/null` with `open`, `dup2`, `close`.
  When argonaut starts without one of those fds, as PID 1 does when the initramfs has no
  `/dev/console`, `open("/dev/null")` returns that fd itself. `dup2(fd, fd)` changed nothing, and
  the `close` that followed closed it.
- **What a service got:** with fd 0 closed, it started with no stdin; with fd 1 or 2 closed, no
  stdout or stderr. Its next `open()` then landed on that number, so a service that wrote to
  stdout wrote into whatever file it had just opened.
- **Fixed** (`src/process_mgmt.cyr`): an fd that is already 0, 1 or 2 is never dup'd onto itself
  and never closed. Every combination of closed std fds now leaves the service with all three on
  `/dev/null`, stdin read-only and stdout and stderr write-only.
- **Reach:**
  - **The shipped binary** spawns through this path only in the qemu harness's L3 case.
  - **kybernet** spawns every service through it, from PID 1.
  - **The condition:** the bug needs PID 1 to start without a std fd. The rating is MEDIUM
    (specific conditions) because the consequence is a service's output written into its own
    files.
- **Not affected:** `run_safe_cmd_timeout` (health-check commands) does no redirect; its child
  inherits PID 1's fds as they are.

No fix in the dependency advance crosses a security boundary in argonaut:
- **cyrius 6.7.10–6.7.18 (ledger `CYRIUS-2026-0036`–`0050`):** none is in code argonaut calls.
  - **Unused modules:** the native TLS server, async DNS, the libssl backend, `ws_server`, HPACK,
    `http_get`, PAM, `lib/regression.cyr`'s captures and `file_write_atomic`.
  - **bayan's PDF Flate guard (0045):** argonaut calls no bayan function, so DCE drops it.
  - **Not argonaut's binary:** 0039 (cyrius's CI runner), 0046 (the cyrius CLI's predictable build
    temp; it reaches a shared build host, not the binary) and 0048 (Windows).
- **sigil 3.13.13–3.13.15:** crypto lanes are a pool (CYRIUS-2026-0040).
  - **How argonaut reaches it:** argonaut is single-threaded and touches the pool only through
    `cbank()` inside Argon2, Ed25519, ML-DSA and SHA-256. `cbank()` answers the lane the thread
    holds, or 0.
  - **The new fail-stop is unreachable:** a direct EC arithmetic call with every lane held now ends
    the process with exit 70, and for PID 1 that would panic the kernel. argonaut calls no ECDSA,
    no Poly1305 stream and no EC arithmetic, so it cannot reach that path.
  - **Checked:** the `emergency_kdf` suite (125 assertions, the Argon2id path) passes.
  - **Out of the thin set:** the X.509 nameConstraints fix (CYRIUS-2026-0042).
- **patra 1.16.1–1.16.6:** failed `fdatasync`s and refused writes are now reported, and malformed
  chains and negative lengths are refused.
  - This reaches argonaut only on the `audit_persist` path, which is off by default.
  - `patra_open` now refuses before `patra_init`. `audit_ext_init` already calls `patra_init()`
    first.
- **libro 2.11.1–2.11.3:** a JSONL record that does not parse now fails verification and
  `chain_import`. argonaut calls neither the file-store readers nor `chain_import`.

### Tests

- **New: `tests/tcyr/spawn_std_fds.tcyr`** (8 assertions), the regression test for the std-fd fix.
  - **How it works:** each case forks a child, closes some of fds 0–2 in it, and spawns a service
    from there. The pre-exec hook runs in the service's process after the redirect. It checks
    that each of 0, 1 and 2 is open on `/dev/null` (same `st_dev` and `st_ino`) in the right
    mode, then exits with a code that names any bad fd.
  - **Coverage:** all eight combinations, from none closed to all three.
  - **Written first:** against the unfixed code it failed 7 / 8, each case leaving one fd closed.
- **`serde.tcyr`:** the getter migration (Changed). 42 suites / **1,670** assertions.

### Performance

The gate ran `./scripts/bench-history.sh "1.16.3-cyrius-6.7.18"` at load ~0.5. Its baseline,
**`1.16.2-baseline`, is a new label:** the same tree on 6.7.9, run on the same host minutes
before the pin moved. A 24-round A/B interleaved the two bench binaries pinned to one core.

| bench | 1.16.2 gate | 1.16.2-baseline | 1.16.3 gate | A/B medians, 6.7.9 → 6.7.18 |
|---|---:|---:|---:|---|
| resolve_order_chain_100 ⚠ | 222.046 | 210.370 | 230.147 | 227.573 → 220.561 (−3.1 %) |
| resolve_waves_chain_20 | 40.584 | 32.914 | 36.200 | 34.444 → 32.962 (−4.3 %) |
| resolve_waves_wide_20 | 15.508 | 12.358 | 15.173 | 13.855 → 13.559 (−2.1 %) |
| resolve_order_desktop | 12.249 | 11.488 | 11.152 | 12.891 → 12.328 (−4.4 %) |
| plan_shutdown_reboot | 14.280 | 13.864 | 13.862 | 15.015 → 14.486 (−3.5 %) |
| init_new_desktop | 24.837 | 24.969 | 25.086 | 25.206 → 25.270 (+0.3 %) |
| mark_all_steps_complete | 48.791 | 46.892 | 47.385 | 49.384 → 49.290 (−0.2 %) |
| audit_log_record | 4.191 | 3.947 | 3.962 | 4.200 → 4.202 (0.0 %) |
| build_boot_seq_edge | 0.600 | 0.541 | 0.717 | 0.621 → 0.669 (+0.05 µs) |

**Verdict: neutral, no regression.**
- **The A/B clears the three gate rows beyond ±2 µs:** `resolve_order_chain_100`,
  `resolve_waves_chain_20` and `resolve_waves_wide_20`. All three read faster in the A/B, and
  every A/B range overlaps. None of their paths changed. ⚠ The chain micros are noise-bound, as
  at every release since 1.15.2.
- **Sub-µs rows:** the four `build_boot_seq_*` read +0.03 to +0.06 µs (+3–8 %) in the A/B, with
  overlapping ranges. That is far inside the ±2 µs band.
- **Every other micro** is within ±0.6 µs in the A/B.
- **The std-fd fix is on no benched path.** The bench binary rebuilt with it differs from the
  gated one in 3 bytes: its segment-size fields (`.text` is 8 B shorter) and one byte at the
  end. Every instruction byte of the benched code is identical, so the gate stands as measured.

### Binary

**x86_64 448,448 → 761,960 B (+313,512).** Measured by moving one pin at a time:

| Step | Binary | `.text` | `.rodata` |
|---|---:|---:|---:|
| 1.16.2, cyrius 6.7.9 | 448,448 | 318,792 | 39,778 |
| 1.16.2 pins, cyrius 6.7.18 | 756,992 | 341,248 | 382,016 |
| + libro 2.11.3, sigil 3.13.15 | 761,960 | 344,232 | 382,342 |
| + the std-fd fix (= 1.16.3) | 761,960 | 344,384 | 382,342 |

- **+308,544 B is the 6.7.18 toolchain, and +342 KB of it is read-only data.** bayan 1.9.0, folded
  at 6.7.13, added a markdown parser. bayan's `# Requires` block now includes all seven
  `lib/unicode/` files, whose tables are top-level string `var`s (about 307 KB). DCE removes
  unreachable fns, not global initializers.
- **bayan reaches the build twice:** through argonaut's own `[deps] stdlib` entry, and through
  `sigil-mldsa`'s `include "lib/bayan.cyr"`, so dropping the stdlib entry would not help.
  argonaut's `src/` calls no bayan function.
- **Code is +25,592 B:** the toolchain's stdlib, including patra 1.16.1–1.16.6's failure-path
  checks, plus +2,984 B from the two dependency bumps and +152 B from the std-fd fix. The fix
  lands inside the page padding, so the file size does not move.
- **`.bss` (not in the file) shrinks 88,824 → 31,104 B.** Not attributed.
- **What it costs:** on disk the tables are never read. Inside an initramfs, though, the file
  itself sits in RAM. The qemu boot test still boots at `-m 128M`, and at `-m 96M` too.
- **The fix is upstream.** Either `sigil-mldsa` stops pulling the whole of bayan, or DCE drops
  unread global initializers. libro 2.11.1 measured the same growth (+283,624 B), and every
  consumer of `sigil-mldsa` carries it, kybernet included.
- **aarch64:** 1,570,488 → **2,183,024 B** (+612,536).
- **Dead-code floor:** 2,987 unreachable fns and 1,118,796 B eliminated on x86_64 (was 2,620 and
  887,483 B). On aarch64, 2,987 fns and 1,325,172 B are NOPed.
- **`cyrius capacity`:** `fn_table` 3,736 / 131,072; `string_data` 382,342 / 2,097,152.

### Verification

- **Tests:** 42 / 42 and 1,670 assertions on x86_64, and under qemu-aarch64
  (`scripts/aarch64-sweep.sh`).
- **Gates:** lint, `fmt --check` and `cyrius vet` are clean on every file CI gates. CI's
  security-pattern scan and required-files check pass locally.
- **Build:** `CYRIUS_DCE=1 cyrius build --check-lib-sync` gives 761,960 B with ELF magic intact.
  The smoke run prints `all systems nominal` on x86_64 and under qemu-aarch64.
- **qemu under KVM**, with the re-cut L3 helper:
  - the PID-1 harness passes at `-m 256M` (`m3 ok`, `l3 ok`, `done`); its L3 case spawns
    through the fixed `fork_exec_service`, and it was re-run with the fix;
  - the boot test reaches `pid1 loop ready` at `-m 256M`, `128M` and `96M`.
- **PID 1 of an unprivileged pid namespace** (`unshare -Urpf`): 0 idle wakeups in 3 s, all 300
  orphans reaped with 0 zombies left, and a clean SIGTERM shutdown. The 1.16.2 binary measures
  the same.

### Downstream: kybernet

Not rebuilt for this release. kybernet takes 1.16.3 on the same terms as 1.16.2, and the floor is
still cyrius 6.6.8.
- **The one `src/` change** is the std-fd fix in `fork_exec_service`, which kybernet spawns every
  service through. The API and the arguments are unchanged.
- **What it changes for kybernet:** a service started while kybernet's PID 1 lacks a std fd now
  gets all three on `/dev/null`.
- **When kybernet moves its own pin to 6.7.18,** it gets the bayan growth through its own
  `sigil-mldsa`, whatever argonaut version it pins.

### Documentation

A full sweep for stale information, plus a roadmap reorganised into pinned releases. The sweep
changes no code: its only `src/` and `tests/` edits are comments. Under 6.7.9 the DCE binary was
byte-identical to 1.16.2's (448,448 B).

**Roadmap** (`docs/development/roadmap.md`): remaining work is pinned to releases.
- **1.17.0:** the announced removals, and a remove-or-wire decision on inert helpers. The sweep
  also planned the next cyrius pin there; this release took it instead.
- **1.17.1:** `0 - N` → `-N`, alone.
- **1.17.2:** CI and doc-tree conformance.
- **1.18.0:** pidfd identity, and health-check commands under the pre-exec hook.
- **Gated:** items that wait on someone else.

The old "Security enforcement" section planned for argonaut to apply seccomp / Landlock /
capabilities itself. 1.9.0 had already decided against that, so it is replaced by a
standing rule.

**New: ADR-013**, "Service policy is enforced by the consumer, through a pre-exec hook".
It records the 1.9.0 decision, which until now lived only in CHANGELOG [1.9.0].
ADR-010 and ADR-011 are marked superseded by it.

**Corrected claims** (each checked against the tree):
- **Enforcement:** "argonaut enforces seccomp / Landlock / capabilities" was wrong in
  README, SECURITY.md, `docs/security/posture.md`, `docs/standards/compliance.md` and
  ADR-011. "Nothing can confine services" was wrong in CLAUDE.md, state.md and
  feature-gaps.md. Both now read: argonaut does not enforce; kybernet does, through
  argonaut's fail-closed pre-exec hook; with no hook, services run as root.
- **Features documented as implemented that are not:** log rotation, socket
  activation, env-file loading, applied rlimits, and `RELOADING` / `STOPPING` handling
  (`docs/architecture/feature-gaps.md`, `posture.md`).
- **Functions that do not exist:**
  - in `posture.md`: `exec_argv`, `register_service`, `create_service_from_request`,
    `spawn_process`, `enable_credentials`, `secure_defaults`;
  - in the quickstart: `restart_config_new`, `edge_config_new`;
  - in ADR-012: `ServiceCreateRequest`.
- **Quickstart snippets that were wrong:** a shutdown-step offset (+8 is the action;
  the description is +0), and start order taken from hash-map order. The snippets also
  missed that the default audit chain streams, so `chain_query` and
  `audit_log_verify` see nothing.
- **"The library makes no syscalls"** (ADR-001, ADR-006, ADR-010, posture,
  compliance), and **"the toolchain translates x86 syscall numbers, no source changes
  needed"** (note 001, `ci.yml`). Both contradict 1.13.1.
- **Stale versions, sizes and counts:** libro 1.0.3, sakshi_full 0.7.0, cyrius 3.9.8+,
  `.cyrius-toolchain`, `cyrius.toml`, "378 KB", "607 / 868 assertions", and the
  supported-versions table.
- **compliance.md:** overclaims withdrawn. SLSA 3 "Full", a coverage step that does not
  exist, AU-3 record fields, and the shutdown residual-information controls (only `sync`
  runs).
- **CLAUDE.md:**
  - `docs/adr/` → `docs/adrs/`; the missing `docs/examples/` dropped;
  - `--check-lib-sync` added to the release-build commands;
  - `cc5` → `cycc`;
  - `constant_time_eq_str` is libro's, not sigil's;
  - the retired 4,096 / 1,024 compiler caps replaced by `cyrius capacity`;
  - the "release hook" that does not exist;
  - the actual CI and release job order.
- **Rewritten whole:** README, SECURITY.md, CONTRIBUTING.md, the quickstart,
  `docs/security/posture.md`, `docs/standards/compliance.md`,
  `docs/architecture/overview.md` and `feature-gaps.md`.
- **state.md trimmed:** the Version section had grown 480 lines of per-release history
  (every entry is in this file). The older bench snapshots are in `bench-history.csv`.

**Closed:**
- **`docs/issues/cc3-readfile-cap.md`:** fixed upstream by cc3 3.6.2; both regression
  tests still pass.
- **`docs/development/issues/2026-05-11-edgebootconfig-deployment-paths.md`:**
  withdrawn by kybernet at 1.5.7. `execute_edge_boot` has always taken the device paths
  as parameters.

Both are kept as historical records.

**Not changed:** CI behaviour and scripts. The sweep found that CI's bench step runs a
bash script under `sh` (dash) and silently records nothing, and that `scripts/version.sh`
edits a `Cargo.toml` that no longer exists. Both are pinned to roadmap 1.17.2.

## [1.16.2] — 2026-10-14

**The 2026-10-14 audit's deferred findings, repaired.** The fixes:
- an ordered, wave-by-wave shutdown;
- an Argon2id emergency-shell credential, with authentication required by default;
- health results audited on transitions plus an hourly heartbeat;
- native, symlink-safe tmpfiles;
- the unauthenticated notify receive deprecated;
- two unit-generation holes closed;
- an architecture note on the TPM key-release policy.

Repairing them turned up two more defects, both fixed: descriptors passed over the notify
socket leaked into PID 1, and a restart refused at the limit left no audit record. 41
suites and 1,662 assertions pass, 0 failures, on x86_64 and under qemu-aarch64. The bench
gate is neutral. The user chose the four policy questions on 2026-10-14: the KDF format,
the emergency-shell default, the health-audit policy, and the TPM handling.

### Security

| Finding (2026-10-14 audit unless noted) | Severity | Fix |
|---|---|---|
| Emergency-shell credential (roadmap KDF item) | LOW | It was an unsalted single-round SHA-256 digest; a v1 **Argon2id** record is now verified (below) |
| Emergency shell open by default | LOW | `emergency_shell_default()` sets `require_auth = 1` and has no credential, so it **denies until one is set** |
| C-8 shutdown order | LOW | `init_stop_all` stopped everything at once; it now stops dependents first, wave by wave (below) |
| `notify_try_recv` / `notify_drain` | LOW | These parsed truncated datagrams and skip sender authentication. They now use `recvmsg`, drop truncated datagrams, pass no control buffer (so no descriptor can be installed), and are `#deprecated`, with removal planned for 1.17.0 |
| Unit generation | LOW | `WatchdogSec=` was emitted under `Type=simple`; an ExecStart binary starting `-@:+!` was read as a systemd prefix |
| tmpfiles via external commands | LOW | Parent-path symlinks were followed as root; the new `tmpfiles_apply` never follows one |
| **New:** fds passed to PID 1 | LOW | On a notify socket without `SO_PASSCRED` (a consumer's own socket; `notify_bind` always sets it), a sender's `SCM_RIGHTS` descriptors were installed in PID 1 and never closed, one leak per datagram. Every passed descriptor is now closed before the verdict |
| **New:** restart limit unaudited | LOW | A restart refused at `max_restarts` left only a sakshi warning. It is now an `EVT_RESTART_LIMIT` ("RestartLimitReached", error) record |
| CVE-2026-32606 class (TPM key release) | — | Documented in `docs/architecture/005-edge-boot-tpm-key-policy.md`, with no code change (the user's decision). argonaut has no TPM code; the policy is kybernet's enrolment |

### Added

- **`init_execute_shutdown(init, timeout_ms)`** stops managed services in reverse dependency
  waves.
  - Each wave's live members (RUNNING / STARTING) are SIGTERMed together, then reaped against
    one wave deadline.
  - Stragglers get SIGKILL to the process group (KillMode=mixed) and up to 500 ms to be
    reaped.
  - Every member then ends STOPPED with pid 0, with its proc-table entry removed. Its
    record goes through the persist-aware audit path: TimeoutKilled after a SIGKILL,
    otherwise Stopped. A process that died of the SIGTERM it was sent counts as a clean
    stop, as in systemd's default `SuccessExitStatus`.
  - **One budget is shared:** each wave gets the remaining time divided by the number of live
    waves left, so the lowest waves (databases) get the most. The worst case is `timeout_ms`
    plus 500 ms for each wave that needed a SIGKILL.
  - A dependency cycle stops everything as one wave.
  - It ends with a `proc_table_stop_all` sweep for tracked-but-unmanaged pids and an audit
    flush.
  - The 1.16.1 B-7 rule holds: a pid that is not our child, or any pid ≤ 1, is never
    signalled.
- **The v1 Argon2id emergency credential**, in kybernet's and agnostic's format:
  `v1$<t>$<m>$<p>$<salt-hex>$<tag-hex>`.
  - **New API:** `emergency_cred_kind(h)` (`ECRED_NONE` / `LEGACY` / `ARGON2ID` /
    `INVALID`), `emergency_cred_parse(h, out)`, and `emergency_auth_arena_live()` /
    `_peak()`.
  - **kybernet's bounds**, rejected rather than clamped: t 1..8, m 8,192..65,536 KiB, p = 1,
    m·t ≤ 131,072, salt 16..64 B, tag 32..64 B.
  - **No fallback:** a malformed `v1$` record is INVALID and never falls back to legacy.
  - **The Argon2 arena is a private `mmap`, unmapped before the verdict.** After sigil's
    one-time setup (≤ 4,320 B on the first call in the process), a verification grows PID 1's
    arena by 0 bytes.
  - A verification costs 54 ms at the floor (m = 8 MiB, t = 1; kybernet's x86_64
    measurement) and 232 ms at kybernet's default. At the m·t cap it takes roughly 800 ms
    (extrapolated) and maps up to 64 MiB temporarily. If the mapping fails, access is
    denied.
- **`tmpfiles_apply(entries)` / `tmpfiles_apply_entry(entry)`:** native tmpfiles that never
  follow a symlink anywhere in the path.
  - **Walk:** from `/`, one `openat(O_PATH|O_DIRECTORY|O_NOFOLLOW)` per component.
  - **Directories:** `mkdirat`, then `fchown` / `fchmod` on an `O_NOFOLLOW` fd.
  - **Symlinks:** created with `symlinkat`. An existing symlink is replaced atomically through
    a temporary link and `renameat`; a file or directory at the path is never replaced.
  - **Devices:** `mknodat`. The node's dev/ino is checked by fd before its owner and mode are
    set.
  - **Missing parents** are created for directory entries only.
  - It keeps going after a failed entry and returns the number of failures.
  - `generate_tmpfile_commands` is unchanged.
- **`ag_sys_symlinkat`** (x86_64 266 / aarch64 36). It runs as `symlinkat(...) = 0` under
  `qemu-x86_64 -strace` and `qemu-aarch64 -strace`.
- **`EVT_RESTART_LIMIT`**, appended to `ServiceEventType`; no existing value shifts.
- **Health-audit policy:** `HEALTH_AUDIT_HEARTBEAT_MS = 3600000`, plus two ManagedService
  fields, `health_rec` and `health_rec_at` (the struct grows from 56 to 72 bytes; only
  `managed_svc_new` allocates it).
- **`docs/architecture/005-edge-boot-tpm-key-policy.md`**, cross-linked from ADR-004. The numbers 003 and 004 were
  retired at 1.8.5 and are not reused.
- **Dependency:** a `[deps.sigil]` block, tag 3.13.12 (libro's pin). It lists libro's four
  thin files plus `dist/sigil-argon2.cyr`. The argon2 bundle repeats 14 scaffolding functions
  that `sigil-mldsa` also defines. Compared body by body at 3.13.12, all 14 are identical, so
  binding to the last definition changes nothing. Each build prints 14 `duplicate fn`
  warnings, as kybernet's does.

### Changed

- **`init_stop_all`** keeps its signature and now runs the ordered shutdown, so kybernet
  gets dependency order without a code change. Its result vec comes back in stop order, and
  a signalled exit reads 128+signal instead of -1.
- **Health checks are audited only on change.** A result is recorded when it is the first
  since a (re)start, when it differs from the last recorded result (pass↔fail), or when it is
  a pass at least one hour after that service's last health record. Repeated failures are not
  re-recorded; the restart and give-up actions they trigger are.
- **`emergency_shell_default()`** has `require_auth = 1`. kybernet's runtime is
  unaffected: `drop_to_emergency` starts from this default but overwrites both
  `require_auth` (+24) and the credential (+32) from its own config. Two assertions in
  kybernet's `test_emergency_auth` do pin the old open default (below).
- **`verify_emergency_auth`:**
  - It classifies the credential first.
  - A null config or null password is denied; before, either crashed PID 1.
  - The legacy path (exactly 64 **lowercase** hex digits) is byte-for-byte the old code,
    because kybernet's legacy arm calls it. An uppercase digest was always denied and now
    classifies INVALID.
- **`generate_unit`:**
  - `WatchdogSec=` is emitted only for `SVC_NOTIFY`, from `watchdog_ms`; a health check
    alone no longer produces it.
  - It returns **0** when the binary is not an absolute path.
- **`notify_drain`** carries on past an empty or truncated datagram.

### Tests

**Three new suites.** Each was run against the unmodified code before its fixes; the
counts that failed then are:

| Suite | Assertions | Failed before the fix |
|---|---:|---|
| `emergency_kdf` | 125 | 63, then a SIGSEGV on the null config |
| `shutdown_audit` | 82 | 40, plus the 2 restart-limit assertions |
| `deferred_fixes` | 116 | 37, plus the SCM_RIGHTS leak |

**Existing tests changed on purpose:**
- `lifecycle`, `modules_a` and `security`: the closed emergency-shell default.
- `api_a`: WatchdogSec now on an `SVC_NOTIFY` service.
- `notify` and `harden_net`: round trips through the authenticated receive.

### Performance

The gate ran `./scripts/bench-history.sh "1.16.2-deferred-fixes"` against
`1.16.1-audit-bench-streaming`. A 24-round interleaved A/B of the 1.16.1 tag and 1.16.2,
pinned to one core, ran alongside it.

**Verdict: neutral, no regression.**
- `generate_unit` is faster: 4.381 → 3.910 µs (−10.8 %).
- `resolve_order_chain_100` reads +3.4 µs (+1.5 %), with fully overlapping ranges: it is
  noise-bound, as at every release.
- In the single gate row, three micros read beyond the ±2 µs band, and the A/B clears all
  three. No code on any of their paths changed in 1.16.2:

  | Micro | Gate row | A/B |
  |---|---:|---:|
  | `resolve_waves_chain_20` | +11.4 µs | −0.5 µs (−1.6 %), near-identical ranges |
  | `resolve_order_chain_10` | +2.9 µs | +0.4 µs |
  | `resolve_waves_wide_20` | +2.8 µs | +0.3 µs |
- Every other micro moves by less than 1.2 µs (the largest is `resolve_order_chain_50`,
  +1.18 µs, with overlapping ranges), inside the ±2 µs noise band.

**Binary size:** x86_64 443,848 → **448,448 B** (+4,600, of which +4,296 is the argon2
bundle's scaffolding before any argonaut code changes); aarch64 1,569,992 → **1,570,488 B**.

### Verification

- **Tests:** 41 suites, **1,662 assertions, 0 failures**, on x86_64 and under qemu-aarch64.
  Test builds add two deliberate deprecation warnings (`notify_try_recv` / `notify_drain`)
  and the 14 sigil duplicates.
- **Gates:** lint, `fmt --check` and `cyrius vet` are clean. `cyrius deps --verify` passes
  61 / 61 (`lib/sigil-argon2.cyr` is the new leaf). The `--check-lib-sync` DCE build gives
  448,448 B.
- **Syscall traces:** every `sendto`, `fcntl` and `poll` line recorded under `qemu -strace`
  is identical to 1.16.1, on both architectures.
- **PID 1:** the qemu harness and boot test at `-m 256M` pass. As PID 1 of a pid namespace,
  argonaut has 0 idle wakeups, reaps 300 orphans with 0 zombies, and shuts down cleanly on
  SIGTERM.

### Downstream: kybernet

Not rebuilt here; kybernet's update is separate work. What it would notice:
- Its `init_stop_all` call now stops dependents first and leaves every service STOPPED.
- Its health tick writes far fewer audit records.
- Its own emergency credential code is unaffected, and its legacy arm still calls the
  unchanged legacy path.
- **Its unit suite will fail two assertions until updated.** `src/test.cyr:1391-1393`
  (`test_emergency_auth`) asserts that `emergency_shell_default()` has `require_auth` 0
  and grants "anything". Both now read the closed default. Its production path, which
  overwrites both fields, is unaffected.

Two open items are on its side: enrolling TPM keys by architecture note 005, and moving off
`notify_try_recv` / `notify_drain` before 1.17.0 if it uses them. It does not; it has its
own receiver.

## [1.16.1] — 2026-10-14

**A hardening and optimization pass. 13 MEDIUM and 18 LOW findings are fixed, each MEDIUM
behind a test that failed first. `ag_sys_poll` now issues ppoll through the stdlib. The
PID-1 loop no longer wakes while idle, and dependency resolution is up to twice as fast.**

- **Audit report:** `docs/audit/2026-10-14-audit.md` (0 CRITICAL / 0 HIGH / 13 MEDIUM /
  18 LOW fixed; 6 LOW and 1 PERF deferred to the roadmap).
- **Tests:** 38 suites and 1,336 assertions, 0 failures, on x86_64 and under qemu-aarch64.
- **Bench gate:** a win; nothing slows down beyond the ±2 µs band.
- Toolchain and dependencies are unchanged (cyrius 6.7.9, libro 2.11.0).

### Security

All 13 MEDIUM findings are in the audit report, with the evidence for each. The reachability
tags mean:
- **kybernet:** reached through kybernet's PID-1 reactor and its config.
- **library:** no in-tree or kybernet caller.

| Id | Reach | Defect | Fix |
|---|---|---|---|
| A-1 | kybernet | The HTTP check's timeout was per read: a peer dripping one byte at a time held a 200 ms check for 2.25 s, and it then reported **passed** | One deadline per check |
| A-2 | kybernet | A timed-out health command's grandchildren (curl, psql) kept running and piled up under PID 1 | The child leads a process group, and the whole group is killed |
| A-3 | kybernet | The `/etc/hosts` lookup allocated on every probe (9.6 KB per call on a 200-line file) | No allocation |
| B-1 | kybernet | The PID-file reader followed symlinks (so argonaut adopted, and later killed, another daemon's pid), blocked PID 1 on a FIFO, and parsed `"12 junk 34"` as 1234. CVE-2018-16888 class | `O_NOFOLLOW` / `O_NONBLOCK`, regular files only, strict 2..2³¹−1 parse |
| B-2 | library | Unit-file injection survived 2026-08-24 MEDIUM-7, through Environment keys, `"` in values, spaces in dependencies, `%` specifiers and a lone `;` | Each setting gets its own escape; invalid keys are dropped |
| B-3 | library | tmpfiles modes were written in decimal but read as octal: 0o660 became `chmod 432` (other-writable) | Octal rendering |
| B-5 | library | Edge-boot tmpfs mounts left `/var/run` and `/var/log` world-writable, and none set `nodev` | `mode=0755` / `1777`, `nodev` |
| C-1 | kybernet | A STARTING service could not be stopped, and restarting it ran a second copy | STARTING→STOPPING is valid; starts are refused unless STOPPED / FAILED |
| C-2 | kybernet | The restart limit was a lifetime budget, so a monthly crash eventually gave up for good | The count resets after a 10 s stable run |
| C-3 | kybernet | Watchdog and health deadlines used the wall clock: an NTP step forward killed every watchdogged service | Monotonic clock |
| C-4 | kybernet | Oneshot and forking starts blocked in `waitpid` with no bound, so a hung oneshot wedged PID 1 | 90 s start timeout, then the group is killed |
| C-5 | library | Persistent audit broke its own chain, so the next boot silently fell back to in-memory | Every lifecycle record is persisted |
| C-6 | kybernet | `init_poll_health` allocated about 232 B per tick | Reused vecs |

**The LOW fixes** are tabulated in the audit report:
- **Health checks:** CR/LF in the URL path (CVE-2025-60876 class); unbounded `timeout ≤ 0`;
  unchecked ports.
- **Notify:** the socket wasn't close-on-exec; `MSG_TRUNC` datagrams were parsed and
  `MAINPID` was unvalidated; Str-view paths were unlinked wrongly.
- **tmpfiles:** commands followed symlinks.
- **Edge boot:** LUKS and verity failed open.
- **Process stop:** `process_stop` signalled pids that were no longer its child.
- **`spawn_service`:** it crashed on every call.
- **Service environment:** a service could not override PATH.
- **LUKS mapper names:** names beginning with `-` were accepted.
- **Init bookkeeping:** stale proc-table entries; leaked sakshi spans; duplicate watchdog
  kills; a notify drain that never promoted READY=1.
- **The shipped binary (C-9):**
  - PID 1 no longer returns, which panicked the kernel, if `signalfd` fails.
  - It runs `sync()` before poweroff.
  - Ctrl-Alt-Del now reaches PID 1 as SIGINT and reboots cleanly, instead of a kernel hard
    reboot with no sync.

**Known-CVE sweep, 2025–2026** (table in the audit report): three classes apply to argonaut
and are fixed above.
- CVE-2026-15060 / -15059: a PID taken from an untrusted source is signalled → B-1.
- CVE-2026-40225: a newline injects a key=value directive → B-2.
- CVE-2025-60876: CR/LF in an HTTP request target → A-5.

None of the other systemd advisories of the period apply.

### Breaking (behaviour)

A consumer that uses these APIs will see the changes below. kybernet is the only known
consumer, and the notes say where it is affected. Taking 1.16.1 still needs cyrius ≥ 6.6.8,
as 1.16.0 did.

- **`init_start_service` refuses a STARTING, RUNNING or STOPPING service** (it returns -1,
  writes no record and forks nothing). Before, it forked another copy. **Migration:** stop
  the service first, or call `init_restart_service`, which now stops a STARTING service
  before starting it again.
- **Oneshot and forking starts time out after 90 s by default.** **Migration:** a consumer
  with a legitimately longer start calls `argonaut_set_start_timeout_ms(ms)`; `≤ 0` restores
  the default.
- **Restart counts reset after a stable run of 10 s or more** (`RESTART_STABLE_MS`). A crash
  after a long run is restarted with the base backoff delay instead of giving up. A crash
  loop still gives up at `max_restarts`.
- **`init_poll_health`'s returned vec is reused**, valid until the next call. kybernet
  consumes it immediately, which is safe.
- **`last_hc`, `last_notify`, `started_at` and the init's boot start/complete times are
  monotonic milliseconds.** None of them is exported, and kybernet reads none of them.
- **Health checks:**
  - An HTTP check never runs past its timeout. A status line still unfinished when it
    expires is a failure ("HTTP response timeout").
  - A TCP or HTTP timeout `≤ 0` means 2000 ms. Before, -1 meant no limit.
  - New failure messages: "TCP check: port out of range", "HTTP check: invalid port",
    "HTTP check: path has invalid byte". URLs with spaces must be percent-encoded.
  - Result messages and type labels are shared constant Strs.
- **`read_pid_file_safe`** refuses symlinks, FIFOs and anything but a regular file, and
  accepts only digits with one optional trailing newline, valued 2..2147483647.
- **`run_safe_cmd_timeout` children lead their own process group.**
- **`process_stop` / `proc_table_stop_all`** return -1 without signalling a pid that is no
  longer their child. `process_stop(pid ≤ 0)` returns -1; before, it sent `kill(0)` or
  `kill(-1)`.
- **Service environment:** a key the service defines suppresses argonaut's default for that
  key (PATH, or anything from `argonaut_set_extra_env`). New `build_service_envp(svc_def)`.
- **`generate_unit`:**
  - `SVC_SIMPLE` renders `Type=simple`, not `Type=notify`.
  - `%` is doubled in every value; `$` is doubled only on the Exec line.
  - Env keys outside `[A-Za-z_][A-Za-z0-9_]*` are dropped.
  - Dependency names use the unit-filename sanitiser (`getty@tty1` → `getty_tty1.service`,
    the same name argonaut gives that service's own unit file).
  - `sanitize_unit_value` no longer doubles `$`.
- **tmpfiles: the mode field is the mode's numeric value. 0o755 is stored as 493.** It is
  now rendered in octal. ⚠ **Migration:** a consumer that stored the decimal number 755,
  as some old tests did, now gets mode 0o1363. Store 493. There is no in-tree or kybernet
  caller.
- **Edge boot:**
  - The four tmpfs option strings now include `mode=` and `nodev`.
  - `luks_unlocked` and the fleet's `luks_active` are 0 when LUKS is disabled.
  - LUKS enabled with no device, or incomplete dm-verity inputs, record an error.
  - cryptsetup argv puts `--` before positionals; mapper names may not begin with `-`.
- **`notify_bind`** returns -1 for an empty path, a path over 107 bytes, or a failed
  `SO_PASSCRED`. `send_notify` refuses paths over 107 bytes. Datagrams over 1024 bytes are
  dropped, and an invalid `MAINPID` leaves `main_pid` 0.
- **`spawn_service`** is `#deprecated` and forwards to `fork_exec_service`, so it returns
  the child pid as documented. It used to crash.
- **The shipped `/sbin/init`:** SIGINT (Ctrl-Alt-Del) **reboots**; SIGTERM still powers off.

### Added

- `ag_sys_setpgid(pid, pgid)` (x86_64 109 / aarch64 154, verified under `qemu -strace` on
  both).
- `argonaut_set_start_timeout_ms` / `argonaut_start_timeout_ms`, and the
  `DEFAULT_START_TIMEOUT_MS` and `RESTART_STABLE_MS` constants.
- `build_service_envp`, `audit_log_record_str`, `tmpfile_mode_octal`, `parse_ipv4_span` and
  `hosts_scan`.
- `docs/audit/2026-10-14-audit.md`.

### Changed

- **`ag_sys_poll` issues the stdlib's `sys_ppoll`** (cyrius 6.7.9+). Its signature is
  unchanged.
  - It converts milliseconds to a timespec itself: a negative timeout is a NULL timespec.
  - Before, it issued x86 `poll` (7) on both architectures and relied on the aarch64
    translation to turn it into ppoll.
  - `tests/tcyr/poll_ms.tcyr` (15 assertions) pins the contract on both architectures and
    passed before and after the change: ready data returns at once, a zero timeout returns
    at once, an idle wait lasts as long as asked (including past one second), and a
    negative timeout means no limit.
  - Under `qemu -strace` the aarch64 trace is unchanged, and on x86_64 `poll(fd,1,ms)`
    became `ppoll(fd,1,ts,NULL)` with the same results.
- **One dependency resolver.** `resolve_service_order` and `resolve_service_waves` share
  `_svc_kahn_levels`, a level-synchronous Kahn's pass, so ADR 008's accepted duplication is
  gone (amendment added). The output is unchanged; `resolve_order.tcyr` passes as it did.
- **The PID-1 loop** (`src/main.cyr`, the shipped binary):
  - It blocks in poll on the signalfd instead of sleeping 100 ms per tick, so it never wakes
    while idle and handles SIGCHLD / SIGTERM at once.
  - A sweep that comes back full (256 orphans) is repeated before blocking, because
    coalesced SIGCHLDs announce no more.
  - It runs `sync()` before poweroff or reboot.
  - Ctrl-Alt-Del is turned off at the kernel (`reboot(CAD_OFF)`), so it arrives as SIGINT.
  - If `signalfd` fails it falls back to a reap-only loop instead of returning.
  - Measured as PID 1 of an unprivileged pid namespace (`unshare -Urpf`): 0 idle wakeups in
    3 s (was about 10/s); 300 simultaneous orphans reaped, 0 zombies; SIGTERM shuts down
    cleanly.
- **`scripts/bench-history.sh`** stops parsing at `=== Summary ===`, so each label records
  29 rows, not 58. This fixes the duplicate-row defect open since 1.8.3.
- **The `audit_log_record` bench** (`src/bench_main.cyr`, `tests/bcyr/argonaut.bcyr`)
  measures the streaming chain init uses, and records once before its heap mark.
  - Every iteration rewinds the heap. A retaining chain's entry storage, and audit.cyr's
    lazily built Strs, were allocated past the mark and overwritten, and only allocation
    order kept that from crashing.
  - Its numbers do not compare with earlier rows; `1.16.1-audit-bench-streaming` is the
    first row with the fixed bench.
- **`docs/guides/quickstart.md`:** the example loop slept with `syscall(35, …)`, a raw x86
  `nanosleep` that is `unlinkat` on aarch64. It now calls `sleep_ms`.
- **Code style:** every `break` inside a loop that declares `var`, in the files this pass
  touched, is converted to the flag style CLAUDE.md requires.

### Performance

The gate ran `./scripts/bench-history.sh "1.16.1-hardening"` against `1.16.0-cyrius-6.7.9`
on a quiet host (load 0.4). A 24-round interleaved A/B of the 1.16.0 tag against 1.16.1,
pinned to one core, gives these medians:

| bench | 1.16.0 | 1.16.1 | Δ | why |
|---|---:|---:|---:|---|
| **resolve_waves_chain_20** | 63.931 | **32.732** | **−48.8 %** | P-1: no per-wave `map_keys` |
| **resolve_waves_desktop** | 15.148 | **12.006** | **−20.7 %** | P-1 |
| resolve_waves_wide_20 | 14.972 | 12.913 | −13.8 % | P-1 (more than recovers 1.15.6's sort cost) |
| **stats_desktop** | 1.375 | **0.287** | **−79.1 %** | P-2: in-place map walk |
| plan_runlevel_switch | 5.499 | 4.026 | −26.8 % | P-2 |
| plan_shutdown_reboot / _poweroff | 15.206 / 15.335 | 14.041 / 13.834 | −7.7 / −9.8 % | P-2 |
| generate_unit | 4.892 | 4.162 | −14.9 % | `str_builder_putc` escapes |
| resolve_order_chain_50 / _100 | 106.698 / 217.255 | 100.678 / 211.858 | −5.6 / −2.5 % | noise-bound; no claim |
| init_new_desktop | 24.991 | 24.885 | −0.4 % | |
| audit_log_record | 4.268 | 4.298 | +0.7 % | |
| generate_tmpfile_cmds_20 | 12.417 | 13.468 | **+1.051** | octal formatting and the extra `-h` argument |
| mark_all_steps_complete | 46.356 | 47.880 | **+1.524** | two monotonic clock reads per init (C-3) |

**Verdict: win, no regression.** Every micro is within ±2 µs of 1.16.0 or faster. The two
that read slower are inside the band and are the cost of B-3/B-4 and C-3. The gate rows
agree, including `resolve_waves_chain_20` 56.682 → 30.352 µs and `stats_desktop` 1.449 →
0.205 µs.

**Allocation per call:**
- An HTTP check that passes: 416 → 48 B.
- A TCP check: 80 → 48 B.
- A hosts lookup: 32–9,600 → 0 B.
- A bare-name command check: 272 → 0 B beyond the result.
- `init_poll_health`: 232 → 0 B beyond the probe's own result.
- `notify_parse` of `WATCHDOG=1`: 648 → 536 B.
- `init_stats`: 200 → 48 B.

**Binary size:** x86_64 434,600 → **443,848 B** (+9,248; 2,544 unreachable fns, 845,564 B
eliminated); aarch64 1,503,424 → **1,569,992 B** (+66,568). aarch64 DCE fills dead code with
NOPs rather than compacting, so every new function shows in full.

### Tests

- **`tests/tcyr/harden_net.tcyr`**, 98 assertions, 44 failing before the fixes.
- **`tests/tcyr/harden_proc.tcyr`**, 106 assertions; 56 of the 96 written before the fixes
  failed. The 10 written afterwards cover B-10's new function.
- **`tests/tcyr/harden_core.tcyr`**, 99 assertions, 40 failing before the fixes.
- **`tests/tcyr/poll_ms.tcyr`**, 15 assertions; a behaviour pin that passed before and after.
- **`health_exec.tcyr`** gains a bare-name zero-allocation case, which failed before the fix
  at 272 B per call.
- **Existing tests changed on purpose:**
  - `modules_b` and `api_a`: decimal 755 → 493; `Type=simple`.
  - `audit_findings`: MEDIUM-7's dependency now goes through the unit-name sanitiser.
  - `edge_exec`: LUKS disabled → `luks_unlocked` 0.
  - `health_due` and `notify_semantics`: stamp `monotonic_ms()`.
- **Test-first:** every MEDIUM's tests were run against the pre-fix code and failed there.
  The per-finding counts are in the audit report.

### Verification

- **Tests:** 38 suites, **1,336 assertions, 0 failures**, on x86_64 and under qemu-aarch64.
  Test builds add one warning kind, the deliberate `spawn_service` deprecation warning in
  `harden_proc`.
- **Gates:** lint, `fmt --check` and `cyrius vet` are clean on every file CI gates.
  `cyrius deps --verify` passes 60 / 60, and the `--check-lib-sync` DCE build gives
  443,848 B.
- **Syscall traces:** every `sendto`, `fcntl` and `poll` line recorded under `qemu -strace`
  in six suites is identical before and after the hardening patches, on both architectures.
- **qemu PID-1 harness under KVM at `-m 256M`:** M3, L3 and the boot test pass.
- **Version:** `VERSION` reads 1.16.1.

### Downstream: kybernet

kybernet still pins argonaut 1.15.4 on cyrius 6.6.6; updating it is separate work. When it
takes 1.16.x it needs cyrius ≥ 6.6.8 (1.16.0), and it should review the Breaking
(behaviour) list above. The items that touch its paths:
- the start refusal and the restart of a STARTING service;
- the 90 s start timeout;
- the restart-count window;
- the reused `init_poll_health` result;
- the bounded HTTP check;
- the strict PID-file reader.

C-8 matters too: kybernet builds `init_plan_shutdown` but then calls `init_stop_all`, which
ignores the plan's order. An ordered stop is on the roadmap.

## [1.16.0] — 2026-10-14

**Toolchain cyrius 6.6.20 → 6.7.9 and libro 2.10.8 → 2.11.0. `fcntl` moves onto the stdlib, and
1.15.6's deprecated `ag_sys_sendto` forwarder is removed.** The toolchain bump itself needed no
source change. 34 suites / 1,017 assertions, 0 failures, on x86_64 and under qemu-aarch64. Bench
gate win / neutral, no regression. **Breaking** for a consumer that compiles argonaut's `src/` on a
cyrius older than 6.6.8, or that calls either removed wrapper.

| | 1.15.6 | 1.16.0 | via |
|---|---|---|---|
| cyrius | 6.6.20 | **6.7.9** | `[package].cyrius` |
| libro | 2.10.8 | **2.11.0** | `[deps.libro]` |
| sigil | 3.13.10 | **3.13.12** | libro's pin |
| patra | 1.15.2 | **1.16.0** | stdlib fold (and libro's pin) |
| sakshi | 2.5.7 | **2.5.8** | stdlib fold |

### Breaking

- **A consumer that compiles argonaut's `src/` needs cyrius 6.6.8 or later.** `src/notify.cyr` and
  `src/health.cyr` call the stdlib's `sys_fcntl`, which first ships in 6.6.8. Under 6.6.6 the build
  fails with `undefined function 'sys_fcntl'`, measured with kybernet (see Downstream).
  **Migration:** move the consumer's `cyrius` pin to 6.7.9, or at least 6.6.8, in the same change
  that takes this release.
- **`ag_sys_fcntl` and `ag_sys_sendto` are removed** from `src/syscall_compat.cyr`. **Migration:**
  call `sys_fcntl(fd, cmd, arg)` and `sys_sendto(fd, buf, len, flags, addr, addrlen)` instead. The
  arguments and the syscalls are the same. Neither argonaut nor kybernet calls the old names.

### Changed

- **`[package].cyrius` `6.6.20` → `6.7.9`** in `cyrius.cyml` and `qemu/helpers/cyrius.cyml`.
- **`[deps.libro]` `2.10.8` → `2.11.0`.** Every resolved library equals its upstream release
  byte-for-byte:
  - `lib/libro.cyr` is libro 2.11.0's `dist/libro.cyr`.
  - The four `lib/sigil*.cyr` files are sigil 3.13.12's. libro's notes record that this thin set
    differs from 3.13.11 (6.7.9's fold) only in the version header.
  - `lib/patra.cyr` is patra 1.16.0's `dist/`.
  - `lib/sakshi.cyr` is sakshi 2.5.8's.
- **The toolchain bump needed no source change.** The main build, the 34 test builds and both bench
  builds print exactly the warnings they printed under 6.6.20.
- **`cyrius.lock`, regenerated from scratch:** both it and `lib/` were deleted before `cyrius deps`.
  It has 60 entries, the same leaf set as 1.15.6, with 40 leaves changing content. The 3 commit
  pins are libro 2.11.0, patra 1.16.0 and sigil 3.13.12, and the lock ends with `cyrius 6.7.9`. A
  fresh copy of the tree resolves the same lock and builds a byte-identical binary.
- **The four `fcntl` call sites call `sys_fcntl`.** That is `notify_bind`'s `F_SETFL O_NONBLOCK` and
  the three in the TCP / HTTP health check. Verified as `src/syscall_compat.cyr` requires: the
  `notify`, `notify_semantics`, `audit_findings` and `health_exec` suites, built for x86_64 and
  aarch64 and run under `qemu-x86_64 -strace` / `qemu-aarch64 -strace`, record identical `sendto`
  and `fcntl` lines before and after the change. Those lines are also identical to 1.15.6's under
  6.6.20.
- **`src/syscall_compat.cyr` now covers only real gaps:** `getsockopt`, `poll`, `clock_gettime` and
  `getsid`. The stdlib still wraps none of them.
- **The qemu L3 helper is re-cut under 6.7.9**, 15,064 → 15,080 B. Eleven vendored files in
  `qemu/helpers/lib/` change; the file set is the same.
- **CLAUDE.md:** the reserved-word rules name `trait`, `const`, `true`, `false`, `do` and `dyn`
  alongside `match`. A new note says `!` has been a real operator since 6.7.3.

### Audited — the 6.7.x changes that alter what already-compiling code computes

A green suite proves nothing about these. So `src/`, `tests/tcyr/`, `tests/bcyr/` and
`tests/test_header.cyr` were scanned for every affected shape, with comments and string literals
stripped:

| Change | Before | argonaut |
|---|---|---|
| A lone `!` (6.7.3) | Silently dropped, so `if (!ok)` ran as `if (ok)` | none |
| Unary `-` on a named constant, or `~`, before an operator and a literal (6.6.10–6.7.8 bug, fixed 6.7.9) | `-K + 10` was 15 | none |
| Typed `*T` pointers: element-width reads and writes (6.7.8); the step no longer leaks through operators (6.7.9) | Read and wrote a word, or stepped by `sizeof(T)` | no typed pointers |
| Signed slice elements read as negative (6.7.8) | Read unsigned | no slices |
| Writes into `f32` round (6.7.6) | Stored the f64 bits | no `f32` |
| `println(n)` on an integer name prints a number (6.7.6) | Crashed | every `println` takes a literal |
| By-value struct arguments copied where written (6.7.7, 6.7.9) | A later argument's write reached the callee | no struct-typed parameters |
| The exec family starts children with default signals and an empty mask (6.7.9) | Inherited an ignored SIGPIPE and the blocked mask | reaches only `spawn_service`, which nothing calls |

`fork_exec_service` and `run_safe_cmd_timeout`, the paths argonaut actually starts processes on,
fork for themselves and have cleared the mask since 1.6.3.

### Security

No fix in this advance crosses a security boundary in argonaut:
- **cyrius 6.7.0–6.7.9** added no kept advisory. The ledger's next id is still `CYRIUS-2026-0036`.
- **sigil 3.13.11:** `sha256()` and `sha384()` now zero their context (LOW hardening). argonaut hashes
  audit entries, not secrets.
- **patra 1.16.0:**
  - WAL recovery runs before every statement, so a surviving process no longer reads a dead
    process's uncommitted rows. This reaches argonaut only on the `audit_persist` path, which is off
    by default. It is a correctness fix.
  - Five SQL shapes that used to return silent wrong answers now error. Per libro 2.11.0, none is in
    the SQL libro issues.

### Tests

- **`tests/tcyr/resolve_order.tcyr` +1, from the closeout code review:** bytes compare unsigned. A
  UTF-8 name sorts after every ASCII name. A sign-extending comparison fails exactly this assertion,
  which was checked by mutation. 34 suites / **1,017** assertions.

### Performance

The gate ran `./scripts/bench-history.sh "1.16.0-cyrius-6.7.9"` against `1.15.6-baseline`, at load
~2.3. **`1.15.6-baseline` is a new label:** the 1.15.6 tag, built on its own 6.6.20 and re-run on a
quiet host, because the row recorded on 1.15.6's release day was inflated by load. A 24-round A/B
interleaved the two bench binaries pinned to one core.

| bench | 1.15.6-baseline | 1.16.0 gate | A/B medians |
|---|---:|---:|---|
| resolve_waves_desktop | 15.597 | 14.587 | 17.380 → 15.985 (−8 %) |
| resolve_order_desktop | 12.206 | 11.646 | 13.896 → 12.703 (−9 %) |
| plan_shutdown_reboot | 15.709 | 14.334 | 17.267 → 16.296 (−6 %) |
| plan_shutdown_poweroff | 15.900 | 14.483 | 17.278 → 16.190 (−6 %) |
| resolve_waves_wide_20 | 18.551 | 18.456 | 16.461 → 15.938 (−3 %) |
| init_new_desktop | 24.652 | 24.681 | 25.535 → 25.190 (−1 %) |
| audit_log_record | 4.338 | 4.462 | 4.473 → 4.447 (−1 %) |
| resolve_order_chain_100 ⚠ | 229.428 | 192.313 | 239.719 → 245.630 (+2.5 %) |

**Verdict: win / neutral, no regression.**
- The desktop resolver and shutdown-plan micros run about 1.0–1.4 µs faster in both the gate and the
  A/B. That is the toolchain; the cause is not attributed further.
- ⚠ **The chain micros are noise-bound, as at every release since 1.15.2.** The gate rows read them
  16–37 µs faster, and the A/B reads `chain_100` +5.9 µs and `chain_50` −0.4 µs. No claim either
  way.
- The 1.16.0 gate row reads `0.000` for three sub-µs micros. That is `lib/bench.cyr`'s `SUB-FLOOR`:
  the measuring window was under one clock read. No claim.
- `audit_log_record` is flat. patra 1.16.0's per-statement WAL probe (libro measured +5–7 % on
  appends) applies to patra-backed stores. This bench appends to the in-memory chain.
- **Binary size:** x86_64 431,032 → **434,600 B** (+3,568); aarch64 1,503,976 → **1,503,424 B**
  (−552). Both are the toolchain's: the 1.15.6 tag built under 6.7.9 measures the same, with libro
  2.10.8 or 2.11.0. The 6.7.9 fold includes patra 1.16.0, whose growth libro measured too. Dead-code
  floor: 2,539 unreachable fns and 845,407 B eliminated on x86_64; 2,541 fns and 1,002,480 B NOPed
  on aarch64.

### Closeout pass (CLAUDE.md, before a minor)

- **Full test suite:** 34 / 34 and 1,017 assertions, x86_64 and qemu-aarch64.
- **Benchmark snapshot:** above. The last closeout label is `1.8.0-closeout`, too old to compare
  against, so the baseline is `1.15.6-baseline`.
- **Dead-code floor:** above.
- **Refactor pass:** nothing to consolidate. `resolve_service_order` and `resolve_service_waves` stay
  two computations, as ADR 008 accepts, and `resolve_order.tcyr` asserts that they agree.
- **Code review** of the whole 1.15.x `src/` diff (+115 / −63 across six files): one gap, the
  comparator's unsigned-byte assumption, which nothing pinned. Pinned above.
- **Cleanup sweep:** no TODO / FIXME and no orphaned `src/test_*.cyr`. The three dated measurement
  comments in `src/` ("measured on 6.5.35") still state true facts.
- **Security re-scan:** no `sys_system` and no shell. The function-local buffers are unchanged since
  the 2026-08-24 audit. The only new syscall sites are the four `sys_fcntl` calls, whose return
  values are handled exactly as before.
- **Downstream check:** below.
- **Doc sync:** CHANGELOG, roadmap, `state.md`, CLAUDE.md.
- **Version verify:** `VERSION` reads 1.16.0; `cyrius.cyml` reads it through `${file:VERSION}`.
- **Full clean build:** a copy of the tree with no `build/` and no `lib/` resolves to the committed
  lock (60 / 60) and builds a byte-identical binary under `--check-lib-sync`.

### Verification

- **Tests:** 34 / 34, 1,017 assertions on x86_64 and under qemu-aarch64. Lint, `fmt --check` and
  `cyrius vet` are clean on every file CI gates.
- **Build:** `CYRIUS_DCE=1 cyrius build --check-lib-sync` gives 434,600 B. The ELF magic checks out,
  and the smoke run prints `all systems nominal` with the 1.15.6 startup order.
- **qemu PID-1 harness under KVM** at `-m 256M`, with the re-cut L3 helper: `m3 ok`, `l3 ok`,
  `done`, and the boot test reaches `pid1 loop ready`.

### Downstream: kybernet

kybernet pins argonaut 1.15.4, cyrius 6.6.6 and libro 2.10.3. A scratch kybernet took this tree
through a `path` dep (6.6.x) or a `CYRIUS_LOCAL` override (6.7.9). Its vendored argonaut modules
are byte-identical to `src/` in both setups.

| kybernet toolchain | Against argonaut 1.16.0 |
|---|---|
| 6.6.6 (its pin) | **build fails**: `undefined function 'sys_fcntl'` — the Breaking note |
| 6.6.20 | builds, 746,680 B, **882 / 882** |
| 6.7.9 | builds, 746,136 B, **882 / 882** |

So kybernet takes 1.16.0 by raising its own `cyrius` pin in the same change; 6.6.20 needs nothing
else. On 6.7.9, kybernet's own code prints warnings that are kybernet's to fix: four
`streq(str_data(..))` calls in `src/main.cyr` (lines 426, 471, 475 and 1374) and 21 deprecated
`json_v_obj_get` calls, 20 of them in `src/lib/svc_config.cyr`. None come from argonaut's modules.

## [1.15.6] — 2026-10-14

**The startup order is the same on every boot, and the sd_notify client sends through the
stdlib's `sys_sendto`.** Both items were roadmapped at 1.15.5. 34 suites / 1,016 assertions, 0
failures, on x86_64 and under qemu-aarch64. The bench gate shows one regression with a written
justification: the new sort costs `resolve_waves_wide_20` about 3–4 µs. kybernet takes it on its
6.6.6 pin with a tag bump.

### Fixed

- **Services with no ordering between them started in a different order on each boot.** Found at
  1.15.5. `resolve_service_order` and `resolve_service_waves` (`src/services.cyr`) took ready
  services in `map_keys` order, and cyrius's hashmap has seeded itself per process since 6.5.39. Six
  x86_64 smoke runs printed four different `startup order:` lines, and four aarch64 runs printed
  four. ADR 008 said each wave is sorted alphabetically, but nothing sorted.
  - **Each wave is now sorted bytewise by service name.** Byte order, not locale order: `Zed` sorts
    before `alpha`, and a name sorts before its extensions.
  - **`resolve_service_order` is now a level-synchronous Kahn's algorithm** with the same levels and
    the same sort. Its linear order is the wave plan read wave by wave, and neither result depends on
    the order services were defined in.
  - **The desktop profile now always starts** `agnos-init, postgres, redis, daimon, aethersafha,
    llm-gateway, agnoshi, ifran`, in waves `[agnos-init, postgres, redis] [daimon] [aethersafha,
    llm-gateway] [agnoshi, ifran]`. Ten x86_64 and six aarch64 smoke runs all print that line.
  - **What a consumer sees:** only the order among services the graph leaves unordered changes.
    Every dependency is still respected, as before.
  - ADR 008 gains an amendment that states the rule and the current desktop plan.

### Changed

- **`send_notify` calls the stdlib's `sys_sendto`**, and so do the two `audit_findings` test sites.
  `src/syscall_compat.cyr` is for syscalls the stdlib does not wrap, and `sys_sendto` (cyrius 6.6.5+)
  issues the same numbers as argonaut's wrapper did, x86_64 44 and aarch64 206. Checked as the
  file's header requires, on both architectures. `notify`, `notify_semantics`, `audit_findings` and
  `health_exec` were built for x86_64 and aarch64 and run under `qemu-x86_64 -strace` and
  `qemu-aarch64 -strace`. Every `sendto` and `fcntl` line they record is identical before and after
  the change. That covers two `sendto` calls with a destination address (one delivered, one refused
  with ENOENT), two without one, and `fcntl(F_SETFL, O_NONBLOCK)`.
- **`ag_sys_fcntl` stays argonaut's own wrapper until 1.16.0.** The stdlib's `sys_fcntl` has the same
  body, but it exists only from cyrius 6.6.8. kybernet compiles argonaut's `src/` under its 6.6.6 pin,
  and a scratch kybernet with the call sites on `sys_fcntl` fails with
  `undefined function 'sys_fcntl'`. The move is on the roadmap for 1.16.0, which takes cyrius 6.7.9.

### Deprecated

- **`ag_sys_sendto`** is now a `#deprecated` forwarder to `sys_sendto`, with the same arguments and
  the same syscall. It is removed at 1.16.0. **Migration:** call `sys_sendto`. Each remaining call
  warns `'ag_sys_sendto' is deprecated: use the stdlib's sys_sendto; ag_sys_sendto is removed at
  argonaut 1.16.0`. A scratch probe confirmed the forwarder still issues the syscall and that the
  warning prints. Nothing in argonaut calls it, so DCE drops it. kybernet never called it.

### Tests

- **New `tests/tcyr/resolve_order.tcyr`, 26 assertions.** It was written before the fix. Against
  1.15.5's resolver, 11 or 12 of its first 23 assertions failed on each run, depending on the seed.
  It pins:
  - eight independent services, defined out of order, coming back alphabetical;
  - level order rather than smallest-ready-first (`b,c,a` when `a` needs `b`);
  - a diamond, and the same graphs with their definitions reversed;
  - the comparator (`Zed,a,ab,abc`);
  - a 40-service wave, past `vec_sort_by`'s 16-element insertion cutoff and into its partitioning;
  - that the linear order equals the waves read in sequence, for every default profile;
  - the desktop plan.

  Mutation-checked: removing the wave sort fails 9 assertions, removing the level sort fails 7, and
  reversing the comparator fails 14.
- **`tests/tcyr/notify.tcyr` +6.** `send_notify` had no caller and no test, so the one `sendto` with
  a destination address was unexercised. The suite now sends `READY=1` / `MAINPID=77` to a bound
  notify socket and parses it back. A send to a path with no listener returns -1. The suite also
  asserts that the bind succeeded; before, a failed bind silently skipped the socket block.

### Performance

**Verdict: one regression, shipped with a written justification.** The cost is
`resolve_waves_wide_20`, +3.3 to +4.3 µs. The desktop resolver micros sit at the edge of the
±2 µs band, and everything else is neutral.

The gate row, `1.15.6-deterministic-order`, was recorded while another job held every core (load
16.7). Its absolute numbers are inflated about 1.5× and are not compared here. The verdict rests on
interleaved runs of the 1.15.5 tag against 1.15.6, pinned to one core, where contention hits both
binaries alike:

- **A:** a 24-round A/B at load ~2, with the first version of the fix. That version's comparator
  went through `str_len` / `str_data`, so it is slower than the final one.
- **B:** a 24-round A/B of the final code at load ~14. Medians.
- **C:** a 16-round four-way run at load ~17: 1.15.5, the first fix, the final code and a rejected
  variant. Contention swamped the medians, so only the minima are used, and the minima flatter
  1.15.5 a little: its minimum is the luckiest of 16 random tie orders, while 1.15.6 always runs the
  same one.

| bench | A: 1.15.5 → first fix | B: Δ, final | C: min, 1.15.5 → final |
|---|---:|---:|---:|
| `resolve_waves_wide_20` ⚠ | 13.28 → 17.58 µs (+32 %) | +34 % | 12.35 → 15.64 µs (+27 %) |
| `resolve_waves_desktop` | 15.20 → 16.85 µs (+11 %) | +9 % | 14.52 → 16.59 µs (+14 %) |
| `resolve_order_desktop` | 11.97 → 13.21 µs (+10 %) | +8 % | 11.01 → 12.80 µs (+16 %) |
| `plan_shutdown_reboot` | 15.37 → 16.67 µs (+8 %) | +14 % | 14.17 → 16.36 µs (+15 %) |
| `resolve_order_chain_*`, `resolve_waves_chain_20` | the sign flips between runs | | |
| the other 20 micros | within ±2 µs, the sign flips | | |

So `resolve_waves_wide_20` costs about +3.3 to +4.3 µs, which is beyond the ±2 µs band. The desktop
resolver and shutdown-plan micros cost about +1.2 to +2.2 µs, at the band's edge. The medians of
run C, and of an earlier four-way run discarded for the same load, read the wide wave at only +8 %
and +18 %; contention dominates them.

- ⚠ **Why `resolve_waves_wide_20` ships slower.** The bench resolves 20 services that share one wave,
  so every call now sorts 20 names (about 80 comparisons). That sort is the fix: it is what makes
  the boot order reproducible. A real boot resolves its services a handful of times (start, shutdown
  planning), so the cost is a few microseconds per boot, against an order that used to change every
  boot. The desktop micros pay the same cost in miniature: waves of 3, 1, 2 and 2 services.
- **Cheaper sorts were tried.** The comparator reads the Str fields directly instead of calling
  `str_len` / `str_data` four times per comparison, and that helped. A hand-written insertion sort
  that calls the comparator directly, instead of through `vec_sort_by`'s fn pointer, was measured
  slower on the 20-name wave (min 18.19 µs against 15.64 µs) and was dropped. Each level and wave
  goes through the stdlib's `vec_sort_by`.
- The chain micros sort one-element levels, which `vec_sort_by` returns from at once.
- **Binary size:** x86_64 **431,032 B**, +4,096 over 1.15.5. Ten more fns are live (2,549 → 2,539
  unreachable), mostly `vec_sort_by`'s introsort, which is 4,482 B more code. The file grows by one
  4 KiB page because the data segment is page-aligned. aarch64 stays **1,503,976 B**: its DCE fills
  dead code with NOPs instead of compacting, so code that becomes live does not change the size.

### Verification

- **Tests:** 34 suites, **1,016 assertions, 0 failures** on x86_64. The aarch64 sweep under qemu-user
  gives 34 of 34 and 1,016. Test-build warnings are the same kinds as at 1.15.5.
- **Order:** ten x86_64 and six aarch64 smoke runs print the same `startup order:` line, the same on
  both architectures.
- **Syscalls:** the `sendto` / `fcntl` traces match before and after, on both architectures (see
  Changed).
- **Build:** `cyrius deps --verify` passes 60 of 60. `CYRIUS_DCE=1 cyrius build --check-lib-sync`
  gives 431,032 B. The ELF magic checks out, and the smoke run prints `all systems nominal`. Lint,
  `fmt --check` and `cyrius vet` are clean on every file CI gates.
- **qemu PID-1 harness under KVM** at `-m 256M`: `m3 ok`, `l3 ok`, `done`, and the boot test reaches
  `pid1 loop ready`.
- **Version:** `VERSION` reads 1.15.6, and `cyrius.cyml` reads it through `${file:VERSION}`.

### Downstream: kybernet

kybernet pins argonaut 1.15.4 on cyrius 6.6.6. A scratch kybernet resolved this tree through a
`path` dep, and its twelve vendored argonaut modules are byte-identical to `src/`. On its own 6.6.6
pin it builds at 723,920 B (+4,168 over 1.15.5) and passes **882 / 882**. Taking 1.15.6 is a tag
bump. Its boot order among unordered services becomes the fixed order above.

## [1.15.5] — 2026-10-14

**Toolchain 6.6.6 → 6.6.20 and libro 2.10.3 → 2.10.8. argonaut now boots as PID 1 on a 256 MB
machine.** In `src/`, only comments change. 33 suites / 984 assertions, 0 failures, on x86_64 and
under qemu-aarch64. The bench gate is neutral: one micro is outside ±2 µs, explained under
Performance.

| | 1.15.4 | 1.15.5 | via |
|---|---|---|---|
| cyrius | 6.6.6 | **6.6.20** | `[package].cyrius` |
| libro | 2.10.3 | **2.10.8** | `[deps.libro]` |
| sigil | 3.12.18 | **3.13.10** | libro's pin |
| patra | 1.14.3 | **1.15.2** | stdlib fold (and libro's pin) |
| sakshi | 2.5.2 | **2.5.7** | stdlib fold |

### Fixed

- **argonaut boots as PID 1 on a 256 MB machine.** Found at 1.15.2: cyrius's `alloc_init` mapped
  its first heap chunk as one 256 MB anonymous region. Under the default overcommit heuristic the
  kernel refuses a single mapping larger than RAM + swap. So on a small machine argonaut exited 1
  before `main`, and the kernel panicked. cyrius 6.6.8 maps that chunk `MAP_NORESERVE`. If the kernel
  still refuses it, the allocator drops to a 16 MB grain. There is no argonaut change. Measured under
  KVM:
  - `qemu/pid1-harness-test.sh` and `qemu/boot-test.sh` pass at their committed `-m 256M`, printing
    `m3 ok`, `l3 ok`, `done` and `pid1 loop ready`. Under the same harness the 1.15.4 binary, built on
    6.6.6, still panics (`Attempted to kill init! exitcode=0x00000100`).
  - The boot test's qemu command also boots at `-m 160M` and `-m 128M`. At `-m 96M` the kernel
    panics (`System is deadlocked on memory`) before argonaut prints anything. That limit comes from
    the kernel and initramfs, not from argonaut's heap.

### Changed

- **`[package].cyrius` `6.6.6` → `6.6.20`** in `cyrius.cyml` and `qemu/helpers/cyrius.cyml`.
- **`[deps.libro]` `2.10.3` → `2.10.8`.** Every resolved library equals its upstream release
  byte-for-byte:
  - `lib/libro.cyr` is libro 2.10.8's `dist/libro.cyr`.
  - The four `lib/sigil*.cyr` files are sigil 3.13.10's.
  - `lib/patra.cyr` is patra 1.15.2's `dist/`.
  - `lib/sakshi.cyr` is sakshi 2.5.7's.
- **libro's sidecar needed no manifest change.** At 2.10.7, libro's `dist/libro.deps` dropped from
  27 stdlib leaves to 1 (`hashmap`), so each consumer must declare every leaf it calls. argonaut's
  `[deps] stdlib` already lists all 26 it uses. The build reports no undefined function.
- **`cyrius.lock` stays at 60 entries** and is still 3 commit-pinned: libro 2.10.8, patra 1.15.2
  and sigil 3.13.10. It ends with `cyrius 6.6.20`. One leaf arrives and one leaves:
  - `lib/poison.cyr` is new; 6.6.18's `freelist` includes it.
  - `lib/test.cyr` is gone. It came in through libro 2.10.3's 27-leaf sidecar, and nothing in
    argonaut includes it.

  ⚠ **Both `cyrius.lock` and the gitignored `lib/` were deleted and resolved again.** Two things
  break an in-place resolve:
  - From 6.6.20, `cyrius deps` keeps a commit pin once it is recorded (the CYRIUS-2026-0030 fix, see
    Security). Resolving over the old lock left six pins, each old tag beside its new one.
  - `cyrius deps` does not remove leaves that are no longer needed, and the lock hashes whatever is
    in `lib/`. So a stale `lib/test.cyr` became a 61st entry that a fresh checkout never has.

  The committed lock equals the one a copy of the tree resolves from nothing. Do the same at the next
  pin move.
- **The qemu L3 helper is re-cut under 6.6.20**, 10,456 → 15,064 B. `cyrius deps` re-vendors 12 files
  in `qemu/helpers/lib/` and adds `poison.cyr`. The build no longer prints the
  `undefined function 'alloc'` warning it had carried since 1.15.2. From cyrius 6.6.9 on, every
  resolve writes a `cyrius.lock` for a stdlib-only project. The helper's lock was deleted rather than
  committed, because its `lib/` is committed directly.
- **17 test comparisons no longer pass a Str's data pointer to `streq`.** 6.6.20 warns on
  `streq(str_data(x), …)`, because `streq` reads up to a NUL and a Str's bytes are not NUL-terminated
  at its length. These now call `str_eq_cstr`, which compares by length:
  - the 14 call sites in `api_a`, `edge_exec`, `parity`, `security` and `types_b`;
  - `svcs_has_name` and `order_pos` in `tests/test_header.cyr`.

  `vec_contains_str` compares two Strs and now calls `str_eq`. Every comparison already passed; the
  change removes the warning and the reliance on a terminator. Test-build warnings now match 6.6.6's
  exactly: the eight sakshi stub duplicates and nothing else.
- **`src/syscall_compat.cyr`, comments only.** Three claims were stale:
  - `ag_sys_getsockopt` said the stdlib's setsockopt has no peer. `sys_setsockopt` has existed on
    every target since 6.6.16; there is still no `sys_getsockopt`. This item came over from cyrius's
    roadmap for this pin move.
  - `ag_sys_sendto` and `ag_sys_fcntl` said no stdlib wrapper exists. `sys_sendto` (6.6.5) and
    `sys_fcntl` (6.6.8) now issue the same numbers. Moving the call sites onto them is a roadmap
    item, because the file's header requires a `qemu-aarch64 -strace` re-check first.

### Security

**No fix in this advance changes argonaut's shipped binary.** Checked against cyrius's security
ledger (`docs/audit/2026-10-08-security-ledger.md` in the cyrius repo) and the dependency
CHANGELOGs:

- **CYRIUS-2026-0028** (6.6.18). `fmt_int_buf` wrote 24 bytes whatever the number's length.
  argonaut reaches it only through `lib/bench.cyr`, so only in the bench binaries. Its other caller,
  patra's JSONL builder, is called by neither argonaut nor libro.
- **CYRIUS-2026-0030** (6.6.20). A resolve that skipped a tagged dep dropped that dep's commit pin,
  so a repointed tag was then accepted. None of argonaut's deps has a shape that triggers it: no
  `optional`, `target` or `path` dep. The fix is why the lock had to be regenerated.
- **libro 2.10.8.** `patrastore_open` no longer crashes when `patra_init()` has not run, and a failed
  open no longer leaks its 32-byte handle. argonaut runs `patra_init()` in `audit_ext_init` before
  it opens a store, and it checks for a 0 store. So only the leak fix reaches it, after a failed open
  on the `audit_persist` path (off by default).
- **sigil 3.12.18 → 3.13.10.** The ECDSA P-256 / P-384 timing fix (CYRIUS-2026-0023) is outside the
  four thin bundles argonaut takes. Inside them, 3.13.8's SHA-NI register scrub matters for hashing
  secrets, and argonaut hashes audit entries. 3.13.6's thread-safe first-use init matters only with
  threads, and argonaut starts none.
- **patra 1.14.3 → 1.15.2.** 1.15.0's security fix is macOS-only. 1.15.1 changes only the fallback
  used when `getrandom` fails.

### Performance

The gate ran `./scripts/bench-history.sh "1.15.5-cyrius-6.6.20"` against
`1.15.4-agnostik-lockstep`. It started at load 6.7, just after the qemu runs, and four micros read
slower beyond noise:

| bench | 1.15.4 | 1.15.5 gate | Δ |
|---|---:|---:|---:|
| `resolve_order_chain_10` | 10.661 µs | 17.637 µs | +6.976 µs |
| `resolve_order_chain_50` | 90.122 µs | 141.845 µs | +51.723 µs |
| `resolve_order_chain_100` | 196.775 µs | 253.936 µs | +57.161 µs |
| `resolve_waves_chain_20` | 57.353 µs | 84.487 µs | +27.134 µs |

So the verdict rests on an interleaved A/B, as at 1.15.2. Three bench binaries ran in turn, pinned
to one core, for 24 rounds: two batches of 12, on cores 7 and 9. They were 1.15.4 on 6.6.6, 1.15.4 on
6.6.20 with libro 2.10.3 (the toolchain alone), and 1.15.5. Medians in µs:

| bench | 1.15.4 (6.6.6) | toolchain only | 1.15.5 | Δ |
|---|---:|---:|---:|---:|
| resolve_order_chain_10 | 12.346 | 12.552 | 12.590 | +0.243 |
| resolve_order_chain_50 ⚠ | 102.662 | 107.101 | 106.840 | +4.178 |
| resolve_order_chain_100 | 222.250 | 225.080 | 221.983 | −0.267 |
| resolve_waves_chain_20 | 62.408 | 61.602 | 62.898 | +0.489 |
| resolve_order_desktop | 11.549 | 12.155 | 12.255 | +0.706 |
| resolve_waves_desktop | 14.985 | 15.712 | 15.688 | +0.704 |
| init_new_desktop | 24.657 | 25.131 | 25.064 | +0.407 |
| plan_shutdown_reboot | 14.875 | 15.601 | 15.794 | +0.919 |
| mark_all_steps_complete | 46.876 | 47.581 | 47.760 | +0.884 |
| audit_log_record | 4.347 | 4.392 | 4.454 | +0.107 |

**Verdict: neutral.** 28 of 29 micros are within ±2 µs. The one outside it is noise, not a
regression:

- ⚠ **`resolve_order_chain_50` reads +4.178 µs (+4.1 %).** Its 24 runs span 91.4–111.2 µs on 1.15.4
  and 93.5–138.4 µs on 1.15.5, so the ranges overlap almost completely. `resolve_order_chain_100`
  runs the same per-node code over twice as many nodes and reads −0.267 µs; a real per-node cost
  would show there at about twice the size. This micro was already called noise-bound at 1.15.2 (one
  binary spanned 88.7–158.2 µs) and at 1.15.4.
- **The micros above 10 µs drift up 0.4–0.9 µs.** That is inside the noise band, but all in one
  direction. The toolchain-only build drifts the same way, so the cause is 6.6.20, not libro. It was
  not narrowed further. One plausible source is the hashmap's tombstone accounting, a correctness fix
  upstream: `map_set` now reads the tombstone count and may rebuild the table in place, and the
  resolver micros lean on the hashmap.
- **Binary sizes.** To attribute them, the 1.15.4 tree was also built under 6.6.20 with libro 2.10.3:

  | | 1.15.4 | + toolchain | 1.15.5 |
  |---|---:|---:|---:|
  | x86_64 DCE | 403,736 | 422,440 (+18,704) | **426,936** (+4,496 libro + sigil) |
  | aarch64 | 1,697,848 | 1,503,584 (−194,264) | **1,503,976** (+392) |

  The aarch64 drop comes from cyrius 6.6.18's ESYSXLAT compile-time fold. A syscall site with a
  literal number no longer inlines the whole x86 → aarch64 translation chain. That more than undoes
  the +131,672 B that 6.6.5's syscall routing added at 1.15.2.
- `bench-history.csv` still records every bench twice per label.

### Verification

- **Tests:** 33 suites, **984 assertions, 0 failures** on x86_64. The aarch64 sweep under qemu-user
  (`scripts/aarch64-sweep.sh`) gives 33 of 33 and 984.
- **Build:** `cyrius deps --verify` passes 60 of 60. `CYRIUS_DCE=1 cyrius build --check-lib-sync`
  gives **426,936 B**, with 2,549 unreachable fns and 848,190 B of dead code eliminated. A copy of
  the tree with no `build/` and no `lib/` resolves to the same lock and builds a byte-identical
  binary. The ELF magic
  checks out, and the smoke run prints `all systems nominal`. The aarch64 build is 1,503,976 B. Lint,
  `fmt --check` and `cyrius vet` are clean on every file CI gates.
- **qemu PID-1 harness under KVM**, at the committed `-m 256M`: see Fixed.
- **6.6.20 binds every call to a redefined fn to its last definition.** argonaut's main build defines
  no fn twice. The test and bench builds redefine the eight sakshi fns as stubs, as they did under
  6.6.6, so every call in them now reaches the stubs.
- **Version:** `VERSION` reads 1.15.5, and `cyrius.cyml` reads it through `${file:VERSION}`.

### Found, not fixed

- **Services with no ordering between them start in a different order on each run.**
  `resolve_service_order` and `resolve_service_waves` (`src/services.cyr`) fill Kahn's queue, and
  each wave, in `map_keys` order. cyrius's hashmap has seeded itself per process since 6.5.39, which
  predates 1.15.2. In six x86_64 smoke runs the `startup order` line came out four different ways; in
  four aarch64 runs, four ways. Kahn's algorithm still keeps every dependency in order. ADR 008 says
  each wave is sorted alphabetically, but the code does not sort. 1.15.4 on 6.6.6 behaves the same.
  It is now a roadmap item.

### Downstream: kybernet

kybernet pins argonaut 1.15.4, cyrius 6.6.6 and libro 2.10.3. A scratch kybernet resolved this tree
through a `path` dep. Its twelve vendored argonaut modules are byte-identical to `src/`. On its own
6.6.6 pin it builds at 719,752 B, the same size as its stock 1.15.4 build, and passes **882 / 882**.
Since `src/` changed only in comments, taking this release is a tag bump. Moving kybernet itself to
6.6.20 and libro 2.10.8 is kybernet's call.

## [1.15.4] — 2026-10-14

**`RestartPolicy` and `SeccompAction` are value-identical to agnostik's, and the restart-policy
parser is renamed `argonaut_restart_policy_parse`, so argonaut and agnostik stop colliding inside
kybernet.**

### Why

kybernet compiles argonaut and agnostik into one unit. Both libraries define `enum RestartPolicy`
and `enum SeccompAction` with the same constant names but different values:

| Constant | argonaut 1.15.3 | agnostik |
|---|---:|---:|
| `RESTART_ALWAYS` | 0 | 1 |
| `RESTART_ON_FAILURE` | 1 | 2 |
| `RESTART_NEVER` | 2 | 0 |
| `SECCOMP_KILL` | 0 | 1 |
| `SECCOMP_TRAP` | 1 | 3 |
| `SECCOMP_LOG` | 2 | 4 |

In that unit one value per constant silently wins, with no warning. kybernet works today only
because both libraries compare these constants by name, never by number. agnostik is also adding
`restart_policy_name` / `restart_policy_parse`, its F-018 pair, spelled `"OnFailure"`. argonaut's
own one-argument `restart_policy_parse`, spelled `"on-failure"`, would collide with it by name,
and whichever definition came last would silently replace the other. agnostik holds the pair back
(it is not in agnostik 1.8.0) until kybernet takes this release. agnostik's consumer sweep flagged
exactly that in kybernet. This is the same lockstep as argonaut 1.11.0's `LinuxCapability`
correction against agnostik 1.5.0.

### Changed

- `enum RestartPolicy` is now explicit and in agnostik's order: `RESTART_NEVER = 0`,
  `RESTART_ALWAYS = 1`, `RESTART_ON_FAILURE = 2`. Nothing in argonaut depends on the numbers:
  `svc_def_new` and every service built in `src/services.cyr` set the policy explicitly, and
  `ServiceDefinition` is not a serialized struct, so no wire format changes. kybernet's own tests
  pin `RESTART_NEVER` by name.
- `enum SeccompAction` is now explicit, with agnostik's values: `SECCOMP_KILL = 1`,
  `SECCOMP_TRAP = 3`, `SECCOMP_LOG = 4`. Nothing in argonaut uses these constants.

### Breaking (one fn rename)

- `restart_policy_parse` → **`argonaut_restart_policy_parse`**: same signature, same spelling
  (`"always"`, `"on-failure"`, `"never"`), and still `Err(EINVAL)` on anything else. The prefix
  follows agnostik 1.6.1's `health_check_new` → `agnostik_health_check_new`. **Migration:**
  rename the call. kybernet's one call site is `src/lib/svc_config.cyr:530`.
  ⚠ Against agnostik ≤ 1.8.x, keeping the old name fails the build (`undefined function`). Once
  agnostik adds its own `restart_policy_parse` (planned after kybernet moves), a consumer that keeps
  the old name still **compiles**: the call
  silently binds to agnostik's PascalCase parser, and every `"on-failure"` in a config fails to
  parse. Rename the call in the same change that takes this release.

### Tests

`tests/tcyr/enum_parse.tcyr` calls the renamed parser and gains a lockstep block. It pins the six
values to agnostik's and checks that `svc_def_new` still defaults to on-failure. 33 test files,
**984 assertions, 0 failures** (976 before). Lint and fmt are clean; `cyrius vet` and
`cyrius deps --verify` pass, 60 of 60. DCE build 403,736 B.

### Performance

The bench gate, `./scripts/bench-history.sh "1.15.4-agnostik-lockstep"`, ran against
`1.15.3-agnos-init` at load 0.9. **Neutral.** 26 of 29 micros are within ±2 µs. Three read slower
beyond it:

| bench | 1.15.3 | 1.15.4 gate | Δ |
|---|---:|---:|---:|
| `resolve_waves_wide_20` | 11.881 µs | 14.606 µs | +2.725 µs |
| `resolve_order_chain_50` | 86.571 µs | 90.122 µs | +3.551 µs |
| `resolve_order_chain_100` | 189.686 µs | 196.775 µs | +7.089 µs |

They are run-to-run noise, not a regression:
- The 1.15.3 and 1.15.4 bench binaries (`CYRIUS_DCE=1` builds of `src/bench_main.cyr`) are
  **byte-identical**: 0 differing bytes. The renumbered constants and the renamed parser reach no
  benchmarked path.
- 18 runs of that one binary span 11.757–16.065 µs, 85.577–94.734 µs and 189.843–203.534 µs on
  these three. Both the 1.15.3 row and this gate run fall inside those ranges.

### Verification

- **Tests:** 33 suites, **984 assertions, 0 failures** on x86_64. The aarch64 sweep under
  qemu-user (`scripts/aarch64-sweep.sh`) gives 33 of 33 and 984, within the known-failure budget.
- **Clean build**, from a fresh copy of the tree with no `build/`: `cyrius deps` and
  `cyrius deps --verify` give 60 of 60. `CYRIUS_DCE=1 cyrius build --check-lib-sync` gives
  **403,736 B** (+64 B over 1.15.3), and aarch64 gives 1,697,848 B (+56 B). Lint, fmt and
  `cyrius vet` are clean.
- **Version:** `VERSION` reads 1.15.4, and `cyrius.cyml` reads it through `${file:VERSION}`.

### Downstream: kybernet

kybernet pins argonaut 1.15.3 and agnostik 1.6.3. A scratch kybernet resolved this release through
a `path` dep, with the vendored copy checked byte-identical to the source:

| kybernet setup | Result |
|---|---|
| argonaut 1.15.4 + agnostik 1.6.3, call renamed | builds (1,616,776 B, unchanged), **876 / 876** |
| argonaut 1.15.4 + agnostik 1.6.3, call **not** renamed | **build fails loudly**: `undefined function 'restart_policy_parse'` |
| argonaut 1.15.4 + agnostik with its planned `RestartPolicy` pair (in-flight tree), call renamed | builds with no duplicate or conflicting-value warning, **876 / 876** |
| argonaut 1.15.4 + agnostik with that pair, call **not** renamed | builds, but config tests fail ("two services parsed: got 1, expected 2"): the silent case in the Breaking note |

So taking this release is a two-line change in kybernet: bump `[deps.argonaut]` to `1.15.4`, and
rename the call in `src/lib/svc_config.cyr:530`.

## [1.15.3] — 2026-09-23

**The desktop compositor now waits for its socket directories.**
`default_services(BOOT_DESKTOP)` gains an `agnos-init` oneshot, and aethersafha
`depends_on` it. 33 suites / 971 → **976** assertions, 0 failures, on x86_64 and under
qemu-aarch64. Bench gate neutral: the desktop micros move about 1.2 to 1.6 µs for
the extra service, which is in the ±2 µs noise band; no regression.

### Fixed — aethersafha's socket directories did not exist on a kybernet desktop

`/run` is a fresh tmpfs on every boot. aethersafha binds its sockets in
`/run/agnos/agents` and `/run/agnos/plugins` and creates neither. Under systemd,
agnosticos's `agnos-init.sh` ran first, and even it never made those two. With
kybernet as PID 1, nothing made them at all.

- **`agnos-init`**, a new default in `BOOT_DESKTOP` only: `/usr/lib/agnos/agnos-init`,
  `type: oneshot`, `restart: never`. The program ships in the kybernet package
  (kybernet 1.7.6), the same package this default set is compiled into, so the
  dependency cannot reach a board without the program it names. It exits non-zero
  when it cannot make the layout.
- **aethersafha `depends_on` `agnos-init`**, beside `daimon`. A failed oneshot now
  skips the compositor instead of starting it without its directories.

It has to be here, not in kybernet's config: kybernet ignores a config service
whose name collides with a built-in, so an operator could not add this edge.

### Tests

- `types_b`: the desktop set is 8 services and includes `agnos-init`, as a oneshot;
  the server set does not; and aethersafha's `depends_on` contains `agnos-init`.
  That last check is the one that counts. `agnos-init` is added to the set before
  aethersafha, so an order check alone passes without the edge (verified: removing
  the dependency left `init` at 32/32 and failed `types_b` 43/44).
- `init`: the resolved desktop order puts `agnos-init` before aethersafha.

### Performance

Neutral. Against `1.15.2-cyrius-6.6.6`, single runs:

| Bench | 1.15.2 | 1.15.3 | Δ µs |
|---|---:|---:|---:|
| init_new_desktop | 22.737 | 24.301 | +1.564 |
| resolve_order_desktop | 9.681 | 10.888 | +1.207 |
| resolve_waves_desktop | 12.503 | 13.839 | +1.336 |
| plan_shutdown_reboot | 12.473 | 13.959 | +1.486 |
| resolve_waves_chain_20 ⚠ | 53.947 | 57.857 | +3.910 |
| init_new_minimal | 5.535 | 5.373 | −0.162 |

The desktop rows grow by one service and one edge, within noise.
⚠ `resolve_waves_chain_20` is a synthetic 20-service chain this change does not
touch. Three unrecorded back-to-back runs on an idle host read 53.9, 64.4 and
50.4 µs, so its own run-to-run spread (about ±7 µs) covers the +3.9.

---

## [1.15.2] — 2026-09-22

**Toolchain 6.6.2 → 6.6.6 and every dependency at its latest tag; `cyrius.cyml`
is a manifest again.** No code change in `src/`. 33 suites / 971 assertions, 0
failures, on x86_64 and under qemu-aarch64. Bench gate win/neutral, no
regression.

| | 1.15.1 | 1.15.2 | via |
|---|---|---|---|
| cyrius | 6.6.2 | **6.6.6** | `[package].cyrius` |
| libro | 2.9.0 | **2.10.3** | `[deps.libro]` |
| sigil | 3.12.9 | **3.12.18** | libro's pin |
| patra | 1.14.1 | **1.14.3** | stdlib fold |
| sakshi | 2.5.1 | **2.5.2** | stdlib fold |

### Changed

- **`[package].cyrius` `6.6.2` → `6.6.6`** in `cyrius.cyml` and
  `qemu/helpers/cyrius.cyml`.
- **`[deps.libro]` `2.9.0` → `2.10.3`.** Every resolved library matches its
  upstream release byte-for-byte: `lib/libro.cyr`, `lib/sigil-mldsa.cyr`,
  `lib/patra.cyr` and `lib/sakshi.cyr` equal the `dist/` files of libro 2.10.3,
  sigil 3.12.18, patra 1.14.3 and sakshi 2.5.2.
- **`cyrius.lock` 58 → 60 entries**, still 3 commit-pinned. New leaves:
  `lib/sys.cyr` (libro 2.10.2's sidecar) and `lib/alloc_cx.cyr` (a 6.6.6 stdlib
  peer). The lock is now sorted and ends with a `cyrius 6.6.6` record, both
  6.6.x formats, so most of this diff is a one-time reorder.
- **`cyrius.cyml` is a plain manifest, 96 → 45 lines, no comments.** They had
  become a ledger of problems long since fixed; the history is already in this
  file (1.8.1, 1.8.3, 1.8.5). The dependency list itself is unchanged.
- **CLAUDE.md**: the rule that told each pin bump to record itself "as a comment
  next to the code the constraint binds" now says such a comment states only
  the rule in force. History goes in the CHANGELOG and figures in `state.md`.
  That sentence is how the manifest turned into a ledger one bump at a time.
- **qemu L3 helper re-cut under 6.6.6**, 18,456 → 10,456 B. `cyrius deps` now
  copies `syscalls`' transitive closure into `qemu/helpers/lib/` (`alloc` and
  its peers, `atomic`, `fnptr`), so seven new files land there. The helper
  still names only `syscalls`, and it still prints the harmless
  `undefined function 'alloc'` warning.
- **`tests/tcyr/audit_lifecycle.tcyr`**: the per-record allocation ceiling
  drops 192 → **32** bytes (see Performance). Checked with teeth: the tightened
  assertion fails (23 / 24) against libro 2.9.0 under 6.6.6.
- **`src/audit.cyr`, comments only.** The block above `audit_log_record` said
  kybernet's MEDIUM-10 was still open and quoted libro 2.8.12's 224-byte cost;
  it now states the current 16 bytes. A note on the returned hash's lifetime
  is added — see below.

### Security

- **LOW, inherited from patra 1.14.3: on aarch64, a symlinked audit database or
  WAL path was followed.** patra's `O_NOFOLLOW` carried the x86_64 value, which
  is a different flag on aarch64. On an aarch64 build with
  `config.audit_persist` enabled (default off), `patrastore_open` →
  `patra_open` followed a symlink planted at the `.patra` path or at the WAL
  that recovery replays. patra now takes the per-architecture value
  from the stdlib (cyrius ≥ 6.6.4), so such a path is refused on aarch64, as it
  always was on x86_64. Exploiting it needed write access to the audit-log
  directory. patra's truncating open is in `wal_start`, which neither argonaut
  nor libro reaches. The same release makes the WAL directory fsync actually
  run on aarch64.
- **Nothing else reaches argonaut.** sigil 3.12.10–3.12.18's fixes (LUKS
  keyfile `O_NOFOLLOW`, dm-verity / cryptsetup / TPM fail-open propagation,
  Argon2 SIGFPE and overflow, `agnosys_uname`) are in code argonaut does not
  call. sakshi 2.5.2 has no source change.

### ⚠ The head hash `audit_log_record` returns now has a lifetime

On a streaming chain (the default) the hash comes from libro 2.10.0's two-slot
scratch. It stays valid until the **second** subsequent append to the same
chain; under libro 2.9.0 it was a fresh allocation that never changed. Nothing
in argonaut or kybernet keeps it, so nothing breaks, but a consumer that stores
it must copy it. A retaining chain is unaffected.

### Performance

Gate: `1.15.1-baseline` → `1.15.2-cyrius-6.6.6`. The baseline is the untouched
1.15.1 tree on 6.6.2, recorded this cycle because the prior label,
`1.13.2-exec-bounded`, was four releases old. The dev host's clocksource is
HPET, so the two bench binaries were also run interleaved, 8 rounds each,
pinned to one core. Medians:

| | 1.15.1 (6.6.2) | 1.15.2 (6.6.6) | Δ |
|---|---:|---:|---:|
| **audit_log_record** | **7.213 µs** | **4.383 µs** | **−2.830 (−39 %)** |
| resolve_order_chain_50 ⚠ | 110.316 µs | 90.952 µs | −19.364 |
| resolve_order_chain_100 ⚠ | 232.963 µs | 213.245 µs | −19.718 |
| resolve_waves_chain_20 | 64.392 µs | 59.004 µs | −5.389 |
| mark_all_steps_complete | 45.648 µs | 45.578 µs | −0.070 |
| init_new_desktop | 23.244 µs | 23.170 µs | −0.074 |
| generate_tmpfile_cmds_20 | 12.729 µs | 12.853 µs | +0.123 |
| resolve_waves_wide_20 | 13.150 µs | 13.611 µs | +0.461 |

**Verdict: win / neutral.** No micro is slower beyond noise; the largest
increase is +0.461 µs.

- **`audit_log_record` −39 %, and arena bytes per record 176 → 16.** Both come
  from libro 2.10.0's allocation-free canonical-JSON emitter and reused
  streaming scratch. The time ranges do not overlap (6.81–7.43 µs against
  4.19–4.41 µs). The 16 bytes left is the `details` box argonaut itself
  allocates, so kybernet's MEDIUM-10 — per-record growth in an arena PID 1
  never resets — is closed on libro's side.
- ⚠ **`resolve_order_chain_*` is noise-bound on this host, in both directions.**
  A first, unpinned A/B read `chain_50` 13.7 µs *slower*; the pinned rerun
  reads it 19.4 µs *faster*, and the 6.6.2 binary alone spans 88.7–158.2 µs.
  Neither direction is claimed. Its stdlib did not change behaviour on
  x86_64: `hashmap` and `str` are byte-identical, and the `vec` / `alloc`
  diffs are include lines and comments.
- ⚠ **cyrius 6.6.5 reworked `lib/bench.cyr`, and the CSV changes meaning at this
  label.** min/max now come only from windows the clock resolves to 1 %, and
  otherwise report the mean. On this host (clock error ~2.3 µs) that is every
  row. From `1.15.2-cyrius-6.6.6` on, `min_us` and `max_us` mostly equal
  `avg_us`, and occasionally hold a single outlier window (`init_new_desktop`
  min = max = 10.134 ms). Compare `avg_us` only across this boundary. The
  rework also removed a per-window clamp that biased averages upward, so the
  sub-µs micros read lower at 6.6.6 partly by construction; no win is claimed
  for them.
- **Binary sizes**, attributed by also building the 1.15.1 tree under 6.6.6:

  | | 1.15.1 | + toolchain | 1.15.2 |
  |---|---:|---:|---:|
  | x86_64 DCE | 398,912 | 399,552 (+640) | **403,672** (+4,120 libro) |
  | aarch64 | 1,566,096 | 1,697,768 (+131,672) | **1,697,792** (+24 libro) |

  The aarch64 growth is the toolchain's: 6.6.5 routes x86_64 syscall numbers on
  aarch64, at roughly 224 B per syscall site by cyrius's own count.

### Verified

- `cyrius deps --verify` 60 / 0; lint, `fmt --check` and vet clean over every
  file CI gates; `--check-lib-sync` DCE build; ELF check; x86_64 and
  qemu-aarch64 smoke.
- 33 suites / **971 assertions**, 0 failures, native x86_64 and under
  qemu-aarch64 (`scripts/aarch64-sweep.sh`, 33 / 33).
- **qemu PID-1 harness under KVM**: `m3 ok`, `l3 marker: sid=59 pid=59`,
  `l3 ok`, `done` with the re-cut L3 helper, and the supervisor-loop smoke
  reaches `pid1 loop ready`. ⚠ **Only at `-m 512M`.** At the scripts' committed
  `-m 256M` argonaut exits 1 before `main` with `alloc_init: mmap failed`, and
  **the released 1.15.1 binary fails identically**, so this predates 1.15.2.
  The cause is upstream: cyrius's heap reserves 256 MB in one mapping. Details
  in `state.md` In-flight.

## [1.15.1] — 2026-09-11

### Changed

- **Toolchain `6.5.35` → `6.6.2`.** Migrated to the `Result` value form:
  2 first-party file(s) changed. Every surface re-verified — build, tests, and any
  bench/fuzz/distlib target the repo ships.

## [1.15.0] — 2026-08-27

**`audit_log_record` adopts libro 2.9.0's `chain_append_nokeep`.** Minor because its
return type changes: it now hands back the chain's new **head hash** rather than an
entry. libro 2.8.12 → **2.9.0**.

### Changed — the audit entry is no longer allocated and abandoned

`chain_append` returns an entry the caller owns and is expected to free. Nothing in
argonaut ever used it — every call site here and in `init.cyr` discards it — while on
a STREAMING chain, which has been the default since 1.13.8, libro retains nothing. So
an entry was allocated and dropped on every service start, stop, crash and health
probe, in an arena kybernet's PID 1 never resets.

`chain_append_nokeep` is libro's opt-in append for exactly this shape: it reuses one
scratch entry per chain and returns the head hash.

### Measured, including what is still there

Per audit record, on a streaming chain:

| | arena | `fl_alloc` |
|---|---:|---:|
| 1.13.9 | 224 | 88 |
| 1.13.10 (constant Strs cached) | 192 | 88 |
| **1.15.0** (nokeep) | **176** | **0** |

312 → 176 bytes of real per-record memory, a 44% reduction. Asserted as a **ceiling**
in `tests/tcyr/audit_lifecycle.tcyr` so the figure cannot silently climb back.

⚠ **The remaining 176 is not the entry struct**, which is what the original analysis
assumed. It is Strs inherent to producing a link with libro's current representation:
the RFC3339 timestamp (40 bytes), the superseded head-hash Str, and the hasher's
output. Closing it means a fixed-buffer hash in libro, which touches
`entry_compute_hash` and therefore byte-identical linkage for every consumer — a libro
change with real blast radius, not a tidy-up. Tracked in kybernet's roadmap as
MEDIUM-10, still open.

### Linkage is unchanged

`entry_compute_hash` reads only the entry struct's fields, so filling a reused struct
produces the same hash as allocating a fresh one. `audit_persist` deployments verify
across this change. Asserted directly: an ordinary `chain_append` after two `nokeep`
records finds the nokeep head as its predecessor.

## [1.14.0] — 2026-08-27

**`check_command` allocated 232 bytes on PID 1's reactor path, once per health
poll per service. It now allocates nothing.** Minor rather than patch because
`run_safe_cmd_timeout` gains a documented argv bound. Suite 38 → 41 assertions in
`tests/tcyr/health_exec.tcyr`.

Filed by kybernet's 2026-08-26 P(-1) audit work and measured there: at a 5 s
interval this is roughly 4 MB/day/service in an arena PID 1 never resets — the
same slow-OOM-of-init class kybernet has now closed five times over.

### Fixed — the allocation, measured at each step

| | bytes/call |
|---|---:|
| 1.13.10 | **232** |
| — of which `safe_cmd_new` (struct + a fresh `vec_new()` for args) | 184 |
| — of which `run_safe_cmd_timeout`'s argv + envp | 32 |
| 1.14.0 | **0** |

One `SafeCommand` per process with its args vec **truncated** rather than
replaced; a fixed pool of `Str` boxes rewritten in place over the words already
NUL-terminated inside `_HC_CMD_BUF` (a `Str` is `{data, len}`, so rewriting one
is two stores); and static argv/envp arrays in `run_safe_cmd_timeout`.

Static is safe here for a specific reason rather than by assumption: the buffers
are filled, handed to `execve` in the child, and dead in the parent the moment
`fork` returns — and `fork` gives the child its own copy, so the parent reusing a
buffer cannot affect a running child. PID 1's reactor is single-threaded and
neither function recurses.

Asserted, not described: `health_exec.tcyr` now measures `alloc_used()` across 50
calls and requires **0** bytes per call, for both the single-word and multi-word
paths. "We made it cheaper" is exactly the claim that rots.

### Fixed — ⚠ an over-long command was silently TRUNCATED, not refused

Found by writing the test for the new argv bound. 1.13.9's word split was
`while (i < slen && nwords < 16)`, which **dropped every word past the sixteenth
and ran the shortened command** — the exact defect the command-length guard three
lines above it exists to prevent, reintroduced one loop down. A command with more
arguments than fit is a different command; running it is worse than reporting the
service unhealthy. It now refuses, and `run_safe_cmd_timeout` refuses an argv
longer than its static buffer for the same reason.

The assertion was written to check a refusal and instead caught a truncation,
which is the argument for writing it at all.

## [1.13.10] — 2026-08-27

**The HTTP health check's connect was unbounded, and it was the second copy of a
connect this repo had already made bounded.** Found by kybernet's 2026-08-26
P(-1) audit (MEDIUM-4). Suite 33 → 38 assertions in `tests/tcyr/health_exec.tcyr`.

### Fixed — `health_check.type = "http"` could stall the caller for ~127 seconds

`execute_health_check`'s `HC_HTTP_GET` arm did a plain blocking
`sys_connect(fd, &addr, 16)` — no `O_NONBLOCK`, no `poll`, no deadline — while
its sibling `tcp_connect_ip` had been given exactly that treatment. So a target
that silently drops SYN (host down, a firewall configured to DROP rather than
REJECT, a pulled cable — ordinary for a health endpoint on another box) blocked
the caller for the kernel's full SYN-retry window, roughly **127 seconds**, no
matter what `timeout_ms` the operator configured.

In kybernet the caller is PID 1's reactor, which blocks every signal into a
signalfd and installs no handler, so the connect cannot even be cut short by
EINTR. For those two minutes nothing reaps zombies, nothing handles SIGTERM or
SIGCHLD, no watchdog is serviced and the notify socket is not drained — and with
a poll interval shorter than the stall, the board is unresponsive essentially
continuously while a shutdown request sits unhandled.

The bounded connect is now **one function, `connect_bounded`**, called by both
arms, so they cannot drift apart again — which is precisely how this arose:
`tcp_connect_ip` was fixed and the HTTP copy was not. It returns a connected
**blocking** fd, since `O_NONBLOCK` is an implementation detail of bounding the
connect and the HTTP arm's subsequent write and poll-bounded read want a normal
socket. `tcp_connect_ip` is now four lines over the top of it, and keeps the
2026-08-24 LOW-5 `SO_ERROR` fail-closed check that a refused connection must not
be reported as a successful one.

Measured: against 198.51.100.1 (TEST-NET-2, RFC 5737) with a 200 ms bound, the
call returns at **200 ms**. The new assertion is written as an upper bound rather
than a range, because on a host where that address is unroutable instead of
blackholed the connect fails immediately — a gate must not demand a network
property the environment may not supply, and an upper bound still catches a
regression to the unbounded form. The test file says so.

### Changed — the two constant audit Strs are cached (partial, MEDIUM-10)

`audit_log_record` called `str_from` three times per append, and two of the three
are invariant: `source` is the literal `"argonaut"` on every call, and
`event_type_str` returns a literal per event type. Both are cached now — the
event-type table is a small lazy array, with an out-of-range index falling back
to allocating so a future event type cannot index past it.

⚠ **This does NOT close kybernet's MEDIUM-10, and is recorded as partial on
purpose.** Measured against libro 2.8.12: a streaming append cost **224 bytes**
per record; it now costs **192**. The other 176 is inside libro's `entry_new` —
an 88-byte struct plus the timestamp, hash and algorithm Strs — and the obvious
fix there does not work. Making a streaming chain reuse one scratch entry was
implemented and reverted: `chain_append` returns the entry to its caller, and
libro's own suite asserts that two returned entries are independent (four tests
go red, verified). Closing it properly needs an opt-in libro API — an append
that returns the head hash rather than an entry — which is a minor release with
consumer review, not a patch.

### Known, still not fixed here

`check_command` allocates **232 bytes per invocation** on PID 1's reactor path —
`str_from` boxes, `safe_cmd_new`, `run_safe_cmd_timeout`'s argv buffer and
`_resolve_safe_binary`'s path builder. At a 5 s interval that is ~4 MB/day/service
in an arena init never resets. Pre-existing, shared with the edge-boot callers
(which run once per boot, where it does not matter), and removing it means
reworking `SafeCommand`'s allocation rather than patching a call site. Filed in
kybernet's roadmap rather than rushed.

---

## [1.13.9] — 2026-08-27

**`health_check.type = "command"` could freeze PID 1's reactor, and could never
run a command with an argument.** Found by kybernet's 2026-08-26 P(-1) audit
(HIGH-6) and fixed here because argonaut is where the defect lives. Three
distinct faults in one call, all in `check_command`. Suite 23 → 33 assertions in
`tests/tcyr/health_exec.tcyr`.

### Fixed — the configured `timeout_ms` was discarded and the wait was unbounded

`timeout_ms` appeared in `check_command`'s signature and **nowhere in its body**:
the call was the cyrius stdlib's `exec_vec_str`, which does
`sys_waitpid(pid, &stbuf, 0)` — flag 0, no WNOHANG, no deadline. Under kybernet,
which is PID 1 and blocks signals process-wide, that wait is not even
EINTR-breakable. A health command blocking on a flock, a dead NFS mount, a socket
read or a full pipe therefore froze the **entire reactor**: no SIGCHLD reaping
(zombies to PID exhaustion), no SIGTERM/SIGINT handling (the box cannot shut
down), no watchdog, no restart queue, no notify drain. The board looks alive and
is dead.

`exec_vec_str` also **fails open**: it discards `waitpid`'s return before reading
a `var stbuf[4]` that is STATIC storage in cyrius, so a wait that does not land
decodes status 0 as SUCCESS — a health check that never ran, reported as passing.

Now `run_safe_cmd_timeout(cmd, ms)`, the bounded, status-checked, PATH-resolving,
mask-resetting runner this repo has had since 1.13.2 and which kybernet's standing
rule 17 mandates for exactly this reason. A `timeout_ms <= 0` falls back to 2000
rather than waiting forever. Measured: `/bin/sleep 5` under a 500 ms bound now
returns unhealthy after 522 ms.

### Fixed — a bare command name was ENOENT, forever

`exec_vec_str` builds an **empty envp**, and `execve(2)` does not search `$PATH`.
So `"target": "true"` or `"systemctl is-active foo"` was ENOENT → 127 → unhealthy,
deterministically, on every tick — and a supervisor then restarts a perfectly
healthy service on a config that reads as correct.

### Fixed — ⚠ a command with ANY argument never ran at all

`str_split` returns **views into the original buffer**, not NUL-terminated
strings. Measured on 6.5.35: splitting `"/bin/sleep 5"` on `" "` gives word[0]
with `str_len` 10 whose **next byte is 32 (the space), not 0**. `execve`'s argv
needs NUL-terminated strings, so argv[0] came out as the entire command line and
every multi-word health check was ENOENT → 127 → unhealthy.

This was never a regression — the old `exec_vec_str` path had the identical
defect. It is why `check_command` only ever worked for a single-word target, and
why the pre-1.13.9 suite only ever tried `/bin/true`. The command is now copied
into a static scratch buffer and split **in place** by overwriting each separator
with a NUL — static because this runs once per health poll per service on PID 1's
reactor path, where an allocation per tick is a slow OOM of init. A command line
longer than the 1023-byte buffer is **refused, never truncated**: a silently
shortened argv is a different command.

⚠ Note the two defects masked each other: against the old implementation the new
timeout assertions PASS, because `/bin/sleep 5` never exec'd, so it returned
"unhealthy" instantly — the answer the assertion wanted, for the wrong reason.
The bound was verified separately by direct probe. The test file says so.

### Known, measured, not fixed here

`check_command` still allocates **232 bytes per invocation** — `str_from` boxes,
`safe_cmd_new`, `run_safe_cmd_timeout`'s argv buffer and `_resolve_safe_binary`'s
path builder. On PID 1's reactor path that is ~4 MB/day/service at a 5 s interval,
in an arena init never resets. It is pre-existing and shared with the edge-boot
callers (which run once per boot, where it does not matter), so removing it means
reworking `SafeCommand`'s allocation rather than patching this one call site.
Filed rather than rushed.

---

## [1.13.8] — 2026-08-26

**Three unbounded or unschedulable things in the long-lived path.** All found by
auditing what a supervisor does *per tick* and *per record* rather than per boot —
the costs that do not show up in any single-shot test because they need a machine
that has been up for a while.

### Changed — the in-memory audit chain streams by default (⚠ behaviour change)

The chain `argonaut_init_new` builds retained every entry forever, at a measured
**240 bytes per record**. Records are written on every service start, stop and
crash, and on every health probe. With a 30 s health interval that is roughly
**0.68 MB per day per service** of live, reachable growth, in a supervisor whose
consumer is PID 1 and never exits.

`config_audit_retain` / `config_set_audit_retain` (`cfg + 80`) select the
behaviour; **it defaults to 0, streaming.** `argonaut_audit_log_new_streaming()`
is the constructor `init.cyr` now uses unless retention is asked for.

⚠ **`chain_with_capacity` is NOT the fix, and this was checked rather than
assumed.** `_chain_auto_rotate` calls `chain_rotate`, which archives the entries
vec into the chain's `overflow` vec — the entries stay referenced. Memory is
*moved*, not freed, so under a bump allocator it is identical growth plus the
archive overhead. libro's streaming chain keeps only the head hash, so **linkage
across appends is byte-identical**: a chain persisted to a `PatraStore` verifies
exactly as it did before, and `audit_persist` deployments are unaffected.

The trade is stated plainly because it is real: on a streaming chain `chain_len`
is always 0 and every in-memory query returns empty. Nothing in argonaut or
kybernet reads the init-owned chain in production — kybernet makes zero direct
`audit_*` calls — so the default costs nothing that anyone was using. A consumer
that genuinely wants to query its own history in memory sets `audit_retain: 1`
and takes the growth knowingly. Two test suites asserted the retained shape and
were updated to say so explicitly (`config_set_audit_retain(cfg, 1)`), which is
the correct outcome: they now document that they are testing the opt-in mode.

### Added — `init_last_orphan_count()`

`init_reap_services` calls `proc_table_reap_orphans_into` and discarded the
count. Orphan reaping is PID 1's most load-bearing quiet duty and there was no
way for a consumer to observe that it had happened at all, let alone gate on it.
The count from the last sweep is now readable.

### Fixed — `interval_ms` was parsed onto `HealthCheck` and never consulted

`init_poll_health` probed **every** service that had a health check, on every
tick, regardless of the interval that service asked for. The field was accepted
from config, stored, exposed via `svc_hc_interval` — and read by nothing on the
scheduling path.

The consumer could not work around it, because it cannot ask for a subset: this
is why kybernet 1.6.7 set its poll timer to the *smallest* configured interval
across all services. A service asking for 60 s was probed every 5 s because
something unrelated wanted 5 s. `_hc_is_due(ms, hc)` now gates each probe, and
the consumer can hold one cheap timer again.

⚠ **A failing service is still re-probed every tick, deliberately.** `last_hc` is
written only when a probe PASSES — that is load-bearing for the watchdog, which
measures its deadline as `now - last_hc` and must fire when checks stop passing.
So a failing service keeps a stale `last_hc` and stays permanently due. That is
correct for a supervisor (watch a failing service closely until it recovers or
the watchdog takes it) and is exactly what every service did before this filter
existed, so it is a regression for nobody. If it ever needs to change, the fix is
a **separate last-attempt timestamp** — never writing `last_hc` on failure, which
would silence the watchdog: the 1.13.6 safety inversion in a different disguise.

### Changed — the Test step's name no longer claims a count nothing enforces

`- name: Test (28 suites / 743 assertions)` while the tree had **33 and 921**. The step
gates on `fail -eq 0` and nothing else, so neither number was ever checked and the label
drifted for releases. Renamed to `Test (every tcyr suite)`; the real counts are reported
from the run.

Deliberately **not** replaced with a count gate. An assertion-total floor would gate the
runner's environment rather than the code, and a suite-count floor is redundant — every
path through the loop increments `pass` or `fail`. Checked rather than assumed: under
bash's default globbing an unmatched `tests/tcyr/*.tcyr` leaves the literal pattern as
`$t`, `cyrius test` fails on it and `fail` becomes 1, so even the empty-glob case is
already caught; only `shopt -s nullglob`, which Actions does not set, would make it
vacuous. A first draft of this release added that floor with a comment asserting the
opposite, and the comment was wrong.

### Added — `tests/tcyr/health_due.tcyr`

Five assertions on the scheduling predicate: never-probed is due (a service must
not wait a full interval for its first check after a spawn), just-probed is not,
past-interval is, exactly-at-interval is (`>=`, not `>`), and interval 0 means
every tick. **Verified to go red on the defect it exists to catch** — stubbing
`_hc_is_due` to `return 1`, the pre-1.13.8 behaviour, fails
`just-probed service is NOT due`. 33 suites, 0 failures.

---

## [1.13.7] — 2026-08-26

**1.13.6 added a service type the dispatcher could not start.**

### Fixed — every `"type": "notify"` service failed to start

`init_start_service` dispatches on the service type with arms for `SVC_SIMPLE`,
`SVC_ONESHOT` and `SVC_FORKING`, and an `else` that sets `STATE_FAILED` and logs
"unknown svc type". 1.13.6 added `SVC_NOTIFY` to the enum and taught
`init_start_simple` how to leave such a service `STATE_STARTING` — but **never
added the arm that routes to it.** So every notify service fell to the `else` and
was marked FAILED. The feature was completely unreachable from a config file.

`SVC_NOTIFY` now routes to `init_start_simple` alongside `SVC_SIMPLE`: it is
spawned identically (fork+exec, no waiting) and differs only in the state it is
LEFT in.

### Fixed — the test that should have caught it was simulating the code

⚠ **This is the more useful half of the entry.** `notify_semantics.tcyr` set the
state by hand —

```
# Simulate what init_start_simple does for SVC_NOTIFY: left STARTING.
managed_svc_set_state(ms, STATE_STARTING);
```

— so it asserted the author's mental model rather than the code. It passed, with 22
green assertions, while the dispatcher had no arm for the type at all. Only the
consumer's QEMU harness caught it, one release later.

The test now calls `init_start_service` and asserts the REAL start path leaves the
service `STATE_STARTING` with `last_notify` seeded. Verified by re-introducing the
1.13.6 dispatcher gap and confirming three assertions go red — including the state
reading `4` (`STATE_FAILED`), which is precisely the "unknown svc type" arm — then
restoring.

**A test that simulates the thing it is testing cannot fail when that thing is
missing.** Drive the real entry point, or the assertions only describe what was
already believed.

## [1.13.6] — 2026-08-26

**sd_notify READY and WATCHDOG can finally mean something.** 32 suites, 0 failures.

### Added — `SVC_NOTIFY`, so READY=1 has somewhere to land

`init_start_simple` sets `STATE_RUNNING` synchronously before returning, so under
every existing type a service is "running" the instant fork+exec succeeds and **no
service was ever left awaiting a notification.** That, not a missing API, is why
sd_notify readiness could not be honoured by any consumer.

A `SVC_NOTIFY` service is left `STATE_STARTING` until it reports in — systemd's
`Type=notify` contract. `init_notify_ready(init, name)` performs the transition.

⚠ **Appended to `enum ServiceType`, not inserted.** The value is stored raw in
`ServiceDefinition`, so renumbering the existing three would silently change the
type of every service in a config written against an older argonaut. A test now
pins `SVC_SIMPLE=0 / SVC_FORKING=1 / SVC_ONESHOT=2 / SVC_NOTIFY=3`.

`init_notify_ready` is **idempotent and one-way**: a second READY is a no-op, and it
never moves a service backwards out of RUNNING. A compromised service must not be
able to declare itself un-ready and trigger restarts of everything downstream of it.

### Added — `last_notify` and `watchdog_ms`, deliberately separate from health

⚠ **THIS SEPARATION IS THE SAFETY PROPERTY OF THE RELEASE.** The only refreshable
deadline used to be `managed_svc_last_hc`, which means *"a probe argonaut RAN and
OBSERVED passing"*. A self-reported `WATCHDOG=1` refreshing that would let a wedged
service **silence a health failure argonaut actually watched happen**.

Authentication does not cure it: `SCM_CREDENTIALS` proves the ping came from the
service, not that the service is honest about its own health. So there are now two
deadlines that never satisfy each other —

- `managed_svc_last_notify` — what the service SAID, refreshed by
  `init_notify_watchdog`, which touches nothing else;
- `managed_svc_last_hc` — what argonaut OBSERVED, untouched by any ping.

`svc_def_watchdog_ms` gives a service a watchdog **independent of `health_check`**.
Before this, the runtime watchdog arm was gated entirely on
`svc_def_health_check(sd) != 0` — so a service without a health check had **no
watchdog at all**, and `WATCHDOG=1` had nothing to refresh for the majority of
services. Defaults to 0, preserving existing behaviour exactly.

Both fields are appended (`ManagedService +48`, `ServiceDefinition +176`); the
constructors size with `sizeof` and nothing hardcodes either, so the layout change
is additive.

### Added — `tests/tcyr/notify_semantics.tcyr`, verified to fail

22 assertions covering the type round-trip, the enum numbering, readiness
(transition, idempotence, one-way, unknown name), the health/notify separation, the
watchdog firing without a health check, a ping clearing it, and `watchdog_ms == 0`
preserving old behaviour.

**Verified by deliberately introducing the inversion it exists to catch** — adding
`managed_svc_set_last_hc` to `init_notify_watchdog` — and confirming the suite goes
red on exactly that assertion, then restoring. A green test proves nothing until it
has been watched fail.

### Still refused — `MAINPID=`

Needs a bounded parse (`str_to_int` honours a leading `-`, so `MAINPID=-1` yields
-1, and `process_kill` has no internal `pid > 0` guard — from PID 1 that is
`kill(-1, SIGKILL)`) **plus** proof the pid belongs to the service's own cgroup.
That cgroup knowledge lives in the consumer, so it is not argonaut's call to make
alone. Roadmapped rather than half-done.

## [1.13.5] — 2026-08-26

**Four defects that all reduce to the same habit: discarding information the code
already had.** 31 suites, 0 failures.

### Fixed — `enum SocketType` had no values, and warned on every build

Unvalued, so cyrius numbered it from 0 — `SOCK_STREAM=0`, `SOCK_DGRAM=1` — while
the kernel and the stdlib's `net.cyr` use 1 and 2. Every build of argonaut and of
every consumer emitted `duplicate symbol 'SOCK_STREAM' redefined with conflicting
value`, and a `conflicting value` warning means two definitions have genuinely
diverged.

Harmless only by accident: every call site passes the literals with the value in a
comment (`sys_socket(1, 2, 0)`), so the enum was decorative. Anyone using the NAMES
would have opened a STREAM socket for a datagram protocol — which is why kybernet
had to define its own `SOCK_DGRAM_TYPE = 2` to avoid it. Now `1 / 2 / 5`, and the
warning is gone from both repos. A build with a permanent warning trains people to
ignore warnings.

### Fixed — the orphan sweep discarded its pids, leaving services RUNNING on dead pids

`proc_table_reap` probes each TRACKED pid and clears that service's entry when the
probe reaps it. `proc_table_reap_orphans` runs afterwards and takes everything else
— **including a tracked service that exited in the window between its own probe and
that sweep.** Its pid was discarded, so the entry was never cleared: the next tick's
`waitpid(pid, WNOHANG)` returns `-ECHILD`, which is not `> 0`, `managed_svc_set_pid`
never runs, and the entry sits `STATE_RUNNING` holding a freed pid indefinitely
(with no `health_check` there is no watchdog to notice).

That is not untidiness. **Any process that later recycles that pid is attributed to
that service** — and sd_notify credential attribution rests entirely on the service
table being true.

`proc_table_reap_orphans_into(out, cap)` now records the reaped pids into a
caller-owned buffer (allocation-free — this runs on the supervisor tick, which is
the 1.13.4 leak class), and `init_reap_services` reconciles the service table
against them. Entries are moved to `STATE_STOPPED`, not `STATE_FAILED`: the exit
status went to the orphan sweep, so there is no code to judge by, and inventing a
failure would restart services that exited cleanly. The count-only
`proc_table_reap_orphans()` is kept so existing callers are unaffected.

### Fixed — `notify_try_recv_authenticated` collapsed four outcomes into `0`

It answered a bare `0` for "queue empty", "ancillary truncated", "no or wrong
SCM_CREDENTIALS" and "sender is not a known service pid" alike, and **discarded the
authenticated sender pid it had just validated.**

Two real consequences:

- `init_poll_health`'s drain `break`s on `0`, so **one forged datagram per tick
  truncated the drain and starved every legitimate message queued behind it.** A
  local sender could silence sd_notify entirely at one bad datagram per tick.
- A consumer could prove a datagram came from *a* service but never *which* — and
  every sd_notify verb (READY, WATCHDOG, MAINPID) needs that attribution, since
  the `MAINPID=` field inside the message is attacker-controlled by definition.

Now five distinguishable outcomes via `notify_recv_outcome()`, plus
`notify_recv_sender_pid()` / `notify_recv_sender_uid()`. The drain ends only on
`NOTIFY_RECV_EMPTY`; a rejected datagram is counted and the loop continues, since
the `recvmsg` consumed it either way. This is standing rule 29's shape — the middle
arm looks like success and is not.

Validation is also stricter: `MSG_CTRUNC` is checked (truncated ancillary means the
credentials cannot be trusted even when the header looks plausible) and `cmsg_len`
is required to be `>= 28` (cmsghdr 16 + ucred 12), neither of which was checked
before.

### Fixed — a zero-length datagram ended the drain early

`recvmsg` returning 0 was treated as "queue empty". A zero-length datagram is legal
on `AF_UNIX SOCK_DGRAM` and `recvmsg` returns 0 having **consumed** it, so this was
the same starvation by another route. Classified as consumed-and-rejected now.

kybernet fixed the identical bug in its own receive at 1.6.3; the two
implementations can now converge.

## [1.13.4] — 2026-08-26

**Two per-tick arena leaks, and a test suite that ran nothing.**

### Fixed — `init_check_watchdog` and `init_poll_health` leaked on every tick

Both run on a PID-1 consumer's reactor timers and both allocated unconditionally,
whether or not there was any work to report. In a bump-allocated arena that PID 1
never resets, that is permanent growth.

- `init_check_watchdog` — `vec_new()` for `timed_out` before anything could time
  out, **plus** `proc_table_keys()`, which is `map_keys` (a fresh vec and a push
  per entry). Measured **304 bytes per tick**. On kybernet's 10 s watchdog timer
  that is 2.63 MB/day on a completely idle board; the first 256 MB arena chunk
  went in ~97 days.
- `init_poll_health` — `vec_new()` for `results` plus a `map_keys` vec on every
  tick, even though most services have no `health_check` at all.

Both now iterate their map IN PLACE (entries stride 24: key, value, occupied) and
allocate the result vec lazily, the treatment `proc_table_reap` already carried.
Measured after: **152 bytes total across 2000 calls** for each — one memoized
empty vec, then nothing.

⚠ **Contract note.** The idle path now returns a SHARED memoized empty vec. It is
never mutated internally and callers must not mutate it either; reading it with
`vec_len`/`vec_get` (what kybernet does) is safe. Same pattern and same caveat as
`_reap_empty_vec`.

### Fixed — `tests/test.sh` compiled and ran NOTHING, and reported success

Six links, each innocuous alone:

1. `CC` defaulted to `$HOME/.cyrius/bin/cc3`, which has not existed for several
   toolchain releases;
2. the compile was `cat "$tcyr" | "$CC" > out 2>/dev/null` — failure silenced;
3. it produced a **0-byte** file;
4. `chmod +x` succeeded on it;
5. **an empty file with the exec bit set exits 0** — the kernel hands it to the
   shell, which runs no commands;
6. so `TOTAL_FAIL` never moved and the suite exited 0.

Result: 33 "passing" suites, every binary zero bytes. Every release from 1.13.0
onward shipped with no test coverage behind it — including `watchdog_kill.tcyr`,
the regression test added for the 1.13.3 PID-1 SIGSEGV, which had never run.

The deeper cause was the pipe into raw `cycc`, which bypasses cyrius dependency
resolution: the `.tcyr` chain reaches libro, which reaches sigil's thin bundles,
whose own `include "src/sha_ni.cyr"` only resolves under a real dep resolve. Raw
`cycc` could never have built these regardless of which binary it pointed at —
which is why `cyrius build src/main.cyr` worked the whole time the tests did not.

Now: `cyrius build` for both suites and benchmarks; the compiler is resolved and
its absence is fatal; stderr is kept and a compile failure fails the run; a
zero-byte binary is refused rather than executed; and a run where `TOTAL_RUN` is
0 fails, because a run that executed nothing is not a pass.

**31 suites now compile and run, 0 failures — and the runner is verified to exit
1 on a deliberately injected failing assertion.** A green suite means nothing
until it has been watched go red.

## [1.13.3] — 2026-08-25

**The watchdog kill path segfaulted, and in a PID-1 consumer that is a kernel
panic.** One argument. Suite 30 → 31 files, 0 failures.

### Fixed — `init_enforce_watchdog` passed a cstr to a Str API

`src/init.cyr` took the cstr view of the timed-out service name and handed it
to `proc_table_pid(name)` — but every `proc_table_*` entry point does
`str_data(name)` internally (`process_mgmt.cyr:480-500`), because they take a
**boxed Str**. So it loaded the first eight characters of the service name
*as a pointer* and gave that to `map_get`: a wild dereference.

In kybernet, which is PID 1, that is
`Kernel panic - not syncing: Attempted to kill init! exitcode=0x0000000b`.

The four other `proc_table_*` call sites in this file are correct — they pass
`svc_def_name(sd)`, which is already a `Str`. Only the watchdog site converted
first and then passed the wrong thing.

### Why thirty test files and every consumer gate missed it

`init_check_watchdog`'s only runtime arm is health-check driven, and
`init_enforce_watchdog` is reached from nowhere else. **No test and no
consumer fixture had ever configured a `health_check`**, so the function had
literally never executed — not once, in any release of argonaut or of the one
consumer that ships it. kybernet added a failing health check to its QEMU
harness at 1.6.1 and PID 1 died on the first tick that recorded a failure.

### Tests

- `tests/tcyr/watchdog_kill.tcyr` — drives the whole path with a real
  proc-table entry and a stale `last_hc`. **Verified to fail on the unfixed
  source: exit 139 (SIGSEGV).** It cannot fail an assertion there, because a
  wild dereference has no other way to present. 6 assertions.

---

## [1.13.2] — 2026-08-24

**The edge-boot execution path could never succeed, and when it failed it
failed OPEN.** Two independent defects on the same trust path. Suite
872 → 886 assertions across 30 suites, 0 failures.

### Fixed — `run_safe_cmd` built argv from a bare binary name

`src/edge_boot.cyr` builds every `SafeCommand` with an unqualified name —
`safe_cmd_new(str_from("mount"))`, `"veritysetup"`, `"cryptsetup"`.
`run_safe_cmd` handed that straight to the stdlib's `exec_vec_str`, which
does a bare `sys_execve(cmd, argv, envp)`.

**`execve(2) does not search `$PATH`.** A pathname containing no slash is
resolved relative to the CWD, so every one of those execs failed `ENOENT`
and the forked child died on `exec_vec_str`'s `sys_exit(127)`.

Verified against cyrius 6.5.35:

```
exec_vec_str(["true"])      -> 127     <- execve failed
exec_vec_str(["/bin/true"]) -> 0
```

So `configure_readonly_rootfs`, `verify_rootfs_integrity`, `unlock_luks`
and `close_luks` returned 127 on every command, and `execute_edge_boot`
recorded "rootfs lockdown failed" / "dm-verity exec failed" unconditionally.
The entire edge-boot execution surface was inert. It went unnoticed because
**no consumer imports `src/edge_boot.cyr`** — argonaut's own binary does,
but nothing exercised the exec path under test.

Found by kybernet's v1.5.7 edge-boot work, and found *before* kybernet wired
it up: had it consumed this as-is with `readonly_rootfs` required, every
edge device would have refused to boot.

`_resolve_safe_binary` now resolves a bare name against `/usr/sbin`,
`/sbin`, `/usr/bin`, `/bin` (sbin first — these are admin tools; all four
because a split-usr system does not resolve the first two through a
symlink), checking `access(X_OK)`. An explicit path is passed through
verbatim. A name that resolves nowhere returns **127** rather than
attempting a fork, matching the shell convention and `exec_vec_str`'s own
failed-exec code.

Note the `envp` `exec_vec_str` passes is empty, so a `PATH` inherited from
the parent would not have helped even if `execve` honoured it — resolution
has to happen on this side.

The new assertions were observed **failing against the unfixed tree**:
`bare 'true' runs and exits 0 (got 127, expected 0)`.

### Fixed — `run_safe_cmd` no longer delegates to `exec_vec_str`

The stdlib's `exec_vec_str` has two properties that are untidy in a CLI and
unacceptable on a PID-1 trust path:

**Unbounded, uninterruptible wait.** `sys_waitpid(pid, &stbuf, 0)` — no
`WNOHANG`, no deadline. A consumer that blocks SIGCHLD/SIGTERM for a
signalfd (kybernet does) cannot even break it with `EINTR`. A `cryptsetup`
stalled on a wedged block device hangs init forever, with no console and no
shutdown.

**Fail-open.** It discards `waitpid`'s return value and reads the status
buffer unconditionally — and `var stbuf[4]` is **static storage in cyrius,
not stack**. Verified on 6.5.35: the same address is returned on every call
and the contents persist between them. So a wait that does not land reports
whatever the *previous* command exited with, or `0` on the first call — and
`0` means `WIFEXITED` true, `WEXITSTATUS` 0, i.e. **success**. On
`veritysetup open` that is a verification which never ran, reported as
verified.

Neither is fixable from argonaut (`lib/process.cyr` belongs to the
toolchain), so `run_safe_cmd_timeout(cmd, timeout_ms)` does the exec
directly with a bounded, status-checked wait modelled on `process_stop`:
`WNOHANG` polling against a deadline, `ret > 0` before any status read,
`ret < 0` reported as failure rather than falling through, and SIGKILL +
reap on timeout so PID 1 is not left with a stray child. `run_safe_cmd`
delegates with a 30 s default.

The child now also gets `reset_child_signal_mask()`, which `exec_vec_str`
omits — without it an inherited PID-1 mask leaves `cryptsetup` unkillable by
SIGTERM — and a real `PATH` in its envp instead of an empty environment.

### Benchmarks

Gate passes: 0 regressions vs the preceding run. No benchmark exercises
`run_safe_cmd` — it forks and execs, which nothing in the suite does.

Recording the reading anyway, because the sub-microsecond benches in this
suite move ±20% run to run and it keeps getting re-litigated. Against the
stable `1.12.0-extra-env` reference, everything lands within noise; the
largest is `health_history_record` 168 → 199 ns. The intermediate
`1.13.2-exec-resolve` run flagged three (`backoff_delay_compute` +19.8%,
`health_tracker_record` +17.4%, `on_service_crash` +15.3%) purely because
`1.13.1` had been an unusually FAST run:

```
backoff_delay_compute   1.12.0: 210   1.13.1: 177   1.13.2: 212
health_tracker_record   1.12.0: 218   1.13.1: 190   1.13.2: 223
on_service_crash        1.12.0: 205   1.13.1: 176   1.13.2: 203
```

All three return to their 1.12.0 values. Treat a single flagged sub-µs bench
here as run-to-run variance until a second run or a bisect says otherwise.

---

## [1.13.1] — 2026-08-24

**aarch64 syscall + `struct stat` portability.** Every literal x86_64
syscall number in argonaut is gone. No API change; x86_64 behaviour is
byte-equivalent. The aarch64 qemu-user sweep goes 29 pass / 1 known-fail /
711 assertions → **30 pass / 0 fail / 872 assertions**, identical to native
x86_64.

### Fixed — nine syscalls dispatched to the wrong kernel entry on aarch64

argonaut is cross-built for aarch64 and linked into kybernet's aarch64 PID-1
binary. A literal `syscall(N, ...)` carrying an x86_64 number names a
different syscall there. Measured under `qemu-aarch64 -strace`, not inferred:

| call site | intended | what aarch64 actually ran |
| --- | --- | --- |
| `syscall(35)` | `nanosleep` | **`unlinkat`** |
| `syscall(44)` | `sendto` | **`fstatfs`** |
| `syscall(47)` | `recvmsg` | **`fallocate`** |
| `syscall(53)` | `socketpair` | **`fchmodat`** |
| `syscall(87)` | `unlink` | **`timerfd_gettime`** |
| `syscall(90)` | `chmod` | **`capget`** |
| `syscall(112)` | `setsid` | **`clock_settime`** |
| `syscall(124)` | `getsid` | **`sched_yield`** |
| `syscall(157)` | `prctl` | **`setsid`** |

Impact on the shipping ARM binary:

- **`init.cyr` never enrolled as a child subreaper.** `PR_SET_CHILD_SUBREAPER`
  went to `setsid` instead, so orphaned grandchildren reparented to the real
  PID 1 rather than to argonaut, and `proc_table_reap_orphans` had nothing to
  collect.
- **No service got its own session.** `fork_exec_service`'s post-fork `setsid`
  was `clock_settime(112, NULL)` → `-EFAULT`, so every service stayed in
  argonaut's session and on its controlling TTY.
- **The service stop path busy-spun.** The 50 ms/10 ms settle sleeps in
  `process_stop_graceful` / `proc_table_stop_all` were `unlinkat` with a
  pointer as `dirfd`: instant `-EFAULT`, no sleep. The bounded wait loops
  became hot spins for their whole timeout.
- **sd_notify was inert.** The client `sendto` was `fstatfs` and the server
  `recvmsg` was `fallocate`, so no readiness datagram could be sent or received.

Fixed by routing every call through a stdlib `sys_*` wrapper
(`sys_setsid`, `sys_prctl`, `sys_recvmsg`, `sys_socketpair`, `sys_unlink`,
`sys_chmod`, `sys_read`, `sys_write`, `sys_socket`, `sys_bind`, `sys_connect`,
`sys_setsockopt`), `chrono.sleep_ms` for the sleeps, or — where the stdlib has
no wrapper and no both-arch enum — a new **`src/syscall_compat.cyr`** holding
`ag_sys_sendto` / `ag_sys_getsockopt` / `ag_sys_poll` / `ag_sys_clock_gettime`
/ `ag_sys_getsid` / `ag_sys_fcntl`. That file is now the *only* place in the
repo with a numeric syscall literal, and each number is documented with the
strace evidence for both arches.

⚠ **The aarch64 backend's x86-compat translation ladder is a trap in both
directions.** It silently rewrites *some* x86 source numbers to their aarch64
equivalents — which is why `read`/`write`/`poll`/`socket`/`connect`/`bind`/
`setsockopt`/`getsockopt`/`fcntl`/`clock_gettime` happened to work while the
nine above did not. It also **claims aarch64-native numbers as x86 sources**:
`73` is aarch64 `ppoll`, but the ladder reads 73 as x86 `flock` and rewrites it
to 32. `ag_sys_poll` therefore issues the x86 number on *both* arches (the
ladder converts it to `ppoll` with the ms→timespec fixup), mirroring what
`chrono.sleep_ms` already does. Verify any new number by strace before adding it.

### Fixed — `read_pid_file_safe` security check failed open on aarch64 (CVE-2025-4598 class)

`read_pid_file_safe` hand-parsed `struct stat` at hardcoded offsets +24
(`st_mode`) and +28 (`st_uid`). Those are the **x86_64** offsets. The aarch64
asm-generic layout puts `st_mode` at +16 and `st_uid` at +24, so on ARM the
code read `st_uid` into `st_mode` and `st_gid` into `st_uid`. For a root-owned
pid file both read **0**, `(0 & 0o022) == 0` passed, and the group/other-
writable rejection — the whole point of the hardening — **never fired**. The
ownership comparison was simultaneously checking the gid.

Now uses the arch-dispatched `STAT_MODE` / `STAT_UID` / `STAT_BUFSZ` constants
from `lib/syscalls.cyr`'s per-arch peer. Kernel struct *layout* is as
arch-specific as the syscall number; neither belongs in a literal.

### Changed — the aarch64 known-failure allowance was a misdiagnosis, and is gone

`docs/architecture/001-cross-arch-aarch64.md` excused `audit_findings.tcyr` and
`audit_extended.tcyr` as qemu-user emulation limits ("reparenting doesn't
compose with the emulator's process model", "`getsid(0)` returns 0 under
qemu-user"), and `scripts/aarch64-sweep.sh` encoded that as a pass. Both suites
were failing on the real bugs above and now pass 161/161 and 47/47 on aarch64.
The excuse arm is removed from the script and the doc section rewritten, so a
future failure there is reported as the regression it is.

For the record: `audit_extended`'s actual aarch64 failure was
`persist: open succeeds` — its scratch-file cleanup used `unlink`, i.e.
`timerfd_gettime` on ARM, so stale state survived and the reopen failed. The
separate ed25519 "wrong vk rejected" assertion the doc blamed passes on aarch64
both before and after this change; that upstream sigil issue was resolved
independently (sigil 3.12.9) and is **not** attributable to this release.

### Verification

- `cyrius fmt --check`, `cyrius lint`, `cyrius vet` — clean.
- x86_64 + aarch64 builds OK; 30 suites / 872 assertions green on **both**
  (`scripts/aarch64-sweep.sh` under qemu-user).
- Bench: 0 regressions ≥ 15 %; largest delta +5.5 % (`resolve_waves_desktop`),
  within run-to-run noise.

---

## [1.13.0] — 2026-08-24

**`ServiceDefinition` carries cgroup limits.** Additive; existing field
offsets unchanged. Suite 868 → 872 assertions across 30 suites, 0 failures.

### Added — `svc_def_cgroup_limits` / `svc_def_set_cgroup_limits`

A new field at the end of `ServiceDefinition` (+168), opaque to argonaut for
exactly the reason `seccomp`, `landlock` and `capabilities` are: argonaut
does not create cgroups and has no opinion on what a "limit" is. It carries
the pointer so a supervisor can attach limits to a service definition the
same way it attaches a security policy, and read them back at start time.
kybernet 1.5.5 stores agnostik's `cgroup_limits` here.

`resource_limits` (+120) was **not** reused, and the distinction matters.
argonaut's own `ResourceLimits` is `{nofile, address_space, nproc, core}` —
RLIMIT-shaped, consumed by `to_prlimit_commands`. agnostik independently
defines a **different** struct with the same name,
`{max_memory, max_cpu_time, max_fds, max_procs, max_disk, net_bw}`, and
ships the only `rlim_*` accessors. A consumer linking both — kybernet does —
gets agnostik's 48-byte layout for `sizeof(ResourceLimits)` while
`svc_def_rlimits` hands back a pointer argonaut filled to its own 32-byte
layout. Reading one through the other's accessors is silent: duplicate
*structs* produce no compiler warning, only duplicate fns and symbols do.
Concretely, `rlim_max_memory` on an argonaut-built `ResourceLimits` returns
`nofile`, so "1024 open files" would have been written to `memory.max` as
**1024 bytes**. A separate field sidesteps the collision entirely.

Purely additive: `svc_def_new` zero-initialises the new slot, every existing
offset is unchanged, and a consumer that never calls the setter is
byte-identical to 1.12.0.

### Benchmarks

Not re-run: no code path changed. The addition is one slot in a struct
literal and two accessors, neither of which any benchmark exercises.

---

## [1.12.0] — 2026-08-24

**Supervisors can inject environment into every spawned service.**
Suite 868 assertions across 30 suites, 0 failures.

### Added — `argonaut_set_extra_env` / `argonaut_extra_env`

argonaut builds the child's `envp` itself, and it has to: the array is
assembled between `fork()` and `execve()` inside `fork_exec_service`, where
a consumer has no seam. `build_default_envp` returned a hard-coded
PATH-only vec, so **there was no way for an embedder to put anything into a
service's environment.**

The concrete casualty was sd_notify. kybernet binds `/run/systemd/notify`,
registers it with epoll and has a handler ready for it — but a service
discovers that socket through `$NOTIFY_SOCKET`, and nothing ever set it.
The entire readiness/watchdog-ping path was unreachable from the service
side of the fork. The Rust implementation kybernet was ported from called
`env::set_var("NOTIFY_SOCKET", ...)` immediately after binding; the port
dropped it, and the gap surfaced in kybernet's 1.5.3 rust-old port review.

```
var envv = vec_new();
vec_push(envv, "NOTIFY_SOCKET=/run/systemd/notify");
argonaut_set_extra_env(envv);       # returns the previous value
```

Entries are appended after PATH, which stays first. They are **cstrs, not
`Str`** — they go straight into the execve envp array — and the caller owns
their lifetime, which must outlive every spawn: string literals or
arena-allocated buffers, never stack. The setter returns the previous vec
so a caller can restore it; setting replaces rather than accumulates.

Purely additive. `build_default_envp()` with no extra env registered
produces exactly the vec it did at 1.11.0, and the default is unset, so
every existing consumer is byte-identical.

### Benchmarks

`1.12.0-extra-env` vs `1.8.6-p-minus-1-audit` (29 benchmarks). The gate
flagged two: `on_service_crash` 168 → 205 ns (+22%) and
`state_transition_check` 160 → 192 ns (+20%).

**Neither is a regression.** Both are sub-microsecond benchmarks reporting
`min=0ns` — under the timer's resolution — and the series shows the flag is
an artifact of the *baseline*, not the new run:

```
on_service_crash        223 -> 229 -> 168 -> 205 ns
state_transition_check  210 -> 209 -> 160 -> 192 ns
```

`1.8.6-p-minus-1-audit` was an unusually fast run. Today's numbers are 8%
**below** the `1.8.6-audit-baseline` two labels back. Neither path reaches
`build_default_envp`; the only added work is one null check on the spawn
path, already dominated by `fork` + `execve`. Note the comparison spans
1.9.0–1.11.0 as well — those releases did not append a bench row.

Everything else moved within ±7%.

---

## [1.11.0] — 2026-08-25

**`LinuxCapability` values are kernel capability numbers.** Security fix.
Suite 860 assertions across 30 suites, 0 failures.

### Fixed — the enum was a 13-entry list in an arbitrary order

`CAP_NET_BIND_SERVICE` was 0. `CAP_SYS_ADMIN` was 1. `CAP_SETUID` was 5.
The kernel's values are 10, 21 and 7.

argonaut only ever used these for `capability_str`, so the wrong numbers
were invisible *here*. They were not invisible downstream: **agnostik
defines an enum with the same name and the same member names**, and any
consumer linking both — kybernet does — got whichever definition came last
in the include chain. argonaut's came last.

kybernet's privilege drop builds a mask with `1 << cap` and hands it to
`capset(2)`, so under the old values "keep `CAP_SYS_ADMIN`" retained kernel
capability 1 — `CAP_DAC_OVERRIDE` — while actually dropping `CAP_SYS_ADMIN`.
Filed in kybernet's 2026-08-24 audit as `cap-ordinal-vs-kernel-number`; it
became load-bearing at kybernet 1.5.2, when capability policy stopped being
decorative.

Now the complete kernel set, 0–40 with explicit values plus `CAP_LAST_CAP`.
These match agnostik's (also corrected, at its 1.5.0), so the duplicate
definition is value-identical and the toolchain no longer reports a
conflicting-value collision for any `CAP_*` symbol.

### Added

- **`capability_from_str(s)`** — inverse of `capability_str`, exact match,
  `Err(EINVAL)` on an unrecognised name.

  ⚠ Named `capability_from_str`, **not** `capability_parse`: agnostik
  exports `capability_parse` for its own (now value-identical) enum, and a
  consumer linking both — kybernet does — would get whichever came last in
  the include chain. The values agreeing makes that harmless today, but
  relying on "last definition wins" for a security primitive is the exact
  defect class this release removes. Same resolution as `svc_hc_*` at
  1.10.0.
- `capability_str` now covers all 41 capabilities and emits the canonical
  lowercase `cap_` spelling used by `capsh(1)` and `capability(7)`, so a
  config written against Linux documentation round-trips.

---

## [1.10.1] — 2026-08-24

**A boot step can finally be marked SKIPPED.** Additive; no layout change.
Suite 860 assertions across 30 suites, 0 failures. Driven by kybernet 1.5.1.

### Added — `init_mark_step_skipped(init, stage, reason)`

`STEP_SKIPPED` has existed as a `BootStepStatus` since the enum was written,
and `init_is_boot_complete` has always accepted it — but **nothing could
ever set it**. A consumer with a boot stage it does not perform therefore
had exactly two options: mark it `COMPLETE` and lie, or mark it `FAILED` and
abort a boot that is fine.

kybernet took the first. Its `execute_boot_stage` returned 1 for all eleven
stages, so every `boot: <stage>` line an operator saw was theatre, and
`init_mark_step_failed` plus the whole emergency-drop path were unreachable
code. There was no third answer available to it. Now there is.

### Added — accessors

- **`init_service_ready(init, name)`** — is a service "up"? `STATE_RUNNING`
  for a long-lived service; for a `SVC_ONESHOT`, having actually run and
  exited cleanly (`STATE_STOPPED` with `started_at` set — a oneshot that
  never ran is *also* `STOPPED`, which is why `started_at` is the
  discriminator). The same predicate the dependency check uses, exposed
  because a consumer verifying a boot stage needs exactly it.
- **`init_boot_sequence(init)`** — the vec of `BootStep`, so a consumer can
  inspect step status without reaching into the struct by offset.
- **`config_set_boot_mode(cfg, mode)`** — `boot_mode` is field 0 and every
  consumer that wanted to change it wrote `store64(cfg, mode)` by hand,
  putting argonaut's layout in their source.

---

## [1.10.0] — 2026-08-24

**Config-driven service definitions become usable from outside argonaut**,
and two defects that only surface once a consumer actually starts services
are fixed. Additive; no layout change. Suite 828 → 860 assertions across 30
suites, 0 failures.

Driven by kybernet 1.5.0, which is the first release to parse services out
of JSON and therefore the first to execute argonaut's start path with
non-default services at all.

### Fixed — a completed oneshot could never satisfy a dependency

`init_set_service_state(..., STATE_STARTING)` required every dependency to
be `STATE_RUNNING`. A oneshot never is: `init_start_oneshot` waits for the
process and then sets `STATE_STOPPED` on exit 0. So **nothing could ever
depend on a oneshot** — the dependent's transition was refused, and
`init_start_service` returned -1 with no diagnostic. Oneshots are precisely
how you express "run this migration/setup step before X", so `depends_on`
was unusable for the case it exists for.

A oneshot now satisfies a dependency when it has actually run and exited
cleanly: `STATE_STOPPED` **and** `started_at != 0`. The `started_at` test is
what separates "completed successfully" from "never started" — both sit in
`STATE_STOPPED`. A failed oneshot lands in `STATE_FAILED` and correctly does
not satisfy. Matches systemd's `RemainAfterExit` ordering semantics.

Found by kybernet's QEMU harness the first time it booted with a config
service depending on a oneshot.

### Added — enum `*_parse` inverses

`restart_policy_parse`, `service_type_parse`, `boot_mode_parse`,
`health_check_type_parse`. Every enum had a `*_str` and no inverse, so each
consumer reading a service definition out of config hand-rolled its own
string→enum mapping — which is how two components come to disagree about
what `"on-failure"` means. Same reasoning agnostik applied at its 1.4.0
F-018.

Exact match, no coercion: no case-folding, no trimming, no aliases. An
unrecognised string returns `Err(EINVAL)` rather than falling back to a
default, so a typo in config surfaces instead of silently becoming
`RESTART_ALWAYS`.

### Added — service-set accessors

- **`init_service_defs(init)`** — every registered `ServiceDefinition`: the
  boot-mode defaults **plus** anything config added. Without it a consumer
  could only see `config_services(cfg)`, i.e. the config half, so resolving
  startup waves over that vec silently omitted every default service.
  kybernet did exactly that, which is why its mode defaults were never
  started.
- **`init_service_names(init)`** — the registered names, as cstrs, safe to
  hand straight to `init_start_service`.

### Added — field accessors, so consumers stop hardcoding struct offsets

- `svc_def_set_desc` / `_binary` / `_restart_policy` / `_restart_config` /
  `_health_check` / `_enabled` / `_service_type` / `_pid_file`.
- `svc_hc_type` / `_target` / `_port` / `_interval_ms` / `_timeout_ms` /
  `_retries` for `HealthCheck`, which argonaut previously read by raw offset
  (`src/health.cyr`) and exposed not at all.

  ⚠ Prefixed **`svc_hc_`**, not `hc_`: agnostik already exports `hc_retries`,
  `hc_timeout` and `hc_interval` for its *own* health_check struct, whose
  layout differs (its retries live at +24, argonaut's at +40). A consumer
  linking both — kybernet does — would otherwise get whichever definition
  came last in the include chain and silently read the wrong field. Same
  collision class as agnostik's namespaced `STIK_ERR_*`.

### Documented

`init_get_service` and friends take a **cstr**, because the service map is
keyed by `str_data(svc_def_name(sd))` — while `resolve_service_waves`
returns waves of boxed **Str**. A consumer walking waves into
`init_start_service` must `str_data()` on the way; passing the box makes
`map_get` miss silently and every start return -1. kybernet shipped exactly
that latent bug until its 1.5.0.

---

## [1.9.0] — 2026-08-24

**Pre-exec hook + per-service security policy accessors.** Additive, no
layout change, no behaviour change for existing consumers. Suite 810 → 828
assertions across 29 suites, 0 failures.

This release exists to unblock a consumer. kybernet's 2026-08-24 P(-1) audit
filed **HIGH-1** against 686 lines of seccomp / Landlock / privilege-dropping
code — ~26 % of its source — that was reachable from **no production path**.
The policy was not missing; the *seam* was. seccomp filters, Landlock rulesets
and capability drops can only be installed in the window between `fork` and
`exec`, argonaut owns that window, and it exposed nothing there.

### Added

- **`argonaut_set_pre_exec_hook(fp)` / `argonaut_pre_exec_hook()`**
  (`src/process_mgmt.cyr`). Registers a callback invoked in the **child**,
  after the signal-mask reset and immediately before `execve`, receiving the
  service's `ServiceDefinition`. `argonaut_set_pre_exec_hook` returns the
  previous hook so callers can chain or restore; pass 0 to clear.

  **It fails closed.** A hook returning non-zero aborts the child with
  **exit 126** and never execs — distinct from 127 ("exec failed") so a
  supervisor can tell "sandbox could not be established" from "binary not
  found". Running a service unsandboxed when its policy failed to apply is
  the one outcome worse than not running it.

  Placed after `reset_child_signal_mask()` deliberately: a hook installing a
  seccomp filter would otherwise have to allowlist `rt_sigprocmask` purely to
  let the reset run.

  argonaut does **not** interpret the policy. It supplies the window and the
  definition; the consumer owns the meaning. That keeps the security model out
  of the service manager and in the component that has an opinion about it.

- **Accessors for the three per-service security fields**
  (`src/types.cyr`): `svc_def_seccomp` / `svc_def_landlock` /
  `svc_def_capabilities` and their setters.

  `seccomp`, `landlock` and `capabilities` have been in `ServiceDefinition`
  since the struct was written (offsets 144/152/160) and zero-initialised by
  `svc_def_new` the whole time — but had no accessors, so no consumer could
  read or set them. Adding them is **layout-neutral and additive**: the
  offsets were already allocated and already zeroed, so every existing
  consumer is unaffected and `0` continues to mean "no policy".

### Tests

- New `tests/tcyr/pre_exec_hook.tcyr` (18 assertions): field defaults and
  setter round-trips, neighbour fields provably undisturbed (an off-by-one in
  the new offsets would surface here and nowhere else), hook registration
  returning the prior value, the hook actually running in the child with the
  exec still happening (child exits 0), the **fail-closed** path (denying hook
  → child exits 126, binary never runs), and clearing the hook restoring
  unhooked behaviour.

---

## [1.8.6] — 2026-08-24

**P(-1) security / correctness / hardening pass — the fourth, and the
first since 2026-05-11.** Full report in
[`docs/audit/2026-08-24-audit.md`](docs/audit/2026-08-24-audit.md).

**0 CRITICAL / 0 HIGH / 9 MEDIUM / 6 LOW / 1 DOC**, all closed. Every
MEDIUM+ earned a regression test that was **observed failing against the
unfixed tree** before its fix landed, per the CLAUDE.md rule; several
produced measurements, which are quoted below rather than asserted. Suite
**748 → 810 assertions**, 28 suites, 0 failures.

Six findings were originally filed at HIGH by the sweep. An adversarial
verification pass refuted four outright and corrected both survivors down
to MEDIUM. Nothing in this release is HIGH — that is the honest result for
a codebase on its fourth pass, and the four dismissals are recorded in the
audit report so they are not re-filed next time.

### Security

- **MEDIUM-1 — `notify_parse` read past the end of the receive buffer.**
  The sd_notify `fields` map was **cstr-keyed**, so hashing walked to the
  next NUL — but a datagram from `sys_read` has no terminator. Measured on
  the unfixed tree: a `READY` key hashed with **strlen 65 against a 64-byte
  allocation**, and `map_get` for every real key returned 0 (the map had
  never worked). An unbounded read driven entirely by attacker-controlled
  datagram content; a fault there is a PID-1 kernel panic. Fixed with a
  **Str-keyed** map (length-based hashing) plus `str_clone` on key and
  value — which also closes a second latent bug, where `notify_drain`
  returned N messages whose strings all aliased the last datagram.
- **MEDIUM-2 / MEDIUM-7 — two NULL-pointer dereferences in the PID-1
  health loop.** `execute_health_check` returned a bare `0` for a
  non-`http://` target, and dereferenced `target` with no null check for
  every type except `HC_PROCESS_ALIVE`. Both callers
  (`src/health.cyr`, `src/init.cyr`) immediately do `load64(result + 16)`.
  Both regression tests **crashed the test binary outright** before the
  fix. A service configured with an `https://` URL — a natural choice for a
  TLS endpoint — panicked init. Both now return a failed
  `HealthCheckResult` with an explicit message.
- **MEDIUM-4 — merkle proof verification was self-referential
  (BREAKING).** `audit_log_verify_inclusion` / `audit_log_verify_consistency`
  checked a proof against the root carried *inside that same proof*, so a
  proof built over a fabricated chain verified. For a tamper-evident audit
  chain that is the entire mechanism. See **Breaking** below.
- **MEDIUM-5 — `verify_emergency_auth` failed OPEN.** With `require_auth`
  set but no password hash configured it returned 1 (grant), handing out an
  unauthenticated emergency root shell on a misconfiguration. Now denies.
- **MEDIUM-8 — systemd unit injection and unit-filename traversal.**
  `Description=` was sanitised but dependency names were added to
  `After=` / `Requires=` **raw**, so a dep carrying a newline closed the
  line and injected arbitrary directives — including a second
  `ExecStart=` — into a unit systemd runs as root. Separately
  `generate_unit_filename` interpolated the service name raw, so `/` or
  `..` escaped the unit directory. Dependency names now go through
  `sanitize_unit_value`; the new `sanitize_unit_name` reduces a service
  name to a single safe path component that can never be `.` or `..`.
- **MEDIUM-9 — forking-service PID file adopted without the ownership
  check (CVE-2018-16888 class).** `read_pid_file_safe` already implemented
  the ownership and writability checks — added for the earlier
  CVE-2025-4598 work — but the wrapper the one production call site uses
  passed `-1`, the sentinel that **skips** them. The mitigation existed and
  was not connected. A service whose PID file sits in an attacker-writable
  location could hand argonaut an arbitrary PID to adopt and later signal.
  Now passes `sys_getuid()`, matching systemd's "trust a PID file only when
  it is root-owned".
- **LOW-5 / LOW-6 — two fail-open paths closed.** `SO_ERROR` was read from
  an uninitialised static buffer with `getsockopt`'s return ignored, so a
  stale `0` reported a **refused** connection as successful — the
  "misleading green badge" the health module exists to prevent.
  `signalfd`'s return was unchecked while SIGTERM/SIGINT/SIGCHLD were
  already blocked, which on failure left an **unkillable PID 1 that never
  powers off**.

### Fixed

- **MEDIUM-3 — the PID-1 supervisor loop leaked bump arena on every
  tick.** `init_reap_services()` runs every 100 ms forever and its result
  is discarded, but it allocated unconditionally — `map_keys()` inside
  `proc_table_reap` plus two `vec_new()`s — and bump memory is never
  freed. **Measured: 456 bytes per idle tick ≈ 375 MB/day, ~11 GB/month.**
  PID 1 cannot be restarted, so the arena grows until allocation fails and
  init dying panics the kernel. No attacker required — it is a timer.
  Fixed by iterating the proc table **in place** via `map_entries` /
  `map_cap` instead of materialising a key vec, and allocating the result
  vecs **lazily**. The public contract is unchanged (a shared, never-mutated
  empty vec is returned when nothing exited). **Post-fix: 0 bytes/tick**,
  asserted directly by the regression test rather than against a threshold.
- **MEDIUM-6 — tmpfiles device-type argument aliased one static buffer.**
  The mknod type came from a function-local `var type_buf[2]` handed out
  via `str_from(&type_buf)`. A fixed-size local in Cyrius is **static
  storage, not stack**, and `str_from` borrows — so a config creating a
  character device followed by a block device emitted `mknod <path> b …`
  for **both**, creating the character device with the wrong node type at
  boot.
- **LOW-1 — `/etc/hosts` silently truncated at 8 KB.** `file_read_all`
  gives the caller no way to distinguish "exactly 8192 bytes" from "more,
  clipped", so entries past the cap became unresolvable and their health
  checks reported the service DOWN — restarting a service that was fine.
  Now reads one byte past the cap to detect the overflow, warns, and clips
  the scan to the last complete line so a record severed mid-token is never
  parsed.
- **LOW-2 — `backoff_delay` overflowed to a negative delay.** `shift`
  saturates at 1e9, so an unvalidated `base_delay_ms` overflowed i64 in
  `base * shift` and sailed past the `delay > cap` clamp.
- **LOW-3 — HTTP health check misreported local errors and split
  responses.** An unchecked `write()` surfaced as "HTTP response timeout",
  blaming the peer; and a single `read()` reported a status line split
  across TCP segments as an "invalid HTTP response" — a false negative that
  restarts a healthy service. The write is now checked and the read loops
  to a line terminator.
- **LOW-4 — `FleetRegistration.kernel_ver` aliased the shared read
  buffer.** The machine-id and hostname reads clone; the `/proc/version`
  one did not, so the returned struct pointed into a static buffer the next
  call rewrites. The in-source comment claiming "buf is on stack" was
  wrong — it is static — and is corrected.

### Breaking

- **`audit_log_verify_inclusion` and `audit_log_verify_consistency` now
  take the trusted root explicitly** (audit MEDIUM-4):
  - `audit_log_verify_inclusion(proof)` → `audit_log_verify_inclusion(proof, expected_root, entry_h)`
  - `audit_log_verify_consistency(cp)` → `audit_log_verify_consistency(cp, expected_new_root)`

  The 1-arg forms delegated to libro primitives that verify a proof against
  the root embedded in that same proof — libro documents this itself as
  *"an append-only proof that proves nothing about YOUR log is worse than
  no proof, because pv_is_valid reports it as passing."* The old signatures
  made the correct check structurally impossible.

  **Migration is safe by construction:** cyrius 6.5.1 made a wrong-arity
  call a hard compile error, so every stale call site fails loudly at build
  time rather than silently keeping the old semantics. Pass the root you
  independently trust (e.g. a pinned boot head) — **not** one read back out
  of the proof, which reinstates the defect. For inclusion, the entry hash
  is `entry_hash(e)`.

### Changed

- **Documentation corrected: seccomp / Landlock / capabilities are NOT
  enforced** (audit DOC-1). `docs/architecture/feature-gaps.md` recorded
  them as "Implemented (v0.9.0) … + agnosys integration", which was wrong
  twice over: `src/security.cyr` contains **zero syscalls** — it builds
  description strings and one `setpriv` command nothing executes — and
  agnosys was dropped from the dependency graph at 1.8.4. Every service
  `fork_exec_service` starts inherits PID 1's full root privileges. The
  code never claimed otherwise; the docs did. CLAUDE.md's project
  description now says *policy modelling* and carries an explicit
  "not yet enforced" note. Real enforcement is filed as roadmap work — a
  feature, not a patch-release fix.
- **`read_pid_file(path)`** now applies the ownership check
  (`sys_getuid()`) instead of skipping it. `read_pid_file_safe(path, uid)`
  still accepts an explicit uid, and `-1` there still skips the check for a
  caller that genuinely needs the legacy behaviour.

### Added

- **62 assertions** across seven new `test_group`s in
  `tests/tcyr/audit_findings.tcyr`, one per MEDIUM finding. Each was
  observed failing before its fix. Two of them assert *measurements* rather
  than behaviour — the notify key length (5, not 65) and the PID-1 idle
  tick allocation (exactly 0 bytes) — because the defect they cover is
  quantitative.
- **`sanitize_unit_name`** in `src/systemd.cyr`.

### Performance

**Mandatory benchmark gate: `1.8.6-p-minus-1-audit` vs
`1.8.5-cyrius-6.5.35` — zero regressions** across all 29 micros; every
delta is inside the ±2 µs noise band, and the heavier micros are broadly
faster (`resolve_waves_chain_20` −1.70, `mark_all_steps_complete` −1.65,
`resolve_order_chain_50` −0.81).

**A correction worth recording, because the first reading of this gate was
wrong.** An intermediate run (`1.8.6-post-audit`) showed `generate_unit` at
+0.506 µs (+10.4 %) and it was initially written up as the attributable
cost of MEDIUM-8's dependency-name sanitization. Re-running the *same
binary* under the release label gave 4.835 µs. Across the four labels the
micro reads 4.911 / 4.860 / 4.835 / 5.366 — three clustered and one
outlier — and the outlier run has the **lowest `min` of all four**
(3.873 µs) with a 16.5 µs `max`, i.e. it was scheduling noise pulling up
the mean, not the sanitizer. **The sanitization cost is not measurable at
this resolution**; the earlier claim is withdrawn.

MEDIUM-3's fix is the one unambiguous win, and it is not a micro — the
PID-1 idle supervisor tick went from **456 bytes/tick to 0**, and
`proc_table_reap` no longer materialises a key vec per call.

x86_64 DCE binary **1,120,400 → 1,124,776 bytes** (+4,376) for the new
guards and the unit-name sanitizer.

---

## [1.8.5] — 2026-08-24

**Toolchain pin bump to cyrius 6.5.35 + dependency refresh to the latest
tags, with the `lib/` snapshot deleted and repopulated from scratch, and the
retirement of two dependency pins that were silently *downgrading* the
toolchain's own bundled libraries.** Moves the cyrius pin **6.4.62 → 6.5.35**
(`cyrius.cyml` + `qemu/helpers/cyrius.cyml`) and **libro 2.8.0 → 2.8.12**,
which carries **patra 1.12.9 → 1.13.10**, **sigil 3.11.1 → 3.12.9** and
**sakshi 2.4.2 → 2.4.11** transitively. `cyrius.lock` is now **56 verified,
0 failed** (was 54). The build is **warning-free** for the first time since
1.8.1 — the nine `assigning non-pointer to typed pointer` notes from
`lib/bayan.cyr` / `lib/libro.cyr` are gone upstream.

No argonaut `src/` change was required for the bump itself — all 28 `.tcyr`
suites pass. Lint / vet clean; the fmt gate is green for the first time in
two releases (see **Fixed**). One test group was **added** (+5 assertions,
**748** total) to pin a genuinely new error path — see **Added**.

### Breaking

- **libro 2.8.11 and 2.8.12 both change the audit-chain on-disk preimage.
  Persisted chains written by libro ≤ 2.8.10 will not verify under 1.8.5.**
  This affects only deployments running with `config.audit_persist`
  enabled (default: off); the in-memory chain is unaffected.
  - **2.8.11** adds `hash_algorithm` as step 9 of `entry_compute_hash`,
    introduces RFC 9162 Merkle leaf/internal domain separation
    (`MTH({d}) = HASH(0x00‖d)`, `MTH(D) = HASH(0x01‖l‖r)`), and *promotes*
    an odd trailing node instead of duplicating it.
  - **2.8.12** normalizes canonical JSON per RFC 8785 §3.2.2.2 and changes
    `sign_tree_head` to sign a length-prefixed
    `tree_head_digest(root, tree_size, timestamp, algorithm)` rather than
    the bare root — so every proof, anchor and signed tree head produced by
    ≤ 2.8.11 is also invalid.
  - There is no migration path. **Re-export and re-anchor** the audit trail
    across this upgrade. A third, independent reason to do so: libro
    2.8.1–2.8.10 bound the `hash_algorithm` column with `strlen()` on a
    `Str` fat pointer, so chains persisted in that window carry garbage in
    that column and produce *false* integrity violations when read back
    under 2.8.11+.

### Added

- **`tests/tcyr/audit_findings.tcyr` — `libro-2.8.7-persist-oversize-field`**
  (+5 assertions). libro 2.8.7 makes `patrastore_append` **reject** any of
  its ten fields over 255 bytes with `PATRA_ERR_ROWSZ` (`_ps_field_too_long`,
  enforced by libro regardless of patra version) where it previously
  truncated silently. Argonaut's only caller-controlled field is `details`,
  which is `str_from(service)` — so an over-long service name is a new error
  path into the MEDIUM-2 disk-fail contract. The test pins the *contract*,
  not libro's internals: `audit_log_record_persistent` must report failure
  (return 0) rather than write a truncated row, and the in-memory chain —
  which `chain_append` has already extended by then — must still advance, so
  the divergence between memory and disk is observable rather than silent.

### Changed

- **`[package].cyrius` pin `6.4.62` → `6.5.35`** in `cyrius.cyml` and
  `qemu/helpers/cyrius.cyml`, clearing the toolchain drift warning. 6.5.x is
  a linear-scan **register-allocator rewrite**; upstream reports the prior
  behaviour failing 69 of 282 corpus tests with *wrong answers rather than
  crashes*, so for PID 1 the full sweep and the bench gate — not a clean
  build — are the evidence. Both ran green.
- **`[deps.libro]` `2.8.0` → `2.8.12`** (latest). No public symbol was
  renamed or removed; all 40 libro symbols argonaut calls from
  `src/audit.cyr` / `src/audit_ext.cyr` keep byte-identical signatures.
  libro 2.8.12 pins sigil **3.12.9** (still the thin sub-bundle selection)
  and patra **1.13.10**, matching what the 6.5.35 fold carries — so the
  transitive overlay and the fold agree and no downgrade is possible at this
  pin.
- **`sakshi` and `patra` git dep blocks REMOVED; both names added to the
  manifest's `stdlib` array.** Neither is newly folded — `lib/sakshi.cyr`
  and `lib/patra.cyr` have shipped in the cyrius stdlib snapshot since at
  least **6.0.1**, verified by direct inspection of every toolchain on the
  build host. That is precisely why the blocks were harmful rather than
  merely redundant: they were downgrading from the day they were written.
  See **Fixed** below. `libro` remains the sole git dep, correctly — it is
  not folded.
- **The `stdlib` array is 26 names** (was 24). `atomic`, `sync` and `test` —
  declared as leaves by `dist/libro.deps` but called zero times by
  `dist/libro.cyr` (they come from libro's own test harness) — are
  deliberately *not* named; cyrius resolves them transitively, verified by a
  clean-room `rm -rf lib && cyrius deps` → 56 deps, 0 failed.
- **CI and release builds now pass `--check-lib-sync`** (cyrius 6.4.63+),
  which promotes the `./lib/ shadows version-pinned <path>` warning to a
  hard error. It is the only automatic detector for the defect class fixed
  in this release — `deps --verify` structurally cannot see it.
- **x86_64 DCE binary 782,688 → 1,120,400 bytes** (+337,712 / +43.1 %).
  Entirely upstream source growth, and **the dominant contributor is the
  stdlib fold, not the git deps**: across argonaut's declared module set the
  6.4.62 → 6.5.35 snapshot grows **+660,550 bytes of source**, of which
  `lib/bayan.cyr` alone is **+496,834** (144,249 → 641,083; bayan 1.1.0 →
  1.5.2). `lib/patra.cyr` adds +43,958, `freelist` +20,481, `thread`
  +16,077, `fs` +14,000, `alloc` +13,147, `chrono` +12,484. The git-dep side
  contributes libro's dist **+90,404 B** and sigil-mldsa's **+9,544 B**.
  Not a static-data regression — `.bss` is **84,336 B** and the build emits
  no `large static data` warning. 2,260 unreachable fns NOPed (661,698 bytes
  reclaimed; was 1,687 / 434,292). Accepted as the cost of the current
  upstream surface; no argonaut-side bloat.
- **Retired the `json_build/6` hard constraint** from CLAUDE.md and the
  stale comment in `tests/tcyr/serde.tcyr`. Patra namespaced its 6-arg
  overload to `patra_json_build` at **1.9.0**; patra 1.13.10 defines no bare
  `json_build`, so the shadowing of the stdlib `json_build/1` no longer
  exists. `str_builder` remains the preferred form for flat JSON, now as a
  preference rather than a ban.
- **New CLAUDE.md quirk: a module-level `var X[N]` is N *slots* (8N bytes),
  not N bytes** — only a function-local `var X[N]` is N bytes. Established
  by sigil 3.12.9's de-banking, whose 9,994,240-byte saving is exactly
  1,249,280 declared units × 8. The rules previously documented only the
  local case.
- **Corrected 004's sigil-monolith size figures.** Its `~13 MB static`
  number is stale after sigil 3.12.9's de-banking (upstream now measures
  785,408 B); the conclusion — keep `sigil` out of the stdlib array — is
  unchanged. The current figures live in the `cyrius.cyml` comment, next to
  the decision they justify.
- **Coupled minimum-toolchain requirements**, recorded here rather than in a
  separate doc: sigil ≥ 3.12.6 needs cyrius ≥ 6.5.14 (its fix depends on
  cycc declining TCO above 6 arguments), and sigil ≥ 3.12.1 needs ≥ 6.4.65
  (`_sigil_ensure_slot` uses a `thread_local_alloc` CAS gate). libro 2.8.12
  pins sigil 3.12.9, so the toolchain pin and the libro pin move together —
  downgrading one without the other is unsound.

### Fixed

- **The `patra` git pin at `1.12.9` was silently reverting argonaut's own
  filed P1 fix on every build.** `cyrius deps` overlays a git dep's
  resolution *on top of* the toolchain's stdlib snapshot, recursing through
  sibling manifests, on **every `cyrius build`** — not only on an explicit
  `cyrius deps`. The 6.4.62 fold carries patra **1.12.10**, which is the
  release that added `''` SQL escaping + `patra_quote_str` for libro's
  `patrastore_append` — the quoting bug argonaut filed. Pinning 1.12.9 on
  top overwrote the fix with the broken version, every build.
  `cyrius deps --verify` cannot detect this: the lock is written *from
  disk*, so it records the downgraded file's hash and then agrees with
  itself. Retiring the block closes it.
- **The `sakshi` git pin at `2.4.2` was the same defect** — the 6.4.62 fold
  carries sakshi **2.4.6**, so the pin reinstated the `i64::MIN` formatter
  bug (`_sk_fmt_int` emitting a bare `-`) and the agnos `_sk_open`
  `O_RDWR` → write-only fold. The block's own justifying comment cited a
  patra README instruction that patra has since **retracted** as "false and
  harmful". Both upstreams removed the identical block from their own
  manifests for this reason (patra at 1.13.0, sigil at 3.12.7).
- **CI format gate was about to fail unconditionally and rewrite the
  checkout.** `cyrius fmt <file>` changed between 6.5.0 and 6.5.35 from
  *print-to-stdout, leave the file alone* to *rewrite in place, print
  nothing*. `.github/workflows/ci.yml` used
  `diff -q <(cyrius fmt "$f") "$f"`, which under 6.5.35 diffs an empty
  stream against every file — reporting drift for all of them *and*
  silently reformatting the CI checkout underneath the later build/test
  steps. Replaced with `cyrius fmt "$f" --check`, which sets the exit code
  and is verified non-mutating.
- **Format drift on 8 files, red since before 1.8.4.** `src/audit.cyr`,
  `src/audit_ext.cyr`, `src/boot.cyr`, `src/health.cyr`,
  `src/pid1_harness.cyr`, `src/services.cyr`,
  `tests/tcyr/audit_extended.tcyr` and `tests/tcyr/modules_c.tcyr` all
  failed `fmt --check` on continuation indent. Replaying CI's gate under
  the **6.4.62** toolchain reproduces all 8, so the 1.8.4 "lint / fmt / vet
  clean" claim was wrong. Now canonically formatted; the diff is
  whitespace-only (`git diff -w` is empty) and the sweep is 0 drift.

### Removed

- **`docs/architecture/003-cyrius-6.2-stdlib-resolution.md` and
  `004-thin-sigil-and-cyrius-6.4.md` deleted.** Both were toolchain- and
  dependency-bump quirk references, not argonaut architecture — the kind of
  thing that is already recorded in the CHANGELOG entry that caused it and
  in a comment next to the code it constrains. Keeping a third copy in a
  numbered series meant three places to update and two that would rot. The
  1.8.5 bump did not get a `005` for the same reason.
  - The one live constraint 004 carried that lived nowhere else — *test and
    bench files must not hand-include `lib/sigil.cyr`* — moved into
    `tests/test_header.cyr`, next to the include block where someone would
    otherwise add it.
  - Everything else was already duplicated in `cyrius.cyml`'s comments
    (bayan replacing json/bigint, `thread_local` ahead of sigil, keeping
    sigil out of the stdlib array) or in the [1.8.3] / [1.8.4] entries below.
  - `001-cross-arch-aarch64.md` and `002-qemu-pid1-harness.md` are kept —
    they document argonaut's own surface (the aarch64 artifact matrix plus
    its qemu-user known-failure budget, and the PID-1 boot harness), not
    toolchain behaviour. Per CLAUDE.md the series is **not** renumbered; the
    next quirk takes `003`.
  - Historical references to the deleted files remain in the [1.8.3] and
    [1.8.4] entries below. Those are a record of what was true then and are
    left as written.

### Security

- **No Security section is claimed for argonaut, and that is a deliberate
  finding rather than an omission.** sigil 3.11.1 → 3.12.9 ships two
  CRITICAL authentication bypasses — **3.12.3** (PKCS#1 v1.5: both operands
  of the `ct_eq_bytes` decision shared a lane-indexed global; ~1 in 450
  forged signatures accepted, measured) and **3.12.6** (RSA-PSS, same
  class) — plus a HIGH at **3.12.9** (the Bellcore verify-after-sign guard
  structurally defeated by the same lane aliasing) and two HIGH
  availability fixes at 3.12.4 / 3.12.5.
  **None of them is on argonaut's linked path.** Every fix lives in
  `src/rsa.cyr`, `src/bignum.cyr`, `src/authenticode.cyr` or
  `src/sys_error.cyr`; none of those four modules is in the `mldsa` profile
  libro selects, and `dist/sigil-mldsa.cyr` at 3.12.9 contains **zero**
  `bn_*`, `_rsa_*` or `x509_*` call sites. Argonaut's sigil surface is
  SHA-256, SHA-512, Ed25519, ML-DSA and hex; `src/sha256.cyr`,
  `src/sha_ni.cyr` and `src/hex.cyr` are **byte-identical** between 3.11.1
  and 3.12.9. Independently, argonaut spawns no threads, and the entire
  lane-collision class requires ≥ 2 threads. Recorded here so a future
  reviewer does not have to re-derive it.
- Inherited but likewise not exploitable from argonaut's surface: libro's
  own two audits (2026-08-22, 1 Critical + 13 High and 33-filed/28-confirmed
  respectively) hardened the canonical-JSON hasher, Merkle domain
  separation, and the PatraStore read path; and bayan 1.4.2 → 1.5.2 fixed
  two heap overflows in `csv`, a one-byte crash in `base64`, an OOB read in
  `cyml` and a memory-exhaustion DoS in `json`. Argonaut consumes the fixed
  versions.

### Performance

**Mandatory benchmark gate: `1.8.5-cyrius-6.5.35` vs `1.8.4-cyrius-6.4.62`
— net win, zero regressions.** 28 of 29 micros are faster; the sole uptick is
`mark_all_steps_complete` (+0.452 µs / +1.0 %), well inside the ±2 µs noise
band.

| Bench | 1.8.4 | 1.8.5 | Δ |
|---|---|---|---|
| build_boot_seq_desktop | 2.295 µs | 1.084 µs | −1.21 (−52.8 %) |
| **init_new_desktop** | **24.972 µs** | **22.817 µs** | **−2.16 (−8.6 %)** |
| init_new_minimal | 6.620 µs | 5.511 µs | −1.11 (−16.8 %) |
| resolve_order_chain_10 | 10.315 µs | 9.266 µs | −1.05 (−10.2 %) |
| resolve_order_chain_50 | 74.421 µs | 73.752 µs | −0.67 |
| resolve_order_chain_100 | 184.792 µs | 182.968 µs | −1.82 (−1.0 %) |
| resolve_waves_chain_20 | 56.009 µs | 54.299 µs | −1.71 (−3.1 %) |
| resolve_waves_desktop | 12.946 µs | 12.634 µs | −0.31 |
| plan_shutdown_reboot | 13.415 µs | 12.631 µs | −0.78 |
| generate_unit | 5.898 µs | 4.911 µs | −0.99 (−16.7 %) |
| **generate_tmpfile_cmds_20** | **14.513 µs** | **12.526 µs** | **−1.99 (−13.7 %)** |
| configure_readonly_rootfs | 3.451 µs | 2.044 µs | −1.41 (−40.8 %) |
| verify_rootfs_integrity | 2.965 µs | 1.691 µs | −1.27 (−43.0 %) |
| mark_all_steps_complete | 45.295 µs | 45.747 µs | +0.45 (+1.0 %, noise) |
| audit_log_record | 7.841 µs | 7.113 µs | −0.73 (−9.3 %) |

⚠ **The apparent ~85–88 % wins on the five sub-µs micros are a
measurement-floor change, not an argonaut speedup.** `health_tracker_record`,
`health_history_record`, `state_transition_check`, `backoff_delay_compute`
and `on_service_crash` all report `min=907 ns` at 1.8.4 and `min=0 ns` at
1.8.5 — the 6.5.x bench clock resolves below the ~0.9 µs floor the 6.4.x
harness clamped to, so the averages drop by roughly that floor. Read those
five rows as "unchanged, now measurable", and treat 1.8.5 as the new
baseline for them rather than comparing across the 6.4/6.5 boundary. Full
series in `bench-history.csv`.

Worth recording that the win comes *despite* a known upstream cost: cyrius
**6.5.19** made `fl_alloc` / `fl_free` thread-safe (five races closed), which
takes the single-threaded alloc+free pair from **26.4 ns to 29.9 ns (+13 %)**.
Argonaut is single-threaded and pays that on every freelist operation.

---

## [1.8.4] — 2026-07-13

**Toolchain pin bump to cyrius 6.4.62 + dependency refresh to the latest
tags, with the `lib/` snapshot deleted and repopulated from scratch.**
Moves the cyrius pin **6.2.11 → 6.4.62** (`cyrius.cyml` +
`qemu/helpers/cyrius.cyml`) and the git-pinned siblings to latest:
**patra 1.11.2 → 1.12.9**, **libro 2.7.4 → 2.8.0**. libro 2.8.0 pulls a
**thin sigil surface** (sha256 + ed25519 + ML-DSA + hex sub-bundles)
instead of the monolithic `dist/sigil.cyr`, advancing **sigil 3.7.14 →
3.11.1** and **sakshi 2.2.3 → 2.4.2** while **dropping agnosys** (1.3.2)
from the dependency graph entirely. `lib/` was removed and rebuilt via
`cyrius deps`; `cyrius.lock` is now **54 verified, 0 failed** (was 49).

The dominant effect is a **51.7 % smaller binary** — the thin sigil surface
drops sigil's x509/RSA/authenticode path (whose bignum tables carried a
~13 MB static `.bss` footprint the audit chain never used). Several
consumer-side migrations were required for the 6.4.62 toolchain and the new
dep graph (the binary built clean once these landed; the full 28-suite test
sweep passes 0-fail; benches are a net win with no regressions):

### Changed

- **`[package].cyrius` pin `6.2.11` → `6.4.62`** in `cyrius.cyml` and
  `qemu/helpers/cyrius.cyml`, clearing the toolchain drift warning.
- **`[deps.patra]` `1.11.2` → `1.12.9`; `[deps.libro]` `2.7.4` → `2.8.0`**
  (both latest). libro 2.8.0 resolves the **thin sigil sub-bundles**
  (`sigil_sha256` / `sigil_sha_ni` / `sigil-mldsa` / `sigil_hex`) rather
  than the monolithic `dist/sigil.cyr`; transitive sigil advances
  **3.7.14 → 3.11.1**, sakshi **2.2.3 → 2.4.2**, and **agnosys is no longer
  in the graph** (its `ERR_IO`/`ERR_UNKNOWN` duplicate-symbol and
  `run_capture` arity warnings are gone with it).
- **Removed the monolithic `include "lib/sigil.cyr"` from 10 test/bench
  files** — 6 self-contained suites (`audit_a`, `audit_b`, `audit_lifecycle`,
  `cc3_ptr_regression`, `cc3_readfile_cap`, `parity`), both benches
  (`argonaut.bcyr`, `api.bcyr`), the **shared `tests/test_header.cyr`** (used
  by ~21 suites), and the bench-gate entry point **`src/bench_main.cyr`**
  (built by `scripts/bench-history.sh`). None call `sigil_*` directly — sigil
  is used only transitively via libro, whose manifest now resolves the thin
  sub-bundles. The explicit monolith include dragged the ~13 MB static into
  each test/bench binary and collided with the thin bundle (234 `duplicate fn`
  warnings per file → 8 residual sakshi dups; large-static warning
  eliminated). Notably it made the **bench-gate binary 14.3 MB** with a
  last-wins duplicated crypto core; the thin binary is ~791 KB, so the
  recorded 1.8.4 bench row now measures the same code the production `main.cyr`
  binary runs.

### Fixed

- **Three test suites missing `src/resolver.cyr` + `src/audit_ext.cyr`
  includes** (`audit_lifecycle`, `parity`, `cc3_ptr_regression`).
  `health.cyr` (via `resolve_host_ipv4` / `write_ipv4_octets`) and
  `init.cyr` (via `audit_log_*_persistent` / `pal_chain`) referenced those
  modules, but the suites omitted them. Under 6.2.11 the call sites were
  treated as unreachable (warnings); **cyrius 6.4.62's stricter
  reachability analysis flags them as reachable → hard compile error**
  (*refusing to emit binary with N reachable undefined functions*). Added
  in the documented order (resolver before health, audit_ext after audit).
- **`tests/tcyr/audit_extended.tcyr` passed a `Str` where a cstr was
  expected.** `init_audit_record(init, service, event_type)` (and the
  `audit_log_record[_persistent]` it dispatches to) take **service as a
  cstr** — every production caller in `src/init.cyr` passes
  `str_data(...)`. Three call sites wrapped the argument in `str_from(...)`,
  yielding a `Str` pointer that `str_from` then re-read as a C string →
  garbage service name. Latent since 1.5.3; **exposed by 6.4.62** when the
  garbage bytes happened to include a `'`, producing a malformed
  `INSERT … VALUES` and `PATRA_ERR_SYNTAX` (patra rejected the audit
  write; reopen replayed 0 entries). Fixed to pass cstr literals.
- **`tests/bcyr/argonaut.bcyr` called the pre-1.6.1 `audit_log_new()`.**
  argonaut renamed its constructor to `argonaut_audit_log_new()` in 1.6.1;
  the bench kept the old name, which silently resolved to a shadow symbol
  in the sigil monolith. Removing the monolith exposed the undefined
  reference — corrected to `argonaut_audit_log_new()`.
- **`scripts/bench-history.sh` parser rewritten for the 6.4.x bench output
  format.** Cyrius 6.4.x emits **decimal** values with **mixed units**
  (`2.389us`, `min=908ns`, `max=10.200ms`); the old integer-`Nus` regex
  matched nothing, silently appending **zero rows**. The parser now
  normalizes every token to microseconds (ns/us/ms/s) with 3-decimal
  precision (`LC_ALL=C`-pinned so a comma-radix locale can't corrupt the CSV),
  keeping the whole `bench-history.csv` history comparable.
- **`[deps.sakshi]` now declared explicitly in `cyrius.cyml`** — fixes a
  clean-checkout CI failure. libro 2.8.0 lists `sakshi` (an external git
  crate) in its own `[deps] stdlib`, and cyrius does not recursively resolve a
  git dep referenced that way, so a single-pass `cyrius deps` (what CI runs)
  died with `dep libro requires 'sakshi' but it is not in the cyrius stdlib`
  (a second local pass masked it — patra's transitive `[deps.sakshi]` wrote
  `lib/sakshi.cyr` *after* libro's stdlib check already failed). argonaut now
  replicates patra's `[deps.sakshi]` block (git, tag `2.4.2`) so the resolve
  is deterministic in one pass. `sigil` needs no such block (it rides libro's
  own `[deps.sigil]`). See `docs/architecture/004` §4.

### Performance

- **x86_64 DCE binary: 1,629,880 → 786,776 bytes (−843,104 / −51.7 %)**,
  entirely upstream — libro 2.8.0's thin sigil surface drops the ~13 MB
  x509/RSA/authenticode static the audit chain never linked. 1,683
  unreachable fns NOPed (was 2,970). No argonaut-side change.
- **Benchmark gate `1.8.4-cyrius-6.4.62` vs `1.8.3-cyrius-6.2.11`: net win,
  no regressions.** Heavy micros improved materially:
  `resolve_order_chain_100` 225 → 185 µs (−18 %),
  `resolve_order_chain_50` 99 → 74 µs (−25 %),
  `init_new_desktop` 35 → 25 µs (−29 %),
  `generate_tmpfile_cmds_20` 31 → 14.5 µs (−53 %),
  `resolve_waves_chain_20` 67 → 56 µs, `mark_all_steps_complete` 53 → 45 µs;
  `audit_log_record` (sha256) 8 → 7.8 µs. The only upticks are sub-µs on
  1 µs-scale micros (`health_tracker_record`, `backoff_delay_compute`,
  `state_transition_check`, `on_service_crash`, `stats_desktop`) — within the
  ±2 µs noise floor and partly an artifact of the historical integer-rounded
  rows vs the new decimal precision — not regressions. The gate is measured on
  the thin `src/bench_main.cyr` binary (~791 KB, matching production). See
  `bench-history.csv`.

## [1.8.3] — 2026-06-15

**Toolchain pin bump to cyrius 6.2.11 + dependency refresh to the latest
tags, with the `lib/` snapshot deleted and repopulated from scratch.**
Moves the cyrius pin **6.0.56 → 6.2.11** (`cyrius.cyml` +
`qemu/helpers/cyrius.cyml`, the latter also catching up from its stale
6.0.53), and the git-pinned siblings to latest: **patra 1.10.3 → 1.11.2**,
**libro 2.7.1 → 2.7.4** (pulling **sigil 3.6.0 → 3.7.14** and newer
transitive crypto). `lib/` was removed and rebuilt via `cyrius update` +
`cyrius deps`; `cyrius.lock` is now **49 verified, 0 failed** (was 45).

The 6.2.x stdlib reorganization required several consumer-side migrations
(the binary built clean once these landed; the full 28-suite test sweep
passes 0-fail):

### Changed

- **`[package].cyrius` pin `6.0.56` → `6.2.11`** in `cyrius.cyml` and
  `qemu/helpers/cyrius.cyml`.
- **`[deps.patra]` `1.10.3` → `1.11.2`; `[deps.libro]` `2.7.1` → `2.7.4`**
  (both latest). Transitive crypto advanced (sigil **3.6.0 → 3.7.14**).
- **`json` + `bigint` stdlib modules consolidated into `bayan`.** Cyrius
  6.2.x no longer ships standalone `lib/json.cyr` / `lib/bigint.cyr`; the
  consolidated **`bayan`** module bundles base64 + json + bigint and
  re-exports the legacy `json_*` / `bigint_*` shims. The manifest `[deps]
  stdlib` list drops `json` and `bigint` for **`bayan`**, and every test/
  bench that hand-included `lib/json.cyr` / `lib/bigint.cyr` now includes
  `lib/bayan.cyr` (9 files).
- **libro sub-module includes collapsed to the `dist/libro.cyr` bundle.**
  Test/bench headers that included libro's pre-bundle source modules
  (`error.cyr`, `hasher.cyr`, `entry.cyr`, `verify.cyr`, `query.cyr`,
  `retention.cyr`, `chain.cyr`, `export.cyr`, plus the extended
  `store`/`merkle`/`signing`/… set) now include the single bundled
  `lib/libro.cyr`, per libro's `DEPS-PATTERN.md` contract (the bundle is
  the sole distribution artifact). 9 files.
- **`thread_local` made an explicit include ahead of sigil.** sigil
  3.7.x's banked crypto scratch (`cbank`/`crypto_tls_main_init`) calls
  `thread_local_{init,get,set}`; under cyrius 6.2.x the manifest
  `stdlib` auto-resolver no longer pulls a module referenced **only** by
  a transitive git dep, so `lib/thread_local.cyr` is now included
  explicitly before sigil in `src/main.cyr`, `src/bench_main.cyr`,
  `tests/test_header.cyr`, and the standalone audit/bench suites. Without
  it the audit-hash path SIGILLs (exit 132). Documented as
  architecture quirk.
- **Benchmark harness ported off the `alloc_reset()` + `alloc_init()`
  fresh-chunk idiom.** cyrius 6.1.23 made `alloc_init()` idempotent, so
  the old per-iteration "reset then re-mmap a fresh chunk" no longer
  isolated transient allocations from the long-lived bench bookkeeping
  (the `benches` vec + `bN` timers) — every section SIGSEGV'd (exit 139).
  Replaced with a heap high-water-mark rewind (`_heap_ptr = _bm`)
  captured after each section's fixtures, which frees per-iteration
  garbage while preserving bookkeeping and bounding memory. Sakshi span
  tracing (default stderr target, no level gate) is silenced via a null
  emit hook so it neither floods bench output nor inflates timed init
  sections.

### Fixed

- **`src/bench_main.cyr` and the `.bcyr` benches were missing
  `src/resolver.cyr` and `src/audit_ext.cyr` includes** — `init_new`'s
  audit chain and `health.cyr`'s resolver consumer referenced undefined
  functions (`resolve_host_ipv4`, `audit_log_*_persistent`, `pal_chain`).
  Added in the documented order (resolver before health, audit_ext before
  init).
- **Stale `lib/sakshi_full.cyr` include** in `tests/tcyr/cc3_ptr_regression.tcyr`
  and `tests/bcyr/api.bcyr` → `lib/sakshi.cyr`.
- **Stale `src/compat.cyr` / `ct_eq`-shim comment** in `src/main.cyr`
  removed (the shim was retired in 1.8.1).

### Performance

- **Mandatory benchmark gate** run as `1.8.3-cyrius-6.2.11` vs the prior
  `1.8.1-libro-2.7.1` label in `bench-history.csv`. Net favorable:
  notable wins (`build_boot_seq_*` −2/−3 µs, `init_new_edge` −5 µs,
  `init_new_minimal` −4 µs, `mark_all_steps_complete` −14 µs) against five
  small regressions concentrated in dependency resolution
  (`resolve_order_chain_50` +14, `resolve_order_chain_100` +16,
  `resolve_waves_chain_20` +6, `resolve_order_chain_10` +3) and
  `generate_tmpfile_cmds_20` (+12). **argonaut's source logic is
  unchanged** in this release; the deltas are attributable to the cyrius
  6.0.x → 6.2.x codegen change and the necessary bench-harness alloc-port
  (not argonaut-side regressions). Accepted.

### Build

- **x86_64 DCE build clean: 1,629,880 bytes** (`CYRIUS_DCE=1`),
  **+332,136 / +25.6 %** from 1.8.1's 1,297,744 — entirely
  upstream-transitive (sigil 3.7.14 + patra 1.11.2 + libro 2.7.4 + the
  `bayan` consolidation under 6.2.11); no argonaut-side bloat. 2,970 dead
  fns NOPed (892,878 bytes). ELF magic verified.

### Validated

- 28 `.tcyr` suites, **0 failures**. `cyrius.lock` 49 verified / 0 failed.
  Lint / fmt clean on the changed surface.

## [1.8.2] — 2026-06-03

**Toolchain pin alignment to cyrius 6.0.56.** Moves the cyrius pin
6.0.53 → **6.0.56** so argonaut sits on the same toolchain as the rest
of the agnos boot pack (agnos 1.41.4 / agnoshi 1.3.5 / kybernet 1.3.3)
after 6.0.55/6.0.56 landed the `CYRIUS_TARGET_AGNOS` stdlib peer that
unblocked boot-to-agnsh. No `src/` changes, no sibling-dep version
changes — pin + regenerated `lib/` snapshot + lock only. Builds clean
on both arches; the test suite (28 programs) passes 0-fail.

### Changed

- **`[cyrius]` pin 6.0.53 → 6.0.56.** `cyrius update` regenerated the
  vendored `lib/` stdlib snapshot against the 6.0.56 toolchain; the only
  `cyrius.lock` movement is `lib/*.cyr` content hashes (the 6.0.54–56
  arc). Git-tagged sibling deps (sigil 3.6.0, libro 2.7.1, agnosys 1.3.2,
  sakshi 2.2.3) unchanged from 1.8.1.

### Validated

- `tests/test.sh` — 28 test programs (advanced / api / audit / modules /
  security / serde / lifecycle / …), **0 failures** (`TOTAL_FAIL=0`).

## [1.8.1] — 2026-06-03

**Toolchain pin bump to cyrius 6.0.53 + the long-deferred libro 2.7.1
bump, now unblocked.** Aligns the manifest pin with the installed
6.0.53 wrapper (clearing the `6.0.26 but cycc is 6.0.53` drift warning)
and lands **libro 2.6.2 → 2.7.1** — the bump deferred since 1.7.1
because libro 2.6.3 tripped a `cycc` 6.0.14 single-unit limit (silent
abort). Under 6.0.53 the enlarged unit compiles clean. libro 2.7.1
pulls newer transitive crypto deps (**sigil 3.0.1 → 3.6.0**, **agnosys
1.0.4 → 1.3.2**; sakshi held at 2.2.3, patra held at 1.10.3 — already
latest) and finally **retires the `ct_eq` compat shim**: libro migrated
to `ct_eq_bytes_lens`, which now lives in the stdlib `ct` module rather
than sigil's mutable dist, so the tag-mutation churn the shim insulated
against can no longer occur.

### Changed

- **`cyrius.cyml`** — `[package].cyrius` pinned `6.0.26` → `6.0.53`.
  **`[deps.libro]`** `2.6.2` → `2.7.1` (patra stays `1.10.3`, the
  latest). Added stdlib modules **`slice`** and **`thread_local`** to
  `[deps]` — agnosys 1.3.2 lowers slice subscripts to `_slice_idx_get_W`
  helpers (needs `lib/slice.cyr`), and sigil 3.6.0 / `thread.cyr`
  reference `thread_local_{init,get,set}` (needs `lib/thread_local.cyr`).
  Without them the build fails (`slice subscript requires include` /
  `undefined function 'thread_local_init'`).
- **`qemu/helpers/cyrius.cyml`** — same toolchain bump (`6.0.26` →
  `6.0.53`); the helpers subproject tracks the parent harness's pin.
- **`cyrius.lock`** — regenerated by 6.0.53's `cyrius deps`: 45 units
  (was 38 — newer sigil/agnosys split into more files, minus the
  dropped compat unit). `cyrius deps --verify` → `45 verified, 0 failed`.

### Removed

- **`src/compat.cyr`** + the **`[deps.argonaut_compat]`** self-dep —
  the `ct_eq` → `ct_eq_bytes_lens` shim (UPSTREAM-1, live since 1.5.5)
  is retired. libro 2.7.1 calls `ct_eq_bytes_lens` directly; sigil
  3.6.0 no longer ships its own `ct_eq`; the canonical symbol now lives
  in the stdlib `ct` module. Nothing references the bare `ct_eq` symbol,
  so the long-standing `duplicate fn 'ct_eq'` build warning is gone.

### Performance

- **No regression.** The `1.8.1-libro-2.7.1` bench label sits at-or-below
  the `1.8.1-baseline` taken before the bump on every micro — all deltas
  within the ±2 µs run-to-run noise floor, with the heaviest chain
  micros measuring a touch faster (`resolve_order_chain_100` 215 → 209
  µs, `resolve_order_chain_50` 89 → 85, `resolve_waves_chain_20` 65 →
  61). Full series in `bench-history.csv`.

### Verified

- **DCE build clean** under cyrius 6.0.53: `build/argonaut`
  **1,297,744 bytes** (**+253,304 / +24.3 %** from 1.8.0's 1,044,440).
  The growth is entirely upstream-transitive: sigil 3.6.0's crypto-bank
  static buffers (`var buf[32768]` + multiple 4 KB SIGIL_CRYPTO_BANKS
  slots, ~159 KB of `.bss` flagged by the new `large static data`
  note) plus the larger sigil 3.6.0 / agnosys 1.3.2 code footprint. No
  argonaut-side bloat — accepted as the cost of the latest crypto
  surface. 2,634 unreachable fns NOPed (795,348 bytes reclaimed); ELF
  magic `7f 45 4c 46`.
- **28 `.tcyr` suites / 743 assertions** green, 0 failures.
- **qemu helper** (`qemu/helpers/l3-helper.cyr`) builds under 6.0.53;
  the committed fixture is unchanged (codegen drift only — the helper's
  syscall ABI and `/l3.marker` output are identical, and the harness
  only greps that; re-cut deferred to the next harness change, per
  state.md).
- **Lint / fmt / vet**: clean across `src/*.cyr`. `cyrius vet`: 15 deps,
  0 untrusted, 0 missing.

## [1.8.0] — 2026-06-01

**Toolchain pin bump to cyrius 6.0.26 + closeout refactor.** Aligns
the manifest pin with the installed 6.0.26 wrapper (clearing the
`cyrius.cyml pins 6.0.14 but cycc is 6.0.26` drift warning), removes
leftover debug instrumentation from the service-spawn path, and
consolidates the open-coded health-result allocation. Also makes the
benchmark delta-check a **mandatory, release-blocking gate** for every
`VERSION` bump (see CLAUDE.md). Dependencies unchanged: patra 1.10.3,
libro held at 2.6.2 (2.6.3 still trips a `cycc` unit limit — deferred).

### Changed

- **`cyrius.cyml`** — `[package].cyrius` pinned `6.0.14` → `6.0.26`.
- **`qemu/helpers/cyrius.cyml`** — same toolchain bump (`6.0.14` →
  `6.0.26`); the helpers subproject tracks the parent harness's pin.
- **`src/health.cyr`** — extracted `health_result_new(service,
  check_type_str, passed, latency, message)`, consolidating the six
  open-coded `alloc(sizeof(HealthCheckResult))` + 6×`store64` +
  `now_ms()` blocks at every check exit into one helper.
  Behavior-preserving; `health_exec` / `svc_life` assertions unchanged.

### Removed

- **`src/process_mgmt.cyr`** — deleted the leftover `/child.marker`
  debug write in `fork_exec_service`'s child branch (a 1.6.2 harness
  artifact). It opened/wrote `/child.marker` on the root filesystem on
  **every** service spawn under PID 1; nothing referenced it (the real
  L3 validation writes `/l3.marker` via `qemu/helpers/l3-helper`).

### Fixed

- **`src/main.cyr`** — stale header comment `cyrius.toml` → `cyrius.cyml`
  (the manifest was renamed at the 1.3.0 port).

### Process

- **CLAUDE.md — mandatory benchmark gate.** Added a hard `VERSION`-bump
  constraint plus a dedicated "Mandatory Benchmark Gate (every release)"
  section and a Work Loop step: every release (patch, minor, *and*
  major) runs `./scripts/bench-history.sh`, diffs against the prior
  label, classifies (win / neutral / regression), and records the
  result. An unexplained regression is now a release blocker.

### Performance

- No regression. The `1.8.0-closeout` bench label is statistically
  indistinguishable from `1.8.0-baseline`: a same-binary control re-run
  swings up to 21 µs run-to-run on the heaviest micros
  (`resolve_waves_chain_20`), which exceeds every apparent delta — the
  spread is system-load variance, not code. The DRY refactor sits on
  cold, non-benched health paths. Full series in `bench-history.csv`.

### Verified

- **DCE build clean** under cyrius 6.0.26: `build/argonaut`
  **1,044,440 bytes** (−704 from 1.7.1's 1,045,144 — debug-block
  removal + health-result consolidation); 2,090 unreachable fns NOPed
  (629,474 bytes reclaimed); ELF magic `7f 45 4c 46`. The pin-drift
  warning is gone.
- **28 `.tcyr` suites / 743 assertions** green, 0 failures.
- Known harmless `duplicate fn 'ct_eq'` warning persists (sigil 3.0.1
  dist ships `ct_eq`, colliding with the live 1.5.5 compat shim — not
  a cyrlint finding).

## [1.7.1] — 2026-05-28

**Toolchain pin bump to cyrius 6.0.14 + aarch64 cross-build
restored.** First production adoption of the 6.x line. Picks up the
`cc5` → `cycc` compiler rename and the downstream `cc5_aarch64` →
`cycc_aarch64` cross-compiler rename. The `cyrius build` / `test` /
`bench` driver surface is unchanged (the driver wraps the underlying
compiler — was cc3 → cc5 → cycc across Cyrius majors). The 6.0.1
`cycc_aarch64` regression that blocked the cross-build (hang/stub on
`src/main.cyr`) is **fixed in 6.0.14** — `cyrius build --aarch64`
emits a real aarch64 ELF again, so the CI / release cross-build is
re-enabled. Also bumps **patra 1.9.3 → 1.10.3**.

### Changed

- **`cyrius.cyml`** — `[package].cyrius` pinned `5.10.44` → `6.0.14`
  (drafted against 6.0.1; shipped on 6.0.14 once the `cycc_aarch64`
  fix landed). **`[deps.patra]`** `1.9.3` → `1.10.3`.
- **`qemu/helpers/cyrius.cyml`** — same toolchain bump (`5.10.44` →
  `6.0.14`); the helpers subproject tracks the parent harness's
  toolchain pin per the 1.7.0 contract.
- **`.github/workflows/ci.yml`** — `cc5 --version` → `cyrius --version`
  (the driver answers `--version` consistently across toolchain
  majors). Install step adds the agnosys/sankoch/yukti workaround
  copying `cycc_aarch64` from the tarball top-level when the
  release didn't drop it under `bin/`. Aarch64 cross-build step
  and "build artifact present?" guard renamed `cc5_aarch64` →
  `cycc_aarch64`. The 6.x-major gate that disabled the cross-build
  under 6.0.1 is **removed** (fixed in 6.0.14); the
  `cycc_aarch64`-presence check is the only remaining skip. Test
  step name corrected to `28 suites / 743 assertions`.
- **`.github/workflows/release.yml`** — same install-step workaround,
  `cc5_aarch64` → `cycc_aarch64` renames, and 6.x-major gate removal
  in the cross-build and archive steps.
- **`scripts/aarch64-sweep.sh`**, **`scripts/aarch64-pi-smoke.sh`** —
  toolchain-binary checks renamed `cc5_aarch64` → `cycc_aarch64`.
- **`scripts/bench-history.sh`** — comment updated to reflect the
  full cc3 → cc5 → cycc compiler-name history under the driver.
- **`cyrius.lock`** — regenerated by 6.0.14's `cyrius deps`: the
  previously-empty lockfile now records per-file SHA-256 hashes for
  all 38 resolved `lib/*.cyr` units, so the CI `cyrius deps --verify`
  gate verifies real content (`38 verified, 0 failed`).

### Verified

- **DCE build clean** under cyrius 6.0.14: `build/argonaut`
  1,045,144 bytes (+8 KB from the 1,036,656-byte 6.0.1 draft — tracks
  patra 1.10.3); 2,086 unreachable fns NOPed (629,092 bytes
  reclaimed); ELF magic 7f 45 4c 46.
- **aarch64 cross-build RESTORED**: `cyrius build --aarch64
  src/main.cyr` produces a real **1,166,336-byte** ARM aarch64 ELF
  (statically linked, ELF magic 7f 45 4c 46; 2,091 fns NOPed) — vs
  the 6.0.1 hang / ~21 KB stub. The +121 KB delta over x86_64 tracks
  aarch64's fixed-width instruction encoding.
- **28 .tcyr suites / 743 assertions** pass under cyrius 6.0.14
  (unchanged test surface from 1.7.0).
- **Smoke**: `./build/argonaut` reaches `argonaut: all systems
  nominal` and the seven-step reboot shutdown plan executes
  end-to-end. (aarch64 qemu-user smoke deferred to CI — `qemu-aarch64`
  not present on the dev host.)
- **Lint / fmt / vet**: clean across `src/*.cyr`, `tests/tcyr/*.tcyr`,
  `tests/bcyr/*.bcyr`. `cyrius vet`: 15 deps, 0 untrusted, 0 missing.
- **Bench snapshot** (`1.7.1-patra-1.10.3` label in
  `bench-history.csv`, vs the `1.7.1-toolchain-bump` 6.0.1 draft):
  every micro within ±2 µs (noise). The 6.0.x codegen wins recorded
  in the draft hold — e.g. `resolve_order_chain_100` 207 µs,
  `mark_all_steps_complete` 65 µs. No regressions from patra 1.10.3.

### Known issues

- **`ct_eq` duplicate-fn warning** — the build emits
  `warning: lib/sigil.cyr: duplicate fn 'ct_eq' (last definition
  wins)`. sigil 3.0.1's dist re-published *with* its native
  `ct_eq(a, alen, b, blen)`, which collides with the deliberate
  `src/compat.cyr` shim (the 1.5.5 `UPSTREAM-1` insurance against
  sigil dropping the symbol). Both forward to identical branchless
  constant-time semantics, so "last definition wins" is harmless;
  it is **not** a `cyrlint` finding (the collision is across pinned
  deps, not `src/*.cyr`) so the blocking CI lint gate stays green.
  Resolved upstream by **libro 2.6.3**, which migrates its 5 call
  sites to `ct_eq_bytes_lens` directly and lets the shim retire —
  but 2.6.3 is deferred (see below).
- **libro 2.6.3 deferred** — the latest libro (and the transitive
  sigil 3.5.7 / agnosys 1.2.8 it pulls) makes `cycc` 6.0.14 abort
  silently: the compiler exits 0 but emits **no output**, so the
  driver reports `compile failed (exit0)`. The enlarged single
  compilation unit appears to trip a `cycc` internal limit
  (functions / fixups). libro is held at **2.6.2** for this release;
  patra 1.10.3 (which builds cleanly) ships. Re-attempt the libro
  bump — and the attendant `ct_eq` shim retirement — once the `cycc`
  unit-size limit is raised or libro's footprint shrinks. File
  upstream against MacCracken/cyrius (silent abort on large units)
  and track the libro bump as a follow-up.

### Operator notes

- **Wipe `./lib/` after pulling this version.** `./lib/` is
  gitignored and populated by `cyrius deps` from the
  version-pinned snapshot, but `cyrius deps` does **not** detect a
  toolchain-major change and refresh stale entries. A stale
  pre-1.7.1 `./lib/` shadows the 6.0.x stdlib's typed-Str
  `exec_*_str` family (consumed since 1.6.1), emitting
  `undefined function 'exec_vec_str' / 'exec_env_str'` warnings.
  `rm -rf lib && cyrius deps` clears it. CI is unaffected — it
  starts from a clean checkout.

---

## [1.7.0] — 2026-05-11

**Boot-to-shell MVP path.** `default_services(BOOT_MINIMAL)` and
`build_boot_sequence(BOOT_MINIMAL)` now register/announce **agnoshi
as a console shell** (no `aethersafha` Wayland dependency). This
unblocks the AGNOS closed-beta MVP — kernel + kybernet + agnoshi
reaching a shell prompt on real iron without the desktop compositor
stack.

### Added

- **`default_services(BOOT_MINIMAL)`** now registers **agnoshi** alongside
  daimon. Console-mode shell, no `aethersafha` dependency, no `daimon`
  dependency. Same binary path (`/usr/lib/agnos/agnoshi`) as the
  desktop-mode shell; agnoshi handles the console-vs-terminal distinction
  itself. Process-alive health check (10s interval, 3 failures).
- **`build_boot_sequence(BOOT_MINIMAL)`** gains `STAGE_SHELL` announcement
  ("Start agnoshi (console shell)"). Pairs with the services-side change
  so the boot log surfaces the shell stage in minimal mode the same way
  it does in desktop mode.

### Changed

- `default_services(BOOT_MINIMAL)` service count: **1 → 2** (daimon +
  agnoshi). Consumers asserting the previous count (kybernet ≤1.2.0,
  test fixtures) need to update — see kybernet 1.2.1 for the consumer
  bump that picks this up.
- `build_boot_sequence(BOOT_MINIMAL)` step count: **6 → 7**.

### Tests

- `tests/tcyr/types_b.tcyr` — service-count assertion bumped 1→2;
  new `svcs_has_name(min_v, "agnoshi")` assertion. **40 passed, 0 failed**
  (was 39).
- `tests/tcyr/types_a2.tcyr` — step-count assertion bumped 6→7;
  new `steps_has_stage(min_s, STAGE_SHELL)` assertion. **18 passed, 0 failed**.

### Backward compatibility

- **Breaking for service-count assertions in BOOT_MINIMAL** only. Any
  consumer treating BOOT_MINIMAL as a "daimon-only" mode will see one
  additional service registered. agnoshi is a process-alive service —
  if it isn't present at `/usr/lib/agnos/agnoshi`, the service
  will fail health checks but won't block boot (default-failure-tolerant
  health check).
- BOOT_SERVER, BOOT_DESKTOP, BOOT_EDGE, BOOT_RECOVERY behavior **unchanged**.

### Motivation

The AGNOS closed-beta MVP is **boot-to-shell on real hardware** —
kernel + PID 1 + shell prompt on iron. Previously the only mode that
launched a shell (BOOT_DESKTOP) required `aethersafha` (Wayland
compositor, not yet Cyrius-ported, blocked on Asahi-class driver work).
Adding a no-deps agnoshi to BOOT_MINIMAL unblocks the MVP path without
waiting on the compositor.

---

## [1.6.3] — 2026-05-11

**1.6.x arc closeout.** Lands L3 end-to-end (the carry-forward
from 1.6.2) via a statically-linked test helper, plus the
arc-closing P(-1) audit per CLAUDE.md procedure. Findings in
[`docs/audit/2026-05-11-audit.md`](docs/audit/2026-05-11-audit.md):
**0 CRITICAL / 0 HIGH**; 2 MEDIUM closed with regression tests
(signal-mask inheritance into spawned services; empty envp
dropping PATH); 3 LOW (1 closed, 2 documented). Closes the
2026-04-26 audit's PID-1 graduation re-audit trigger.

### Added

- **`qemu/helpers/l3-helper.cyr`** — 12 KB statically-linked
  cyrius binary. Spawned by argonaut's `fork_exec_service` from
  `pid1_harness_l3`; writes `sid=N pid=M\n` to `/l3.marker` via
  raw syscalls (no shell, no dyn-loader). Sidesteps the
  busybox-shell-path blockers from 1.6.2 (Arch's busybox is
  dynamically linked; even after bundling ld-linux a parent-side
  waitpid hang remained that didn't reproduce outside the
  harness). Its own minimal `cyrius.cyml` lists only the
  `syscalls` stdlib module — no libro / sigil / sakshi
  transitive pull-in.
- **`qemu/helpers/cyrius.cyml`** — 30-line minimal manifest
  for the helpers subproject. Pins cyrius 5.10.44 (matches
  argonaut's pin); no external deps.
- **`qemu/build-initramfs.sh`** — builds the L3 helper from its
  subdir, then stages it as `/bin/l3-helper` in the initramfs
  alongside the argonaut binary and busybox.
- **`src/pid1_harness.cyr` `pid1_harness_l3`** — now wires the
  full path: `fork_exec_service(/bin/l3-helper)` → waitpid →
  read `/l3.marker` → parse `sid=N pid=M` → assert `n == m`.
  Output via raw `sys_write` to fd 1 (the 1.6.2 debug session
  revealed that the `print()` + `str_println()` builder chain
  silently dropped output on the PID-1 path under some
  conditions; raw writes are unbuffered and reliable). The
  `audit-l3-fork-setsid` unit shape from `audit_findings.tcyr`
  is now validated end-to-end under real PID 1
  (`sid=59 pid=59` on local KVM runs).
- **`docs/audit/2026-05-11-audit.md`** — full 1.6.x closeout
  audit report. Summary table, per-finding analysis, scope
  notes, bench impact, test count delta.

### Security (1.6.x closeout audit findings)

- **[MEDIUM-1, closed]** `fork_exec_service` child path
  inherited the PID-1 supervisor loop's SIGTERM/SIGINT/SIGCHLD
  block (added at 1.6.2). Services spawned with that mask
  can't receive shutdown signals — the kernel queues them
  against the masked process indefinitely. New
  `reset_child_signal_mask()` helper in `src/process_mgmt.cyr`
  calls `sys_sigprocmask(SIG_SETMASK, empty_set, 0)` before
  `sys_execve`. Regression in `audit_findings.tcyr`
  `closeout-medium1-fork-exec-sigmask-reset`.
- **[MEDIUM-2, closed]** `fork_exec_service` passed an empty
  envp to spawned services — the 1.6.2 fix for the
  nested-fork-via-`exec_env_str` bug punted on the
  map→flat-cstrs conversion. Services lost PATH silently. New
  `build_default_envp()` helper produces a minimal vec with
  `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`.
  Full per-service env override tracks as a roadmap item.
  Regression in `closeout-medium2-fork-exec-envp-path`.
- **[LOW-1, closed]** `pid1_harness_requested` substring match
  added boundary checks (start-of-buffer / space / tab / NL on
  both sides). Pre-1.6.3 raw substring match would have
  accepted `argonaut.harness=11` or `noargonaut.harness=1`
  (neither shows up in practice, but the safety property is now
  explicit).
- **[LOW-2, documented]** `/proc/cmdline` read buffer capped at
  1024 bytes. Linux `CONFIG_CMDLINE_SIZE` is typically 2048
  or 4096; argonaut deployments don't have very long cmdlines.
  Bump when a consumer surfaces a need.
- **[LOW-3, documented]** `qemu/build-initramfs.sh` `ldd`
  output parsing — handles the two common shapes (`lib => path`
  and bare absolute paths) but theoretical edge case for paths
  containing spaces. Documented; no fix shipped.

### Stats

- **28 .tcyr suites / 741 assertions** pass under cyrius
  5.10.44 (was 28 / 735 at 1.6.2; +6 for the closeout
  regressions M1 + M2 + the helper-fn unit checks).
- **Binary x86_64 ~1.00 MB** (1033368 bytes,
  `CYRIUS_DCE=1`) — effectively unchanged from 1.6.2.
- **L3 helper binary**: 11936 bytes static cyrius ELF.
- **qemu harness wall time**: ~0.5 s under KVM
  (`pid1-harness-test.sh` covers M3 + L3 end-to-end).
- 1 audit re-trigger CLOSED: argonaut graduating to true PID 1
  (queued in `docs/audit/2026-04-26-audit.md` since 1.4.0).

### Disposition

1.6.x arc CLOSED at 1.6.3. PID-1 surface is now validated
end-to-end under qemu — boot to supervisor loop (1.6.0), clean
shutdown via signalfd (1.6.2), orphan reap under real-PID-1
reparenting (1.6.2 M3), and fork_exec_service controlling-TTY
decoupling via setsid (1.6.3 L3). The static L3 helper pattern
also unlocks future end-to-end tests for any service-lifecycle
behaviour that needs validation under real PID 1 — drop a
helper next to `l3-helper.cyr`, spawn via `fork_exec_service`,
assert via marker file.

Remaining 1.6.x carry-forwards (still open, gated on external
work): native aarch64 CI runner; WitnessAnchor publishing
(AGNOS federation protocol); durable signing-key rotation
(kybernet key-management surface); per-service env override
(map→flat-cstrs conversion in fork_exec_service).

## [1.6.2] — 2026-05-10

PID-1 harness extensions, partial. Lands signal-handled clean
shutdown + M3 (orphan-reap under real-PID-1 reparenting) end-to-end
inside qemu; L3 (fork_exec_service controlling-TTY decoupling)
end-to-end is deferred to 1.6.3 after the harness path hit two
compounded blockers documented in the source. Also fixes the
1.6.0-discovered double-fork bug in `fork_exec_service`.

### Added

- **`src/pid1_harness.cyr`** — opt-in self-test mode activated
  by `/proc/cmdline argonaut.harness=1`. `pid1_harness_requested`
  reads `/proc/cmdline` and substring-matches the flag.
  `pid1_harness_m3` forks a child that forks a grandchild and
  exits, leaving the grandchild reparented to argonaut (PID 1);
  asserts `proc_table_reap_orphans` collects it via the
  supervisor-loop tick. Production boots never carry the flag.
- **`src/main.cyr` signal-handled supervisor loop** — blocks
  SIGTERM / SIGINT / SIGCHLD via `sys_sigprocmask(SIG_BLOCK)`
  and reads them through a non-blocking signalfd. SIGTERM or
  SIGINT breaks the loop and calls `sys_reboot(RB_POWER_OFF)`
  for a clean shutdown; SIGCHLD wakes the reap path on the
  next tick. Replaces the 1.6.0 "qemu-timeout is the only
  exit path" wart.
- **`src/main.cyr` early-mount block** — mounts `/proc`,
  `/sys`, `/dev` (devtmpfs) when running as PID 1 so
  subsequent code sees them. Equivalent to the early sysroot
  setup every real PID-1 does; kernel hands argonaut the
  initramfs cpio with nothing auto-mounted.
- **`qemu/pid1-harness-test.sh`** — wrapper that boots with
  `argonaut.harness=1` on the kernel cmdline and asserts the
  M3 + harness-done markers via the qemu serial output.
  Falls back to TCG + warning when `/dev/kvm` isn't readable;
  surfaces the `l3 deferred-to-1.6.3` marker so the wrapper's
  exit status confirms the gated path reached.
- **`qemu/build-initramfs.sh` dynamic-loader bundling** —
  detects when the staged busybox is dynamically linked
  (`file ... | grep dynamically linked`) and copies
  `/lib64/ld-linux-x86-64.so.2` + each NEEDED library (per
  `ldd`) into the initramfs at the same path. The 1.6.2 L3
  prototype path was blocked by execve returning ENOENT until
  this landed; the loader is now bundled regardless of which
  harness variant runs.
- **`docs/architecture/002-qemu-pid1-harness.md`** updated
  with the harness-mode contract (cmdline flag, M3 path,
  marker list, L3 deferral note).

### Fixed

- **`src/process_mgmt.cyr` `fork_exec_service`** — pre-1.6.2
  the child's `exec_env_str(argv, env)` call **forked again**
  internally (since exec_*_str is fork+exec, not just exec).
  The intermediate's `setsid` then applied to the wrong
  process; the grandchild that actually exec'd the service
  binary inherited the intermediate's session id rather than
  becoming its own session leader. Replaced with a direct
  `sys_execve(str_data(binary), argv_buf, envp_buf)` after
  building argv/envp in-place — the child is already in the
  forked context, no nested fork needed. Env-vec handling
  also corrected: `svc_def_env` returns a map, not a vec, so
  the pre-1.6.2 `exec_env_str(argv, env)` was reading garbage
  for envp; an empty envp is now passed (no consumer
  currently needs envp; full map → flat-cstrs lands when one
  does).

### Deferred to 1.6.3

- **L3 end-to-end harness path.** Prototyped at 1.6.2 with the
  fork_exec_service + busybox-shell shape but hit a
  parent-side waitpid hang after the dyn-loader fix landed.
  The fork_exec_service double-fork bug was discovered + fixed
  in this slot, but the harness shape needs more work — likely
  a statically-linked test helper bundled into the initramfs
  rather than going through busybox. Tracked in the file
  comment in `src/pid1_harness.cyr:pid1_harness_l3`.

### Stats

- **28 .tcyr suites / 735 assertions** unchanged from 1.6.1.
  Per-suite asserts unaffected by the PID-1 harness work (it's
  gated on `getpid() == 1` and inert under `cyrius test`).
- **Binary x86_64 ~1.00 MB** (1034568 bytes, `CYRIUS_DCE=1`).
  +6 KB vs. 1.6.1 for `src/pid1_harness.cyr` + the signalfd
  supervisor loop + the early-mount block.
- **qemu/boot-test.sh** + **qemu/pid1-harness-test.sh** both
  green under KVM + `-cpu host,+invtsc` locally. Boot wall
  time ~0.3 s; harness wall time ~0.5 s (M3 + 200 ms grandchild
  reap window).

## [1.6.1] — 2026-05-10

Toolchain + cleanup combined slot. Consumes the upstream cyrius
fix argonaut filed at 1.5.2 (`exec_vec_str` / `exec_env_str` /
`exec_capture_str` — typed Str-shape siblings of the cstr-shape
`exec_*` family), migrates every argonaut call site, drops the
`audit_log_new` shadow warning by renaming the wrapper, and
flips the determinism-only `health_exec.tcyr` assertions back
to strict expected-result form now that the silent-failure path
is closed.

### Changed

- **`cyrius.cyml`** — `[package].cyrius` pinned `5.10.34` →
  `5.10.44`. Ten upstream slots picked up (5.10.35–.44 mix of
  codegen polish + the `exec_*_str` typed-shape fix).
- **`src/process_mgmt.cyr`** — `run_safe_cmd` →
  `exec_vec_str(argv)`; `spawn_service` → `exec_env_str(argv,
  env)`; `fork_exec_service` child body → `exec_env_str(argv,
  svc_def_env(svc_def))`. The pre-1.6.1 `exec_vec` / `exec_env`
  calls silently mis-execed when argv elements were Str (which
  is every argonaut call site — `svc_def_binary`, `svc_def_args`,
  `safe_cmd_args` all return Str). The new typed-shape variants
  `str_data` each element on the way into `execve`.
- **`src/health.cyr`** — `check_command` →
  `exec_vec_str(argv)`. Same fix shape.
- **`src/audit.cyr`** — `audit_log_new` →
  `argonaut_audit_log_new` (the libro chain-wrapper). Drops the
  `duplicate fn 'audit_log_new' (last definition wins)`
  warning that fired on every build since sigil 3.0.1 added
  its own `audit_log_new`. The two functions are unrelated;
  the shadow was benign last-wins behaviour but the
  build-time noise was a constant smell. All 16 argonaut /
  test call sites migrated atomically.
- **`tests/tcyr/health_exec.tcyr`** — assertions flipped from
  `assert(cmd_ok == 0 || cmd_ok == 1, "cmd det")` to
  `assert_eq(check_command(str_from("/bin/true"), 5000), 1, ...)`
  + `assert_eq(check_command(str_from("/bin/false"), 5000), 0, ...)`.
  +1 strict assert on `execute_health_check`'s HC_COMMAND
  branch as well. Closes the "exec_vec may not find binaries
  via Str path" caveat noted in the pre-1.6.1 comment.

### Stats

- **28 .tcyr suites / 735 assertions** pass under cyrius
  5.10.44 (was 28 / 734 at 1.6.0; +1 for the strict
  `execute_health_check` HC_COMMAND assertion the determinism
  caveat blocked).
- **Binary ~1.00 MB** (1028760 bytes) — effectively unchanged
  from 1.6.0 (the `_str` variants are byte-identical to the
  cstr variants on the hot path; the `str_data` call is
  inlined under DCE).
- 1 audit-noted warning class CLOSED:
  `duplicate fn 'audit_log_new'` no longer fires.

### 1.6.1 → 1.6.x carry-forwards

Still open for 1.6.2+:
- **1.6.2** — PID-1 harness extensions (signal-handled clean
  shutdown via signalfd-blocked SIGTERM/SIGINT; M3 + L3
  end-to-end coverage gated on `/proc/cmdline argonaut.harness=1`).
  Unblocked by the 1.6.1 `exec_vec_str` migration (L3
  end-to-end needs `fork_exec_service` actually working).
- **1.6.3** — 1.6.x arc closeout P(-1) audit.
- Native aarch64 CI runner — still gated on runner
  allocation.
- WitnessAnchor publishing / durable signing-key rotation —
  still gated on external work (AGNOS federation protocol,
  kybernet key-management surface).

## [1.6.0] — 2026-05-10

**PID-1 graduation.** Argonaut now runs as `/sbin/init` under
qemu, validated end-to-end via the new `qemu/` harness adapted
from the kybernet pattern (pull pattern, not code — the harness
is standalone). Closes the 2026-04-26 audit's "argonaut
graduating to true PID 1" re-trigger as a 1.6.x arc-opening
event; corresponding closeout re-audit slots at the end of the
arc.

### Added

- **`src/main.cyr` PID-1 supervisor loop** — when
  `sys_getpid() == 1`, after the standard init prints, argonaut
  enters a 100 ms-tick loop that calls `init_reap_services(init)`
  on each tick (drains zombies via the M3 orphan-reap path
  added in 1.5.0). Returning from `main` while PID 1 panics the
  kernel ("Attempted to kill init"); the loop holds the process
  open until external signal / `sys_reboot` from outside.
  Non-PID-1 runs (`cyrius test`, dev binary smoke) unchanged —
  the path is gated on the runtime `getpid()` check.
- **`qemu/build-initramfs.sh`** — stages a minimal cpio with
  argonaut as `/sbin/init`, bundles busybox if present
  (`/usr/lib/initcpio/busybox`, `/usr/bin/busybox`, or
  `/bin/busybox`), installs minimal `/etc/hosts`, creates
  console/null/ttyS0 device nodes (best-effort under sudo).
  Rebuilds argonaut if the manifest is newer than the binary.
- **`qemu/boot-test.sh`** — runs the cpio under
  `qemu-system-x86_64`, asserts three boot markers
  (`argonaut: init system ready` →
  `argonaut: all systems nominal` →
  `argonaut: pid1 loop ready`), fails on missing marker or
  kernel panic ("Attempted to kill init"). Auto-picks kernel
  from common paths (override via `$1`); default 15 s timeout
  (override via `$2`).
- **`docs/architecture/002-qemu-pid1-harness.md`** — second
  numbered architecture doc; documents producer commands,
  marker contract, the KVM-required invariant-TSC gate (sakshi
  panics without CPUID 0x80000007 EDX bit 8; qemu TCG doesn't
  expose it), kernel + initramfs sizing, future M3/L3
  end-to-end shape, re-audit trigger.

### Changed

- **`qemu/boot-test.sh`** uses `-enable-kvm -cpu host,+invtsc`
  when `/dev/kvm` is readable; falls back to
  `-cpu max,+invtsc` (will fail under TCG with a clear
  diagnostic) otherwise. KVM accel is effectively required for
  the harness — documented in arch doc 002.
- **`.gitignore`** — added `/qemu/initramfs/` (staging tree)
  and `/qemu/initramfs.cpio.gz` (build output) so the
  checked-in shape is the scripts only.

### Stats

- **28 .tcyr suites / 734 assertions** pass under cyrius
  5.10.34 — unchanged from 1.5.5 (no production source
  changes other than the PID-1 loop, which is gated on
  `getpid() == 1` and inert during tests).
- **Binary x86_64 ~1.00 MB** (1028760 bytes, `CYRIUS_DCE=1`).
  +232 bytes vs. 1.5.5 for the supervisor loop body.
- **Initramfs ~376 KB** cpio.gz (argonaut binary + busybox).
- **Boot wall time:** ~0.3 s under KVM, ~2.5 s under TCG
  (kernel decompress dominates; argonaut init_new is ~50 µs).

### Deferred to 1.6.1+

- **M3 end-to-end** — orphan reap under real-PID-1
  reparenting from inside qemu (busybox helper that forks +
  exits; assert reaper collects via supervisor-loop tick).
- **L3 end-to-end** — `fork_exec_service` controlling-TTY
  decoupling validated by a test service writing
  `getsid(0)` to a tmpfs marker.
- **Signal-handled clean shutdown** — SIGTERM → `init_plan_shutdown`
  → `sys_reboot(RB_POWER_OFF)`; current 1.6.0 loop is
  sleep-and-reap only, relies on qemu-side timeout or
  external `sys_reboot`.
- **1.6.x arc closeout P(-1) audit** — mirrors the 1.5.5
  closeout; covers the PID-1 surface + signal handling
  (once landed) + any other 1.6.x additions.
- **Carry-forwards from 1.5.x** (still open): cyrius pin
  bump → 5.10.44 + `exec_vec_str` migration (unblocked by
  the upstream issue argonaut filed at 1.5.2);
  `audit_log_new` rename; WitnessAnchor publishing;
  durable signing-key rotation.

## [1.5.5] — 2026-05-10

**1.5.x arc closeout.** Final patch before 1.6.x; closes the
arc-spanning P(-1) audit pass per CLAUDE.md procedure
(roadmap review → cleanliness gate → bench baseline → internal
deep review → audit report → failing regression tests → fixes
→ post-audit benches → cleanup → downstream check → full
clean build). Full disposition in
[`docs/audit/2026-05-10-audit.md`](docs/audit/2026-05-10-audit.md).

### Security (1.5.x closeout audit findings)

- **[UPSTREAM-1]** sigil 3.0.1 dist tag re-published mid-arc
  for the third time, dropping `ct_eq` again (caught by the
  cleanliness gate). `src/compat.cyr` + `[deps.argonaut_compat]`
  self-reference re-installed and re-documented as a
  **permanent** fixture, not a 1.6.x-deferred cleanup —
  three observations of tag mutation in two weeks of arc work
  proves the upstream tag isn't a stable contract. Drops when
  libro migrates its own internal call sites to
  `ct_eq_bytes_lens` directly.
- **[MEDIUM-1, closed]** `lookup_etc_hosts` hoists its 8 KB
  scratch buffer to a module-scope static (`_etc_hosts_buf`)
  alloc'd lazily on first call and reused after.
  Pre-fix: bump-arena grew 8 KB / call. Post-fix: 8 KB total
  across the supervisor's lifetime. Probe via new
  `_etc_hosts_buf_ptr()` accessor; regression in
  `audit_findings.tcyr` `closeout-medium1-etc-hosts-stable-buf`
  asserts the buffer pointer stays identical across 100
  successive resolves.
- **[MEDIUM-2, closed]** `audit_log_record_persistent` now
  returns `0` when `patrastore_append` reports failure
  (libro non-zero error convention). The in-memory chain
  still carries the entry (rolling it back would break the
  hash linkage for subsequent appends); the 0 return signals
  "disk diverged from chain; treat as unrecorded for
  durability". Same contract on the `_with_agent` variant.
  Regression in `closeout-medium2-persist-disk-fail` via a
  new `_audit_ext_test_force_disk_fail` test hook (avoids
  the fragility of simulating real fs-readonly conditions
  in CI).
- **[MEDIUM-3, closed]** `audit_log_open_persistent` calls
  `chain_verify` after `chain_from_entries` on replay; verify
  failure closes the store and returns 0, so callers see the
  same "open failed" signal as for any other open-time error
  rather than silently accepting tampered on-disk state.
  Regression in `closeout-medium3-persist-tamper-rejected`
  via a new `_audit_ext_test_mutate_first_detail` helper
  that mutates a row's `det` column directly via
  `patra_exec(UPDATE ...)` bypassing the audit_log API; the
  reopen-then-verify path rejects the resulting chain.
- **[LOW-1, closed]** TCP health-check dispatcher pre-resolves
  the target host once and dispatches to a new
  `tcp_connect_ip(ip, port, timeout)` core fn rather than
  letting `check_tcp_connect` re-resolve internally. Removes
  the redundant `/etc/hosts` read on the hot path and
  closes the (narrow) TOCTOU window between resolve and
  connect. `check_tcp_connect` retained as a BC wrapper.
- **[LOW-2, closed]** HTTP_GET branch rejects port values
  outside `[1, 65535]` at parse time with a clear
  `"HTTP check: port out of range"` message rather than
  silently connecting to a wraparound port. Regression in
  `closeout-low2-http-port-range`.
- **[LOW-3, closed]** New `sanitize_host_for_header(host)`
  defense-in-depth gate in `src/health.cyr`: rejects any host
  string containing a control byte ([0..31] or DEL) before
  the value reaches the `Host:` header builder. The resolver
  gate already blocks CRLF-containing inputs at parse / lookup
  time; this is a second gate so a future refactor that
  skips the resolver doesn't re-open an HTTP-injection class.
  Regression in `closeout-low3-http-host-crlf` (CRLF, bare
  LF, embedded NUL, empty all rejected; alphanumeric +
  dotted-quad accepted).
- **[LOW-4, documented]** `audit_ext_init`'s static-flag
  guard isn't atomic. Argonaut 1.5.x is single-threaded —
  no thread spawn points in the call graph — so the race is
  speculative. Re-evaluate when argonaut grows its first
  intentional thread.

### Changed

- **`src/resolver.cyr`** — `lookup_etc_hosts` uses
  `_etc_hosts_buf` module static instead of per-call
  `alloc(8192)`. `_etc_hosts_buf_ptr()` accessor added for
  the regression test.
- **`src/audit_ext.cyr`** — `PersistentAuditLog` grows a
  `_force_disk_fail` slot at offset +24 (1.5.5 test hook,
  default 0). `audit_log_open_persistent` adds
  `chain_verify` on replay; `audit_log_record_persistent` +
  `_with_agent` return 0 on patrastore failure; new test
  hooks `_audit_ext_test_force_disk_fail` and
  `_audit_ext_test_mutate_first_detail` (not public API —
  prefixed with `_` and called only from
  `tests/tcyr/audit_findings.tcyr`).
- **`src/health.cyr`** — new `sanitize_host_for_header(host)`
  helper. `check_tcp_connect` split into a thin
  resolve-then-call wrapper around the new `tcp_connect_ip`
  core. HTTP_GET branch gains the port-range gate, the
  Host-header sanitize gate, and uses the pre-resolved IP
  to the TCP connect.
- **`src/compat.cyr`** — restored after sigil 3.0.1 dist
  re-publication; permanent fixture now (was 1.5.2 retirement,
  1.5.1 first install).
- **`cyrius.cyml`** — `[deps.argonaut_compat]` self-reference
  restored.

### Removed

- **`src/test_*.cyr`** orphan stubs — `test_advanced.cyr`,
  `test_api.cyr`, `test_audit.cyr`, `test_display.cyr`,
  `test_header.cyr`, `test_init.cyr`, `test_lifecycle.cyr`,
  `test_modules.cyr`, `test_serde.cyr`, `test_types.cyr`.
  Predate `tests/tcyr/`; not referenced by anything in
  production or the CI workflows. State.md's "stale stub
  cleanup" deferral closes here.

### Added

- **`docs/audit/2026-05-10-audit.md`** — full closeout audit
  report (summary table, per-finding analysis, downstream
  consumer check, bench-impact note). Replaces the 1.4.0
  audit doc as the canonical reference for the 1.5.x arc
  surface.
- **`tests/tcyr/audit_findings.tcyr`** — 5 new test groups
  (`closeout-medium1-etc-hosts-stable-buf`,
  `closeout-medium2-persist-disk-fail`,
  `closeout-medium3-persist-tamper-rejected`,
  `closeout-low2-http-port-range`,
  `closeout-low3-http-host-crlf`); +14 assertions.

### Stats

- **28 .tcyr suites / 734 assertions** pass (was 28 / 720 at
  1.5.4; +14 for the closeout regressions).
- **Binary ~1.00 MB** (1024256 bytes, `CYRIUS_DCE=1`).
  Effectively unchanged from 1.5.4 — the audit fixes are
  small surface tweaks, the orphan stub removal didn't shift
  the DCE-eliminated set since the stubs were already
  dead.
- Dead-code floor: ~2,114 unreachable functions NOPed under
  DCE (was ~2,140 at 1.5.4 — the orphan stub removal +
  the tcp_connect_ip split reduce the unreachable set).
- Bench: no measurable regression on existing groups
  (`bench-history.csv` 1.5.5-baseline → 1.5.5-post-audit).

### Disposition

1.5.x arc CLOSED at 1.5.5. **0 CRITICAL / 0 HIGH** findings;
3 MEDIUM (all closed with regression coverage); 4 LOW
(3 closed, 1 documented); 2 UPSTREAM (1 mitigated locally
via permanent shim, 1 filed against sigil at 1.5.4).
Argonaut 1.5.5 is BC-clean for kybernet's declared pin
surface (kybernet's coordinated-bump tracked in kybernet's
own roadmap). 1.6.x picks up the QEMU PID-1 harness +
re-audit on PID-1 graduation + native aarch64 CI runner.

## [1.5.4] — 2026-05-10

Cross-arch — restores aarch64 builds. argonaut hasn't been
cross-built since the cc3 era; cyrius's `cc5_aarch64`
translator converts x86_64 syscall numbers + ABI at codegen, so
no argonaut source changes are required. CI / release publish
`argonaut-<VER>-aarch64-linux` alongside x86_64 as best-effort
(skip without failing when the toolchain release didn't bundle
`cc5_aarch64`). Surfaces an upstream sigil Ed25519-aarch64
verify quirk during the sweep; filed against sigil with a clean
minimal repro.

### Added

- **`.github/workflows/ci.yml`** — `Cross-build aarch64
  (best-effort)` step after the x86_64 build: warns + skips
  without failing when `cc5_aarch64` isn't in the toolchain bin
  dir; otherwise builds `build/argonaut-aarch64`, verifies ELF
  magic + `file` reports `aarch64`. `Smoke test (aarch64 via
  qemu-user)` runs the binary under `qemu-aarch64(-static)` if
  available and grep-asserts `"all systems nominal"`.
  Conditional aarch64 artifact upload (only when produced).
- **`.github/workflows/release.yml`** — same cross-build step;
  release archive includes `argonaut-<VER>-aarch64-linux` when
  the binary was produced. `SHA256SUMS` glob auto-picks up the
  aarch64 binary alongside x86_64.
- **`scripts/aarch64-sweep.sh`** — developer-facing local
  validation. Builds the x86_64 + aarch64 binaries, smokes via
  `qemu-aarch64`, then runs the full `.tcyr` sweep with a
  known-failure budget (`audit_extended.tcyr`, `audit_findings.tcyr`).
  Exits non-zero only when a failure lands outside the budget
  or any build fails.
- **`docs/architecture/001-cross-arch-aarch64.md`** — first
  numbered architecture doc. Documents the producer command,
  CI smoke shape, qemu-user emulation limits (fork/reap +
  setsid don't replicate fully), the upstream sigil Ed25519
  quirk, and the real-hardware validation pathway.

### Filed upstream

- **sigil `2026-05-10-ed25519-verify-aarch64-accepts-wrong-pk.md`**
  — `ed25519_verify(pk, msg, len, sig)` returns 1 for the wrong
  public key on aarch64 (qemu-user 11.0.0-1 repro on x86_64).
  Native x86_64 returns 0 correctly. Both the minimal sigil-only
  repro and the libro `proof_verify_signed` downstream shape
  are included. Two root-cause hypotheses (NI-path dispatch
  regression vs. ct_eq aarch64 codegen) flagged for sigil-side
  investigation.

### Known-failure surface (documented, not regressions)

Two `.tcyr` suites fail under `qemu-aarch64`; both are
documented in `docs/architecture/001-cross-arch-aarch64.md`:

- **`audit_findings.tcyr`** — `audit-m3-reaper-orphans` and
  `audit-l3-fork-setsid` rely on `fork/waitpid` reparenting and
  `setsid/getsid` semantics qemu-user can't fully emulate.
  Real aarch64 hardware should pass these.
- **`audit_extended.tcyr`** — `audit-ext-sign-ed25519`'s
  "wrong vk rejected" assertion trips the upstream sigil quirk
  filed above. `audit-ext-persist`'s "open succeeds" also
  trips under qemu-user (qemu fs layer specifics). Net 47-2
  asserts in this suite still pass.

The `scripts/aarch64-sweep.sh` known-failure budget captures
both; CI smoke gates only on the main-binary smoke. Surface to
a real aarch64 runner once allocated (1.6.x roadmap).

### Stats

- **28 .tcyr suites / 720 assertions** native x86_64 — unchanged
  from 1.5.3 (no argonaut surface changes).
- **aarch64 sweep**: **26 of 28 suites / 605 assertions** pass
  under qemu-user via `scripts/aarch64-sweep.sh`; 2 suites
  inside the known-failure budget (see above).
- **Binary**: x86_64 ~1.00 MB (unchanged from 1.5.3); aarch64
  **~1.14 MB** (1141376 bytes). +140 KB delta tracks aarch64's
  fixed-width instruction encoding vs. x86_64 variable-length.

### Deferred

- **Native aarch64 CI runner** — RPi4 / Graviton / Ampere /
  Apple Silicon real-hardware boot smoke. Gated on runner
  allocation; the qemu-user-only known-failures should resolve
  on real hardware (fork/setsid emulation limits don't apply).
  Lands in 1.6.x once a runner exists.
- **sigil Ed25519 aarch64 verify fix** — upstream; consume via
  toolchain bump or sigil version bump once a fix lands. The
  argonaut-side workaround is documented as "sign + verify on
  the same arch — the supervisor is always single-arch".

## [1.5.3] — 2026-05-10

Libro extended surface — pulls forward libro 2.x audit-chain
features argonaut had only consumed at the in-memory chain level
(`src/audit.cyr`'s `audit_log_*` wrappers). New `src/audit_ext.cyr`
adds opt-in **PatraStore persistence** (record-by-record
write-through, chain replayed from disk on open), **snapshot
signing** (Ed25519 / ML-DSA-65 / hybrid via libro `proof_build_signed`),
and **merkle integrity** (root, inclusion proof, consistency proof
wrappers). `argonaut_init_new` wires the persistent log when
`config.audit_persist` is set; `init_audit_record` /
`init_audit_flush` dispatch helpers route through the wrapper or
the in-memory chain automatically.

### Added

- **`src/audit_ext.cyr`** — 1.5.3's headline module. Public API:
  - **Persistence**: `audit_log_open_persistent(path)`,
    `audit_log_record_persistent(pal, service, event_type)`,
    `audit_log_record_persistent_with_agent(...)`,
    `audit_log_flush_persistent(pal)`,
    `audit_log_close_persistent(pal)`,
    `audit_log_verify_persistent(pal)`. Backed by libro
    `patrastore_*`; chain replay uses `chain_from_entries`
    (preserves original `prev_hash` linkage — does NOT recompute,
    so verify holds across reopens).
  - **Merkle**: `audit_log_merkle_root(chain)`,
    `audit_log_inclusion_proof(chain, index)`,
    `audit_log_verify_inclusion(proof)`,
    `audit_log_consistency_proof(chain, old_size)`,
    `audit_log_verify_consistency(cp)`.
  - **Signing**: `audit_log_keygen()` (Ed25519),
    `audit_log_keygen_mldsa()` (FIPS 204 PQ),
    `audit_log_keygen_hybrid()` (AND-mode),
    `audit_log_sign_snapshot(chain, sk)`,
    `audit_log_verify_snapshot(proof, vk)`,
    `audit_log_signer_verifying_key(sk)`. Per-entry signing
    deliberately not surfaced — sign at snapshot boundaries
    (shutdown, runlevel transitions) for fixed cost vs.
    per-record overhead.
  - **`PersistentAuditLog` struct** (offsets +0 chain, +8 store,
    +16 path; `pal_chain` / `pal_store` / `pal_path` accessors).
    No `#derive(accessors)` — keeps the cu fn-count headroom.
  - **`audit_ext_init()`** — one-shot guarded init for
    `fl_init` / `ed25519_init` / `patra_init`. Called lazily by
    every entry point in the module; safe to invoke directly
    from consumer code if eager init is desired.
- **`tests/tcyr/audit_extended.tcyr`** — 47 assertions across 4
  groups: `audit-ext-merkle` (root, inclusion 0 + 3, oob,
  empty-chain edges, consistency 2→4, cp oob); `audit-ext-sign-ed25519`
  (keygen, snapshot sign, own-vk verify, wrong-vk reject, empty
  / 0-input edges); `audit-ext-persist` (open / record / close /
  reopen / replay / verify / extend / sign-over-replayed);
  `audit-ext-init-integration` (default config = in-memory;
  `config_set_audit_persist(1)` + `config_set_audit_path` →
  persistent wrapper attached; replay round-trips through
  `argonaut_init_new`).

### Changed

- **`src/types.cyr`** — `ArgonautConfig` grows 64 → 80 bytes:
  `audit_persist` (offset +64, default 0) and `audit_path`
  (offset +72, default `/var/log/argonaut.patra`). New
  accessors `config_audit_persist` / `config_audit_path` and
  fluent setters `config_set_audit_persist` /
  `config_set_audit_path`. Default config keeps persistence
  off — opt-in via the setters.
- **`src/init.cyr`** — `ArgonautInit` grows 56 → 64 bytes with
  a new `persistent_audit` slot at offset +56 (0 when in-memory
  only). `argonaut_init_new` opens the PatraStore-backed log
  when `config.audit_persist == 1`; on open failure (read-only
  fs, bad path) it falls back to in-memory and leaves the
  wrapper slot at 0 — init still completes, callers detect via
  `init_audit_log_persistent(init) == 0`. `init + 40`
  (existing `audit_log` chain ptr) stays a valid AuditChain
  regardless of persistence mode (preserves backward
  compatibility with consumers using `init_audit_log`).
- **`src/main.cyr` + `tests/test_header.cyr`** —
  `src/audit_ext.cyr` added to the include chain after
  `src/audit.cyr` (audit_ext consumes the event-type enum +
  severity mapping from audit.cyr).

### Stats

- **28 .tcyr suites / 720 assertions** pass under cyrius 5.10.34
  (was 27 / 673 at 1.5.2; +1 suite / +47 assertions for
  `audit_extended.tcyr`).
- **Binary ~995 KB → ~1.00 MB** (1023544 bytes,
  `CYRIUS_DCE=1`). +5 KB for the audit_ext wrapper module +
  ArgonautInit slot growth + config fields; libro's
  patra/sign/merkle paths were already linked (libro 2.6.2
  pulls them transitively even when unused, eliminated by DCE
  unless reachable from main).
- Dead-code floor: ~2,140 unreachable functions NOPed under DCE
  (was ~2,268 at 1.5.2 — the new module brings ~128 previously-
  dead libro fns into the reachable set).

### Deferred

- **WitnessAnchor publishing** — libro's `anchor_new(tree, chain)`
  + `anchor_with_prev(a, prev)` builds the cross-snapshot anchor
  primitive. Out of scope for 1.5.3 (no consumer with a
  cross-boot trust-pin mechanism yet); pick up when an AGNOS
  federation protocol surfaces (libro's own roadmap calls this
  out under "Ecosystem-blocked").
- **Signing-key rotation / persistence** — current shape generates
  an ephemeral signing key per `audit_log_keygen()` call.
  Long-running argonaut sessions across boots will want a
  durable key (libro `signing_key_from_seed` + sigil key
  storage). Lands when kybernet wires a real key-management
  surface; argonaut's API stays stable.
- **Per-entry signing** — explicitly omitted per the 1.5.3
  design note ("sign at snapshot boundaries, not on every
  record"). Re-evaluate only if a consumer surfaces an
  individual-entry trust requirement libro snapshot signing
  can't cover.

## [1.5.2] — 2026-05-10

Audit follow-up patch. Closes the 1.4.0 HIGH-1 deferral (the
reject-non-loopback gate that preserved the safety property at
the cost of feature surface) with a real IPv4 resolver. Filed the
1.6.x-deferred `lib/process.cyr` `exec_env` Str/cstr quirk
upstream against `cyrius` per their `docs/development/issues/`
convention. Side benefit: sigil 3.0.1's dist was re-published
upstream with `ct_eq` restored, so the 1.5.1 `src/compat.cyr`
shim + `[deps.argonaut_compat]` self-dep retire one minor early.

### Security

- **[HIGH-1, closed]** — `check_tcp_connect` and the HTTP_GET
  path in `execute_health_check` now route via
  `resolve_host_ipv4` rather than hardcoding `127.0.0.1`. The
  pre-1.4.0 silent-localhost-fallback class is gone (kept gone
  since 1.4.0's reject-non-loopback gate), and the
  configured-host-actually-probed feature surface is back.
  Unresolvable inputs short-circuit with a clear
  `"host did not resolve"` message; resolvable-but-unconnectable
  targets surface a distinct `"connect failed"` message. HTTP
  `Host:` header now echoes the configured host instead of
  hardcoded `127.0.0.1`, so virtual-host servers route the
  request correctly.

### Added

- **`src/resolver.cyr`** — IPv4 host resolution for health
  checks. `parse_ipv4(host)` is a strict dotted-quad parser
  (4 octets, each 0–255, no leading zeros — rejects
  CVE-2021-29923-style decimal/octal ambiguity). Returns the
  packed BE 32-bit IP on success, `-1` on any parse failure.
  `lookup_etc_hosts(host)` scans `/etc/hosts` line-by-line
  (handles leading whitespace, comments, inline comments,
  aliases, IPv6-line skip). `resolve_host_ipv4(host)` is the
  single public entry point — tries the parser, then the file
  scan. Full DNS via `gethostbyname` / `getaddrinfo` deferred
  (libc linkage; no consumer yet justifies the dep weight).
- **`write_ipv4_octets(dst, ip)`** in `src/resolver.cyr` —
  pairs with `sockaddr_in.sin_addr`; writes the 4 BE octets of
  `ip` into `dst[0..3]`. Replaces the per-octet `store8`
  blocks at the two health-check call sites.

### Changed

- **`src/health.cyr`** — `check_tcp_connect(host, port, timeout)`
  resolves `host` first, returns `0` on resolver miss without
  opening a socket. Dispatcher in `execute_health_check`
  pre-resolves so the resulting `HealthCheckResult.message`
  names the actual failure mode (resolver miss vs. connect
  failure). HTTP_GET path uses the same resolver + emits the
  configured host in its `Host:` header.
- **`src/main.cyr` + `tests/test_header.cyr`** — `src/resolver.cyr`
  added to the include chain ahead of `src/health.cyr`
  (health consumes the resolver).
- **`is_localhost_target`** in `src/security.cyr` retained as a
  public predicate for callers that need it; no longer the only
  path through the health-check dispatcher.
- **`tests/tcyr/audit_findings.tcyr`** — `audit-high1-resolver`
  group replaces the prior `audit-high1-localhost_target`
  group. +24 assertions: `parse_ipv4` accept / reject cases
  (well-formed quads, leading-zero CVE class, malformed shapes,
  hostnames, IPv6), `resolve_host_ipv4` round-trip,
  `/etc/hosts` resolution for `localhost`, end-to-end TCP /
  HTTP failure-mode discrimination (resolver miss vs. connect
  failure vs. unreachable).

### Removed

- **`src/compat.cyr`** + **`[deps.argonaut_compat]`** in
  `cyrius.cyml` — the 1.5.1 `ct_eq` shim is no longer needed.
  Sigil 3.0.1's dist was re-published upstream between 1.5.1 ship
  and 1.5.2 work-start with `ct_eq` restored as a public surface
  (alongside `ct_eq_bytes_lens`), so libro 2.6.2's
  `constant_time_eq_str` call site links cleanly without
  argonaut-side glue. `cyrius.lock` drops from 6 → 5 deps.

### Toolchain / docs

- **`docs/development/issues/2026-05-10-process-exec-str-cstr-ambiguity.md`**
  in the **cyrius** repo (not argonaut) — upstream issue report
  for the `exec_vec` / `exec_env` / `exec_capture` Str-vs-cstr
  silent-failure class. Documents the repro, root cause, two
  proposed fix shapes, and the argonaut-side workaround. Once
  the cyrius fix lands, argonaut consumes via toolchain bump
  and re-enables the gated `audit-l3-fork-setsid` /
  `health_exec.tcyr` strict-result assertions.

### Stats

- **27 .tcyr suites / 673 assertions** pass under cyrius 5.10.34
  (was 27 / 649 at 1.5.1; +24 for the HIGH-1 resolver coverage).
- **Binary ~990 KB → ~995 KB** (`CYRIUS_DCE=1`). +4 KB for
  the resolver module (`parse_ipv4` + `/etc/hosts` scan +
  `write_ipv4_octets`); some offset from removing the compat
  shim.

### Deferred

- **DNS resolution via `gethostbyname` / `getaddrinfo`** — out
  of scope for 1.5.2 (libc linkage; no consumer currently
  configured against a name argonaut can't resolve via
  `/etc/hosts`). Lands when a real consumer justifies the dep
  weight; the resolver module is the obvious extension point.
- **IPv6 transport (`::1`, `[fe80::]`, etc.)** — `resolve_host_ipv4`
  returns `-1` for v6 inputs; full AF_INET6 path is a separate
  initiative tied to the IPv6 socket-family work in the broader
  AGNOS network stack.
- **`audit_log_new` name collision** (carry from 1.5.1) — sigil
  3.0.1 still defines its own `audit_log_new`; argonaut's
  wrapper at `src/audit.cyr:91` shadows it (last-wins, benign
  but noisy). Rename to `argonaut_audit_log_new` deferred to
  the 1.6.x arc once kybernet is ready to follow.

## [1.5.1] — 2026-05-10

Toolchain + dep refresh. Cyrius pin 5.7.5 → 5.10.34 (70+ upstream
slots picked up: parser/codegen polish, stdlib additions
[`thread`, `random`, `result`], sakshi/sigil promoted from stdlib
to external git pins). Libro 2.0.5 → 2.6.2; patra 1.1.1 → 1.9.3.
CI / release workflows aligned with the agnosys / agnostik 5.10
pattern (versioned toolchain layout, lockfile-gated hash verify,
fmt-via-diff for the 5.9 `--check` no-op).

### Changed

- **`cyrius.cyml`** — `[package].cyrius` pinned `5.7.5` → `5.10.34`.
- **`cyrius.cyml`** — `[deps.libro]` pinned `2.0.5` → `2.6.2`,
  `[deps.patra]` pinned `1.1.1` → `1.9.3`. New `[deps.argonaut_compat]`
  self-reference auto-loads `src/compat.cyr` ahead of every
  compilation unit (build + every standalone `.tcyr` test).
- **`cyrius.cyml`** — `[deps].stdlib` trimmed: `sakshi` and `sigil`
  removed (libro 2.5+ promoted both to external git pins and patra
  1.9+ pulls sakshi as its own dep; they now land in `lib/` via
  `cyrius deps` transitive resolve and would duplicate-define
  against the version-pinned stdlib copy). `thread` and `random`
  added — libro 2.6.2's dist depends on both.
- **`/lib/`** — removed from the tree; gitignored. Now repopulated
  by `cyrius deps` from the version-pinned stdlib + git-pinned dep
  snapshots. Matches yukti / patra / agnosys / agnostik convention.
- **`.gitignore`** — adds `/lib/`, `cyrius-*.tar.gz`, `SHA256SUMS`.
- **`tests/tcyr/serde.tcyr`** — rewritten for the 5.10 `#derive(Serialize)`
  2-arg `_to_json(ptr, sb)` form (pre-5.8 was 1-arg returning Str).
  All 39 assertions pass under the new derive codegen.
- **`src/init.cyr`** — fmt pass under cyrius 5.10.34 (re-indent of
  two `str_builder` blocks; no behavioural change).

### Added

- **`src/compat.cyr`** — thin `ct_eq(a, alen, b, blen) → ct_eq_bytes_lens`
  alias. Libro 2.6.2's dist still calls bare `ct_eq` from
  `constant_time_eq_str` (5 call sites: chain verify, integrity
  walk, merkle root, anchor roots), but sigil 3.0.2 retired the
  name in favour of `ct_eq_bytes_lens`. Same signature, same
  constant-time semantics — just renamed. Wired into every
  compilation unit via `[deps.argonaut_compat]` in `cyrius.cyml`.

### Toolchain / CI

- **`.github/workflows/ci.yml`** — versioned toolchain layout
  (`~/.cyrius/versions/<V>/{bin,lib}` + symlinks) so cc5 5.10.9+
  resolves arch-peer includes (`syscalls_x86_64_linux.cyr` etc.);
  fmt check switched from `cyrius fmt --check` (no-op in 5.9.x —
  silent pass on drift) to `diff <(cyrius fmt $f) $f`; dep-hash
  verify is now lockfile-gated (skip with warning when
  `cyrius.lock` doesn't exist yet, enforce once committed).
- **`.github/workflows/release.yml`** — same toolchain + lockfile-
  gate updates as CI. Tag-style + version-verify gates unchanged.

### Stats

- **27 .tcyr suites / 649 assertions** pass under cyrius 5.10.34
  (was 27 / 649 under 5.7.5 — same coverage, regenerated against
  the new derive(Serialize) codegen).
- **Binary `652 KB` → `~990 KB`** (`CYRIUS_DCE=1`). The +338 KB
  jump tracks libro 2.6.2 bringing its full transitive surface
  (agnosys 1.0.4, sigil 3.0.1, sakshi 2.2.3) — under 2.0.5 these
  were stub-shimmed; the dist bundle now self-contains. ~2,262
  unreachable fns NOPed under DCE (was ~1,430).

### Deferred

- **Libro `ct_eq` shim** — drop `src/compat.cyr` once libro
  releases a version that calls `ct_eq_bytes_lens` directly.
  Track upstream; remove the `[deps.argonaut_compat]` self-dep at
  that time.
- **`audit_log_new` name collision** — sigil 3.0.1's dist defines
  `audit_log_new()`; argonaut's `src/audit.cyr:91` shadows it
  (last definition wins, argonaut's wrapper around `chain_new()`
  is what callers get). Benign but noisy at compile time —
  rename argonaut's wrapper (e.g. `argonaut_audit_log_new`) in a
  later minor once kybernet (the consumer) is ready to follow.

## [1.5.0] — 2026-04-27

PID-1 readiness minor — closes the three audit deferrals from
[`docs/audit/2026-04-26-audit.md`](docs/audit/2026-04-26-audit.md)
(MEDIUM-1, MEDIUM-3, LOW-3) with regression coverage. The QEMU
PID-1 boot harness that the audit gated end-to-end M3 / L3
validation on slips to 1.6.0; the syscall-level fixes themselves
ship now so consumers (kybernet, AGNOS boot) can adopt them
ahead of the harness.

### Security

- **[MEDIUM-1]** sd_notify peer-credential check now wired.
  `notify_bind` enables `SO_PASSCRED` on the AF_UNIX/SOCK_DGRAM
  socket; new `notify_try_recv_authenticated(fd, expected_pids)`
  uses `recvmsg` + `SCM_CREDENTIALS` and drops any datagram whose
  kernel-stamped sender PID isn't in the expected set. New
  `init_notify_bind(init, path)` opt-in + `init_notify_fd(init)`
  accessor; `init_poll_health` drains authenticated messages when
  a notify fd is registered. Closes the spoof primitive flagged
  against `READY=1` / `WATCHDOG=1` injection. `pid_in_vec` helper
  in `src/notify.cyr`.
- **[MEDIUM-3]** generic-`waitpid` reaper for orphans landed.
  `argonaut_init_new` now calls
  `prctl(PR_SET_CHILD_SUBREAPER, 1)` (non-fatal — kernels < 3.4
  return EINVAL and we fall back to tracked-PID-only reaping).
  `proc_table_reap_orphans()` drains `waitpid(-1, ..., WNOHANG)`
  in a bounded loop (256-iter guard) and is called from
  `init_reap_services` after the existing tracked reap. Resolves
  the zombie accumulation gap when argonaut graduates from
  systemd-delegate to true PID 1.
- **[LOW-3]** `fork_exec_service` now `setsid`s the child and
  redirects stdout / stderr to `/dev/null` after the existing
  stdin redirect. Service log output stops mixing into argonaut's
  stdio; signals on argonaut's controlling TTY (e.g. `^C` when
  foregrounded for testing) no longer reach service children.
  Production wiring should swap `/dev/null` for a journal fd.

### Added

- **`notify_try_recv_authenticated(fd, expected_pids)`** in
  `src/notify.cyr` — `recvmsg` + `SCM_CREDENTIALS` peer-cred
  variant of `notify_try_recv`.
- **`pid_in_vec(pids, pid)`** in `src/notify.cyr` — linear
  membership test for tiny pid sets.
- **`proc_table_reap_orphans()`** in `src/process_mgmt.cyr` —
  bounded `waitpid(-1, ..., WNOHANG)` drain.
- **`init_notify_bind(init, path)` + `init_notify_fd(init)`** in
  `src/init.cyr` — opt-in sd_notify socket binding for consumers
  that want per-service authenticated `READY=1` / `WATCHDOG=1`
  observation in their poll loop.
- **`notify_fd` field on `ArgonautInit`** (offset 48). The struct
  grows from 48 → 56 bytes; downstream consumers that allocate
  the struct via `argonaut_init_new` pick this up transparently.
- **3 new groups in `tests/tcyr/audit_findings.tcyr`** —
  `audit-m1-notify-cred` (7 assertions, real socketpair +
  PASSCRED + cross-PID drop test), `audit-m3-reaper-orphans` (3
  assertions, fork-and-orphan grandchild collected via subreaper +
  reap_orphans), `audit-l3-fork-setsid` (3 assertions, child
  `getsid(0)` after `syscall(112)` equals own PID — platform
  validation; end-to-end via QEMU in 1.6.0).

### Changed

- **27 test suites / 649 assertions** (was 27 / 637; +12 across
  the M1 / M3 / L3 groups).
- **Binary 650 KB → 652 KB** (`CYRIUS_DCE=1`) for the
  `notify_try_recv_authenticated` recvmsg path, the orphan reaper
  loop, the prctl + setsid + dup2 syscalls, and the
  `init_notify_bind` opt-in surface.

### Deferred to 1.6.0

- **QEMU PID-1 boot harness** — minimal initramfs + kernel boot
  + assertion harness that runs argonaut as PID 1 and validates
  the M3 / L3 integration end-to-end (orphan reap under real
  PID-1 reparenting; service detached from controlling TTY).
  Tracked in [`docs/development/roadmap.md`](docs/development/roadmap.md).
- **HIGH-1 follow-up** — real host resolver for non-loopback
  health checks. The 1.4.0 fix rejects non-loopback targets
  explicitly; the resolver restores the feature surface.

### Verified

- `cyrius lint` clean across `src/*.cyr`, `tests/tcyr/*.tcyr`,
  `tests/bcyr/*.bcyr`.
- `cyrius fmt --check` clean across all sources.
- `cyrius deps --verify` → 2 verified, 0 failed.
- Full test sweep: 27 suites, 649 assertions, 0 failures.
- `CYRIUS_DCE=1 cyrius build` produces 652584-byte ELF;
  `./build/argonaut` exits 0 with the standard sakshi span trace.

### Notes

- The audit-1.4.0 disposition table claimed M1's helper shipped
  unwired in 1.4.0. It hadn't actually landed — 1.5.0 ships both
  the helper and the `init_poll_health` wiring in one go.
- The `lib/process.cyr` `exec_env` Str/cstr quirk noted in
  `tests/tcyr/health_exec.tcyr` (Str pointers passed where the
  kernel wants `char*`) blocks unit-level shell-exec testing of
  the L3 fix path. The audit explicitly gated this on the QEMU
  harness; the 1.5.0 L3 regression test validates the platform
  setsid syscall directly. Filing the `exec_env` cleanup as a
  stdlib upstream issue is on the 1.6.0 plate.

---

## [1.4.0] — 2026-04-26

P(-1) hardening minor — full security audit cycle, CLAUDE.md split into
durable rules + a `docs/development/state.md` volatile snapshot, eight
audit findings landed with regression tests. CVE / 0day landscape
research scoped to 2025–2026 init / service-manager class
(systemd-coredump CVE-2025-4598, snap-confine × systemd-tmpfiles
CVE-2026-3888, systemd-machined CVE-2026-4105, sd_notify spoofing
class). Two HIGH, three MEDIUM (one shipped, two deferred to 1.4.x
patches with helpers in place), four LOW. Full report in
[`docs/audit/2026-04-26-audit.md`](docs/audit/2026-04-26-audit.md).

### Security

- **[HIGH-1]** `src/health.cyr` — `check_tcp_connect` and HTTP_GET
  hardcoded the destination address to `127.0.0.1` while pretending
  to consult the caller-supplied host argument. Health checks against
  any non-loopback target silently probed localhost, so the supervisor
  could mark a service "healthy" based on an unrelated localhost
  responder. Until a resolver lands, both paths now reject any host
  string that isn't `127.0.0.1`, `localhost`, or `::1` — explicit
  failure with a "non-loopback target" message instead of a
  misleading green badge. New helper: `is_localhost_target(host)` in
  `src/security.cyr`.
- **[HIGH-2]** `src/notify.cyr:92` — `sys_mkdir("/run/argonaut", 493)`
  created the notify-socket parent directory mode 0o755, leaving the
  AF_UNIX sd_notify socket reachable by every local user. Combined
  with the absence of a peer-credential check (MEDIUM-1, see below),
  any local process could inject fake `READY=1` / `MAINPID=<pid>`
  notifications. Mode tightened to **0o700** (`sys_mkdir(...,
  448)`). One-line fix; argonaut is the only consumer of
  `/run/argonaut`.
- **[MEDIUM-2]** `src/health.cyr` HTTP_GET — the request `path` was a
  raw pointer into the URL Str's data buffer with no NUL terminator,
  then passed to `str_builder_add_cstr` which reads until NUL. The
  GET line therefore contained undefined trailing bytes whenever the
  URL had a path component. Now heap-allocates a `path_len + 1`
  buffer, `memcpy`s the path bytes, NUL-terminates, and emits the
  copy.
- **[MEDIUM-4]** `src/process_mgmt.cyr` `read_pid_file` — same class
  as CVE-2025-4598's PID-recycling primitive, applied to argonaut's
  pid-file consumption: file content was trusted without verifying
  the file's owner uid or rejecting world-writable mode bits. New
  `read_pid_file_safe(path, expected_uid)` opens via `sys_open` +
  `SYS_FSTAT`, rejects mode `& 0o022` and `st_uid != expected_uid`
  before parsing the integer. The legacy `read_pid_file` now
  delegates with `expected_uid = -1` (skip-check) so existing
  callers keep working; production wiring should pass the service's
  expected runtime uid in a 1.4.x patch.
- **[LOW-1]** `src/edge_boot.cyr` `unlock_luks` — `mapped_name` was
  checked for non-empty only, allowing slashes / control bytes to
  flow through into the `/dev/mapper/<name>` path. Now validated
  against `[a-zA-Z0-9_-]{1,32}` via the new `validate_mapper_name`
  predicate (matches yukti's sysfs-basename rule).
- **[LOW-2]** `src/edge_boot.cyr` `verify_rootfs_integrity` —
  `root_hash` length was checked but its character set wasn't.
  Cryptsetup's positional argv catches this in practice; defense in
  depth says reject early. New `is_hex64(s)` predicate enforces
  exactly 64 chars in `[0-9a-fA-F]`.
- **[LOW-4]** `src/process_mgmt.cyr` `load_env_file` — env files
  larger than the 8 KB read buffer were silently truncated.
  `lseek(SEEK_END)` probe in front of the read fails with a
  distinct return code when the file exceeds 8 KB, so misconfigured
  env files don't ship as silently-half-loaded.
- **[LOW-5]** `src/health.cyr` HTTP response status parser — code
  positions were hardcoded to offsets 9–11, valid only for
  `HTTP/1.x ` prefixes. Now finds the first space and parses the
  three digits after it; any HTTP/x.y prefix length parses
  correctly.

### Deferred to 1.4.x patches (regression in audit, helper unwired)

- **[MEDIUM-1]** sd_notify peer-credential check via `recvmsg` +
  `SCM_CREDENTIALS`. Demoted from HIGH-class once HIGH-2 closed the
  socket-reachability primitive. The protocol-level
  `SO_PEERCRED` / `NotifyAccess=` model is still the right
  defense-in-depth; helper function lands in 1.4.x with the
  `init_poll_health` wiring.
- **[MEDIUM-3]** Generic-`waitpid` reaper for orphans. Required only
  when argonaut runs as actual PID 1 (the AGNOS boot path); dormant
  under the systemd-delegate consumer. Plumbing
  (`prctl(PR_SET_CHILD_SUBREAPER)` enrol + a `waitpid(-1, ...,
  WNOHANG)` sweep) lands together with the QEMU-PID-1 boot test
  harness in 1.4.x.
- **[LOW-3]** `fork_exec_service` `setsid` + stdout/stderr `dup2`.
  Same gating as MEDIUM-3 — needs the QEMU harness to validate
  that decoupling from the controlling TTY doesn't break the
  current test fixtures.

### Added

- **`docs/audit/2026-04-26-audit.md`** — full P(-1) audit report
  (external CVE landscape, 12 findings, disposition table,
  re-audit triggers).
- **`docs/development/state.md`** — live state snapshot (version,
  toolchain, binary size, suites, bench snapshot, dep pins,
  consumers, in-flight). Refreshed every release per the
  CLAUDE.md split.
- **`tests/tcyr/audit_findings.tcyr`** — 30 assertions across 3
  groups (HIGH-1 localhost gate, LOW-1 mapper-name predicate,
  LOW-2 hex64 predicate). Each finding has at least one positive
  + one negative case; HIGH-1 has end-to-end
  `execute_health_check` assertions confirming non-loopback TCP
  and HTTP targets return `passed = 0` with the explicit
  "non-loopback" message.
- **Validation helpers** in `src/security.cyr`: `is_hex64(s)`,
  `validate_mapper_name(name)`, `is_localhost_target(host)`. All
  pure / reusable.
- **`read_pid_file_safe(path, expected_uid)`** in
  `src/process_mgmt.cyr` — the M4 fix; legacy `read_pid_file`
  delegates.

### Changed

- **`CLAUDE.md` rewritten** to the agnosticos
  `example_claude.md` template — durable rules only (project
  identity, goal, key principles, hard constraints, P(-1) /
  work loop / security hardening / closeout process, cyrius
  conventions, CI/release rules, doc tree). Volatile state moved
  to `docs/development/state.md`. Adds the new
  CLAUDE-file-mandated `Rules (Hard Constraints)` and `Cyrius
  Conventions` sections; the `# DO NOT` block from prior
  versions is folded into the new Rules section.
- **`docs/development/state.md` is now the live state snapshot**
  and the source of truth for current version / binary size /
  suite count / bench snapshot / consumer status.
- **27 test suites / 637 assertions** (was 26 / 607; +1 suite
  + 30 assertions for the audit regressions).
- **Binary 641 KB → 650 KB** (CYRIUS_DCE=1) for the validation
  helpers + `read_pid_file_safe` + tightened HTTP path / status
  parsing.

### Verified

- Pre-audit baseline `bench-history.csv` label
  `v1.4.0-pre-audit`; post-audit `v1.4.0-post-audit`. All 29
  benchmarks within noise band; no regressions, small
  improvements on `init_new_desktop` (27 → 26 µs),
  `mark_all_steps_complete` (79 → 76 µs), `plan_shutdown_*`
  (22 → 20 µs).
- `cyrius lint` clean across `src/*.cyr`, `tests/tcyr/*.tcyr`,
  `tests/bcyr/*.bcyr`.
- `cyrius fmt --check` clean across `src/*.cyr`.
- `cyrius deps --verify` → "2 verified, 0 failed".
- Full test sweep: 27 suites, 637 assertions, 0 failures.
- Smoke test: "argonaut: all systems nominal" on
  `./build/argonaut`.

---

## [1.3.0] — 2026-04-26

Toolchain + dep bump release. Cyrius 4.5.0 → 5.7.5, libro 1.0.3 →
2.0.5, manifest format `cyrius.toml` → `cyrius.cyml`. CI/release
workflows refactored to the yukti 5.7-era pattern (toolchain
version derived from `cyrius.cyml`, lockfile-gated `cyrius deps
--verify`, auto-discovered `cyrius lint` / `cyrius fmt --check`,
DCE build, ELF magic check, dual `vX.Y.Z` / `X.Y.Z` release tag
shapes). All 26 test suites / 607 assertions passing on the new
toolchain.

### Changed

- **Toolchain bump 4.5.0 → 5.7.5** (`cyrius.cyml`, was
  `.cyrius-toolchain` + `cyrius.toml`). Compiler renamed cc3 → cc5
  at v5.0.0; argonaut's cc3-era regression tests
  (`cc3_ptr_regression.tcyr`, `cc3_readfile_cap.tcyr`) keep their
  filenames as historical markers.
- **Libro 1.0.3 → 2.0.5**. Argonaut's libro consumers
  (`audit_log_*` wrappers in `src/audit.cyr`) sit above the
  `chain_verify` / `chain_append` API and were API-compatible with
  the 2.0 breaking change set (`verify_chain(entries)` →
  `verify_chain(entries, base_index)` is hidden behind the
  unchanged `chain_verify(log)` wrapper; argonaut's `details`
  values are always strings, so the 2.0 nested-canonical-JSON hash
  change is a no-op for the existing chain). Libro now consumed as
  a single-file dist (`dist/libro.cyr`) instead of 8 vendored
  modules — drops `lib/libro_*.cyr`.
- **Manifest format `cyrius.toml` → `cyrius.cyml`**. Yukti-pattern
  layout: `version = "${file:VERSION}"` so VERSION is the single
  source of truth, `[deps] stdlib = […]` lists 23 stdlib modules
  (added `ct`, `keccak` for libro 2.0's signing/anchoring paths;
  swapped `sakshi_full` → `sakshi`), `[deps.libro]` and
  `[deps.patra]` git stanzas. Patra is a transitive requirement
  of libro 2.0 (PatraStore audit-entry persistence path). Deletes
  `cyrius.toml` and `.cyrius-toolchain`.
- **`cyrius.lock`** introduced — sha256 of `lib/libro.cyr` and
  `lib/patra.cyr`. Generated by `cyrius deps --lock`, enforced by
  `cyrius deps --verify` in CI.
- **CI/release workflows** rewritten on the yukti-2.1.1 pattern.
  Toolchain version pulled from `cyrius.cyml`, `cyrius deps
  --verify` gates dep hashes, auto-discovered `cyrius lint`
  (warnings = fail) and `cyrius fmt --check` (drift = fail) sweep
  `src/` + `tests/tcyr/` + `tests/bcyr/`, build uses
  `CYRIUS_DCE=1`, ELF magic verified, smoke test gate retained.
  Release accepts both `v1.3.0` and `1.3.0` tag shapes; version
  verification trusts `${file:VERSION}` instead of grepping the
  manifest. CHANGELOG slice extracted by the section anchor.
- **Binary size 378 KB → 641 KB** (CYRIUS_DCE=1 build). +263 KB
  for libro 2.0's signing / anchoring / merkle / streaming
  surface + patra dependency. The cc3-era 197 KB → 378 KB jump
  in 1.2.0 was the libro 1.0 audit-chain landing; this jump is
  the libro 2.0 cryptographic feature expansion.
- **`scripts/bench-history.sh`** — `CC=cc3` default replaced with
  `cyrius bench` (cc3 was renamed cc5 at v5.0.0; the script's
  raw-cc invocation no longer matched the 5.x toolchain layout).

### Fixed

- **`tests/tcyr/serde.tcyr` — silent SIGSEGV on `json_build`
  call**. `lib/patra.cyr:2097` defines a 6-arg `json_build(buf,
  max, keys, vals, types, n)` that shadows the stdlib's 1-arg
  `json_build(pairs)`. Cyrius doesn't have function overloading
  and emits no arity warning; the late-bound patra version reads
  garbage for the missing 5 params and returns junk (observed:
  ptr=2). Refactored the test to build the expected `{"k1":"v1",
  …}` JSON object via `str_builder` directly. Production code
  was not affected — `json_build/1` is only called from this
  test. Patra-side rename or namespacing should be filed
  upstream.
- **`tests/tcyr/modules_c.tcyr:16`** — single 121-character line
  flagged by `cyrlint`; wrapped to two lines. Lint sweep now
  clean across all `src/*.cyr` + `tests/{tcyr,bcyr}/`.

### Removed

- **`lib/libro_*.cyr`** — 8 vendored libro 1.0.3 modules
  superseded by `lib/libro.cyr` from libro 2.0.5's `dist/`.
- **`cyrius.toml`**, **`.cyrius-toolchain`** — replaced by
  `cyrius.cyml`.
- **`lib/sakshi_full.cyr`** — replaced by `lib/sakshi.cyr`
  (cyrius 5.x stdlib module name).

### Verified

- `cyrius build src/main.cyr build/argonaut` clean (CYRIUS_DCE=1
  → 641 KB ELF, smoke test "all systems nominal").
- 26 test suites / 607 assertions, 0 failed.
- `cyrius lint` clean across `src/*.cyr`, `tests/tcyr/*.tcyr`,
  `tests/bcyr/*.bcyr`.
- `cyrius fmt --check` clean across `src/*.cyr` (no drift).
- `cyrius deps --verify` → "2 verified, 0 failed" against
  `cyrius.lock`.
- One known upstream warning passes through:
  `lib/syscalls_x86_64_linux.cyr:358: syscall arity mismatch` —
  benign, documented in cyrius v5.4.20 changelog as low-priority
  cleanup; resolves automatically when upstream lands the fix.

---

## [1.2.0] — 2026-04-13

### Added

#### Libro 1.0.2 Integration — Cryptographic Audit Chain
- **libro 1.0.2** replaces FNV-1a audit shim with SHA-256 hash-linked chain
- 8 libro modules: error, hasher, entry, verify, query, retention, chain, export
- Dependencies: sigil (SHA-256), bigint, chrono via `cyrius deps`
- `audit_log_new()` creates a libro `AuditChain` with UUID, RFC 3339 timestamps, SHA-256 hashing
- `audit_log_verify()` performs cryptographic chain integrity verification
- `audit_log_query_full(log, source, min_sev, agent, after, before)` — full QueryFilter with time range and agent_id
- `audit_log_record_with_agent(log, service, event_type, agent)` — agent-attributed events
- `audit_log_export_jsonl(log, fd)` / `audit_log_export_csv(log, fd)` — audit trail export
- `audit_entry_agent_id(e)` accessor

#### Lifecycle Audit Recording
- `ArgonautInit` carries an `audit_log` field (libro AuditChain)
- `init_audit_log(init)` accessor
- `init_start_service` records EVT_STARTING, EVT_STARTED / EVT_STOPPED_FAIL / EVT_READY_PASSED / EVT_READY_FAILED
- `init_stop_service` records EVT_STOPPING, EVT_STOPPED_OK / EVT_STOPPED_FAIL
- `init_restart_service` records EVT_RESTARTING
- `init_reap_services` records EVT_STOPPED_OK / EVT_CRASH_DETECTED
- `init_enforce_watchdog` records EVT_TIMEOUT_KILLED
- `init_poll_health` records EVT_HEALTH_PASSED / EVT_HEALTH_FAILED

#### P(-1) Scaffold Hardening
- `health_check_type_str(t)` — human-readable strings for HealthCheckType
- `ReapResult` struct for `init_reap_services` return values
- cc3 regression tests: `cc3_ptr_regression.tcyr`, `cc3_readfile_cap.tcyr`
- `audit_lifecycle.tcyr` — 17 assertions for lifecycle audit recording

### Fixed
- **Security**: non-http:// URLs rejected in HTTP health checks (was: silent port corruption)
- **Security**: `verify_emergency_auth` uses `constant_time_eq_str` (was: `str_eq` timing oracle)
- **Security**: `password_hash` upgraded from FNV-1a to SHA-256 via sigil
- **Correctness**: `execute_ready_check` initializes `timeout_ms` field (was: uninitialized heap)
- **Correctness**: zombie prevention — `sys_waitpid` after SIGKILL on ready-check failure
- **Correctness**: `generate_unit` emits correct systemd `Type=` per service type (was: always `Type=notify`)
- **Correctness**: `HealthCheckResult.check_type_str` set from actual check type (was: placeholder)
- **Correctness**: `resolve_service_order` / `resolve_service_waves` — external deps get `in_degree` entries; cycle detection uses `map_count(in_degree)`. Fixes false cycle detection when depending on unregistered services.
- **Correctness**: TCP health check verifies `SO_ERROR` via `getsockopt` (was: false positive on ECONNREFUSED)
- **Memory**: `fleet_registration_from_system` uses `str_clone` for stack-buffered values (was: dangling stack pointers)
- **Memory**: `notify_try_recv` uses static buffer (was: 1KB alloc per poll tick, never freed)

### Changed
- **audit.cyr**: 328-line FNV-1a shim → libro bridge (51% smaller)
- **Include order**: audit.cyr before init.cyr (init depends on audit)
- **Dependencies via `cyrius deps`** — `cyrius.toml` declares `[deps]` stdlib and `[deps.libro]`; no more manual vendoring
- **Include paths**: `lib/libro/X.cyr` → `lib/X.cyr` (flat layout from `cyrius deps`)
- **Binary size**: 197KB → 378KB (+181KB for libro + sigil SHA-256 + bigint)
- **Minimum toolchain**: cyrius 3.9.8 (`.cyrius-toolchain` file)
- CI/release workflows: `cyrius deps` + `cyrius build` + `cyrius test`, version from `.cyrius-toolchain`
- `cyrfmt` and `cyrlint` clean — zero warnings, zero format issues
- All documentation updated from Rust to Cyrius (README, ADRs, guides, quickstart, security, contributing)
- `scripts/bench-history.sh` rewritten for Cyrius
- `lib/fnptr.cyr` added to include chain (suppresses `fncall2` warning from hashmap)
- Test suites: 26 (607 assertions)

### Removed
- **FNV-1a hash** in audit.cyr and security.cyr — replaced by SHA-256
- **`lib/libro/`** directory — libro modules now resolved via `cyrius deps`
- **`lib/patra.cyr`** — unused vendored copy

---

## [1.0.0] — 2026-04-12

Argonaut 1.0.0 — init system and service manager for AGNOS, written in Cyrius.

All pre-1.0 features complete: boot sequencing, service lifecycle (simple/forking/oneshot), dependency resolution (Kahn's algorithm), health checks (HTTP/TCP/command/process-alive), watchdog enforcement, shutdown orchestration, runlevel switching, edge boot (dm-verity/LUKS/read-only rootfs), security enforcement (seccomp/Landlock/capabilities), sd_notify protocol, systemd unit generation, tmpfiles setup, API response builders, and cryptographic audit trail via libro.

---

## [0.96.1] — 2026-04-11

### Added
- API response builders: `init_list_services`, `init_system_status`, `init_system_metrics`, `init_boot_log`
- Boot execution plans: `init_boot_execution_plan`, `init_boot_execution_plan_waves`
- `safe_cmd_display()`, `to_prlimit_commands()`
- HTTP health check upgraded to full HTTP/1.x GET with status line parsing
- `sakshi_full.cyr` v0.7.0 — real span stack, ring buffer, UDP output
- Full sakshi tracing across all lifecycle events
- 8 new test suites (184 assertions), 8 new benchmarks (37 total)

### Changed
- Cyrius toolchain: cc2 → cc3, minimum version 3.4.0
- Binary size: 213KB → 197KB (heap buffers + sakshi_full)
- Test suites: 15 → 23 (579 assertions)

### Removed
- **`rust-old/`** — original Rust source (13,577 lines). All ported to Cyrius.

---

## [0.96.0] — 2026-04-08

### Added
- Sakshi integration — structured tracing via sakshi 0.5.0

### Changed
- Binary size: 207KB → 213KB (+6KB for sakshi)
- Test suites: 12 → 15 (395 assertions)

---

## [0.95.0] — 2026-04-08

### Added
- Full rewrite from Rust (13,577 lines) to Cyrius (6,124 lines — 2.2x compression)
- 13 source modules, 207KB statically linked ELF x86_64 binary
- `audit.cyr` — libro-compatible API shim (FNV-1a, replaced in 1.2.0)
- Edge boot: `parse_meminfo_total_mb()`, memory validation, fleet registration
- 12 test suites (395 assertions), 29 benchmarks
- CI/CD workflows for Cyrius toolchain

### Fixed
- Unknown service type transitions to STATE_FAILED (was stuck in STATE_STARTING)
- `/proc/meminfo` parsing implemented (was stub)
- `fleet_registration_from_system` reads real memory (was hardcoded 0)

---

## [0.90.0] — 2026-04-02

### Added
- Initial scaffold: types, boot sequences, service definitions, dependency resolution
- Boot modes: Server, Desktop, Minimal, Edge, Recovery
- Service management: registration, state machine, dependency-aware ordering (Kahn's)
- Shutdown planning: ordered steps with wall message, service stops, filesystem sync
- Runlevel system: Emergency, Rescue, Console, Graphical, Container, Edge
- Edge boot: read-only rootfs, dm-verity verification
- Health checks: HTTP GET, TCP connect, command, process-alive
- Emergency shell, crash action determination, safe command abstraction
- 148 tests

---

## Pre-0.90 (Rust era)

Features implemented in the original Rust codebase (v0.2.0–v0.9.0) and ported to Cyrius at v0.95.0. See `docs/benchmarks-rust-baseline.md` for Rust performance comparison. The Rust source was removed at v0.96.1.

Key milestones: v0.2.0 (hardening, `forbid(unsafe_code)`), v0.3.0 (process execution, ProcessTable), v0.4.0 (health check execution), v0.5.0 (runlevel switching), v0.6.0 (edge boot execution), v0.7.0 (API, audit, systemd integration), v0.8.0 (service types, resource limits, log rotation), v0.9.0 (seccomp, Landlock, capabilities, tmpfiles).
