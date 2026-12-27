# Argonaut Roadmap

Forward-looking work only. Completed work is in [CHANGELOG.md](../../CHANGELOG.md); live
state (version, binary size, suite count, dep pins) is in [`state.md`](state.md).

Each release below is pinned to the work it ships. The order is the dependency order: a
later release may assume everything above it. An item whose start depends on someone
else is in [Gated](#gated--1x-pinned-when-the-gate-opens). It gets a release number when
that gate opens.

---

## Release plan

**No release is pinned after 1.21.1.** Two kinds of work are left:
- the [open findings of the 2026-12-26 audit](#open-findings-of-the-2026-12-26-audit). Nothing blocks
  them. They take the next free number when they are scheduled;
- what is [Gated](#gated--1x-pinned-when-the-gate-opens): each item takes the next free number when
  its gate opens.

**Every release:**
- the security-hardening pass and the benchmark gate (CLAUDE.md);
- a closeout pass before each `X.Y.0`.

**The next cyrius pin has no release number.** 1.21.0 moved to 6.7.24, with libro and sigil
at the newest tags that build on it. The next move takes the next free number when a newer
cyrius is wanted; [its checklist](#every-cyrius-pin-move) is below.

---

## Open findings of the 2026-12-26 audit

[The audit file](../audit/2026-12-26-audit.md) has the evidence for each. 1.21.1 was approved for the
lost-exit repair alone, so it took none of them in. Each is written test-first, as every MEDIUM is
(CLAUDE.md).

| Finding | Severity, reach | What lands | Test |
|---|---|---|---|
| **D-1:** a changed LUKS2 header makes the edge-boot unlock succeed on a volume that stores plaintext | MEDIUM, library-only | Opening with a detached header that is on the verified root or was checked in memory. It needs a new parameter, so a minor. Before that, or beside it: read the active mapping's cipher after the open, and refuse any but the expected one | The genuine image and the changed one, in a VM |
| **D-2:** a NUL byte in service text injects directives into a generated unit | MEDIUM, library-only | `_unit_escape_into` drops byte 0, or `generate_unit` returns 0 for it | One per field: description, argument, environment value |
| **D-3:** a service can grow PID 1's memory through its notify datagrams | MEDIUM, library-only | The drain reads `READY` and `WATCHDOG` in the receive buffer. `notify_parse` stays | `reactor_spend.tcyr`: a tick with datagrams takes 0 B |
| **D-6:** the PID-1 loop can sleep on a child it has not reaped | LOW, shipped binary | Empty the signalfd, then reap, then poll | One pass of the loop, with a child that ends when the sweep has answered 0 |
| **D-7:** a command check that leaves a process behind adds one on every probe | LOW, kybernet | `run_check_as` kills the check's process group once the check has ended. `run_safe_cmd_timeout` does not: a mount helper may stay | N probes and a reap leave no process |
| **D-8:** a NUL shortens a command check, and a tmpfiles path in the command form | LOW, kybernet (the check) | Both are refused | `health_exec.tcyr`, `harden_proc.tcyr` |
| **D-9:** the HTTP check's request write has no deadline | LOW, kybernet | A URL has a length limit, or the write polls inside the deadline | A long URL is refused at once |
| **D-10:** a ready check allocates on every start | LOW, kybernet | One static check, one reused result, constant messages | `reactor_spend.tcyr`: a service with a ready check |
| **D-11:** a forking service whose pid file is refused is FAILED while its daemon runs on | LOW, kybernet | A definition without `pid_file` is refused before the fork; every other failed start ends the process group the parent led. Which owner a pid file may have when the service has a uid is to be decided (`read_pid_file` wants argonaut's own) | A refused start leaves no process |
| **D-12:** `tmpfiles_apply` does not range-check uid and gid | LOW, library-only | An id below -1 or above 4294967294 is refused | Both ends of the range |
| **D-13:** a description that ends in a backslash swallows `After=` | LOW, library-only | A space after a trailing backslash | `harden_proc.tcyr` |
| **D-14:** a service name is checked by its length and registered up to the next NUL | LOW, library-only | Registration keeps a NUL-terminated copy of the checked bytes. Mind the start-up figures of 1.21.0 | `register_names.tcyr` with a name from `str_split` |
| **D-15:** the pid a consumer puts into a service's record has no identity | LOW, library-only | Part of acting on `MAINPID=` ([Gated](#gated--1x-pinned-when-the-gate-opens)): argonaut takes the named process with a pidfd, and the end of the one it started is not the service's then | `service_exits.tcyr` |

---

## Every cyrius pin move

The procedure 1.16.0, 1.16.3 and 1.21.0 followed. It ships as its own release, or with
whatever release is next.

- [ ] Read cyrius's `docs/development/ecosystem-migration.md` for every release in range.
      List the changes that alter what already-compiling code computes. Scan `src/`,
      `tests/` and `qemu/helpers/` for each shape, with comments and strings stripped. A green
      suite proves nothing about them; the method is in CHANGELOG [1.16.0], [1.16.3] and
      [1.21.0] Audited.
- [ ] Move `cyrius` in `cyrius.cyml` and `qemu/helpers/cyrius.cyml`, and move `[deps.libro]`
      to the libro release that matches the new fold. Set `[deps.sigil]` to the sigil tag that
      libro pins, or to a later patch of it: the root's tag is the one that resolves, and
      cyrius prints a note that libro's was not used. For a later patch, build both ways and
      account for any byte that differs (at 1.21.0 there was none).
- [ ] **Re-diff the scaffolding fns that `sigil-argon2` and `sigil-mldsa` both define.**
      There are 15 at 3.14.10 (`state.md` Toolchain). They must stay identical for
      last-definition binding to be harmless.
- [ ] **Delete `cyrius.lock` and `lib/` before `cyrius deps`.** Otherwise old commit pins,
      and leaves the new toolchain no longer needs, survive into the lock.
- [ ] Check every resolved library against its upstream tag byte for byte.
- [ ] **Check that the new release ships both linux tarballs and a signed `SHA256SUMS`.**
      `scripts/ci-install-cyrius.sh` installs x86_64-linux for the CI and release jobs and
      aarch64-linux for the arm64 job, and refuses a release whose signature does not verify
      against its pinned key.
- [ ] **Check that the native and cross aarch64 builds still match** (`cmp`), before CI
      does. Build `src/main.cyr` with `--aarch64` on x86_64, and natively with the
      aarch64-linux tarball's `cycc` (on arm64, or under `qemu-aarch64`).
- [ ] Re-cut the qemu L3 helper (`qemu/helpers/`) with `CYRIUS_DCE=1`, as
      `qemu/build-initramfs.sh` builds it. Then delete the `cyrius.lock` its resolve writes.
- [ ] **Re-check the two stdlib layouts argonaut reads directly** (`state.md` Toolchain):
      - the hashmap entry slots walked in `src/init.cyr`;
      - the `str_builder` length that `src/health.cyr` resets.
- [ ] **Re-check `src/syscall_compat.cyr`.** Where the stdlib now wraps `getsockopt`,
      `getsid`, `setpgid`, `prlimit64` or `pidfd_send_signal`, move to the wrapper. Check
      each move with a before/after `qemu -strace` trace. As of 6.7.24 it wraps none of
      them; `clock_gettime` and `symlinkat` moved at 1.21.0.
- [ ] State the consumer floor: the oldest toolchain argonaut's own calls need (≥ 6.7.22
      today, for `sys_clock_gettime` and `sys_symlinkat`). Measure it: build the tree on
      that toolchain, and see the one before it refuse.
- [ ] **Attribute any binary-size change** by building the old pins under the new toolchain.
- [ ] Run the full gates, plus the bench gate against the baseline `state.md`'s Bench
      snapshot names.

---

## Gated — 1.x, pinned when the gate opens

| Item | Gate | What lands |
|---|---|---|
| **Retire the legacy emergency credential** (64 lowercase hex, unsalted SHA-256) | kybernet moves operators to v1 Argon2id records; its legacy arm calls `verify_emergency_auth` | `emergency_cred_kind` returns `ECRED_INVALID` for a legacy digest. Breaking, so a minor |
| **cgroup v2 membership per service** | kybernet owns cgroup setup today (`svc_def_cgroup_limits` is opaque to argonaut) | Kill-by-cgroup, and membership as the identity invariant beside the pidfd |
| **WitnessAnchor publishing** | Consumer demand and the AGNOS federation protocol | libro's anchor primitive, for cross-snapshot trust pins |
| **Durable signing-key rotation** | A key-management surface in kybernet | Today `audit_log_keygen()` makes an ephemeral key per call. argonaut's API stays stable |
| **Abstract-namespace notify socket** | A consumer that needs it | `notify_bind` on an abstract address |
| **dm-verity FEC** (`--fec-device`) | Edge storage that needs error correction | An optional FEC device in `verify_rootfs_integrity`. It names the kernel and cryptsetup versions it needs: CVE-2025-71161, CVE-2026-43132, CVE-2026-46130 and CVE-2026-72098 are in the kernel's FEC code, and `veritysetup verify` gave the FEC result in place of its own until 2.8.9 |
| **sd_notify `MAINPID=` / `STATUS=` / `RELOADING=1` / `STOPPING=1`** | A service that relies on them | These are parsed today, but only `READY=1` and `WATCHDOG=1` change state. `MAINPID=` settles D-15 of the 2026-12-26 audit |
| **Service log capture and rotation** (`LogConfig`, `log_config_default`, `svc_def_log_config`) | A design: where service output goes instead of `/dev/null` (a journal fd, files under a log dir), and who rotates. Kept, not removed, by the 1.17.0 decision | `fork_exec_service` wires stdout / stderr to the chosen sink, and `LogConfig` drives rotation |
| **Socket activation** (the `socket_activation` field, `socket_env_listen_fds`) | A design for the listening-socket protocol (it is not a scalar config key) and a service that needs it. Kept by the 1.17.0 decision | argonaut creates and passes the sockets, and sets `LISTEN_FDS` / `LISTEN_PID` |
| **`capability_setpriv_cmd`, `is_localhost_target`** | A call site. ADR-013 puts capability drops in the consumer's hook, and the health checks deliberately accept any IPv4 literal or `/etc/hosts` name. Kept by the 1.17.0 decision | Each is wired where a caller needs it |

---

## Kybernet-side (separate repo)

[kybernet](https://github.com/MacCracken/kybernet) consumes argonaut's `src/` as a
library. These items are kybernet's to do; each touches argonaut's surface.

- [ ] **Check what the unlocked volume is.** kybernet's edge boot builds the same `cryptsetup open` as
      `unlock_luks` and takes its exit status as proof, so by reading D-1 of the 2026-12-26 audit is
      there too, in a path that kybernet uses. Not tested there.
- [ ] **Hand reaping back to argonaut.** kybernet 1.13.0 (argonaut 1.21.0) reaps its services
      itself, because `init_reap_services` lost the exit of one that ended between its own pid
      probe and the orphan sweep. From 1.21.1 it returns that exit too. kybernet's roadmap has the
      item, and its boot gates decide. ⚠ D-15 of the 2026-12-26 audit becomes reachable then, and so
      does the SIGKILL that D-4 added: kybernet already writes a service's `MAINPID=` into the record.
- [ ] **Move operators to v1 Argon2id emergency credentials.** This opens the
      legacy-credential gate above.
- [ ] A control socket for agnoshi runtime commands.
- [ ] Real-hardware boot validation (RPi4, NUC).

---

## Standing rules

- **Policy enforcement belongs to the consumer.** By the 1.9.0 design argonaut does not
  apply seccomp / Landlock / capabilities. The `seccomp`, `landlock` and `capabilities`
  fields are opaque, and `fork_exec_service` hands each definition to the pre-exec hook,
  which fails closed (exit 126). kybernet's `service_sandbox.cyr` is that hook. With no
  hook, the spawn child sets the uid, gid and groups a definition names (1.20.0), and a
  service that names none runs with PID 1's root privileges. Do not describe argonaut itself
  as sandboxing services. Moving enforcement into argonaut would be a new design decision
  (an ADR), not a roadmap item.

- **Re-audit trigger.** Several severities (2026-08-24, 2026-10-14 and 2026-12-26) stay bounded only
  because the shipped PID-1 loop (`src/main.cyr`) never calls the service-lifecycle
  machinery. Re-rate them the day it calls `init_start_service`, `init_poll_health` or
  `init_notify_bind`.
- **Consumer floor.** A release that raises the toolchain a consumer needs says so under
  Breaking in the CHANGELOG.

---

## Non-goals

- **Container orchestration** — that's stiva
- **Package installation** — that's ark
- **Agent lifecycle** — that's daimon (argonaut manages the process, daimon manages the
  agent)
- **Scheduling and timer-based services** — that's samay (argonaut starts and stops; samay
  decides when)
- **D-Bus interface** — only if the AGNOS desktop requires it
- **Automating `docs/development/state.md`** — it is refreshed by hand as part of every
  release; no generator, CI gate or workflow commit
