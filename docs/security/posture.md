# Argonaut Security Posture

## Overview

Argonaut runs inside PID 1 (its own minimal binary, or kybernet) with root privileges.
Compromising the init process compromises the whole system. This document describes the
security measures argonaut actually implements, what it leaves to its consumer, and the
known gaps.

Findings and fixes are in [`docs/audit/`](../audit/) and in the Security sections of
the CHANGELOG.

**Two facts frame everything below:**

- **argonaut does not confine services.** It models seccomp / Landlock / capability
  policy but does not apply it. `fork_exec_service` passes each service definition to a
  consumer-registered pre-exec hook, in the child just before `execve`. A hook that fails
  aborts the service with exit 126 (fail closed). kybernet's hook applies the policy.
  **With no hook, none of that policy applies**
  ([ADR-013](../adrs/013-policy-enforcement-in-the-consumer.md)). The spawn child then sets
  the uid, gid and groups the definition names, and exits 126 if it cannot (1.20.0). A
  service that names none runs with PID 1's full root privileges.
- **argonaut makes syscalls itself:** process, socket, signalfd, mount and `*at` calls.
  Each goes through a stdlib `sys_*` wrapper or an arch-dispatched `ag_sys_*` in
  `src/syscall_compat.cyr`, never a literal number.

## Defense Layers

### 1. Execution and injection

| Measure | Detail |
|---------|--------|
| SafeCommand | Every external command is an explicit `{binary, args}` executed by `run_safe_cmd_timeout` (or, for a service's command check, `run_check_as`, which adds the service's environment, limits and pre-exec hook: ADR-015). It resolves the binary against a fixed PATH, puts the child in its own process group, calls `execve` directly with no shell, and waits against a deadline, killing the whole group on timeout |
| systemd unit generation | Escaping per setting: `%` doubled everywhere; `$` doubled on Exec lines; `"` and `\` escaped inside `Environment=`; a lone `;` written as `\;`; newlines folded. Keys and dependency names are validated, not escaped. A non-absolute binary is refused. A NUL byte and a trailing backslash are not handled yet (Known Gaps) |
| Device paths | `validate_device_path` requires `/dev/`, has no `..`, and allows a character whitelist only |
| dm-verity / LUKS parameters | The root hash must be 64 hex digits (`is_hex64`). Mapper names are validated (`validate_mapper_name`; no leading `-`), and `--` precedes positional arguments |
| tmpfiles | Entries must be absolute with no `..` (`validate_tmpfile_entries`). `tmpfiles_apply` walks every path component with `openat(O_PATH|O_DIRECTORY|O_NOFOLLOW)` and creates with `mkdirat` / `symlinkat` / `mknodat`. It sets owner and mode on an `O_NOFOLLOW` fd, and never follows a symlink. Modes are rendered in octal |
| HTTP health checks | `http://` only; control bytes in the path refused; ports range-checked and digits-only; the `Host:` header sanitised |

### 2. Boot integrity (edge mode)

| Measure | Detail |
|---------|--------|
| dm-verity | `veritysetup open` with `--restart-on-corruption`. A verity failure stops the edge boot before LUKS |
| Read-only rootfs | The root is remounted read-only, and writable state goes on tmpfs overlays with size limits and explicit modes. `/tmp` and `/var/tmp` are `noexec,nosuid,nodev` (sticky); `/var/run` and `/var/log` are `nosuid,nodev,mode=0755` |
| LUKS2 | `cryptsetup open --type luks2 --token-only --token-id 0 --tries 1 --`: the key comes only from the volume's token, with one attempt and no passphrase fallback. That the open succeeds does not prove that the volume is encrypted (Known Gaps) |
| TPM key-release policy | **Not argonaut's.** Which boot states the TPM releases the key to is set at enrolment, which kybernet owns. `pcr_bindings` is a read-out set, not a sealing policy. See [architecture note 005](../architecture/005-edge-boot-tpm-key-policy.md) |
| Boot budget | `EdgeBootConfig.max_boot_ms`; the result reports `within_budget` |

### 3. Process supervision

| Measure | Detail |
|---------|--------|
| Signalling the right process | Every tracked process has a pidfd (1.18.0, ADR-016). Signals go through it, and a process reaped elsewhere is never probed, waited on or signalled by its old number. With no pidfd (Linux < 5.3), argonaut signals only its own running child, probed first (B-7). Never any pid ≤ 1. Timed children run in their own process group, and a timeout kills the group |
| PID files | Read strictly: no symlinks, FIFOs or loose parsing; numeric only (`read_pid_file_safe`) |
| Service standard fds | Every service starts with fds 0, 1 and 2 open on `/dev/null`, even when PID 1 started without them (1.16.3) |
| Resource limits | Applied in the child before the pre-exec hook, as soft and hard limit; a refused limit fails the start closed with 126 (1.17.0, ADR-014) |
| Env files | Regular files only, opened non-blocking (a FIFO cannot hang PID 1), at most 8 KiB, valid variable names only; a bad file refuses the start or fails it closed (1.17.0) |
| Service names | Registration refuses a name outside `[A-Za-z0-9._-]`, empty, `.`, or holding `..`, and audits the refusal (`EVT_REGISTRATION_REFUSED`, 1.17.0) |
| Start and stop bounds | Oneshot and forking starts have a 90 s default timeout. A stop that times out escalates from SIGTERM to SIGKILL: to the process group in the ordered shutdown, to the process alone in `init_stop_service` and `proc_table_stop_all` |
| Restarts | Exponential backoff with a 100 ms floor, inside a restart window. `max_restarts` gives up, and the give-up is audited (`EVT_RESTART_LIMIT`) |
| Watchdog | An authenticated `WATCHDOG=1` refreshes the deadline from `watchdog_ms`; a service that misses it is killed and audited |
| Ordered shutdown | `init_execute_shutdown` stops services in reverse dependency waves within one budget. Every service ends STOPPED and audited |
| Orphans | PR_SET_CHILD_SUBREAPER plus an orphan sweep; PID 1 reaps every child |

### 4. sd_notify

| Measure | Detail |
|---------|--------|
| Socket | `SOCK_CLOEXEC`, with `SO_PASSCRED` required (`notify_bind`) |
| Sender authentication | `notify_try_recv_authenticated` accepts a datagram only from one of the service's pids |
| Malformed input | Truncated datagrams (`MSG_TRUNC` / `MSG_CTRUNC`) are dropped. `MAINPID` is strictly parsed |
| Passed descriptors | Any `SCM_RIGHTS` descriptor is closed before the verdict (1.16.2) |
| Flooding | At most 32 datagrams per supervisor tick. That bounds the time, not the memory (Known Gaps) |
| Unauthenticated receive | Removed at 1.17.0: `notify_try_recv` / `notify_drain` skipped sender authentication. `notify_try_recv_authenticated` is the only receive |

### 5. Emergency shell

| Measure | Detail |
|---------|--------|
| Default | `emergency_shell_default()` requires authentication and has no credential, so it denies until one is configured |
| Credential | A v1 Argon2id record: `v1$t$m$p$salt$tag`, with kybernet's bounds rejected rather than clamped. The Argon2 arena is a private `mmap`, unmapped before the verdict |
| Legacy | A 64-lowercase-hex unsalted SHA-256 digest is still accepted, for kybernet's migration. Retiring it is gated on kybernet (roadmap) |
| Comparison | Constant time. A null config or password denies |

### 6. Audit trail

| Measure | Detail |
|---------|--------|
| Hash-linked chain | Every lifecycle event goes into a [libro](https://github.com/MacCracken/libro) SHA-256 chain. It streams by default (hashed, not retained). Retention, persistence (patra), signed snapshots and merkle proofs are opt-in. A persistent record the disk refused is taken off the chain before the next one is linked, so the log still opens and verifies at the next boot. While the store cannot be read either, the next records are refused (the call returns 0) and not linked to an entry that may not be there |
| Event types | `ServiceEventType` in `src/audit.cyr`: enable / disable, start / started, stop OK / fail, restart, crash, timeout kill, health pass / fail (on change plus an hourly heartbeat), restart limit, and others |
| Tracing | sakshi structured tracing |

### 7. Supply chain

| Measure | Detail |
|---------|--------|
| Dependencies | libro and sigil are git dependencies pinned by tag; patra and sakshi come from the stdlib fold. `cyrius.lock` records a SHA-256 for every resolved file, and CI runs `cyrius deps --verify` |
| No package registry | All dependencies are AGNOS-maintained |
| Release artifacts | Source tarball, binaries, `SHA256SUMS` and `cyrius.lock`. No provenance attestation (see gaps) |

## CWE Coverage

| CWE | Name | Mitigation |
|-----|------|------------|
| CWE-78 | OS Command Injection | SafeCommand: explicit argv, `execve`, no shell |
| CWE-93 / CWE-74 | Injection into systemd units | Per-setting escaping; validated keys and dependency names |
| CWE-22 | Path Traversal | `validate_device_path`, `validate_tmpfile_entries`, absolute-binary check in `generate_unit` |
| CWE-59 | Link Following | `tmpfiles_apply` (`O_NOFOLLOW` walk, `*at` creation); strict PID-file reader |
| CWE-20 | Improper Input Validation | Hash, device-path and mapper-name validation; service names checked at registration (1.17.0); env-file variable names checked; strict PID-file and `MAINPID` parsing; port and URL checks; credential-record bounds |
| CWE-190 | Integer Overflow | Saturating backoff; Argon2 `m` bounded during digit accumulation |
| CWE-400 | Uncontrolled Resource Consumption | Restart window and limits, backoff floor, health deadlines, watchdog kills, notify drain cap, streaming audit chain |
| CWE-362 | TOCTOU | `*at` / `O_NOFOLLOW` tmpfiles. pidfd process identity closes the pid-recycling window (1.18.0); a forking service's pid file is still read before its pidfd is opened |
| CWE-269 / CWE-250 | Privilege management | **Consumer**: the fail-closed pre-exec hook (ADR-013), which owns the definition's uid, gid and groups as well. With no hook registered, argonaut's spawn child applies those three itself and exits 126 if one fails (1.20.0) |
| CWE-284 | Access control | Emergency-shell authentication (Argon2id, required by default); notify sender authentication |
| CWE-835 | Infinite Loop / hang | Deadline-bounded health checks, starts and stops; SIGKILL escalation |
| CWE-696 | Incorrect Behavior Order | Kahn's algorithm with cycle detection; ordered shutdown |
| CWE-829 | Untrusted Control Sphere | Tag-pinned, hash-locked AGNOS dependencies |

## Known Gaps

| Gap | Severity | Status |
|-----|----------|--------|
| No confinement without a hook | High (by design) | Without a registered pre-exec hook no seccomp, Landlock or capability policy applies, and a service whose definition names no uid runs as root. kybernet registers it |
| A LUKS2 volume that stores plaintext can be reported as unlocked | Medium | The header is not authenticated, and argonaut takes a successful `cryptsetup open` as proof. Library-only. D-1 of the [2026-12-26 audit](../audit/2026-12-26-audit.md); use cryptsetup 2.8.9 or later |
| A NUL byte in service text injects unit directives | Medium | Library-only (`generate_unit`). D-2 |
| A service can grow PID 1's memory through notify datagrams | Medium | Library-only: no known consumer binds argonaut's socket. D-3 |
| Ten smaller findings of the same audit | Low | D-6 to D-15, each with a roadmap item. One is in the shipped binary (a zombie can stay until the next signal), five are reached through kybernet's config |
| PID reuse on a kernel without pidfd | Low | Before Linux 5.3 argonaut falls back to probe-then-signal (ADR-016), exact only while argonaut is its children's only reaper |
| Log rotation | Low | Modelled only; not applied (`LogConfig`) |
| Legacy emergency credential | Low | Unsalted SHA-256 is still accepted beside Argon2id; retirement is gated on kybernet |
| SBOM / provenance | Low | No SBOM or SLSA provenance attestation |

## Module Map

| Capability | Module |
|------------|--------|
| Service lifecycle, health, watchdog, shutdown | `src/init.cyr` |
| Health checks | `src/health.cyr`, `src/resolver.cyr` |
| Boot sequencing | `src/boot.cyr`, `src/services.cyr` |
| Process execution, SafeCommand runner, pre-exec hook | `src/process_mgmt.cyr` (SafeCommand type in `src/types.cyr`) |
| Edge boot | `src/edge_boot.cyr` |
| sd_notify | `src/notify.cyr` |
| Policy modelling, emergency credential, validators | `src/security.cyr` |
| systemd units | `src/systemd.cyr` |
| tmpfiles | `src/tmpfiles.cyr` |
| Audit chain, persistence, signing | `src/audit.cyr`, `src/audit_ext.cyr` |
| Arch-dispatched syscalls | `src/syscall_compat.cyr` |
