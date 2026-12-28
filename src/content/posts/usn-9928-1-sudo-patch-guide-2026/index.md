---
title: "USN-9928-1: Patch sudo on Ubuntu, Check SSSD Defaults"
description: "USN-9928-1 fixes two sudo flaws on Ubuntu. Check the package version, whether SSSD supplies your rules, and whether intercept logging is in use."
pubDate: 2026-12-29
coverImage: "./cover.webp"
coverImageAlt: "A server room desk with a laptop showing a plain terminal window, a key cabinet and a paper checklist beside it, warm light, no logos and no readable text."
category: "troubleshooting"
tags: ["Ubuntu", "CVE", "patch management", "troubleshooting", "Linux"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "15 minutes"
prerequisites:
  - "Shell access to each Ubuntu host, plus a second admin path in case sudo misbehaves during the update"
  - "A record of which hosts get sudo rules from SSSD and which use local sudoers files"
osCompatibility:
  - "Ubuntu 22.04 LTS and 24.04 LTS"
  - "Ubuntu 26.04 LTS and 26.10"
  - "Ubuntu 20.04 LTS and older with Ubuntu Pro coverage"
---

Ubuntu published [USN-9928-1](https://ubuntu.com/security/notices/USN-9928-1) on 28 December 2026. The notice covers two sudo flaws. One sits in command intercept cleanup and can crash sudo, with arbitrary code execution listed as a possibility. The other makes sudo skip site-wide Defaults when a lookup against SSSD fails, so a command can run with privileges the administrator did not intend.

Both flaws need a local account. That narrows the audience, and it also describes most shared servers, build machines, jump hosts, and long-lived virtual machines where several people hold shell access. Patching sudo belongs near the front of the queue on those hosts. On a single-user laptop the same update still applies, with less urgency attached to the scheduling.

The useful work here goes past running an update command. You need to know which of the two flaws can reach each host, confirm the fixed package revision actually landed, and check that sudo still grants exactly the access your rules describe after the change. A version number alone answers only the first part of that list.

## How this guide was put together

This is a documentation-based patch guide. The facts come from Canonical's own material: the [USN-9928-1 notice](https://ubuntu.com/security/notices/USN-9928-1), the [CVE-2026-155025 page](https://ubuntu.com/security/CVE-2026-155025), and the [CVE-2026-155918 page](https://ubuntu.com/security/CVE-2026-155918), both updated on 28 December 2026. No host was used to produce test results for this article, and no claim below rests on a local experiment.

You can verify every step on your own systems. Compare the installed package revision against the table in the notice, read your sudoers and SSSD configuration to see which rule source each host uses, and run `sudo -l` for a representative account before and after the update. If anything here disagrees with the notice, the notice wins, since Canonical can revise package versions after publication.

## The intercept flaw: CVE-2026-155025

[CVE-2026-155025](https://ubuntu.com/security/CVE-2026-155025) affects sudo 1.9.9 through 1.9.17p2. Canonical describes a double free in the DSO-based command intercept implementation, in `src/exec_intercept.c`. The reachable configuration involves commands running under intercept or `log_subcmds` policies. Heap corruption and a sudo crash are the stated outcomes on the CVE page, and the notice adds possible arbitrary code execution. The CVSS scores listed are 7.3 under version 4.0 and 7.0 under version 3.1, both in the high band, with local access and low privileges in the vector.

Release scope matters when you triage a fleet. The notice says this issue affected only Ubuntu 22.04 LTS, 24.04 LTS, 25.10, and 26.04 LTS. Older releases running sudo 1.8.x are marked not affected, because that series has no intercept support at all. A 20.04 LTS host therefore has no exposure to this particular flaw, though the second flaw still reaches it, as the next section explains.

There is a second scope detail worth checking before you rank hosts. Canonical notes that from sudo 1.9.14 onward, the DSO intercept path is a runtime fallback used on Linux kernels without the seccomp trap action, while 1.9.9 relies on the DSO path only. In plain terms, a modern host with intercept logging enabled may exercise a different code path than an older 22.04 LTS host with the same policy turned on. The patch removes the question either way. Until the patch lands, hosts that combine intercept or `log_subcmds` policies with older sudo versions deserve the earliest slots in your maintenance window.

Plenty of servers never enable intercept logging. Those hosts still get the fixed package, and the update stays routine. The triage value lies in sequencing: shared hosts with subcommand logging go first, single-admin hosts without it can follow the normal patch cadence. Our earlier [curl patch guide](/posts/usn-9886-1-curl-patch-guide-2026) used the same sequencing logic for a library that hides inside other programs.

## The SSSD Defaults flaw: CVE-2026-155918

[CVE-2026-155918](https://ubuntu.com/security/CVE-2026-155918) reaches much further back: sudo 1.8.6 through 1.9.17p2. The mechanism is a failure-handling choice. When sudo asks SSSD for the `cn=defaults` entry and that query fails, the code treats the failure as non-fatal and carries on. Site Defaults that administrators set centrally then never apply, and they fail silently. Canonical's notes add that every shipped sudo version queries SSSD this way, so the skip can happen on any release in the affected range.

The practical consequence depends on what your Defaults carry. A common central setting is `runas_default`, which pins commands to a service account or another restricted identity. When that setting drops out, the command can run as root instead. Other Defaults govern logging, environment handling, and authentication prompts, so the blast radius varies by site. The common thread is silence: the user sees a command succeed, the logs show a normal sudo invocation, and nothing announces that a layer of policy went missing.

Exploitability has a clear precondition. Canonical states the flaw requires a sudoers source backed by SSSD. Hosts that read only local files in `/etc/sudoers` and `/etc/sudoers.d/` do not depend on that lookup for their rules, so this flaw has much less to bite on there. Hosts joined to a directory, where SSSD serves sudo rules centrally, sit squarely in scope. That distinction should drive your inventory work: list which hosts take sudo rules from SSSD before you decide how fast each group moves.

There is a defensive lesson that outlives this CVE. Any policy lookup that fails open deserves a second look in your configuration reviews. Centralized rules are attractive because one change reaches every host. The same centralization means a lookup failure can change behavior everywhere at once. After patching, consider what your monitoring would show if SSSD became unreachable on a production host, and whether anyone would notice before a user did. The [glibc patch guide](/posts/usn-9923-1-glibc-patch-guide-2026) raised a similar point about restarts: the package version is only half the evidence.

## Fixed versions, release by release

The notice lists these fixed package revisions. Compare the full revision string, including the Ubuntu suffix, because the upstream version number stays the same across the fix.

| Ubuntu release | Fixed sudo package |
| --- | --- |
| 26.10 | 1.9.17p2-7ubuntu5.2 |
| 26.04 LTS | 1.9.17p2-1ubuntu3.4 |
| 24.04 LTS | 1.9.15p5-3ubuntu5.24.04.6 |
| 22.04 LTS | 1.9.9-1ubuntu2.9 |
| 20.04 LTS | 1.8.31-1ubuntu1.5+esm3 |
| 18.04 LTS | 1.8.21p2-3ubuntu1.6+esm3 |
| 16.04 LTS | 1.8.16-0ubuntu1.10+esm4 |
| 14.04 LTS | 1.8.9p5-1ubuntu1.5+esm11 |

On 24.04 LTS and 22.04 LTS, the `sudo-ldap` package carries the same fixed revision as `sudo`. Hosts with that package installed need both updated, which a standard system update handles together. The older releases receive their fixes through Ubuntu Pro coverage, as the `esm` suffix in the revision shows. A 20.04 LTS host without that coverage will not see the fixed package in its normal repositories, and the version check below will keep reporting the old revision. That result calls for a coverage decision or a migration plan, and the [Dirty Wrap patch guide](/posts/dirty-wrap-cve-2026-145930-patch-guide) covers the same pattern for kernel fixes on older releases.

Notice what the table says about the two flaws together. The intercept flaw stops at 22.04 LTS on the old end, while the SSSD flaw continues down to 14.04 LTS in the notice. A fleet report that only tracks the intercept issue would mark the oldest hosts as clear and miss the Defaults bypass entirely. Track both CVEs in your patch records, even when one update closes both.

## Checking a host before you patch

Start with the package revision and the rule source. These commands only read state:

```bash
lsb_release -ds
dpkg-query -W -f='${Package} ${Version}\n' sudo sudo-ldap 2>/dev/null
sudo -V | head -n 2
```

The `dpkg-query` output gives the exact revision to compare against the table. `sudo -V` prints the upstream version and build options, which helps when a host carries a locally built sudo that the package manager knows nothing about. A locally built copy needs its own rebuild or replacement, since apt will happily report a fixed package while a different binary sits earlier in the path. Check `command -v sudo` if the two outputs ever disagree.

Next, establish where the rules come from:

```bash
grep -R -i 'sssd' /etc/nsswitch.conf /etc/sssd/sssd.conf 2>/dev/null
sudo grep -R -E 'intercept|log_subcmds' /etc/sudoers /etc/sudoers.d/ 2>/dev/null
sudo -l -U <representative-user>
```

The first command shows whether SSSD participates in system lookups on that host. The second looks for intercept-related policy in local sudoers files, though centrally served rules will not appear there, so treat a clean result as one piece of evidence rather than proof. The third prints what a given user may run, which becomes your before picture. Save that output somewhere outside the host, along with the package revision, so the after picture has something to compare against.

While you are reading configuration, note which Defaults your site sets centrally and what each one protects. If `runas_default` is among them, the SSSD flaw has a direct path to root-level execution on unpatched hosts, and those hosts move to the front of the queue. If your Defaults only tune logging, the exposure is smaller and the scheduling can relax a little. Either way, write the reasoning into the change record. Future you will thank present you when an auditor asks why one group patched on day one and another waited for the weekend.

## Applying the update and confirming the result

A standard system update installs the corrected packages. On a single host, the targeted form looks like this:

```bash
sudo apt update
sudo apt install --only-upgrade sudo sudo-ldap
```

Leave `sudo-ldap` out of the command on hosts where it was never installed, since apt will otherwise add a package you did not ask for. Keep a second admin session open during the upgrade, or confirm that your cloud console or out-of-band access works before you start. Sudo upgrades are normally uneventful, and the cost of a spare session is a few minutes. The cost of a broken sudo with no other way in is a rescue boot.

No restart is required for the sudo package itself, because sudo runs per invocation rather than as a long-lived daemon. The next `sudo` command on the host uses the new binary. That convenience cuts both ways for verification: there is no service status to check, so the package revision and a live policy check carry the whole burden of proof.

Run the same checks again after the update:

```bash
dpkg-query -W -f='${Package} ${Version}\n' sudo sudo-ldap 2>/dev/null
sudo -l -U <representative-user>
sudo -n true && echo ok
```

The revision should match or exceed the fixed version for your release. The `sudo -l` output should match the before picture, allowing for any rule changes made in the meantime. The last command confirms sudo still executes a trivial command without prompting, which catches gross breakage. Then repeat the policy check with an account whose access comes through SSSD, on hosts where that applies, and confirm the runas identity in the output matches what your Defaults intend. A command that runs as the wrong user after patching points at configuration trouble that predates the update, and it deserves its own investigation.

For fleets, push the same three checks through your configuration management or inventory tooling and collect the revisions centrally. Hosts that report the old revision after the window closes usually fall into a few buckets: no Ubuntu Pro coverage on an old release, a held package, a local mirror that has not synced, or a machine that was offline. Each bucket has a different remedy, and the revision string tells you which one you are looking at.

## What to do while some hosts wait

Patch windows take time to arrange, and a few defensive steps reduce exposure in the interval. These steps lower risk; none of them substitutes for the fixed package.

Review who holds sudo rights on SSSD-backed hosts and remove accounts that no longer need them. The SSSD flaw needs an existing sudo rule to abuse, so a shorter list of rule holders means a smaller set of people who could reach it. The same review helps with the intercept flaw, which also starts from a local account with sudo access under the relevant policies.

Check whether intercept or `log_subcmds` policies are actually earning their keep. Subcommand logging produces valuable audit records on some hosts and noise on others. Where nobody reads those logs, turning the policy off until the patch lands removes the reachable configuration for CVE-2026-155025. Where the logs feed a compliance requirement, keep the policy and move that host earlier in the patch order instead.

Watch SSSD health on directory-joined hosts during the waiting period. The Defaults bypass begins with a failed lookup, so unexplained SSSD errors in the journal deserve prompt attention on unpatched systems. Alerting on those errors is good practice beyond this CVE, since the same failure can disturb authentication and group lookups.

Finally, keep the before-and-after evidence with the change record: package revisions, the `sudo -l` outputs, and the list of SSSD-backed hosts you prioritized. USN-9928-1 closes two flaws with one package, and the record should show both CVE numbers so a later scan result can be matched against the work. When the fleet report shows every host at or past the fixed revision, and the policy checks match, this one is done.
