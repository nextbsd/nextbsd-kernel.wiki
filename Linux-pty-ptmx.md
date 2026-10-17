# Linuxulator ptys (ptmx / devpts)

**Status:** design — proposed, not started
**Ticket:** [nextbsd/nextbsd#530](https://github.com/nextbsd/nextbsd/issues/530) — no
`/dev/ptmx` in the linux devfs: **new** ptys fail (zpty, `script`, `expect`, `emacs`,
python-pty, apt opq) while **inherited** session ptys work.
**Audience:** kernel developers touching the linuxulator or the pty / devfs stack.
**Repo:** [`nextbsd-kernel`](https://github.com/nextbsd/nextbsd-kernel) — the fix is a
config change, plus possibly one `compat/linux` patch (Part 5).
**Prerequisite:** none. The pty *implementation* already exists and is fully
Linux-ready; this doc explains where it lives and what the one missing **node** is.

Sources: the base tree
[`nextbsd/freebsd-src`](https://github.com/nextbsd/freebsd-src)
(`sys/kern/tty_pts.c`, `sys/dev/pty/pty.c`, `sys/fs/devfs/*`, `sys/compat/linux/*`,
`sys/amd64/conf/GENERIC`) and
[`nextbsd-kernel/config/NEXTBSD`](https://github.com/nextbsd/nextbsd-kernel/blob/main/config/NEXTBSD).
The userland side of the six ABI mounts is
[`launchctl.c:4148` `linux_abi_mounts()`](https://github.com/nextbsd/nextbsd-userland/blob/main/src/launchd/support/launchctl.c)
in [`nextbsd-userland`](https://github.com/nextbsd/nextbsd-userland).

> **The reframe.** The ticket reads as "the linuxulator never implements the
> create-a-pty half — write it." That is not what the source shows. The create-a-pty
> half **already exists** in `kern/tty_pts.c` (the `pts` driver), always built, with
> every Linux-compat flag on. The actual gap is one **device node** — `/dev/ptmx` —
> that is not built because its driver is `optional` and nothing enables it. The fix
> is therefore much smaller than the ticket implies.

---

## Part 1 — The problem, precisely

A pty in `/compat/linux` behaves one of two ways, and the split is the bug:

| | who allocates it | what happens in the linux devfs |
|---|---|---|
| **Inherited session pty** (e.g. `ssh` → `chroot` → `zsh`) | the *host* allocated it; the linuxulator **mediates** an already-existing pty | works: the linuxulator registers `pts/<N>` slaves (major 136) per session, `/dev/tty` resolves, the terminal runs |
| **New pty** (zsh `zpty`, in-chroot `script`/`expect`/`emacs`/python-pty, apt opq log) | the *linux process* must create one via `/dev/ptmx` | **fails with ENOENT**: there is no `/dev/ptmx` node in the linux devfs instance |

Observed on the provisioned v1 base (ThinkPad T460s, amd64):

- `zsh` `zpty` → `can't open pseudo terminal: no such file or directory` (+ the
  `no such pty command` cascade).
- apt → `E: Can not write log (Is /dev/pts mounted?)` from libapt-pkg's opq log path
  (non-fatal; apt falls back).
- The linux devfs instance (a **second devfs** that launchctl mounts at
  `$emul/dev`, one of the six ABI mounts) has `/dev/pts/<N>` slaves appearing only
  *after* sessions use ptys, and **no `/dev/ptmx`** — neither at the top level nor
  inside `/dev/pts/`.
- Host-side shells are unaffected: FreeBSD terminals use a different pty path, so the
  gap is only visible to Linux binaries that go through `/dev/ptmx`.

The userland side is already handled and self-disabling:
[PR nextbsd-userland#323](https://github.com/nextbsd/nextbsd-userland/pull/323)
drops only the pty-based zsh `completion` strategy while `/dev/ptmx` is absent (TAB
completion is pty-free and unaffected). It becomes a no-op once this lands.

---

## Part 2 — Where each piece of a pty lives

A working "create a pty" needs four pieces. Picking the wrong one to change is the
expensive mistake, so the map comes first:

| piece | where it lives | built? | holds |
|---|---|---|---|
| **pts driver** | [`sys/kern/tty_pts.c`](https://github.com/nextbsd/freebsd-src/blob/main/sys/kern/tty_pts.c) | **`standard`** — always | the actual pty implementation: `pts_alloc`/`pts_alloc_external`, `TIOCGPTN`, `TIOCGETA` (tcgetattr), the `pts/<N>` **slave** nodes (major 136), and a `posix_openpt` **syscall** |
| **ptmx node** | [`sys/dev/pty/pty.c`](https://github.com/nextbsd/freebsd-src/blob/main/sys/dev/pty/pty.c) | **`optional pty`** — *off* | the `/dev/ptmx` **magic node** + `/dev/ptyXX` nodes |
| **devfs** | [`sys/fs/devfs/*`](https://github.com/nextbsd/freebsd-src/tree/main/sys/fs/devfs) | always | lazy, per-instance node population (Part 4) |
| **linuxulator** | [`sys/compat/linux/*`](https://github.com/nextbsd/freebsd-src/tree/main/sys/compat/linux) | `compat_linux` | `pts/` → major 136 mapping; mediation of inherited ptys; (the `$emul/dev` devfs is mounted by **launchctl**, userland) |

Layer 2 is the only `off` piece. Layers 1, 3 and 4 are already on and already
Linux-ready.

---

## Part 3 — Root cause: the one missing node

**The `pts` driver is present and fully Linux-capable.** It is a `standard` file
([`files:4031`](https://github.com/nextbsd/freebsd-src/blob/main/sys/conf/files)), so
it is compiled into every kernel. It unconditionally defines all three compat flags —
`PTS_COMPAT`, `PTS_EXTERNAL`, `PTS_LINUX` (`tty_pts.c:34/36/38`) — so it carries the
full Linux surface:

- `pts_alloc()` (`tty_pts.c:732`) allocates a unit, the tty, exposes the **slave** as
  `tty_makedev(tp, cred, "pts/%u", unit)` (`:776`), and makes the **master** a
  `DTYPE_PTS` file. `pts_alloc_external()` (`:783`) is the variant the `ptmx`/`ptyXX`
  nodes call with an existing cdev.
- `TIOCGPTN` (`:318`, behind `PTS_COMPAT || PTS_LINUX`) returns the unit number — this
  is what glibc's `ptsname_r` turns into `/dev/pts/<N>`.
- `TIOCGETA` via `tcgetattr` (the `PTS_LINUX` branch) — the `isatty()` path Linux
  pty routines rely on.
- **`sys_posix_openpt`** (`:835`) — FreeBSD implements `posix_openpt` as a **kernel
  syscall**, not a path open.

**The `ptmx` node is *not* built.** `dev/pty/pty.c` is `optional pty`
([`files:2802`](https://github.com/nextbsd/freebsd-src/blob/main/sys/conf/files));
`device pty` is declared in `NOTES:1483` but **absent from
`amd64/conf/GENERIC`** — and `config/NEXTBSD` `include`s GENERIC and adds no `pty` of
its own (verified: no `device pty` / `module pty` in any NextBSD config or patch).
Without it, `ptmx_modevent` never runs, so the `ptmx` cdev
(`make_dev_credf(..., 0666, "ptmx")`, `pty.c:148`) is never created.

**Why stock FreeBSD can live without the node, and Linux cannot:**

- A **BSD** app calls `posix_openpt(3)` → `sys_posix_openpt` **syscall** → `pts_alloc`.
  It never touches `/dev/ptmx`. That is precisely why stock `GENERIC` omits `device
  pty` — no BSD code path needs the magic node.
- A **Linux** app (glibc) implements `posix_openpt` as `open("/dev/ptmx", O_RDWR|
  O_NOCTTY)` **by path** — Linux has no such syscall; `/dev/ptmx` is a magic node.
  glibc *requires* the node to exist in its devfs. No node → `ENOENT`.

This is the entire asymmetry. Nothing in the linuxulator is "missing the create-a-pty
half" — that half is the `pts` driver. The linuxulator is only *missing a node to put
its feet on*, because the node's driver is off.

---

## Part 4 — How the node reaches the linux devfs (for free)

The linux devfs at `$emul/dev` is a **second devfs instance** mounted by
[launchctl `linux_abi_mounts()`](https://github.com/nextbsd/nextbsd-userland/blob/main/src/launchd/support/launchctl.c)
(`mount -t devfs … nocover`), distinct from host `/dev`. It gets its node set from
devfs's **lazy, generation-based population**:

- `make_dev` → `devfs_create()` adds the cdev to the global `cdevp_list` and bumps the
  global `devfs_generation` ([`devfs_devs.c:702`](https://github.com/nextbsd/freebsd-src/blob/main/sys/fs/devfs/devfs_devs.c)).
- On first access to a directory, `devfs_populate_vp()` → `devfs_populate()` walks
  `cdevp_list` and materializes a dirent for **every active cdev** in *that* instance,
  tracking it per `(cdev, instance)` via `cdp_dirents[dm->dm_idx]`.
- A bump of `devfs_generation` marks every instance stale, so a cdev created *after*
  an instance was mounted still gets its dirent there on next access.

Consequence: **a built-in `ptmx` cdev appears in every devfs instance** — host `/dev`
*and* the linux `/compat/linux/dev` — with **no linuxulator code** for the node to
appear. The node reaching the linux devfs is a property of devfs, not something the
linuxulator has to do.

The resulting happy path, all pieces already in place:

```
open("/dev/ptmx")          [linux devfs; the new node from Part 3]
  -> ptmx_fdopen()         dev/pty/pty.c:128
  -> pts_alloc_external()  kern/tty_pts.c:783   (real pty; PTS_LINUX on)
  -> master fd (DTYPE_PTS); slave node pts/<N> created (major 136)
glibc ptsname_r()
  -> TIOCGPTN => unit       kern/tty_pts.c:318
  -> "/dev/pts/<N>"
open("/dev/pts/<N>")       slave, present in the linux devfs (major 136)
```

`/dev/pts/<N>` at major 136 is exactly the mapping the linuxulator already performs in
[`linux_util.c:161` `linux_driver_get_name_dev()`](https://github.com/nextbsd/freebsd-src/blob/main/sys/compat/linux/linux_util.c) — the same one that makes the *inherited* path work. So the new path lands on infrastructure that is already proven.

---

## Part 5 — The fix

**Primary (config):** add **`device pty`** to
[`config/NEXTBSD`](https://github.com/nextbsd/nextbsd-kernel/blob/main/config/NEXTBSD).

- **Built-in (`device`), not a module (`module`)** on purpose. `ptmx` is created in
  `pty_modevent` (`MOD_LOAD`). If it is a loadable module, `kldload` timing races the
  launchctl devfs mount and the population-ordering guarantee of Part 4 is no longer
  clean. Built-in means the cdev exists at boot, *before* launchctl mounts the linux
  devfs — the safe order.
- No source patch needed for the node: `device pty` is a stock FreeBSD config
  directive, and the `pts` driver it depends on is already `standard`.
- A push touching `config/**` triggers a kernel-only rebuild in CI (per
  [`patches/README.md`](https://github.com/nextbsd/nextbsd-kernel/blob/main/patches/README.md)).

**Possibly a `nextbsd-kernel` `compat/linux` patch — only if a gate in Part 7
requires it. Do not add speculatively.** Two candidates, both *verification outcomes*,
not assumptions:

1. **ptmx *master* major mapping.** glibc uses `TIOCGPTN` (a unit number), not the
   master's major, so this likely does *not* matter. But if any Linux tool `stat`s
   `/dev/ptmx` and checks for Linux's ptmx major (5, minor 2), the linuxulator's
   BSD→Linux major translation must map the `ptmx` cdev's major to 5. Confirm in
   Gate 3; add a `linux_device_handler` entry only if a gate actually fails on it.
2. **Coexistence with the mediated path.** The linuxulator already registers
   `pts/<N>` slaves (major 136) for *inherited* ptys. The new `pts`-driver slaves also
   come out as `pts/<N>` major 136. Gate 4 must show these two sources of `pts/<N>`
   don't collide (double-mapping, or one shadowing the other). If they do, reconcile
   in `compat/linux`, not by reaching into the `pts` driver.

---

## Part 6 — Out of scope (separate tickets)

These appear in the ticket but are **not** part of this fix:

- **A mountable `devpts` at `$emul/dev/pts`** (a "stronger form"; would be a *seventh*
  `linux_abi_mounts()` mount + a `devpts` fstype in the linuxulator). That is a
  genuinely new filesystem, not a node. The `ptmx` fix does **not** require it — Linux
  needs only the `ptmx` node to `open`. Defer to its own ticket.
- **zsh guard cleanup** in `nextbsd-linux-bootstrap`
  ([nextbsd-userland, PR #323](https://github.com/nextbsd/nextbsd-userland/pull/323)).
  Becomes a no-op once `/dev/ptmx` exists. Small follow-up in
  `nextbsd-userland`, not this repo.

---

## Part 7 — Verification gates

The lazy-devfs population + built-in-vs-module ordering + linuxulator coexistence trio
is the real risk, so the fix is gated on an **empirical build + boot** (QEMU is
sufficient; the ticket's box is a T460s). Do not start the next gate until the
previous one passes:

| gate | check | asserts |
|---|---|---|
| **1** | `stat /compat/linux/dev/ptmx` in the provisioned root | the node actually appears in the *linux* devfs (not just host `/dev`) — validates Part 4's population + built-in ordering |
| **2** | from a chrooted `zsh`: `zpty` allocates; `script`/`expect` get a pty | the user-visible symptoms from the ticket are gone |
| **3** | glibc end-to-end: `posix_openpt` → `TIOCGPTN` → `open("/dev/pts/<N>")` readable | confirms the `pts` major (136) and `TIOCGPTN` unit format line up inside the linux devfs; **also the gate that decides candidate patch #1** (ptmx major 5) |
| **4** | regression: inherited session ptys still work; host `/dev` ptys unaffected; `kldstat`/devfs listing sane | the new `pts`/`ptmx` nodes coexist with the existing mediated path — **decides candidate patch #2** |

A build+boot that passes Gate 1 but fails 2–4 is the expected shape if a linuxulator
patch is needed; the fix for that is a `compat/linux` change, still in
`nextbsd-kernel`.

**Iteration loop:** CI is slow. The toolchain container
(`ghcr.io/…/nextbsd-kernel-toolchain:amd64-latest`) plus the kernel obj from
`nextbsd-kernel`'s continuous release reproduces the CI build locally in minutes;
check the kernel-obj timestamp matches the test VM's `uname -r` or the build is not
the one under test.

---

## Part 8 — Rollout

1. Branch `530-linux-pty-ptmx` off `main` in `nextbsd-kernel`
   (matches the `526-linux-bootstrap` convention).
2. Edit `config/NEXTBSD`: add `device pty`.
3. Build + boot, run **Gate 1 → 4**.
4. If Gate 3/4 fails, add the `compat/linux` patch(es) from Part 5 as a `git
   format-patch` in `patches/` + `series` line; re-run gates.
5. Open the PR to `nextbsd-kernel`, linked to
   [nextbsd/nextbsd#530](https://github.com/nextbsd/nextbsd/issues/530).
6. Follow-ups (separate PRs): drop the zsh guard in `nextbsd-userland`; file the
   `devpts`-7th-mount ticket.

---

## Part 9 — Risks & open questions

| risk | note |
|---|---|
| node permissions | `ptmx` is created `0666 root:wheel` (`pty.c:148`) — world-writable magic node, the same posture as stock Linux/FreeBSD. Note it in the PR; do not tighten in this change |
| `pty_clone` is a global `dev_clone` handler | it catches `/dev/ptyXX` in *every* devfs instance. Benign, but it is why `ptyXX` nodes also appear in the linux devfs — covered by Gate 4 |
| regression to working ptys | the one real risk. Gate 4 exists for it; the new path is additive, but a double `pts/<N>` registration could bite |
| `pts` major not actually 136 | assumed from the `pts/` mapping in `linux_util.c`; **confirm the built major in Gate 1/3** before relying on it |
| module-vs-built-in | mitigated by choosing built-in (Part 5); re-check if `pty` ever becomes module-only in a config |

**Open questions (resolve during the gates, not before):**
- Is the `ptmx` cdev's major one the linuxulator already maps, or does it need the
  major-5 entry (candidate patch #1)?
- Do `pts`-driver slaves and mediated slaves coexist cleanly as `pts/<N>` (candidate
  patch #2)?

---

## Appendix — file map

```
nextbsd/freebsd-src (base tree, releng/15.1 sync)
  sys/kern/tty_pts.c        the pts driver — standard; pts_alloc, TIOCGPTN, pts/<N>,
                            sys_posix_openpt; PTS_COMPAT/EXTERNAL/LINUX all defined
  sys/dev/pty/pty.c         the ptmx + ptyXX nodes — optional pty (THE missing piece)
  sys/fs/devfs/             lazy, generation-based per-instance node population
  sys/compat/linux/*        pts/ -> major 136; mediation of inherited ptys
  sys/amd64/conf/GENERIC    no device pty (why the node is absent today)
  sys/conf/files            :2802 dev/pty/pty.c optional pty
                            :4031 kern/tty_pts.c standard
  sys/conf/NOTES            :1483 device pty

nextbsd-kernel
  config/NEXTBSD            include GENERIC + the fix (device pty) lands here
  patches/                  a compat/linux patch lands here ONLY if a gate requires it

nextbsd-userland (follow-ups, not this change)
  src/launchd/support/launchctl.c   linux_abi_mounts(): the devfs at $emul/dev
  overlay/usr/sbin/nextbsd-linux-bootstrap   the zsh guard (self-disables on fix)
```
