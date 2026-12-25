---
title: "USN-9923-1: Patch glibc on Ubuntu and Plan Restarts"
description: "USN-9923-1 fixes three glibc CVEs on Ubuntu. Check your libc6 version, triage LANG, charset and DNS exposure, update, then restart services or reboot."
pubDate: 2026-12-26
coverImage: "./cover.webp"
coverImageAlt: "A Linux server rack beside a workbench holding a wrench and a metal shield, warm light, no readable text"
category: "security"
tags: ["Ubuntu", "security", "CVE", "patch management", "Linux"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "15 minutes"
prerequisites:
  - "Shell access to the Ubuntu host, with sudo for package updates"
  - "A maintenance window long enough to restart services, or to reboot the host"
  - "A note of which services accept environment variables, locale settings, or DNS answers from untrusted sources"
osCompatibility:
  - "Ubuntu 26.10 and 26.04 LTS"
  - "Ubuntu 24.04 LTS and 22.04 LTS"
  - "Ubuntu 20.04 LTS, 18.04 LTS, and 16.04 LTS with ESM coverage"
---

Ubuntu published [USN-9923-1](https://ubuntu.com/security/notices/USN-9923-1) on 23 December 2026, covering three vulnerabilities in the GNU C Library, glibc. The package you install is libc6, and that name understates the blast radius. Almost every dynamically linked program on an Ubuntu host loads this library when it starts, so the update touches the whole system at once. Installing the fixed package is the easy half. The other half is getting long-running processes to let go of the old library they already have mapped in memory.

The three flaws have different triggers, which helps with ordering. One needs a program that reads message catalogs with a caller-controlled LANG value. One involves two specific character sets. One needs a particular resolver option plus a crafted DNS response. A host can be exposed to one of these and untouched by the others, and the checks below sort that out before you book a maintenance window.

## How this guide was put together

The facts about the flaws, the affected releases, and the fixed package versions come from Ubuntu's own publications: the [USN-9923-1 notice](https://ubuntu.com/security/notices/USN-9923-1) and the [CVE-2026-146837 page](https://ubuntu.com/security/CVE-2026-146837) linked from it. The CVE page was last updated on 24 December 2026 and adds detail the notice leaves out, including a CVSS score. No test host was patched for this guide, and no timings or restart behaviour here are measured results.

The operational advice, covering restart planning, needrestart, and container images, is general Ubuntu administration practice applied to this notice. You can verify every factual claim against the two Ubuntu pages, and you can verify your own exposure with the commands in the checking section. Where the notice is silent, for example on severity ratings for two of the three CVEs, this guide stays silent too.

## What USN-9923-1 fixes

CVE-2026-146837 is the one with the most detail available. The glibc function catopen, which programs use to open message catalogs for localized text, mishandled the LANG environment variable. According to the [CVE-2026-146837 page](https://ubuntu.com/security/CVE-2026-146837), LANG values containing a slash or equal to two dots were accepted for ordinary programs, with setuid and setgid programs exempt through the AT_SECURE mechanism. That let a caller point a program at a message catalog outside the trusted system locations. A crafted catalog could crash the program, and mismatched format directives in its strings could produce undefined behaviour in the printf family of functions, with arbitrary code execution at the program's privilege level as the stated worst case. Ubuntu lists a CVSS v3 base score of 7.0, rated High, with a vector that assumes local access, high attack complexity, and low privileges. In plain terms, somebody or something already able to run code or set environment variables on the host is part of the picture.

CVE-2026-146838 concerns MB_CUR_MAX, the value glibc reports for the maximum number of bytes in a multibyte character, for the CP1255 and CP1258 character sets. The notice says the value was specified incorrectly for those two charsets, and that an attacker could use the issue to crash glibc or execute arbitrary code. The notice gives no trigger conditions beyond the charsets themselves, so the practical reading is narrow: systems that actually process text in CP1255 (Hebrew) or CP1258 (Vietnamese) encodings carry this risk, and systems that never touch those encodings have less to worry about. The fix still arrives in the same libc6 update either way.

CVE-2026-148716 is a denial of service in the resolver. When the RES_NOAAAA resolver option was set, glibc mishandled crafted DNS responses, and a program doing a lookup could crash. Ubuntu scopes this one to 24.04 LTS, 26.04 LTS, and 26.10 only. Older releases in the notice do not carry it. The option matters because it is uncommon: it tells the resolver to skip IPv6 AAAA queries, and most hosts never set it. If you never set it, this CVE is mostly a footnote. If a past IPv6 workaround left it in your configuration, it deserves a faster slot in the queue.

The fixed package versions, per the notice, are:

| Ubuntu release | Fixed libc6 version |
| --- | --- |
| 26.10 | 2.44-1ubuntu2.3 |
| 26.04 LTS | 2.43-2ubuntu2.9 |
| 24.04 LTS | 2.39-0ubuntu8.14 |
| 22.04 LTS | 2.35-0ubuntu3.20 |
| 20.04 LTS | 2.31-0ubuntu9.18+esm3 |
| 18.04 LTS | 2.27-3ubuntu1.6+esm8 |
| 16.04 LTS | 2.23-0ubuntu11.3+esm11 |

The update also covers the locales and locales-all packages at the same versions, and on 26.04 LTS and 26.10 it includes libc-gconv-modules-extra as well. Note the +esm suffixes on the three oldest releases. Those builds come through Ubuntu's Expanded Security Maintenance stream, which is part of Ubuntu Pro, so a 20.04, 18.04, or 16.04 host without that coverage attached may not see the fixed package in apt at all. The notice itself points readers at Ubuntu Pro for ten-year coverage. Check entitlement before you promise a patch date for an old host.

## Which hosts to patch first

Start with the LANG question, because it has the widest reach. Any service that lets a caller influence environment variables and then runs a program that opens message catalogs sits closest to CVE-2026-146837. Job runners, CGI-style setups, web applications that shell out with user-supplied locale settings, and multi-user shell servers all belong on the early list. A single-purpose appliance where only root sets the environment and nothing untrusted runs is further back, although the CVSS vector's local-access assumption cuts both ways: shared hosts have more local users by definition.

Next, look for the two charsets. Search application configuration and locale lists for CP1255 and CP1258, and think about data pipelines that ingest legacy-encoded files. A mail gateway or document converter handling Hebrew or Vietnamese legacy encodings is the kind of system this CVE describes. If nothing on the host names those charsets, record that finding and move on.

Then check the resolver option. RES_NOAAAA is the flag name inside glibc. On disk it usually appears as the no-aaaa option in /etc/resolv.conf, or through the RES_OPTIONS environment variable in a service definition. Hosts on 24.04 LTS or newer with that option set, resolving names that untrusted parties can influence, go earlier in the queue. Everyone else can treat CVE-2026-148716 as covered by the same update without special urgency.

This ordering exercise pairs well with the two other Ubuntu notices ServerHi covered recently. The [curl USN-9886-1 guide](/posts/usn-9886-1-curl-patch-guide-2026) dealt with a client library that services link in a similar way, and the [Kerberos USN-9887-1 guide](/posts/usn-9887-1-kerberos-kdc-patch-guide-2026) covered a daemon where configuration decided exposure. glibc combines both patterns: a library everything links, with configuration deciding which flaw actually bites.

## Check your current version

Four commands establish where a host stands. They only read state, so they are safe to run outside a maintenance window.

```bash
lsb_release -a
dpkg -l libc6
apt-cache policy libc6
grep -Ei 'no-aaaa|RES_NOAAAA' /etc/resolv.conf
```

The first command confirms the release, which selects the row of the version table you compare against. The second shows the installed libc6 version. The third shows what apt would install, including the candidate version and which repository it comes from. On an ESM release, that repository line tells you whether the fixed build is actually reachable from this host. If the candidate is older than the fixed version in the table, the host is either not yet refreshed or not entitled, and `sudo apt update` followed by a second look separates those two cases.

The grep checks the resolver option for CVE-2026-148716. No output is the common and reassuring result. If it matches, also look for RES_OPTIONS in systemd unit files and application environment files, since a per-service setting would not show up in resolv.conf. While you are there, a quick look at /etc/nsswitch.conf confirms how name resolution is wired on the host, which is useful context if DNS behaviour ever needs debugging after the update.

For the charset question, `locale -a` lists generated locales, and application configuration is the other place to search. Neither check proves a host is safe in any absolute sense. Together they tell you which of the three flaws plausibly apply, which is what patch ordering needs.

## Update, then restart what matters

The update itself is short:

```bash
sudo apt update
sudo apt install --only-upgrade libc6 locales
```

Add locales-all and, on 26.04 LTS and 26.10, libc-gconv-modules-extra if those packages are installed. A plain `sudo apt upgrade` inside your normal patch window also works and catches the companions without naming them. During installation, Ubuntu may prompt about restarting services that use the old library. That prompt exists because of the core fact about glibc updates: a running process keeps using the library code it loaded at startup. Replacing the file on disk changes nothing for a daemon that has been up for ninety days. Until that daemon restarts, it runs the vulnerable code, whatever dpkg says.

So the real decision is restart scope. The thorough option is a reboot, which guarantees every process starts on the new library and removes all doubt about stragglers. For a host that reboots easily, that is the cleanest close to this notice. Where a reboot is expensive, restart services instead and verify the remainder. The needrestart tool, present on many Ubuntu installs, lists processes still using deleted or outdated library files:

```bash
sudo needrestart -b
cat /var/run/reboot-required 2>/dev/null
```

Batch mode prints the services it would restart without asking. Work through that list, restart what it names, and run it again until the list comes back empty or contains only things you have consciously deferred. The reboot-required file, when present, is Ubuntu's own signal that a reboot is the expected finishing step. Treat a deferred restart as an open item with an owner and a date, since the host stays exposed through that process until it cycles.

Order matters on clustered services. Patch and restart one node, confirm it rejoins and serves traffic, then move to the next. glibc sits under the cluster software too, so a rolling approach keeps a known-good majority while each node crosses over.

## Containers, images, and final verification

Patching the host does nothing for the glibc copy inside a container image. Each image carries its own libc6 from its base layer, and a container started tomorrow from an old image runs the old library on your freshly patched host. The fix on that side is rebuilding images on an updated base and redeploying, which for most teams means refreshing the base image tag, rebuilding, and rolling the deployment. Images built on non-glibc bases, such as musl-based Alpine, do not carry this particular library at all, though they have their own update streams to watch. Inventory which of your running workloads sit on Ubuntu or Debian glibc bases, and let that list drive the rebuild queue. The host patch and the image rebuild are separate change records, and closing one says nothing about the other.

Verification after the window takes a minute. Confirm the installed version matches or exceeds the fixed version for your release:

```bash
dpkg -l libc6 locales
apt-cache policy libc6
sudo needrestart -b
```

Then spot-check the services you restarted, confirm they are up and logging normally, and file the output with the change record. If needrestart still names processes, those processes still run the old library, and the honest status for the host is partially patched. That distinction is worth keeping in compliance reporting too. A scanner that only reads package versions will call the host fixed the moment apt finishes. Your own record can be more accurate than the scanner.

To close out: identify which of the three flaws plausibly apply to each host, confirm the fixed version is reachable, especially on the ESM releases, update libc6 with its companion packages, and then restart services or reboot so the new library is the one actually running. Rebuild glibc-based container images on the same schedule. USN-9923-1 is a routine notice in shape and an unusually wide one in reach, and the restart step is where its value is either collected or left on the table.
