# Mach & MIG core: Stage 2 and epic completion plan

The order of work for every open ticket in epic
[nextbsd/nextbsd#434 (E1 Mach & MIG core)](https://github.com/nextbsd/nextbsd/issues/434).
Each ticket carries its own `## Implementation brief (groomed 2026-10-20)`. That brief is
the source of truth for its file:line references, change list and done criteria. This page
covers only what no single ticket can: **ordering, cross-repo sequencing, and the rules
every change follows.**

Background: [namespace-separation plan](https://pkgdemon.github.io/nextbsd-mach-namespace-separation-plan.html),
[MIG restoration plan](https://pkgdemon.github.io/nextbsd-mach-mig-restoration-plan.html),
umbrella [#145](https://github.com/nextbsd/nextbsd-kernel/issues/145).

## Status (2026-10-20)

- **Wave 1 is done.** #270, #271, #272, #273 and #274 are merged, closing #166, #169, #129, nextbsd#66, #266 and #153.
- **Wave 2 is done.** #275, #276, #277 and #278 are merged, closing #151, #150, #149, #155, #152 and #265. The umbrella #145 is closed.
- **Follow-ups are done.** #280, #279, #281 and userland#331 are merged, closing #267, #268, #269 and userland#330.
- **Wave 3 round 1 is done.** userland#332 (#84 Phase A) and kernel #282, #283, #284, #285 and #287 are merged. #286 and #288 have been rebased onto main and are open.
- **Wave 3 round 2 is in progress:** the userland MIG clients for `task`, `host_priv` and `mach_host`, and the #93 groups 1, 3 and 6 wrappers.
- **Remaining:** round 3 (#93 groups 2, 4 and 5 in userland, after #286 and #288) and round 4 (#84 Phase C, deleting the old kernel traps).

## Ground rules (maintainer decision, 2026-10-20)

1. **The only acceptance gate is that existing CI passes as-is** in the repo the change lands
   in: the build plus the pinned [nextbsd-ci](https://github.com/nextbsd/nextbsd-ci) boot
   smoke test, on amd64 and arm64.
2. **No new tests, no new test infrastructure, and no hardware-verification gate.** No new
   nextbsd-ci markers, manifest or overlay rows, or pin bumps are made for this epic.
3. **Test-only tickets are closed as won't do.** [#156](https://github.com/nextbsd/nextbsd-kernel/issues/156)
   (the test harness) is closed for this reason.
4. Open design questions were resolved with a recorded default, marked in each brief as
   **"Decision (default — maintainer may override)"**. Override in the ticket before work
   starts, not in review.
5. **Reframing.** The cold-boot wedge that motivated Stage 2 was a userland `EV_CLEAR` bug
   (fixed in [userland#136](https://github.com/nextbsd/nextbsd-userland/issues/136)). Stage 2
   is a **correctness** project, not a wedge fix: port names stop being file descriptors and
   gain generations, reference counts become real, and fork and exit stop leaking task state.

## Where the work lands

Most of the work lands in **nextbsd-kernel** (`src-overlay/sys/compat/mach/`). Two tickets
need userland changes, and #66 lives in nextbsd/nextbsd but its remaining work is a kernel cleanup.

## Dependency graph

```mermaid
graph LR
  subgraph W1["Wave 1 — independent, on main"]
    K266["#266 fresh task on fork"]
    K153["#153 C4 fork/exec"]
    K166["#166 pset_signal in-flux"]
    K169["#169 knote re-home"]
    K129["#129 MIG-first skill (docs)"]
    N66["nextbsd#66 OOL cleanup"]
  end
  subgraph W2["Wave 2 — Stage 2 core"]
    K151["#151 C2b name table<br/>closes #149 #150"]
    K155["#155 C6 introspection"]
    K152["#152 C3 delete fd backing"]
    K265["#265 NMS on task death"]
  end
  subgraph W3["Wave 3 — libmach, cross-repo"]
    U84["userland#84 trap-first layering"]
    U93["userland#93 remaining entry points"]
  end
  K266 --> K153
  K166 --> K169
  K151 --> K155 --> K152 --> K265
  K151 -. rebase only .- K153
  U84 --> U93
```

Solid arrows are hard dependencies. The dotted edge is textual overlap only: whichever of
#151 and #153 lands second rebases.

## Order of work

### Wave 1: independent fixes on `main` (any order; can run in parallel)

| Ticket | What | Branch | PR closes | Notes |
|---|---|---|---|---|
| [#266](https://github.com/nextbsd/nextbsd-kernel/issues/266) | Recycled proc structs keep the previous process's task; fork reuses its space and task port | `mach/fresh-task-on-fork` | #266 | Land with or before #153. One PR may close both. |
| [#153](https://github.com/nextbsd/nextbsd-kernel/issues/153) | C4: fork inherits the bootstrap port only; exec destroys names and keeps special ports; `ipc_entry_list_close` rewrite; Linux-ABI guard | `stage2/c4-fork-exec` | #153 | Does **not** need #151. Port names are already not copied by `fdcopy()` on releng/15.1. It overlaps #151 in `ipc_entry.c:733-889` (rebase only). |
| [#166](https://github.com/nextbsd/nextbsd-kernel/issues/166) | `ipc_pset_signal` must honour the kqueue in-flux protocol | `fix/166-pset-signal-influx` | #166 | Lands before #169 (same file). |
| [#169](https://github.com/nextbsd/nextbsd-kernel/issues/169) | Re-home `EVFILT_MACHPORT` knotes on re-registration (`f_touch`) | `fix/169-machport-rehome-on-register` | #169 | After #166. #152 removes the fd-recycling trigger but **not** the bug, so #152 only says `Refs #169`. |
| [#129](https://github.com/nextbsd/nextbsd-kernel/issues/129) | Kernel-change skill: MIG-first, `.defs` workflow | `docs/129-mach-kernel-skill` | #129 | Docs only. Best landed first so that later agents use it. |
| [nextbsd#66](https://github.com/nextbsd/nextbsd/issues/66) | Out-of-line (OOL) receive: the userland half is done (userland PR #88); kernel cleanup remains | per brief | nextbsd#66 | Kernel-only. |

### Wave 2: Stage 2 core (strictly in this order)

| # | Ticket | What | Branch | PR closes | Depends on |
|---|---|---|---|---|---|
| 1 | [#151](https://github.com/nextbsd/nextbsd-kernel/issues/151) | **The pivot.** `is_table` becomes a real name-indexed table with per-slot generations; urefs move off `fp->f_count`; `ipc_entry_lookup` takes the space lock and honours `space`; per-space entry cap of 65,536 (`mach.ipc_space_max_entries`) | `stage2/c2b-name-table` | #151, #150, #149 | nothing unmerged |
| 2 | [#155](https://github.com/nextbsd/nextbsd-kernel/issues/155) | C6: re-enable `mach_port_names` / `mach_port_space_info` (object ids hashed) | `stage2/c6-introspection` | #155 | #151 |
| 3 | [#152](https://github.com/nextbsd/nextbsd-kernel/issues/152) | C3: delete `ie_fp`, `mach_fileops` and the implicit fileport path; lift #151's cross-space refusal | `stage2/c3-delete-fd-backing` | #152 | #151 (hard); #155 (soft, so introspection exists before ports leave `procstat -f`) |
| 4 | [#265](https://github.com/nextbsd/nextbsd-kernel/issues/265) | No-more-senders never fires when a task dies (`ip_srights` not decremented) | `stage2/teardown-right-clean` | #265 | #152 (edits its `ipc_entry_teardown`) |

When Wave 2 is done, close the umbrella [#145](https://github.com/nextbsd/nextbsd-kernel/issues/145).

### Wave 3: libmach (cross-repo, kernel first)

| Ticket | What | Depends on |
|---|---|---|
| [userland#84](https://github.com/nextbsd/nextbsd-userland/issues/84) | Apple's trap-first / MIG-fallback layering; convert the 3 non-Apple traps. Phased; part A redoes closed PR #124. | kernel `.defs` user-prefix change (`_kernelrpc_`) published first |
| [userland#93](https://github.com/nextbsd/nextbsd-userland/issues/93) | Remaining entry points. A re-audit found only **6 of 16** actually fabricate success. | #84's MIG client generation step; kernel handlers that still return `KERN_NOT_SUPPORTED` |

Wave 3 can start in parallel with Wave 2 as long as it follows the cross-repo rule below.

### Follow-ups found during grooming

Filed as sub-issues of the epic. They don't block any wave, and each has its own brief:

| Ticket | What | Ordering |
|---|---|---|
| [#267](https://github.com/nextbsd/nextbsd-kernel/issues/267) | Set-id exec does not reset task special ports (XNU `ipc_task_reset`) | After #153 (uses its exec hook and `mach_proc_task()`) and #266 |
| [#268](https://github.com/nextbsd/nextbsd-kernel/issues/268) | Audit token not re-stamped after `setuid()`; the plan derives it from the sender's credentials at send time | Any time |
| [#269](https://github.com/nextbsd/nextbsd-kernel/issues/269) | `td_machdata` aliases `td_emuldata`: Linux-ABI threads are read as Mach threads | After #153 commit 1; with or after #266. If #267 lands first, its thread reset uses the accessor this adds. |
| [userland#330](https://github.com/nextbsd/nextbsd-userland/issues/330) | `bootstrap_port`, ASL and notify client state not refreshed after `fork()` without exec (no atfork handlers) | Any time; best after #266 |

## Cross-repo rule

Each repo's CI boots against the other repo's **published** artifacts, and userland CI reads
the kernel's `main` `.defs`. So any change that crosses the kernel/userland boundary lands as:

1. **Kernel change**, made backward-compatible. Published userland must still boot on it.
2. **Kernel publishes.**
3. **Userland change** consuming it.
4. **Userland publishes.**
5. **Kernel cleanup**, for example removing a trap userland no longer calls.

Because of this rule, the port-name layout stays **gen-high / index-low-24** permanently.
A kernel-only switch to Apple's index-high layout would make the published libmach decode
names wrongly, and CI would fail
(Decision in [#152](https://github.com/nextbsd/nextbsd-kernel/issues/152)).

## Key defaults adopted (override in the ticket)

| Ticket | Decision |
|---|---|
| #151 | Keep the current name layout; the entry cap of 65,536 lands here, not in #152; cross-space allocation is refused until #152 |
| #149 | Closed by #151's PR; the INVARIANTS/WITNESS debug-config item is dropped |
| #152 | Keep the gen-high layout permanently; no libmach companion change |
| #155 | `mach_port_space_info` object ids are always hashed (per-boot keyed SipHash) |
| #153 | Inherit `itk_bootstrap` only; a dead task in a slot the Linux layer takes over is leaked and counted, not freed; the audit-token re-stamp after `setuid()` is a follow-up |
| #169 | Re-home on registration, rather than eager reaping or reverting `f_isfd = 0` |
| nextbsd#66 | The kernel-buffer copy is accepted as policy |
| userland#84 / #93 | `_kernelrpc_` user prefix on the kernel `task` / `host_priv` / `mach_host` `.defs`; root gets host_priv from `mach_host_self()` as on XNU (**the riskiest default: review it**); keep the userland POSIX semaphores |

## Closed as won't do

- [#156](https://github.com/nextbsd/nextbsd-kernel/issues/156), the test harness (rule 3).

_Last updated 2026-10-20._
