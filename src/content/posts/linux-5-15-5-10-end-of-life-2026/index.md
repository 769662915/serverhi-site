---
title: "Linux 5.15 and 5.10 Are End of Life: Check Your Kernel"
description: "Linux 5.15.227 and 5.10.276 are the final upstream releases. Check your kernel, learn what EOL means for Ubuntu 22.04, and pick a supported branch."
pubDate: 2026-12-03
coverImage: "./cover.webp"
coverImageAlt: "A quiet server room with a rack of Linux servers, one amber status light glowing, and a terminal showing a kernel version check."
category: "linux"
tags: ["Linux", "Kernel", "Ubuntu", "Security"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "20 minutes"
prerequisites:
  - "SSH or console access to the Linux hosts you want to check"
  - "A note of which hosts run distribution kernels and which run kernels built from kernel.org sources"
osCompatibility:
  - "Ubuntu 22.04 LTS"
  - "Ubuntu 24.04 LTS"
  - "Debian 11 and 12"
  - "Any distribution shipping a 5.10 or 5.15 kernel"
---

On 1 December 2026, Greg Kroah-Hartman released Linux 5.15.227 and Linux 5.10.276 and marked both branches end of life. The announcement for 5.15.227 is blunt: this is the last 5.15.y release, the branch is now end of life, and it should not be used. The 5.10.276 announcement says the same for the 5.10.y tree. Both announcements end with the same instruction, move to a newer kernel branch. Kernel.org now lists both releases with an [EOL] tag, and no 5.x branch remains supported upstream.

The two branches had long runs. Linux 5.10 shipped in December 2020 and received about six years of maintenance. Linux 5.15 shipped on 31 October 2021 and was supported for just over five years. Together they were the last of the 5.x longterm branches, and their retirement closes the 5.x series for good. The practical question for anyone running servers is narrower than the headline: what kernel is actually running on your hosts, and whose support clock applies to it. Upstream end of life and distribution end of life are two different dates, and confusing them leads to the wrong plan in both directions.

## What ended on December 1

The two final releases arrived together on the morning of 1 December 2026. Kroah-Hartman posted 5.10.276 at 08:01 CET and 5.15.227 a minute later, and both messages carry the same warning in plain language. The 5.15 announcement states that the branch is end of life and should not be used, and that all users of the 5.15 kernel series must upgrade. The 5.10 announcement tells users to move to a newer kernel tree at this point in time. There is no ambiguity to parse here, and no grace period built into the wording. Upstream will publish no further security patches for either branch.

Kroah-Hartman also put numbers on the cost of staying put. The final 5.10.276 tree still carries 2,366 unfixed CVEs, and the final 5.15.227 tree carries 2,264. He added that the number will only increase over time, which follows directly from the retirement: new flaws will keep being found in old code, and nobody will be backporting fixes to these trees anymore. Kernel.org confirms the picture on its front page, where 5.15.227 and 5.10.276 both appear with an [EOL] marker dated 2026-12-01, while the current stable release is 7.3.7 and the mainline test kernel is 7.4-rc5.

The retirement also settles which branches remain. Kernel.org now lists four longterm branches: 6.1.193, 6.6.163, 6.12.120 and 6.18.66. The next longterm branch has not been formally named yet, although Kroah-Hartman has indicated he expects 7.3 to become the next LTS kernel rather than the upcoming 7.4. That expectation has not been formally announced, so treat it as a planning hint and check kernel.org again before committing a fleet to 7.3 on that basis.

## How to check what kernel you are running

Start with the running kernel, not the newest package available. The command is short and read only, and it works on any Linux host:

```bash
uname -r
```

The output tells you the version and, just as importantly, whether it is a distribution kernel. Kernel.org's own releases page explains the test: if anything follows the dash in the version string, you are running a distribution kernel. A bare `5.15.227` would be a kernel built from kernel.org sources. Something like `5.15.0-198-generic` is Ubuntu's build of a 5.15-based kernel, and the number after the dash is the distribution's build, not an upstream release. That distinction decides whose support dates apply to the host in front of you.

On Ubuntu, a second command shows the upstream base the distribution kernel was built from:

```bash
cat /proc/version_signature
```

Ubuntu keeps the `5.15.0` prefix for the whole life of a release, so the version number you see never tells you how current the kernel is. The version signature names the upstream base instead, and it is the number to compare against the kernel.org table. On a host that has been patched, the installed package and the running kernel can also differ, so check both. `apt list --upgradable` shows whether a newer kernel package is waiting, and a reboot is what actually moves the running kernel to it. The site's earlier guide to patching Ubuntu kernels walks through that check and the reboot planning in detail, and it applies here too: the update changes the kernel, and the host needs a restart before the new one runs. See [Patch the Ubuntu Kernel: USN-9173-1, USN-9183-1, Reboot](/posts/ubuntu-kernel-usn-9173-9183-patch-reboot-guide-2026/).

Make a list before you plan anything. For each host, record the distribution and release, the running kernel from `uname -r`, whether it is a distribution kernel or a kernel.org build, and the services that cannot stop without warning. The list is the whole plan. Without it, an upgrade turns into a series of surprises, usually discovered during a reboot window.

## Reading the CVE counts honestly

The numbers Kroah-Hartman quoted are large enough to look decisive: 2,366 unfixed CVEs in 5.10.276 and 2,264 in 5.15.227. They are worth reading carefully rather than repeating as a scare figure, because the count measures something specific. The kernel project assigns a CVE whenever some configuration could be vulnerable, and the count covers every subsystem and driver in the tree, including hardware most servers never have and configurations most operators never enable. A local privilege escalation in a driver your host does not load is a real entry in the count and no risk at all to that host.

That does not make the count meaningless. It measures exposure over time, which is a different thing from a score for a single machine.

Two things are true at once. First, most of those CVEs will never be reachable on a given server, because the vulnerable code is not compiled in, not loaded, or not reachable from the network. Second, the count will keep growing, and nobody will be fixing any of it. Every new flaw found in 5.10 or 5.15 code from now on stays open forever in those trees. The 2,264 flaws are unlikely to all be exploitable on your host today. The list only grows, and the day one of them turns out to matter for your configuration, there is no patch coming.

The right response is proportionate. An air-gapped machine running fixed, trusted code has a different risk profile from an internet-facing server that runs untrusted workloads. Both should move off the retired branches, but the internet-facing host goes first, and the air-gapped one gets scheduled rather than rushed. The count is a reason to schedule the move during a normal maintenance window.

The right response is proportionate. An air-gapped machine running fixed, trusted code has a different risk profile from an internet-facing server that runs untrusted workloads. Both should move off the retired branches, but the internet-facing host goes first, and the air-gapped one gets scheduled rather than rushed. The count is the reason to schedule the move, not a reason to panic-reboot a fleet at midnight.

## Ubuntu 22.04 is the exception that matters

The headline that 5.15 is dead will worry a lot of Ubuntu 22.04 operators, and most of them do not need to worry yet. Ubuntu 22.04 LTS shipped with the 5.15 GA kernel, but Canonical maintains its own 5.15 kernel and backports fixes itself. Upstream stopping does not stop Canonical. According to Canonical's release-cycle and kernel-lifecycle pages, the 22.04 GA kernel 5.15 receives standard security maintenance until May 2027, Expanded Security Maintenance through Ubuntu Pro until May 2032, and the Legacy add-on until May 2037.

The same dates apply to the hardware enablement kernel. Ubuntu 22.04.5 and later point releases offer the HWE kernel 6.8, and Canonical gives that kernel the same support window as the GA kernel: May 2027 for standard maintenance, May 2032 with Ubuntu Pro. Switching to the HWE kernel gets you a newer kernel on the same release, but it does not extend the release's own timeline. The real deadline for a 22.04 host is May 2027, when standard support for the whole release ends, not December 2026.

That said, May 2027 is five months away, and a distribution upgrade takes planning. The supported path forward from 22.04 is the LTS-to-LTS upgrade to 24.04, which runs the 6.8 kernel and stays in standard maintenance until May 2029. Ubuntu Pro is the alternative for hosts that cannot move yet: it extends security updates for 22.04 to May 2032, and it is free for personal use on up to five machines. Either way, the decision is about the distribution's calendar, not kernel.org's. Check the vendor's lifecycle page for your distribution and plan against that date. The same principle applies to other distributions that maintain their own kernels: Debian, Red Hat and SUSE all backport fixes on their own schedules, and their kernels stay supported for as long as the distribution says they do.

## Where to go next

For hosts running kernels built from kernel.org sources, or for anyone choosing a new longterm branch, the supported table is short. Kernel.org's releases page lists the projected end-of-life dates for the four remaining longterm branches, and the maintainers are Greg Kroah-Hartman and Sasha Levin for all of them:

| Branch | Latest release | Projected EOL |
| --- | --- | --- |
| 6.18 | 6.18.66 | December 2028 |
| 6.12 | 6.12.120 | December 2028 |
| 6.6 | 6.6.163 | December 2027 |
| 6.1 | 6.1.193 | December 2027 |

The dates are projections, and kernel.org says so explicitly: they are not set in stone, and a branch's support can be extended if there is enough industry interest in keeping it alive. That has happened before, and it may happen again. Even so, plan against the published date and treat an extension as a bonus, not as part of the schedule.

The choice between branches comes down to how long you want the runway to be. The 6.12 and 6.18 branches run to December 2028, which gives a fleet about two years from now. The 6.6 and 6.1 branches end in December 2027, which is barely a year away, so moving to one of them now means planning the next move almost immediately. For most operators, 6.12 is the conservative pick: it is a year old, it is the branch several distributions have standardized on, and it carries the longest remaining window alongside 6.18. The 6.18 branch is newer and has the same December 2028 date, which suits hosts that want the newest longterm code.

There is also the question of whether to wait for 7.3. The stable 7.3.7 release is already out, dated 30 November 2026, and 7.3 is expected to become the next LTS branch. If your hardware or workload benefits from something in 7.3, it is a reasonable target, but remember that the LTS designation has not been formally announced. A fleet that needs a supported kernel today should move to 6.12 or 6.18 now and revisit 7.3 once the designation is official. Waiting for an announcement while running a retired branch is the worst of both options.

One more check belongs in this section. The November kernel security work is a reminder that stable branches move fast and that the patching habit matters more than the branch choice. The site covered one example in November, when the KVM flaw CVE-2026-99312 was fixed across the stable kernels: [Linux 7.3.5, 6.18.64, and 6.12.118 patch KVM CVE-2026-99312](/posts/kvm-cve-2026-99312-linux-stable-kernels/). Whatever branch you land on, keep the weekly patch routine. A supported branch that is never updated is no better than a retired one.

## Method and upgrade checklist

This guide is built from the primary sources named in the text: the two LWN announcements from Greg Kroah-Hartman, the LWN summary of the final 5.x releases, and the kernel.org front page and releases page. Ubuntu dates come from Canonical's release-cycle and kernel-lifecycle pages. No lab test was run for this article, so nothing here is presented as a hands-on result. Every command in it is a standard read-only check, and any reader can run the same commands on their own host and compare the output against the same pages.

Work through the list in order, and do the inventory first:

1. Run `uname -r` on every host and record the version. A bare version number means a kernel.org build; anything after the dash means a distribution kernel.
2. On Ubuntu hosts, run `cat /proc/version_signature` to see the upstream base the distribution kernel was built from.
3. Sort the hosts into three groups: distribution kernels still inside the vendor's support window, distribution kernels past it, and kernels built from kernel.org sources.
4. For the third group, check the version against the kernel.org table. Anything on 5.10 or 5.15 is now running a retired branch.
5. Pick the target branch from the table above. For most fleets that is 6.12, with 6.18 as the newer alternative.
6. Test the new kernel on one non-production host first, with the services that host runs. Check that out-of-tree modules, such as ZFS or vendor drivers, rebuild against the new kernel before you touch production.
7. Schedule the reboot. A kernel change only takes effect after a restart, and the services on the host need to come back in the right order. The site's Ubuntu patching guide covers the reboot planning in detail: [Patching APT Vulnerability USN-8996-1 on Ubuntu and Debian](/posts/patching-apt-vulnerability-usn-8996-1/).
8. After the reboot, run `uname -r` again and confirm the new version is running. Then update the inventory so the next person does not have to repeat the discovery.

The 5.x series had a good run, and the retirement was flagged well in advance. The branches were projected to end in December 2026 for months, and the final releases landed on schedule. What matters now is the inventory: knowing which hosts run a retired branch, which run a vendor kernel with months left on its own clock, and which need a move in the next maintenance window. Do that check this week, and the upgrade itself becomes ordinary work instead of an emergency.
