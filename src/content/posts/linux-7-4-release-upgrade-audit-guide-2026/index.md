---
title: "Linux 7.4 Released: Upgrade Audit for Server Hosts"
description: "Linux 7.4 shipped on December 20, 2026. Audit Binder, Btrfs, cgroups, and VM steal time before your distribution moves production hosts to it."
pubDate: 2026-12-23
coverImage: "./cover.webp"
coverImageAlt: "A compact rack server with amber status lights beside an NVMe drive and a laptop on a workbench"
category: "linux"
tags: ["Linux", "Kernel", "Performance", "system administration"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "25 minutes"
prerequisites:
  - "A staging host or VM where you can read kernel config and mount options"
  - "An inventory of which kernel each production host boots, from uname -r"
  - "A snapshot or a known-good older kernel entry you can boot if an upgrade misbehaves"
---

Linux 7.4 was released on December 20, 2026, with the signed v7.4 tag dated 12:38 Pacific time that day, according to [TecAdmin's release report](https://tecadmin.net/linux-7-4-released/). The [KernelNewbies changelog for Linux 7.4](https://kernelnewbies.org/Linux_7.4) lists the changes most operators will notice: HDMI 2.1 enabled by default on supported AMD GPUs, io_uring transfers between GPU memory and NVMe devices, a steal_governor driver for virtual machines, and removal of the C implementation of the Binder driver.

For a server fleet, the useful question is narrower than the feature list. Which hosts change behavior on the day their distribution ships 7.4, which workloads can use the new paths, and which old settings stop working? This guide works through that audit. It also covers timing, because 7.4 is a mainline release first and a distribution kernel later. Most production hosts should receive it through their normal distribution channel, with a rollback kernel still installed.

Our earlier note on [the Linux 7.4-rc7 scheduler fix](/posts/linux-7-4-rc7-scheduler-idle-cpu-fix-2026) covered one idle-CPU regression during the release candidate phase. The final release is a different decision. You are choosing when to adopt a whole kernel series, and how long you plan to stay on it.

## What shipped, and how long 7.4 will live

TecAdmin, citing LWN figures, puts the release at nearly 24,000 non-merge changesets from about 3,500 contributors, with more than 1,000 first-time contributors. Size alone says little about risk on a given host. A large release can still be quiet for a plain web server, while a small removal can break one Android container host. The audit below therefore starts with removals and defaults, then moves to opt-in features.

Support length matters more for planning. TecAdmin reports that Greg Kroah-Hartman plans to make Linux 7.3 the long-term kernel for this cycle, and that kernel.org had not yet added 7.3 to its long-term list when that report was written. Linux 7.3 was released on October 18, 2026 and had reached 7.3.10 by the time 7.4 shipped. Treat 7.4 as a short-lived series until kernel.org says otherwise in its own listing. A host that needs a kernel you can leave alone for years belongs on a distribution kernel or on the designated long-term series, whichever your distribution supports with security updates.

The next cycle has already started. The Linux 7.5 merge window opened on December 21, 2026, according to the same report. That pace is normal for mainline, and it is also why chasing mainline on production servers creates constant upgrade work. Each new series brings its own removals to check. Rolling distributions absorb that work for you and test their packaging. Fixed-release distributions backport fixes into an older base. Either route gives you a support story. A hand-built mainline kernel gives you a version number and the maintenance burden that comes with it.

Ubuntu illustrates the gap. On December 21, Ubuntu 26.04 LTS offered a 7.0 series kernel and Ubuntu 24.04 LTS offered 6.8 or a 7.0 hardware enablement kernel, per TecAdmin's package checks. Ubuntu's mainline builds of 7.4 exist for testing. Those builds receive no security updates, lack Ubuntu's own patches, and are unsigned, so they will not boot with Secure Boot enabled. Use them on a test machine if you want an early look. Keep them off hosts that need signed boot or a security update path.

## Removals to check before any host moves

Four removals deserve a search across your fleet before a distribution upgrade lands.

The C Binder driver is gone. KernelNewbies states that the Rust implementation is now the only Binder implementation in the tree. Modern Android devices already use the Rust driver, so phones are not the concern. Linux hosts running Waydroid or other Android containers are. TecAdmin checked Ubuntu's mainline 7.4 build and found no Binder enabled at all, because the Rust driver was not turned on in that configuration. A distribution kernel may make a different choice. Before upgrading an Android container host, check the candidate kernel config for the Rust Binder option and test the container stack on staging.

```bash
uname -r
grep -i binder "/boot/config-$(uname -r)" 2>/dev/null || zgrep -i binder /proc/config.gz
```

You are looking for how Binder is provided in the kernel you run now, and then you repeat the check against the candidate package before it reaches production. If the new kernel has no Binder, or has the Rust driver where your tooling expects the old device layout, that host waits.

Btrfs loses its v1 space cache. TecAdmin lists the removal among the headline deletions and advises moving to the free space tree, selected with space_cache=v2, before upgrading. The free space tree has been the default since btrfs-progs 5.15, so many filesystems already use it. Older filesystems, or mounts with an explicit old option in fstab, are the ones to find.

```bash
findmnt -t btrfs -no TARGET,OPTIONS
grep -n btrfs /etc/fstab
```

If an entry shows space_cache without =v2, plan the conversion during a maintenance window and confirm the mount succeeds with the new option before the kernel upgrade. Filesystem option changes and kernel upgrades belong in separate steps. Combining them makes a failed boot harder to diagnose.

cgroup v1 memory soft limits are removed as well. Hosts still writing to memory.soft_limit_in_bytes under a v1 hierarchy need to move that policy to cgroup v2 controls such as memory.low and memory.high. Search configuration management code and local scripts for the old filename. Container runtimes on current distributions generally use cgroup v2 already, so the risk concentrates in hand-rolled scripts and older appliance images that survived several upgrades.

```bash
grep -R "memory.soft_limit_in_bytes" /etc /usr/local 2>/dev/null
stat -fc %T /sys/fs/cgroup/
```

A result of cgroup2fs for the second command tells you the unified hierarchy is in use. It does not prove that no script still references the v1 file, which is why the search comes first.

Support for Windows Server 2012 and 2012 R2 as Hyper-V hosts is also removed, according to TecAdmin. That affects Linux guests on very old Hyper-V hosts. The fix is to upgrade the host or keep those guests on an older kernel. Either way, it belongs in an inventory, since a guest that stops receiving host integration support can fail in ways that look like random network or storage trouble.

## Defaults that change on upgrade day

HDMI 2.1 Fixed Rate Link is now enabled by default in the AMDGPU driver. KernelNewbies says supported hardware can run modes such as 4K at 120 Hz, with Variable Refresh Rate, FreeSync over HDMI 2.1, and Auto Low Latency Mode for compatible displays. Headless servers will not care. A workstation, a media PC, or a small server driving a TV might. If a display negotiates a different mode after the upgrade, check the cable and the display input settings before blaming the driver. FRL needs a cable rated for the bandwidth, and a marginal cable that worked at a lower link rate can produce dropouts at the higher one.

File descriptor closing gets faster and more flexible. The close_range system call gains CLOSE_RANGE_EXCEPT, which operates on descriptors outside a given range, and CLOSE_RANGE_CLOEXEC_ONLY, which closes only descriptors marked close-on-exec. KernelNewbies also reports synchronous closing during close_range, exec, and process exit, with a developer benchmark dropping from 484 ms to 337 ms for one million descriptors. Service managers and process launchers benefit without code changes from the speed work. The new flags need application changes, so any gain there arrives with your software updates rather than with the kernel alone. If you run a supervisor that forks many children with large descriptor tables, measure process startup before and after on staging. The benchmark came from the developers' test setup, and your descriptor counts may be far smaller.

Core dumps over sockets can now be sparse. KernelNewbies describes a selftest in which a 1 GB core dump from a 128-thread process required 1.4 MB of transfer, because unused reserved memory no longer travels as zero bytes. Dump servers can also select which memory types to include for each request, independent of the crashing process settings. Teams that collect crashes centrally should check whether their collector understands the sparse format before the kernel that produces it arrives. A collector that mishandles the new protocol could store incomplete dumps, and you would find out during an incident. Test with a deliberate crash of a throwaway process on staging, then open the resulting dump with your usual tools.

## Opt-in features worth a staging test

Several additions stay off until you ask for them. Those are the safest to evaluate, since a failed experiment can be switched off without a kernel rollback.

io_uring can now move data between DMA-BUF buffers and block devices. KernelNewbies gives GPU memory as the example: data can go from a GPU to a block device without a copy through main RAM, which suits AI pipelines and video capture. The limit for this release is clear. Only NVMe block devices are supported, and filesystem direct I/O support may come later. That makes the feature relevant to specialized pipelines that already manage raw devices or plan to. A general-purpose server writing files through a filesystem gains nothing yet. If your team builds GPU ingestion software, this is a reason to test 7.4 early on a lab machine with the exact NVMe hardware you deploy.

The ext4 buffered I/O path through iomap is another opt-in. KernelNewbies notes that it requires the buffered_iomap mount option, stays off by default, and does not support many ext4 features, while large writes show significant improvement in the developers' results. The feature limits are the deciding factor. Test on a scratch filesystem with your write pattern, check which features your volumes rely on, and compare against your current mount options. A database volume and a log archive volume have different needs, and the mount option lets you choose per filesystem. Keep the production change separate from the kernel upgrade so you can attribute any performance shift to the right change.

TCP ROCCET is a new congestion control algorithm based on CUBIC, designed for cellular networks. KernelNewbies explains that it watches round-trip times and acknowledgment rates to detect filling buffers, then reduces its sending rate before loss occurs. Its authors reported lower latency at throughput comparable to CUBIC in real 5G measurements. That claim comes from the algorithm's own evaluation, so treat it as a reason to test rather than a result you will automatically reproduce. The sending side is where ROCCET acts, which makes it interesting for a server streaming to phones over mobile links. Check whether your distribution builds the module, then trial it on one host with traffic you can compare against a CUBIC baseline.

```bash
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_congestion_control
```

Record the current setting before any trial, and write the rollback command into the change ticket. Congestion control changes affect every new connection on the host, so a small test group and a clear revert path matter more than enthusiasm.

steal_governor addresses overcommitted virtual machines. KernelNewbies describes a driver that monitors steal time, the time a virtual CPU was ready to run while the hypervisor ran something else, and concentrates work on a smaller set of preferred CPUs when contention rises. When contention falls, the set expands again. In developer benchmarks with two virtual machines sharing 50 physical cores on a PowerPC system, kernel compilation time fell by 14 percent and some hackbench workloads improved by up to 44 percent. Those numbers describe that test setup. Your cloud instance type, host contention pattern, and workload shape will produce different results. The idea is still worth attention if you run guests on shared hosts and see steal time in your monitoring. Check whether your distribution enables the driver, and compare steal time and application latency on a staging guest under load.

sched_ext gains proxy execution and lazy preemption, per KernelNewbies. Proxy execution lets a task blocked on a mutex donate its scheduling context to the lock holder. Lazy preemption lets a BPF scheduler defer preemption until the task returns to user space or the next tick. These matter to teams writing custom BPF schedulers. If you run the default scheduler, nothing changes for you in this release. If you do run a sched_ext scheduler, retest it against the new kernel before production, since scheduler behavior shifts can hide in tail latency rather than averages.

eBPF work includes scalar evolution analysis in the verifier, a callx instruction for indirect calls, and unwind instructions for Rust and C++ exception handling, according to KernelNewbies. Observability tools that load large BPF programs may verify faster. Test your agents on staging anyway. A verifier change that rejects a program your monitoring depends on is an outage in your visibility, even when the host itself runs fine.

## Method: how to verify this on your own hosts

This article is based on the KernelNewbies changelog and TecAdmin's release report, which included checks of Ubuntu's mainline build. No 7.4 kernel was installed on a production host for this guide, and every benchmark figure above is attributed to the developers or authors who published it. The commands shown are read-only checks you can run yourself. They report your current kernel, Binder configuration, Btrfs mount options, cgroup hierarchy, and TCP congestion control settings.

To verify the release facts, open the two sources linked at the top and compare the feature names and dates. To verify your exposure, run the checks on one representative host from each group in your fleet: Android container hosts, Btrfs hosts, virtual machines on shared infrastructure, and plain bare-metal servers. Record the output with the host name and date. When your distribution publishes a 7.4 based package, repeat the checks against that package's config before scheduling the reboot.

A sensible rollout keeps the previous kernel installed and selectable at boot. Upgrade one staging host, run your service checks, then move a small production group. Watch boot logs, filesystem mounts, container startup, and application latency for a full business cycle before continuing. If something breaks, boot the older kernel entry and hold the rest of the fleet. That rollback path only exists if you preserved it, so confirm the boot menu still lists the old kernel before the first production reboot. The same discipline applies to other system upgrades, as in our [systemd 263 upgrade audit](/posts/systemd-263-upgrade-audit-guide-2026), and to end-of-life planning in [Linux 5.15 and 5.10 are end of life](/posts/linux-5-15-5-10-end-of-life-2026).

## Who should move now, and who should wait

Move early on lab and staging machines if you build GPU data pipelines, write BPF schedulers, run Android containers, or operate guests on heavily shared hosts. Early testing there buys information while the cost of a surprise stays low. Workstations with AMD graphics and an HDMI 2.1 display have a visible reason to try the release through a rolling distribution.

Wait on production servers that run stable workloads on a distribution kernel. Nothing in 7.4 fixes an urgent problem for a typical web or database host, and the planned long-term series is 7.3 rather than 7.4. Waiting also lets distributions decide on Binder, steal_governor, and ROCCET configuration, so you inherit tested defaults instead of guessing.

The deciding factor is support. A kernel you can patch quickly, boot with Secure Boot, and roll back cleanly beats a newer kernel without those properties. Linux 7.4 brings real improvements for specific workloads. Adopt it through your distribution, on your schedule, after the removal checks above come back clean.
