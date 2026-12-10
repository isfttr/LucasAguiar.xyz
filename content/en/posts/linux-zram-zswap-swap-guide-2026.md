---
date: 2026-12-10T15:01:11-03:00
draft: true
title: "Linux Swap, zram and zswap [2026]: Surviving Memory Pressure on a Homelab Server"
description: "How to configure swap, zram and zswap on Linux to survive memory pressure on homelab servers: decision table, zram-generator config, kernel parameters and sysctl tuning."
url: ""
featured_image: ""
categories:
  - article
tags:
  - linux
  - homelab
  - memory-management
  - zram
  - zswap
---

Your homelab server has 8 GB of RAM, and you just added one more container, one more VM, or tried to run a local LLM — and now the machine is either crawling or killing processes at random. The classic advice, "just buy more RAM", stopped being reasonable when memory prices went up and homelabs started running dozens of services on a single box. Modern Linux gives you better tools than that: swap, zram and zswap let the kernel manage memory the way your workload actually needs, instead of letting the OOM killer decide for you. This guide explains how each one works, when to use which, and gives you copy-paste configurations for a homelab.

## Why memory pressure is a homelab problem

A homelab accumulates services fast: Proxmox with a few VMs, Docker with a database plus a media stack, an Open WebUI instance running a quantized model, backups running at 3 a.m. None of these is huge alone, but together they push a small server past its physical RAM — and the first symptom is often a mysterious OOM kill of the process you cared about most. Before you spend money on hardware, it is worth understanding that Linux can handle this gracefully if you give it the right tools. The topic got renewed attention in December 2026 after a [detailed write-up on swap, zram and zswap](https://blog.bosscher.ch/posts/linux_memory_hierarchy/) hit the top of Hacker News — a good sign that this is a recurring problem worth solving properly.

## How Linux actually uses memory

Programmers and even sysadmins tend to think of RAM as one homogeneous block, but Linux manages several kinds of pages with very different rules. From `/proc/meminfo`:

| Page type | What it is | Reclaimable without swap | Reclaimable with swap |
|---|---|---|---|
| Anonymous | Heap, stack, memory a program allocates itself | No | Yes, written to swap |
| File pages (page cache) | Contents of files: executables, libraries, databases | Yes: clean pages dropped, dirty written back first | Yes, same as without swap |
| Shared memory (tmpfs) | `/tmp`, `/dev/shm`, GPU buffers | No | Yes, written to swap |
| Slab | Kernel object caches (dentries, inodes) | Only the reclaimable part | Same as without swap |

The important insight: if you run Linux **without swap**, the kernel can only reclaim file pages and some kernel caches when memory runs out. Anonymous pages — the heap and stack of every process — cannot be moved anywhere, so the kernel is forced into an OOM kill much sooner than necessary. Swap is not "emergency memory"; it is what gives Linux the ability to manage anonymous memory at all.

## Swap: a management tool, not an emergency brake

Swap has a bad reputation, and it was deserved in the old days: before the reclaim rework in kernel 5.8 and the multi-generational LRU in 6.1, swap was not implemented optimally, and most machines had spinning hard drives. Every page read back from an HDD costs a several-millisecond seek; thousands of those stall the system for minutes. People preferred rebooting.

Modern kernels are a different story. With an SSD or NVMe behind it, disk swap is perfectly usable — but it should still be the *last* layer, not the first. If your kernel supports zram or zswap, put one of those in front of disk swap: they keep the fast part of the memory hierarchy in RAM and only let the coldest pages touch the disk.

## zram: a compressed swap device inside RAM

zram creates a block device (`/dev/zram0`) that lives entirely in RAM: pages written to it are compressed and kept in memory instead of being written to disk. It is a compressed swap device, not a cache. Compression ratios of 2–3x are common, and up to 4x with zstd on compressible data — so on a 4 GB single-board computer, a 2 GB zram device effectively stores ~4-6 GB of swapped-out pages.

The trade-off is CPU: every page swapped into zram must be compressed, and every page read back decompressed. That penalty is microseconds on any modern core — far cheaper than a disk I/O — but under heavy memory *and* CPU pressure the system becomes slower and less predictable. That unpredictability is the reason zram is a poor fit for a database server that needs consistent query latency; zswap with a small pool is a better fit there.

**When zram wins:** single-board computers and mini servers with 512 MB–4 GB of RAM and slow storage (SD card, eMMC). Swapping to an SD card wears it out and thrashes it; keeping the swap in compressed RAM and accepting an occasional OOM kill is the right call.

**Configuration with zram-generator** (Fedora: `sudo dnf install zram-generator-defaults`; Debian 12+: `systemd-zram-generator`). Create `/etc/systemd/zram-generator.conf`:

```ini
# /etc/systemd/zram-generator.conf
[zram0]
zram-size = ram / 2
compression-algorithm = zstd
```

The default `zram-size` is `min(ram / 2, 4096)`; `zram-size = ram / 2` or even `ram` works well on small machines. zram devices get swap priority 100 by default, so Linux fills zram before touching disk swap. Verify with `zramctl` and check compression stats under `/sys/block/zram0/`.

## zswap: a compressed cache in front of disk swap

zswap is a different design: it is not a swap device, but a compressed cache that sits in front of a regular swap partition or file. When the kernel swaps a page out, zswap compresses it into a RAM pool (by default at most 20% of RAM, `max_pool_percent`). Only when that pool fills up does zswap write the least recently used pages through to the disk swap device. Since kernel 6.8 you can also enable the zswap shrinker (`shrinker_enabled`), which proactively writes cold pages to disk so the RAM pool does not fill up with pages nobody touches.

This gives you the best of both worlds on fast storage: recently swapped pages are still served from RAM at microseconds, while pages that have been cold for a long time end up on the NVMe and free the pool. Latency stays more predictable than with zram, which is why zswap is the recommended option for desktops, workstations and servers with a decent SSD.

**When zswap wins:** any machine with an NVMe or fast SATA SSD — desktops, gaming rigs, Proxmox hosts, batch servers. Keep a disk swap partition or swap file behind it.

**Configuration:** zswap is enabled by default on most distros (`zswap.enabled=1`); you tune it with kernel parameters or sysfs:

```bash
# Kernel command line (GRUB)
zswap.enabled=1 zswap.compressor=zstd zswap.max_pool_percent=20

# Runtime tuning
echo Y > /sys/module/zswap/parameters/shrinker_enabled
echo zstd > /sys/module/zswap/parameters/compressor
```

Then make sure you actually have disk swap: a swap partition or a swap file (`fallocate -l 16G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile`), added to `/etc/fstab` with `pri=10` so the priority sits below zram if you chain them.

## Can you use both? Yes, but not stacked

zram and zswap can technically be enabled at the same time, but you should not — zswap sits in front of *every* swap device, including zram, so pages would be compressed twice. If you use zram, disable zswap (`zswap.enabled=0`). What you *can* do is combine zram with a regular disk swap: give zram the higher priority, let Linux fill zram first, and spill to disk only when zram is full. Be aware that pages which land in zram stay there even when cold, so a zram + disk combo can keep stale pages in RAM; zram's writeback device can work around that but needs manual configuration.

One more experimental option for laptops and desktops: using GPU memory as swap (vramfs, nbd-vram, USM). It is genuinely useful when an iGPU reserves RAM you cannot reconfigure in BIOS, but it is experimental and can freeze systems under pressure — treat it as a last resort.

## Decision table for homelab scenarios

| Scenario | RAM | Storage | Recommended config |
|---|---|---|---|
| SBC / mini server (Raspberry Pi, N100 box) | 512 MB–4 GB | SD card / eMMC | zram 50–100% of RAM, no disk swap |
| Proxmox host with VMs and containers | 16–64 GB | NVMe | zswap (small pool, `max_pool_percent=10`) + 16 GB disk swap |
| Docker/media homelab server | 8–32 GB | SATA SSD / NVMe | zswap + disk swap equal to RAM |
| LLM inference box (local models) | 8–32 GB + VRAM | NVMe | zswap + disk swap; see our [low-VRAM inference guide]({{< relref "posts/run-70b-llm-low-vram-gpu-guide-2026/" >}}) |
| Workstation compiling/video editing | 32 GB | NVMe | zswap + 32 GB disk swap |

If you are running Proxmox or KVM guests, remember that the host sees the guest's anonymous memory as its own — sizing swap on the host matters even when guests have their own. Our guides on [Docker containers vs VMs]({{< relref "posts/containers-vs-vms-complete-guide-2026/" >}}) and [KVM/virsh virtualization]({{< relref "posts/kvm-virsh-linux-virtualization-guide-2026/" >}}) cover the memory-planning side of that choice.

## Final tuning and verification

A couple of sysctl values worth setting once zram/zswap are in place:

```bash
# Prefer keeping file cache over swapping anonymous pages
vm.swappiness = 100   # with zram (zram is cheap to reclaim)
# or
vm.swappiness = 10    # with zswap + disk swap on SSD
```

There is no single correct swappiness; it depends on whether your workload benefits more from cached files or from keeping anonymous memory resident. Test, then watch real numbers: `zramctl`, `/proc/meminfo` (check `SwapTotal`/`SwapFree`), `cat /sys/block/zram0/mm_stat`, and `zswap` counters in `/sys/kernel/debug/zswap/`. Monitoring is covered in our [lightweight Linux VPS monitoring guide]({{< relref "posts/lightweight-linux-vps-monitoring-guide-2026/" >}}).

The takeaway: before buying more RAM, give Linux the tools to manage the RAM you have. Swap alone is better than no swap; zram or zswap in front of it is dramatically better; and the right choice between them comes down to one question — how fast is your storage, and how predictable do you need your latency to be?

Also read:

- [How to Run 70B LLMs on a 4GB GPU: Low-VRAM Inference Guide [2026]]({{< relref "posts/run-70b-llm-low-vram-gpu-guide-2026/" >}})
- [Docker Containers vs Virtual Machines: Complete Comparison Guide [2026]]({{< relref "posts/containers-vs-vms-complete-guide-2026/" >}})
- [KVM and Virsh on Linux: Complete Guide to Virtual Machines [2026]]({{< relref "posts/kvm-virsh-linux-virtualization-guide-2026/" >}})

---

You can reach out to talk about this and other topics at <contact@lucasaguiar.xyz>
