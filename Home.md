> These are developer notes. To use NextBSD, see the [documentation](https://www.nextbsd.org/documentation/).

# nextbsd-kernel wiki

Engineering design notes for the NextBSD kernel.

The kernel is built from the base FreeBSD tree
([`nextbsd/freebsd-src`](https://github.com/nextbsd/freebsd-src), a `releng/15.1`
sync) with the patches in [`patches/`](https://github.com/nextbsd/nextbsd-kernel/tree/main/patches)
applied over it and the config in
[`config/`](https://github.com/nextbsd/nextbsd-kernel/tree/main/config). These
notes are the design and rationale behind the less-obvious parts of that tree,
written so the *reason* a piece of code exists is not re-learned from scratch.

## Design

- **[Linuxulator ptys (ptmx / devpts)](Linux-pty-ptmx)** — why new ptys fail in
  `/compat/linux` while inherited ones work, the one missing device node that is
  the actual root cause, the fix, and the build+boot gates that must pass before
  it ships. Fixes [nextbsd/nextbsd#530](https://github.com/nextbsd/nextbsd/issues/530).

- **[Darwin kernel events (`PF_SYSTEM` / `KEV_*`)](Kernel-Event-Socket-PF_SYSTEM)**: viability
  study for supporting Darwin's kernel-event socket natively. Covers the kernel design, how events
  map onto FreeBSD hooks, what the userland gains, the address-family decision and a phased plan.
  Prompted by [nextbsd-userland#257](https://github.com/nextbsd/nextbsd-userland/issues/257).

## Plans

- **[Mach & MIG core: Stage 2 and epic completion plan](Mach-Stage-2-Plan)**:
  the order of work for every open ticket in epic
  [nextbsd/nextbsd#434](https://github.com/nextbsd/nextbsd/issues/434). Covers the waves,
  the cross-repo rule, and the defaults adopted.

## Reference in the repo

- [`config/NEXTBSD`](https://github.com/nextbsd/nextbsd-kernel/blob/main/config/NEXTBSD)
  — the kernel config (`include GENERIC` + the NextBSD additions)
- [`patches/README.md`](https://github.com/nextbsd/nextbsd-kernel/blob/main/patches/README.md)
  — how kernel source patches are authored and applied
- [`.claude/skills/`](https://github.com/nextbsd/nextbsd-kernel/tree/main/.claude/skills)
  — condensed rule sets for recurring kernel change classes
