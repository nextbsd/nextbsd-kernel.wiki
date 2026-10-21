# Darwin kernel events (`PF_SYSTEM` / `KEV_*`) on NextBSD: viability study

Status: **investigation only, nothing implemented** (2026-10-21).

This was prompted by [nextbsd-userland#257](https://github.com/nextbsd/nextbsd-userland/issues/257).
There, launchd's Apple code opens `socket(PF_SYSTEM, SOCK_RAW, SYSPROTO_EVENT)`, which fails on
NextBSD. [PR #336](https://github.com/nextbsd/nextbsd-userland/pull/336) replaces it with a routing
socket, as a stopgap. The maintainer would rather NextBSD support the Apple mechanism natively.
This page asks whether that is viable, what it costs, and what it buys.

**Sources:**
- FreeBSD `releng/15.1` @ `95719d8`; FreeBSD paths are relative to `sys/`.
- XNU `xnu-12377.1.9`.
- nextbsd-kernel @ `bec15fa`; nextbsd-userland @ `9ed5054`.
- Apple configd-1405.100.8, bootp-534.100.6, mDNSResponder-2881.0.25, launchd-842.x and
  network_cmds-741.100.2.

## Conclusion

1. **Kernel: viable and fairly small.**
   - **The socket layer:** a domain, one protocol, `kev_post_msg()`, the filter ioctls and the
     statistics. It is about 900 lines of new `src-overlay` code and can be written clean-room
     under BSD.
   - **Base changes:** none for the socket layer. About 70% of the events the daemons use map onto
     existing FreeBSD EVENTHANDLERs.
   - **The rest:** flag/MTU changes, IPv6 duplicate-address detection (DAD), ARP collision, and
     ND6 lifetimes. These need small patches that add new hook points, each 10–20 lines in the
     style of patch 0061.
2. **Userland: the payoff is smaller than it looks.**
   - **Few consumers left:** only **launchd** still contains Apple's kernel-event code.
     NextBSD's configd and IPConfiguration are rewrites, and mDNSResponder already uses its own
     upstream routing-socket code.
   - **Little code removed:** native support would delete roughly 100–200 lines of NextBSD code.
   - **Not much new for free:** it adds nothing that `PF_ROUTE` can't already deliver, *unless* the
     kernel also emits the events `PF_ROUTE` can't. The ones that matter are DAD failure,
     ARP collision after DHCP has bound, ND6 router/address expiry, and "interface detaching".
3. **Recommendation:**
   - Merge #336 now. Keep its routing-socket path as a permanent fallback.
   - Build kernel events in phases (below), where each phase is a no-op until a consumer uses it.
   - Point configd's link monitor and launchd at `PF_SYSTEM` first, falling back to `PF_ROUTE`.
   - Treat the events `PF_ROUTE` can't provide as the real reason to do this.

## 1. How Darwin does it

**The domain**
- `AF_SYSTEM` = `PF_SYSTEM` = **32** (`bsd/sys/socket.h:425,536`).
- The domain struct `systemdomain_s` (`bsd/kern/sys_domain.c:45-66`) registers two protocols:
  `SYSPROTO_EVENT` (1, kernel events) and `SYSPROTO_CONTROL` (2, kern_control).

**`SYSPROTO_EVENT`** (`bsd/kern/kern_event.c`)
- One `SOCK_RAW`, `PR_ATOMIC` protosw (`:8612-8629`). All sockets sit on one global list.
- **Attach** (`:8804-8828`) reserves 4 KiB send / 32 KiB receive buffers and sets the vendor filter
  to `0xffffffff`. So **a new socket receives nothing until `SIOCSKEVFILT` is issued**.
- **Ioctls** (`:9032-9070`): `SIOCGKEVID`, `SIOCSKEVFILT`, `SIOCGKEVFILT` and `SIOCGKEVVENDOR`.
  Anything else returns `ENOTSUP`.
- **Filter rule** (`:8971-8988`): vendor 0 matches everything. Otherwise the vendor must match;
  then class 0 matches any class, otherwise it must match; then subclass 0 matches any subclass,
  otherwise it must match.
- **`kev_post_msg`** (`:8891-9017`):
  1. Joins up to 5 data vectors behind the header. A message must fit in one plain mbuf (`MLEN`).
  2. Stamps a global `++id`.
  3. Copies the message to each matching socket with `sbappendrecord` + `sorwakeup`.
  4. If a socket buffer is full, the event is dropped and counted (`net.systm.kevt.stats`).

**Messages**
- `struct kern_event_msg` has six `u_int32_t` header fields followed by `event_data[]`
  (`bsd/sys/kern_event.h:150-158`).
- Network payloads begin with `struct net_event_data`: `if_family`, `if_unit`, and `if_name`
  without the unit number (`bsd/net/if_var.h:150-154`).
- Codes are in `bsd/net/net_kev.h`. `kev_in6_data` is about 190 bytes with the header, which fits
  FreeBSD's `MLEN` of 224.
- One detail matters: Darwin posts `KEV_INET6_NEW_USER_ADDR` when **DAD finishes or fails**
  (`bsd/netinet6/nd6_nbr.c:2093,2230`), not when the address is added.

**kern_control (`SYSPROTO_CONTROL`)** is a separate, optional protocol of about 2,400 lines. It
serves kext↔userland channels (utun, ntstat). None of the event consumers need it; its only user
we found is `network_cmds` `netstat -f systm`. Design the domain so it can be added later, but leave
it out of scope.

## 2. Kernel design

### Where the code goes

- **No base patch for the socket layer:**
  - `DOMAIN_SET` is a `SYSINIT` (`sys/domain.h:79-84`, `kern/uipc_domain.c:231-252`). Netlink is a
    precedent for a self-contained domain.
  - `soo_ioctl` forwards any ioctl group other than `'i'`/`'r'` to `pr_control`
    (`kern/sys_socket.c:265-275`). `SIOCSKEVFILT` is group `'e'`, which no FreeBSD header uses.
  - `pr_init` defaults (`kern/uipc_domain.c:194-204`) give `soreceive_generic` and kqueue
    `EVFILT_READ` for free, which launchd and dispatch sources rely on.
- **Compiled in, not a kld:** NextBSD ships no `/boot/kernel` module tree.
- **Recommended home:** `src-overlay` with a `files.kev` fragment and a `build.yml` wire-in step,
  copying the `vfs_pivot` pattern (`build.yml:236-250`).
  - **Not compat/mach:** kernel events aren't Mach, and `files.compat_mach` is generated.
  - **Not nextbsd-kernel-extensions:** kexts load after launchd and configd.
- **Hook-point patches must be self-contained.** The modules build applies `patches/series`
  without the overlay (`build.yml:105-107,135-137`).

| File | Contents | Lines (approx.) |
|---|---|---|
| `src-overlay/sys/net/kern_event_sock.c` (new) | Domain and protosw, socket list, `kev_post_msg()`, the ioctls, stats | 350 |
| `src-overlay/sys/net/kev_net.c` (new) | EVENTHANDLER subscribers that build `KEV_DL`/`INET`/`INET6` messages; `if_type`→`if_family` mapping; interface name/unit split | 300 |
| `src-overlay/sys/sys/kern_event_kpi.h` (new) | `kev_msg`, `kev_post_msg`, `AF_SYSTEM` | 60 |
| `src-overlay/sys/net/net_kev.h` (new) | Codes, `net_event_data`, `kev_in_data`, `kev_in6_data`, `kev_dl_proto_data` | 150 |
| `src-overlay/conf/files.kev` + `build.yml` step | wire-in | 20 |
| Base patches (later phases) | `rt_ifmsg` hook; DAD done/duplicate; ARP collision; ND6 lifetimes | 10–20 each |

### Locking and the network epoch

The places that post events run in mixed contexts:
- `ifaddr_event_ext` runs under the sleepable `in_control_sx`;
- `ifnet_link_event` runs in `taskqueue_swi`;
- `rt_addrmsg` and DAD run inside `NET_EPOCH_ENTER`, where sleeping is not allowed.

So `kev_post_msg()` works the same way in all of them:
1. It copies the interface fields into the message straight away, and never holds `ifp`.
2. It allocates with `M_NOWAIT`, records `curvnet`, and puts the message on one ordered taskqueue.
3. The taskqueue walks the socket list under its own mutex. For each socket it matches
   `so->so_vnet`, applies the filter, and does `m_copym` → `sbappendrecord_locked` →
   `sorwakeup_locked`.
4. A full buffer means the event is dropped and counted, as on Darwin.

GENERIC has `VIMAGE`, so delivery must stay within the socket's own vnet.

### Licence

`xnu/bsd/kern/kern_event.c` is APSL-2.0, while nextbsd-kernel is BSD-2-Clause and has no APSL `.c`
in `src-overlay`. Write the socket logic clean-room (about 200 lines of socket-buffer handling).
Take only interface facts from Darwin: constants, struct layouts, ioctl numbers and filter rules.

## 3. Event mapping (FreeBSD hook → Darwin event)

| Darwin event | FreeBSD source | Status |
|---|---|---|
| `KEV_DL_IF_ATTACHED` | `ifnet_arrival_event` (`net/if.c:947`) | Clean |
| `KEV_DL_IF_DETACHING` / `IF_DETACHED` | `ifnet_departure_event` (`net/if.c:1210`) | Clean, but both are sent together, after `if_purgeaddrs` |
| `KEV_DL_LINK_ON` / `LINK_OFF` | `ifnet_link_event` (`net/if.c:2177`) | Clean (skip `LINK_STATE_UNKNOWN`) |
| `KEV_DL_LINK_ADDRESS_CHANGED` | `iflladdr_event` (`net/if.c:3931`) | Clean |
| `KEV_DL_PROTO_ATTACHED` / `DETACHED` | None | Made up at arrival/departure (configd only logs them) |
| `KEV_DL_SIFFLAGS`, `KEV_DL_SIFMTU` | `rt_ifmsg()` (`net/route.c:701-705`) feeds only rtsock/netlink | **Patch** (one hook) |
| `KEV_INET_NEW_ADDR` / `ADDR_DELETED` | `ifaddr_event_ext` (`netinet/in.c:685,806`) | Clean (don't use `rt_addrmsg` for IPv4, because it fires again on UP) |
| `KEV_INET_ARPCOLLISION` | Only a `log()` (`netinet/if_ether.c:923`) | **Patch** |
| `KEV_INET6_NEW_*_ADDR` (on add) / `ADDR_DELETED` | `rt_addrmsg` EVENTHANDLER (`net/route.c:82,622`) | Clean, but the new address is still *tentative* |
| `KEV_INET6_NEW_USER_ADDR` on DAD done/failed (`IN6_IFF_DUPLICATED`) | DAD clears `TENTATIVE` silently (`nd6_nbr.c:1463`); `nd6_dad_duplicated` only logs (`:1489-1504`) | **Patch** |
| `KEV_ND6_*` lifetimes, `RTR_EXPIRED`, `KEV_ND6_RA` | `nd6_timer` / `nd6_ra_input` change state silently | **Patch** (later) |
| `KEV_INET6_DEFROUTER` | `rib_subscribe` on the inet6 default route | Possible without a patch |
| Link quality, `ISSUES`, `IFDELEGATE`, `AWDL`, `LOW_POWER`, `QOS`, … | No FreeBSD concept | Never sent; consumers tolerate their absence |
| `KEV_IEEE80211_CLASS` (Apple80211) | Only `RTM_IEEE80211`; Apple's payloads are private | No source and no public format |

Interface names: Darwin's `if_name`+`if_unit` can't represent renamed interfaces (`lan0` can, but
not arbitrary names) or names like `epair0a`. Split `if_xname` at the trailing digits, and accept
the edge cases.

## 4. Userland: who gains what

### Inventory (as of `9ed5054`)

| Component | Apple upstream | NextBSD today |
|---|---|---|
| launchd `monitor_networking_state()` (`launchd.c:831-869`, identical to upstream) | `PF_SYSTEM` + `SIOCSKEVFILT` on `KEV_NETWORK_CLASS`; any event re-checks network state for `NetworkState` keep-alive jobs | `socket()` fails because the shim defines `PF_SYSTEM` as 32, which is `AF_NETGRAPH` and isn't built. PR #336 adds a `PF_ROUTE` branch |
| configd KernelEventMonitor plugin (3,116 lines; upstream's main consumer) | Publishes `Interface/<if>/{Link, LinkQuality, IPv4, IPv6}`, the notify keys (`IPv4ARPCollision`, `IPv6DuplicatedAddress`, `IPv6RouterExpired`, …) and `network_change` | **Not vendored.** `src/configd/config_link_monitor.c` (413 lines, `PF_ROUTE`) publishes only `Link = {Active}` and handles interface departure |
| IPConfiguration (NextBSD rewrite) | Reads KernelEventMonitor keys (`Link.Detaching`, `IPv6RouterExpired`, IPv6 flags) | Reads only `Link` (and `AirPort`). No DAD handling; ARP conflict detection only at OFFER time |
| mDNSResponder (`mDNSPosix.c:1803-1864`) | Upstream code already uses a routing socket | No change needed |
| WLAN `wland.c`, IPConfiguration `sc_link_watch.c` | — | Read configd keys; no socket of their own |
| network_cmds `netstat` (not yet vendored, nextbsd#116) | `-f systm` stats and kern_control | Not present |

**Shim bug found on the way:** `nextbsd-userland/src/launchd/freebsd-shims/sys/kern_event.h:53`
defines `SIOCGKEVID` as `_IOR('e', 3, …)`. On Darwin it's `('e', 1)`, and `('e', 3)` is
`SIOCGKEVFILT`. Fix it whenever the shim is replaced.

**Unrelated gap, fixable now:** nothing posts `com.apple.system.config.network_change`. syslogd
listens for it (`syslogd.c:837`), and hostnamed skips registering for it. configd's link monitor
could post it today over `PF_ROUTE`.

### What PF_ROUTE can't give, and whether it matters

| Event | Matters for NextBSD? |
|---|---|
| Link on/off, interface attach/detach, IPv4/IPv6 address add/delete | Already covered by `PF_ROUTE` |
| IPv6 DAD failure (`IN6_IFF_DUPLICATED`) | **Yes.** It is the most important gap for IPv6 correctness |
| ARP collision after DHCP binds | **Yes** |
| ND6 router/address expiry | Medium. ipconfigd never removes a stale `::/0` today |
| Interface detaching (advance warning) | Low |
| Link quality, router ARP probing, `PORTINUSE`, Apple-only subclasses | No |

### Benefit

- **Deletable NextBSD code:** about 100–200 lines. That's the launchd shim plus #336's branch;
  configd's parse loop would be swapped for a similar-sized kernel-event loop.
- **Apple code restored unchanged:** only launchd's. KernelEventMonitor can't drop in, because it
  needs configd's plugin loader, private SPI and Darwin-only ioctls. Its `ev_ipv4.c` / `ev_ipv6.c`
  logic (about 800 lines) would be adapted into config_link_monitor.
- **New functionality, with kernel emitters plus consumers:**
  - per-interface `IPv4`/`IPv6` keys carrying address flags;
  - the DAD, collision and router-expiry notify keys, with ipconfigd reacting to them;
  - a live `NetworkState` for launchd;
  - `netstat -f systm` after #116.
- **Tickets that benefit:** userland#257; nextbsd#116, #396 and #397 (the per-interface keys,
  which are also possible over `PF_ROUTE`); userland#58 and #59 indirectly. The ticket search was
  rate-limited, so this list may be incomplete.

## 5. Address-family number: the key decision

Darwin's 32 is FreeBSD's **`AF_NETGRAPH`** (`sys/socket.h:262`). NETGRAPH isn't compiled into
GENERIC or NEXTBSD. If it ever were, an INVARIANTS kernel would assert at `uipc_domain.c:244-249`,
and other kernels would pick whichever domain registered last.

| Option | Upside | Downside |
|---|---|---|
| **(a) Keep 32** | Today's launchd binaries start using it with no rebuild. CI boot then really exercises PID 1 opening, filtering and reading the socket | NETGRAPH can never be compiled in (add a `CTASSERT`/`#error`). A kernel-event bug becomes a PID 1 bug as soon as the kernel lands |
| **(b) A vendor slot**, e.g. `AF_VENDOR00` = 39 (`sys/socket.h:275-281`) | Can't collide. Kernel and userland switch over separately | Needs one shared ABI header installed into the userland sysroot, with the shim changed at the same time. No CI listener coverage until userland switches |

The study recommends **(b)**. Either way, the userland copy of the header must come from the
kernel's, not a separate shim, because the two copies already disagree on `SIOCGKEVID`.

## 6. Risks (CI as-is is the only gate)

- **What CI exercises:**
  - that it compiles with `-Werror` on amd64 and arm64, and the patches apply;
  - that the domain registers at boot (a `SYSINIT` panic fails the smoke);
  - that events posted at boot with no listener don't crash: lo0/NIC arrival, link-up, IPv4 and
    IPv6 link-local adds;
  - with option (a), launchd's listener too.
- **What CI doesn't exercise:**
  - payload correctness, the filter semantics, vnet isolation and full-buffer handling;
  - races between interface detach and posting;
  - the DAD and ARP-collision paths, which SLIRP networking can't produce;
  - anything configd does with the events.
  - `KEM-LINK-OK` is satisfied by configd's startup snapshot, so a dead event path still passes.
- **PID 1 safety:** launchd reads the socket inside PID 1. The reads must be non-blocking and must
  tolerate oversized or malformed messages.
- **ABI drift** across nextbsd-kernel, the compat sysroot and userland: `kern_event_msg`,
  `net_event_data` and `kev_in6_data` must match Darwin's layout field for field. Address-family
  values *inside* payloads will be FreeBSD's (`AF_INET6` = 28), which is fine for code compiled on
  NextBSD.

## 7. Proposed phasing

**Kernel**
1. **K1, overlay only:**
   - the domain and protocol, `kev_post_msg`, the ioctls and stats, and the shared ABI header;
   - events: `KEV_DL_IF_ATTACHED`, `IF_DETACHING`/`IF_DETACHED`, `LINK_ON`/`LINK_OFF`,
     `LINK_ADDRESS_CHANGED`, the made-up `PROTO_*`, `KEV_INET_NEW_ADDR`/`ADDR_DELETED` and
     `KEV_INET6_NEW_*`/`ADDR_DELETED`.
2. **K2:** a `rt_ifmsg` hook patch → `SIFFLAGS` and `SIFMTU`.
3. **K3:** a DAD done/duplicate hook patch → Darwin-timed `KEV_INET6_NEW_USER_ADDR` with
   `IN6_IFF_DUPLICATED`.
4. **K4:** an ARP-collision hook patch → `KEV_INET_ARPCOLLISION`, plus `KEV_INET6_DEFROUTER` via
   `rib_subscribe`.
5. **Later:** ND6 lifetimes and `KEV_ND6_RA`; `proc_info` `SOCKINFO_KERN_EVENT`; `netstat`
   stats. Optionally kern_control as its own project.

**Userland** (after K1, and after the header is installed through the compat sysroot)
1. **U0:** remove the launchd shim and use the kernel's installed header.
2. **U1, launchd:** Apple code as-is, `PF_SYSTEM` first, falling back to #336's `PF_ROUTE` path at
   `LOG_DEBUG`.
3. **U2, configd `config_link_monitor.c`:** read kernel events with a `PF_ROUTE` fallback. Keep
   `publish_all()` and the `KEM-LINK-*` marker strings unchanged.
4. **U3, configd:** add the per-interface `IPv4`/`IPv6` keys and the notify keys. The
   `network_change` post can land now over `PF_ROUTE`.
5. **U4, ipconfigd** (needs K3/K4): act on DAD failure, collisions, router expiry and
   `Link.Detaching`.
6. **No change:** mDNSResponder, wland, sc_link_watch, hostnamed.

Keep the `PF_ROUTE` fallbacks at least until a release ships kernel and userland together.

## 8. Open questions for the maintainer

1. **Family number:** keep Darwin's 32 (option a) or use a vendor slot (option b, recommended)?
2. **The shared ABI header:** where does it live, and is it installed through the compat sysroot
   so userland stops carrying its own copy?
3. **Is a `build.yml` wire-in step** (`files.kev`) acceptable, as was done for `vfs_pivot`?
4. **Scope:** worth doing only if K3/K4 (the events `PF_ROUTE` can't provide) follow K1? Or is K1
   alone wanted for Apple fidelity?
5. **CI:** consumers that CI can't exercise (DAD and collision handling) can only be gated on
   build and boot. Is that acceptable under "CI as-is"?
6. **kern_control:** defer it until a consumer (netstat, utun) exists?
7. **`AF_NETLINK`:** FreeBSD already has netlink (rtnetlink, with address flags). Was it ever
   considered as the native substrate instead? mDNSPosix's netlink path is Linux-specific and
   would need checking.
8. **VNET and privilege:** deliver only within the socket's vnet (recommended)? No privilege check
   (as on Darwin and rtsock)?

## Related

- **Execution plan and tickets:** [E4 Darwin kernel events plan](https://github.com/nextbsd/nextbsd-userland/wiki/E4-Darwin-Kernel-Events-Plan)
  (epic [#437](https://github.com/nextbsd/nextbsd/issues/437)). It supersedes the phasing in section 7 and adopts the
  kernel-owned ABI headers and a mandatory mDNSResponder move to the Darwin path.

- [E2 Boot, init & console plan](https://github.com/nextbsd/nextbsd-userland/wiki/E2-Boot-Init-Console-Plan)
  (the #257 stopgap).
- [Mach & MIG core: Stage 2 plan](Mach-Stage-2-Plan). Kernel events are separate from Mach: on
  Darwin they are a BSD socket, not a Mach service.
