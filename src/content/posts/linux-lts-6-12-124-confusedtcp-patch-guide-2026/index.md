---
title: "Linux LTS 6.12.124 Fixes ConfusedTCP: Patch Guide"
description: "Linux LTS 6.12.124, 6.6.167, and 6.1.197 shipped December 30 with the ConfusedTCP fix. Check your distro package, upgrade, and reboot in that order."
pubDate: 2027-01-01
coverImage: "./cover.webp"
coverImageAlt: "Rack-mounted servers with amber and green status lights in a dim data center aisle"
category: "linux"
tags: ["Linux", "Linux kernel", "CVE", "patch management", "Debian"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "20 minutes"
prerequisites:
  - "Root or sudo access on the host you are checking"
  - "A maintenance window long enough for a reboot"
  - "An inventory of which kernel each host boots, from uname -r"
---

Linux LTS kernels 6.12.124, 6.6.167, and 6.1.197 were released on December 30, 2026, and all three carry the fix for ConfusedTCP, tracked as CVE-2026-157840, according to [Linux Updates' report on the releases](https://linuxupdates.org/article/confusedtcp-fix-reaches-lts-kernels-6-12-6-6-6-1). The flaw can crash dual-stack servers remotely, with no login required. Those three long-term branches were the ones still missing a fix when the issue was disclosed on December 29, which is why the researcher held back proof-of-concept code at disclosure time.

The practical point for administrators sits one step downstream. An upstream tarball on kernel.org does not patch your server. Your distribution has to package the fix, you have to install that package, and the machine has to reboot into it. Each of those steps can lag, and the version number you see after `uname -r` may never match the upstream number at all. This guide walks through the order that actually closes the hole, using Debian as the worked example because its advisories are already out.

## What shipped on December 30

Stable maintainer Greg Kroah-Hartman announced the three kernels on December 30, outside the normal release-candidate cycle and with no preceding -rc announcement, per the same Linux Updates report. He described each release as a few handfuls of known bugfixes that already existed in newer kernels, 6.18.y and later, backported for people still relying on the older long-term trees. Anyone still using these LTS kernels should update, he said, and normal stable release cycles resume the following week.

The releases are small. [Linux Compatible counted the commits](https://www.linuxcompatible.org/story/linux-kernel-612124-66167-61197-released-with-networking-cve-fixes/) at 21 for 6.12.124, 20 for 6.6.167, and 19 for 6.1.197, with the networking stack taking most of the space. Tarballs, patches, and PGP signatures are on cdn.kernel.org for anyone who builds kernels directly. Most server fleets should still wait for the distribution package, for reasons covered below.

ConfusedTCP is the headline, and the rest of the batch is worth knowing before you schedule the reboot. Linux Updates lists a tcp_metrics change that stops a remote attacker recovering client IPv4 addresses through response timing (CVE-2026-157837), double-free fixes in the macvlan and macsec drivers (CVE-2026-157835 and CVE-2026-157836), and a use-after-free in IP multicast routing (CVE-2026-157841). MPTCP reset and timer fixes and an IPv6 multicast cleanup ride along. The 6.12.124 release also picks up a Bluetooth connection-lookup fix that the two older trees do not get this time, plus OverlayFS permission checks, TUN iterator validation, and a memory-management fix. If your hosts run macvlan-heavy container networking or multicast routing, this batch closes more than one remotely reachable bug in a single reboot.

With these three releases, every maintained kernel branch now has the ConfusedTCP fix: 7.4, 7.3.11, 6.18.71, 6.12.124, 6.6.167, and 6.1.197. Our earlier [Linux 7.4 upgrade audit](/posts/linux-7-4-release-upgrade-audit-guide-2026) covered the mainline release that carried the fix first. The end-of-life 5.15 and 5.10 branches have no fixed version and will not get one. Hosts on those branches need a migration plan, a point we return to at the end.

## How ConfusedTCP works, in principle

Researcher Juan Agustin Niccolini disclosed the flaw on the oss-security list on December 29, 2026, under the name ConfusedTCP, and also wrote the fix, according to [Corgea's research summary](https://corgea.com/research/confusedtcp-linux-kernel-icmp-ipv6-type-confusion-cve-2026-157840-december-2026). The bug is a type confusion in the IPv4 ICMP error handlers. In plain terms, a forged IPv4 ICMP error message could trick the kernel into storing an IPv4 route inside an IPv6 socket. When that socket later sent a packet, the kernel read the stored route as the wrong structure type and corrupted kernel memory. Dual-stack servers are the exposed population, because they run both protocol families and hold the kind of sockets the confusion needs.

The fix commit is titled "ipv4: ignore ICMP errors for IPv6 sockets that never send IPv4". The error handlers now ignore sockets that are not really speaking IPv4, which removes the confusion at the point where the wrong route would have been cached. That is the whole defensive story from the kernel side. There is nothing to configure, and no sysctl substitutes for the patched code. A firewall workaround existed during the gap between disclosure and the LTS releases, and Linux Updates advises keeping any such rule in place until a fixed kernel is actually running. The researcher withheld proof of concept while the three LTS branches were unpatched. That reason has now gone, so assume attack details could surface and treat the reboot as time-sensitive.

Severity numbers need one careful read. The CVE record carries a CVSS score of 9.8, critical, from the Linux kernel CVE team, higher than the researcher's original 8.1, per Linux Updates. Corgea notes an EPSS score of 0.0088 and that the flaw was absent from CISA's Known Exploited Vulnerabilities catalog, version 2026.12.30. No exploitation in the wild has been reported. Read those together: the impact if triggered is severe, the observed exploitation signal so far is quiet, and the patch window is open right now. That combination argues for patching in the next maintenance window rather than waiting for the regular monthly cycle.

## Upstream fixed does not mean your server is fixed

This is where fleets get caught. Debian 13 uses a 6.12-based kernel and Debian 12 a 6.1-based one, as Linux Updates points out, and plenty of appliances, embedded boards, and long-lived servers pin themselves to 6.6 or 6.1. Those systems do not consume kernel.org tarballs. They consume distribution packages, and distributions backport fixes into their own version numbering.

Debian is the clear example this week. Corgea's December 31 update records that Debian trixie shipped `linux` 6.12.123-1 under advisory DSA-6739-1, and bookworm shipped 6.1.196-1 under DLA-5019-1, both with the ConfusedTCP fix backported. Notice the numbers. A Debian 13 host running 6.12.123-1 is patched even though upstream fixed the flaw in 6.12.124. A Debian 12 host on 6.1.196-1 is patched even though upstream says 6.1.197. If your compliance check compares `uname -r` against the upstream fixed version, it will flag patched Debian hosts as vulnerable and, worse, may wave through a hand-built kernel that happens to carry a high number without the distribution's other fixes.

The reliable check is the distribution security tracker or advisory for CVE-2026-157840, matched against the package version actually installed and running. Version-number comparison against upstream only works for hosts that genuinely run upstream kernels, which in most production fleets is a small minority. For everyone else, the advisory is the source of truth, and the package changelog is the evidence. On Debian-family systems you can read that changelog from the installed package before you reboot, which gives you a record of exactly which CVEs the incoming kernel claims to close.

The same logic applies to cloud images and appliance firmware. A vendor may ship the fix inside an image update or a firmware bundle whose version string says nothing about 6.12 at all. Ask the vendor which advisory or CVE list the update covers. If the answer is a version number alone, keep asking.

## Check, upgrade, reboot: the order that works

Start with an inventory, because the fix only matters on hosts that are actually exposed and actually behind. For each host, record the running kernel and the distribution release:

```bash
uname -r
cat /etc/os-release
```

Dual-stack hosts with public network exposure go first. A host that only speaks IPv4, or sits behind a firewall that already drops the relevant ICMP errors, carries lower risk, though patching it in the same window costs little once you are rebooting its neighbours. Hosts on 5.15 or 5.10 go on a separate list. No package will fix them, and mixing them into the patch run hides the migration decision they need.

Next, confirm the fixed package exists for your distribution before you schedule anything. On Debian 12 and 13, Corgea reports that `apt upgrade` followed by a reboot closes the flaw, with the fixed versions named above. The general shape on Debian-family systems is:

```bash
sudo apt update
sudo apt upgrade
```

On Fedora and RHEL-family systems, Linux Updates gives the equivalent as `sudo dnf upgrade`. Whichever family you run, check that the transaction actually includes a kernel package. A routine upgrade that updates userland only leaves the running kernel untouched, and the host stays exposed while looking maintained. If no kernel update appears, your distribution may not have shipped yet, or the fixed package may sit in a security repository your host does not have enabled. Both are worth discovering before the maintenance window, not during it.

Then reboot, and verify after the reboot rather than before it. A fixed package on disk does nothing until the machine restarts into it. After the host comes back, run `uname -r` again and compare against the advisory's fixed package version, keeping the Debian numbering lesson in mind. Confirm the services that depend on the network stack came up cleanly, especially anything using macvlan, macsec, multicast routing, or MPTCP, since those areas changed in this batch. Keep the old kernel installed until the new one has survived a normal traffic cycle. It is your rollback path if a driver or module misbehaves, and removing it early buys nothing.

Two habits round out the run. Keep any ConfusedTCP firewall workaround in place until the fixed kernel is confirmed running, then remove it deliberately and note the removal, so the rule does not linger unexplained for the next administrator. And resist hand-rolling an upstream 6.12.124 kernel on a production distribution system just to get the number, a warning Linux Updates makes directly. Unless you already maintain your own kernels and know the configuration, a hand-built kernel trades a known package for an unknown config and breaks the distribution's security update path for the next flaw.

## The warning inside the release

The most consequential line in Kroah-Hartman's announcement concerns everything this batch does not fix. He noted that users of the older LTS trees are still ignoring, in his words, "the other few hundred unfixed CVEs in those trees", according to Linux Updates. The December 30 releases close a selected handful of known flaws. They do not make an old branch fully patched. He also counted more than 2,500 cc: stable patches already queued in the current merge window, so the backport backlog is large and growing.

Corgea's update adds the sharper edge for the oldest branches. Kernel.org marks 5.15 and 5.10 as end of life, and Kroah-Hartman confirmed on oss-security on December 31 that the 5.15.y branch is end-of-life, which is why this flaw and thousands of other known kernel CVEs are not fixed there. Our earlier note on [the Linux 5.15 and 5.10 end of life](/posts/linux-5-15-5-10-end-of-life-2026) laid out how to check whether a host is stranded on those branches. ConfusedTCP turns that housekeeping item into an exposed, remotely triggerable bug with no patch coming. If a host still runs 5.15 or 5.10 and faces the network, moving it to a maintained kernel is now the patch.

For 6.12, 6.6, and 6.1 hosts, the planning signal is softer but real. Staying on an old LTS branch because it is labelled long term is not the same as staying secure, and the maintainer has said so in plain language. Fixes land first in current branches such as 6.18 or the 7.3 LTS, and older trees receive a selection later, sometimes only after public pressure of the kind that produced this out-of-cycle release. A reasonable response is to take the December 30 updates now, then put a branch migration on the roadmap with a date attached, rather than waiting for the next disclosure to force the conversation. The December pattern of kernel networking flaws is not new here either. Our [CVE-2026-139281 netfilter IPv6 guide](/posts/cve-2026-139281-netfilter-ipv6-firewall-bypass-2026) covered a similar case earlier in the month, and each one has rewarded fleets that could patch and reboot quickly over fleets pinned to old branches.

## How this guide was put together

This article is based on the upstream release reporting, the CVE record as summarised by the sources linked above, and Debian's advisory numbers as recorded by Corgea. It was not tested on a production fleet, and no host was deliberately exposed to the flaw. The check sequence uses only read-only inventory commands plus your distribution's standard upgrade path, so you can verify every claim yourself: compare `uname -r` against your distribution's security tracker entry for CVE-2026-157840, read the incoming kernel package changelog for the fix commit title, and confirm the running version after reboot. If your distribution's tracker disagrees with anything here, trust the tracker for your hosts and treat the difference as a sign the situation has moved since December 31.
