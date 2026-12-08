---
date: 2026-12-08T15:01:35-03:00
draft: true
title: "Linux TCP Port Hijacking: The SO_REUSEPORT Vulnerability (CVE-2026-143532) and How to Secure Your Ports [2026]"
description: "A Linux kernel flaw lets unprivileged users hijack TCP ports on 0.0.0.0 since 4.11. Learn how it works, which kernels are fixed, and how to harden your homelab and VPS."
featured_image: ""
categories:
  - article
tags:
  - linux
  - security
  - networking
  - homelab
  - servers
---

If you self-host anything — a web server, a database, an LLM proxy — on a Linux box, you have processes listening on TCP ports. A vulnerability disclosed in December 2026 (CVE-2026-143532) lets an **unprivileged** user on the same machine silently take over any TCP service that listens on `0.0.0.0`, and steal all of its incoming traffic. The flaw has been in the Linux kernel since v4.11 (2017), affects nearly every unpatched kernel, and — critically — requires **no special configuration** to exploit. This guide explains how the attack works, whether you are exposed, and what to do about it on both a homelab and a rented VPS.

## What the vulnerability actually is

The bug lives in the kernel's TCP bind logic. When a program binds a TCP port, the kernel normally checks the new socket against every socket already using that port, and refuses it if they would conflict. In 2017, a performance optimization (commit `637bc8bbe6c0`) added a shortcut: the kernel remembers **one socket** on the port that already passed the check, and lets later `SO_REUSEPORT` sockets that *resemble* it skip the full check.

That shortcut ignores two socket options that decide whether sockets conflict: binding to a specific network interface (`SO_BINDTODEVICE`) and IPv6-only mode (`IPV6_V6ONLY`).

The attack, demonstrated by researcher Juan Agustin Niccolini, works in two bindings:

1. **Seed socket (no conflict).** The attacker binds an IPv6-only socket on the same port as the victim, for example a service listening on `0.0.0.0`. Because an IPv6-only socket on `::` doesn't share an address with a socket on `0.0.0.0`, the kernel admits it — and remembers it as the port's cached socket.
2. **Conflict socket (skipped check).** The attacker then binds a dual-stack socket that *does* conflict with the victim. The kernel accepts it without checking, because it resembles the cached seed socket. Repeating this once per network interface and CPU — setting `SO_BINDTODEVICE` and `SO_INCOMING_CPU` so each listener is the *better* match for arriving connections — the attacker now receives **every new connection** the victim's service was supposed to get.

The victim process keeps running. It is never stopped, never restarted, never sent an error. It simply stops receiving traffic, and the attacker's process captures everything clients send — credentials, queries, API keys, tokens.

## Who is affected

- **All unpatched kernels from v4.11 (April 2017) through v7.4-rc3.** The fix landed in v7.4-rc4 (November 2026).
- **Any TCP service listening on `0.0.0.0`.** If a service binds only to a specific IP or interface, the shape of the attack changes — but dual-stack listeners on wildcard addresses are the vulnerable pattern, and that is the default for most server software, databases like MySQL/PostgreSQL, and reverse proxies.
- **The attacker needs: an unprivileged account on the machine.** On a multi-user server, a sandboxed app, a compromised container that shares the network namespace, or a malicious tenant, this is a real threat. On a single-user homelab box it is lower risk, but a beachhead on one service becomes a full traffic-interception point.

CVSS 7.8 (High): `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`.

## How to check your kernel

Find your kernel version with:

```bash
uname -r
```

Cross-reference against the fixed stable releases:

| Branch | Fixed version |
|--------|---------------|
| 6.1 (LTS) | 6.1.194 |
| 6.6 (LTS) | 6.6.164 |
| 6.12 (LTS) | 6.12.121 |
| 6.18 | 6.18.67 |
| 7.3 | 7.3.8 |
| mainline | 7.4-rc4+ |

If your kernel is at or above the matching version, you are fixed. Otherwise, update. On Debian/Ubuntu: `apt update && apt upgrade -y` then reboot. On Arch: `pacman -Syu`. On Proxmox hosts, upgrade the kernel through the normal `pve` channel and reboot into the new kernel — and remember the containers and VMs that share the host also run the host kernel for their syscalls.

## There is no clean runtime mitigation

The advisory is blunt: **there is no general mitigation without side effects.** Restricting unprivileged port binding (`net.ipv4.ip_unprivileged_port_start`) or limiting which ports each service may bind can reduce the attack surface, but it is configuration-specific and can break legitimate services. The recommended fix is simply to update the kernel.

That said, defense in depth still matters while you wait for a maintenance window:

- **Bind services to a specific interface rather than `0.0.0.0`** where possible — services on a dedicated IP or interface are a worse shape for this attack, and it reduces the wildcard exposure.
- **Keep unprivileged users off production machines.** The attack needs a local unprivileged account. Fewer accounts, tighter user management, and container isolation all raise the bar.
- **Watch for unexpected listeners.** Regularly audit what is listening with `ss -tlnp` and compare against your expected baseline. A surprise dual-stack listener near a real service is a red flag.
- **Isolate anything untrusted (sandboxed AI agents, multi-tenant containers) in a separate network namespace or VM**, so a compromise there does not share the host's port space.

None of these are a substitute for the kernel update — they just reduce the window.

## Why this matters for homelab and self-hosting

This is exactly the kind of flaw that is easy to dismiss on a "single-user homelab" and dangerous to ignore on anything shared. Many self-hosted stacks today run multiple services on wildcard addresses behind a reverse proxy, and increasingly those services are reached by *other* agents — AI coding assistants, sandboxed tools, LLM proxies — running on the same box. Each of those is a potential beachhead. If you run an LLM gateway or API proxy, the traffic it carries (tokens, keys, prompts) is precisely what an attacker would want to read; if you inspect or log that traffic you already know how valuable it is. When a flawed kernel lets a local user silently become the man-in-the-middle for your own services, the "trusted local network" assumption collapses.

The practical checklist for a homelab or VPS owner:

1. Check `uname -r` against the table above.
2. Update the kernel and reboot — and verify the current version afterward.
3. Prefer binding services to a specific IP/interface over `0.0.0.0` where the software allows it.
4. Limit unprivileged local accounts and keep sandboxed/untrusted processes in isolated namespaces or VMs.
5. Add listener auditing to your monitoring routine, so changes in `ss -tlnp` get noticed.

If you are already monitoring your VPS or inspecting the traffic your self-hosted services carry, fold this check into that routine — it is a five-minute fix once a year, and it closes a hole that has been open for nearly a decade.

## Beyond the patch

This kind of finding is a good reminder that Linux server security is a layered, recurring practice, not a one-time setup. If you maintain a self-hosted stack, keep auditing the surface: review what is exposed, block the noise, and treat local accounts as security boundaries. The kernel update closes this specific hole; the discipline of checking what your ports are — and who can see them — is what keeps the next one from mattering.

Also read:

- [How to Detect and Block Bot Traffic on Your Self-Hosted Website [2026]]({{< relref "posts/detect-block-bot-traffic-selfhosted-guide-2026/" >}})
- [LLM API Security in 2026: How to Inspect AI Traffic and Protect Your Keys]({{< relref "posts/llm-api-security-inspect-traffic-guide-2026/" >}})

---

You can reach out to contact me about this and other topics by filling the form below.

Você pode entrar em contato comigo sobre este e outros tópicos preenchendo o formulário abaixo.