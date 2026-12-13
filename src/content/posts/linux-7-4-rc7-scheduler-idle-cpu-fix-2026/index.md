---
title: "Linux 7.4-rc7 Fixes Idle-CPU Scheduler Regression"
description: "Linux 7.4-rc7 widens the idle-CPU scan on systems with fewer than 32 CPUs per LLC. Check your topology with lscpu and benchmark the fix honestly."
pubDate: 2026-12-14
coverImage: "./cover.webp"
coverImageAlt: "A small single-board computer and a compact server on a workbench next to a terminal showing CPU topology output"
category: "linux"
tags: ["Linux", "Kernel", "Performance"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "25 minutes"
prerequisites:
  - "A Linux host where you can run lscpu and read /sys/devices/system/cpu, with sudo for the optional checks"
  - "A note of which kernel each host actually boots, from uname -r, rather than the newest package installed"
---

A scheduler fix merged on December 13, 2026 for Linux 7.4-rc7 widens the search for an idle CPU on systems where one last-level cache (LLC) serves fewer than 32 logical CPUs. The regression it addresses has been present since Linux 7.2. On the board where it was reported, CPU-bound multithreaded work ran 12 to 19 percent slower than on Linux 7.1 and earlier, and llama.cpp was one of the affected workloads, according to [Phoronix](https://www.phoronix.com/news/Linux-7.4-rc7-Sched-Perf-Fix) and the [original regression report on lore.kernel.org](https://lore.kernel.org/regressions/cea5c1cb-5bad-49ea-88c7-bbf1cf6e02fb@arm.com/T/).

That 12 to 19 percent figure comes from one 12-core Arm board running one workload family. Plenty of machines share the hardware shape that triggers the bug, and most will see a smaller effect, or none. Below: the mechanism, a one-minute topology check, and a benchmarking routine that separates a real recovery from noise. The fix is also headed for a backport to Linux 7.3, so many operators can wait for their distribution instead of chasing a release candidate.

## What broke in idle-CPU selection

When a thread wakes up, the fair scheduler looks for an idle CPU to run it on. Searching every CPU in a large cache-sharing group costs time, so the scheduler caps how many candidates it examines. A feature called SIS_UTIL ties that cap to estimated load: the busier the system looks, the fewer idle CPUs the scheduler bothers to inspect, on the theory that an idle CPU is unlikely to turn up anyway.

Commit `61ea17a63719`, titled "sched/fair: Add SIS_UTIL support to select_idle_capacity()", extended that load-based cap to another selection path in Linux 7.2. The cap is scaled by the size of the LLC group. On a big server socket, where dozens of logical CPUs share one LLC, the arithmetic still leaves a reasonable search budget. On a small group, the same formula shrinks the budget to a handful of candidates, and at high estimated load it can shrink to zero. The scheduler then gives up on finding an idle CPU even when one is sitting right there.

James Buck reported the consequences on November 24, 2026 from a 12-core Orange Pi 6, a big.LITTLE arm64 board with faster and slower cores. Waking threads were landing on idle little CPUs while idle big CPUs went unexamined, because the scan stopped before it reached them. Sampling thread placement every five seconds during an eight-thread run showed between one and four threads on slower cores while faster cores sat idle. For llama.cpp, whose threads synchronize after each operation, one thread on a slow core holds up the rest. Total CPU utilization can look unremarkable while that waiting quietly eats throughput. The numbers from that report, summarized by [Joho no Todai](https://joho-todai.com/en/linux-7-4-rc7-cpu-scheduler-fix-search-range/), were prompt processing falling from 123.5 tokens per second on Linux 6.18.64 to 109.0 on 7.3.5, and generation falling from 36.5 to 29.5 tokens per second. Turning the SIS_UTIL limit off at runtime on the same system brought those back to 122.1 and 35.9. One caveat from the report itself: the 7.3.5 build carried out-of-tree Sky1 SoC patches the board needs to boot, and the reporter stated those patches left the scheduler code untouched.

## The fix, and what it changes in the scan budget

The fix, written by Intel engineer Chen Yu and merged through the scheduler fixes pull request for 7.4-rc7, expands the SIS_UTIL scan depth for small LLC systems. In Chen Yu's words as quoted by Phoronix, scanning more CPUs on a small-LLC system benefits the workload more than limiting the scan, because the scan itself is cheap and keeping work moving matters more. The change makes any system with fewer than 32 CPUs per LLC calculate its scan budget as though it had 32. The real size of the group still caps how far the search can go, since there are only so many CPUs to look at.

The worked examples in the commit show how much headroom that buys. With 12 logical CPUs sharing an LLC at an estimated load of 60 percent, the scan budget rises from 6 candidates to 12, the whole group. At 70 percent load it rises from 3 to 10, and at 80 percent from 1 to 4. The load-based limit still applies at the top end: at 85 percent estimated load the budget stays at zero in the examples, before and after. So the patch widens the search in the middle range where idle CPUs plausibly exist, and leaves the high-load behavior alone.

Reports attached to the patch say the regression is resolved on the Orange Pi 6 and on a Radxa O6. Testing on AMD Milan hardware found no significant change for Redis or MySQL, with improvements in some hackbench and schbench scenarios. Phoronix also notes that Intel servers typically have more than 23 CPUs per LLC, while AMD parts sit below the 32-per-LLC threshold, so some AMD server workloads may gain as well. An AMD engineer reported a few winning cases from the patch. Treat those as directional signals from specific test setups. None of them promises a percentage for your workload.

## Who should care

The affected shape is a small LLC group, and that describes a large share of the machines people actually operate. A desktop with 8 or 16 threads usually has one LLC group well under 32. A compact rack server or a mini PC used as a home lab host qualifies. Arm single-board computers qualify almost by definition, and asymmetric boards with big and little cores are where a bad placement hurts most, because the scheduler can pick a core that is genuinely slower. Small cloud instances deserve a check too, although there the topology you see is whatever the hypervisor presents, which may hide the host's real cache layout.

Workload shape matters as much as hardware shape. The bug bites when threads wake frequently, run in parallel, and wait on each other. Inference servers, build jobs with many short-lived compiler processes, and request handlers with bursty thread pools fit that description. A single-threaded batch job has nothing to gain from a wider idle search. A machine that runs saturated around the clock also has little to gain, because at sustained high load the scan budget stays small by design and there are few idle CPUs to find. The sweet spot for this regression is a partially loaded machine doing parallel work in bursts, which is exactly how a lot of small servers spend their day.

Kernel version is the third condition. The regression arrived in 7.2, so hosts still on 7.1 or earlier never had it, and hosts on a distribution kernel need a version check against what the distribution actually shipped, since distributions backport scheduler changes on their own schedule. Version strings alone can mislead in both directions once backports enter the picture.

## Check CPUs per LLC on your own hosts

Start with the running kernel and the topology summary:

```bash
uname -r
lscpu
```

In the `lscpu` output, look at the CPU count, threads per core, and the cache lines. On many systems `lscpu` prints L3 cache size and, in its extended view, which CPUs share it:

```bash
lscpu -e=CPU,CORE,SOCKET,CLUSTER,CACHE
```

The `CACHE` column groups CPUs by shared cache instances. Count how many logical CPUs share the last-level cache instance. If that count is under 32, your host is in the group the fix targets. Where `lscpu` output is thin, which happens on some Arm boards, read the sysfs cache description directly:

```bash
for d in /sys/devices/system/cpu/cpu0/cache/index*; do
  echo "$d level=$(cat $d/level) type=$(cat $d/type) shared=$(cat $d/shared_cpu_list)"
done
```

The highest level entry is the LLC for CPU 0, and `shared_cpu_list` names every logical CPU sharing it. Repeat for a CPU in a different cluster on asymmetric boards, since big and little clusters often have separate caches with different group sizes. Record the group size next to the kernel version for each host. That pair of facts tells you whether a host is even a candidate for the regression, before you spend time benchmarking anything. If you are already comfortable reading topology output, our [guide to high-CPU troubleshooting with perf](/posts/linux-high-cpu-troubleshooting-perf) covers the next layer of checking where threads actually run.

## Benchmark before and after, honestly

A scheduler placement bug is easy to chase with sloppy measurement, because run-to-run variance on a small board can be several percent by itself. A few habits keep the comparison clean.

Pick a workload that resembles your real one and that wakes threads in parallel. If you run llama.cpp, use the same model file, quantization, thread count, and prompt length on both kernels, and record prompt processing and generation rates separately, since the Orange Pi 6 report showed those moving by different amounts. If you run a service, replay a fixed request mix and record throughput plus a latency percentile. Whatever you choose, write down the exact command and inputs so the after run is identical.

Control the obvious confounders. Let the machine reach a steady temperature before measuring, especially on passively cooled boards where thermal throttling dwarfs scheduler effects. Stop unrelated background jobs. Keep the CPU frequency governor the same across both runs, and note what it was. Run each configuration at least five times and compare medians rather than best runs. A single fast run after an upgrade proves very little on hardware this small.

Compare three states if you can: the current kernel, a kernel with the fix, and, where available, a pre-7.2 kernel as a reference for what the workload used to do. The regression report's own method is worth copying in spirit: it checked where threads were actually placed, not just how fast the job finished. On your host, `pidstat -t` from sysstat or a quick look at `/proc/<pid>/task/*/stat` processor fields during a run can show whether worker threads are piling onto slow cores while fast ones idle. Placement evidence plus timing evidence is much stronger than timing alone. For the tuning knobs people often reach for during this kind of investigation, see [Linux kernel parameters and sysctl tuning](/posts/linux-kernel-parameters-sysctl-tuning), and resist changing any of them mid-comparison, since that breaks the experiment.

Set expectations from the mechanism. If your workload is parallel, bursty, and running on a small-LLC machine with asymmetric cores, a recovery in the low double digits is plausible because that is what the original report measured. If your cores are symmetric, the gain should be smaller, since placement mistakes cost less when every core is the same speed. If you measure no change, that is a legitimate result too, and it probably means your workload was never scan-limited.

## The other scheduler fixes in the same merge

The December 13 merge carried four scheduler fixes in total, and two of the others are worth knowing about if you run latency-sensitive or containerized work. One addresses a core scheduling latency regression that came with the cgroup scheduling redesign in Linux 7.3. Core scheduling uses a cookie to mark which tasks may share a physical core, and a dropped virtual-runtime baseline update could leave a logical CPU forced idle while compatible work waited. In the commit's cyclictest measurements, 99th-percentile wakeup latency with a cookie and low-priority work running fell from 3,290 microseconds to 54 on an Intel Core i7-1185G7, and from 3,160 to 64 microseconds on a fourth-generation AMD EPYC. Those landed close to the no-cookie baselines of 53 and 63 microseconds. Operators who use core scheduling for side-channel isolation and saw latency jump after moving to 7.3 have a concrete reason to track this one.

The remaining two fixes concern Per Entity Load Tracking, the accounting the scheduler uses to estimate how busy tasks and task groups are. One corrects load accounting when a task wakes after deferred removal from a run queue, in a case involving CPU-throttled groups whose PELT clock excludes throttled time. The other fixes a 32-bit overflow: accumulated load was stored in a 64-bit variable, but the value being added was computed in 32 bits and could overflow before the addition. The fix widens the operand to 64 bits before the multiplication or shift. The 32-bit item only matters if you still run a 32-bit kernel, which is rare on servers and not unheard of on older embedded boards.

## Wait for the backport, or take mainline

Linux 7.4-rc6 was tagged on December 6, 2026. If the weekly cadence holds, 7.4 stable is expected around December 20, with rc7 carrying this fix in the meantime. Phoronix reports the patch is also slated for backport to Linux 7.3, which is the path most distribution kernels will pick up. That gives operators three realistic options, and the right one depends on how much the regression is costing you.

Waiting is the default for production hosts. A release candidate kernel on a machine that earns its keep is a risk taken for a performance recovery you have not measured yet. If your distribution tracks the 7.3 stable series, the backport should arrive through normal updates, and your job reduces to watching the changelog and rebooting in a maintenance window. Our [Ubuntu kernel patch and reboot guide](/posts/ubuntu-kernel-usn-9173-9183-patch-reboot-guide-2026) covers the mechanics of checking which hosts still run the old kernel after an update lands.

Testing rc7 makes sense on a spare board or a staging host that mirrors the affected workload, especially if you already suspect the regression from your own numbers. That test also produces the before-and-after evidence that justifies an expedited rollout later. Building a custom kernel with just this patch is the third option, reasonable for Arm boards that already run vendor or out-of-tree patch sets, since those operators are building kernels anyway. For everyone else, the maintenance burden of a self-built kernel outweighs a few weeks of waiting.

## Method and sources

This article is based on published reports and patch descriptions. No ServerHi testing stands behind the performance figures. The 12 to 19 percent regression range and the llama.cpp token rates are measurements from James Buck's regression report on a single 12-core Orange Pi 6, with the kernel and workload details given in that report. The scan-budget examples and the core scheduling latency numbers come from the fix commits as summarized in the sources below. The topology checks, benchmarking routine, and rollout guidance are editorial recommendations built on the mechanism those sources describe.

Sources: [Phoronix on the 7.4-rc7 LLC scheduling fix](https://www.phoronix.com/news/Linux-7.4-rc7-Sched-Perf-Fix), the [lore.kernel.org regression report](https://lore.kernel.org/regressions/cea5c1cb-5bad-49ea-88c7-bbf1cf6e02fb@arm.com/T/), and [Joho no Todai's summary of the four scheduler fixes merged December 13](https://joho-todai.com/en/linux-7-4-rc7-cpu-scheduler-fix-search-range/). To verify the claims on your own hardware, run the `lscpu` and sysfs checks above to confirm your LLC group size, confirm the running kernel with `uname -r`, then benchmark your workload on the current kernel and again after the fixed kernel boots, using identical inputs and comparing medians across repeated runs.
