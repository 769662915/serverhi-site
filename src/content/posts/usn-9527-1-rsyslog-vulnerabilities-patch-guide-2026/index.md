---
title: "USN-9527-1: Patch rsyslog on Ubuntu, Then Check Your Logs"
description: "USN-9527-1 fixes five rsyslog flaws on Ubuntu, including log injection and a TLS peer check that accepts the wrong certificate. Check your version, patch, and verify the daemon."
pubDate: 2026-12-06
coverImage: "./cover.webp"
coverImageAlt: "A row of server log lines on a dark terminal screen with one line highlighted in amber, a small rack of servers out of focus behind it, no readable text beyond the log lines."
category: "server-config"
tags: ["Ubuntu", "Logging", "Linux", "CVE", "patch management"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "25 minutes"
prerequisites:
  - "Shell access to the Ubuntu servers, with permission to install package updates and restart services"
  - "A note of which Ubuntu release each host runs"
  - "Access to the central log host, if logs are forwarded off the server"
osCompatibility:
  - "Ubuntu 26.10, 26.04 LTS, 24.04 LTS, 22.04 LTS, and older LTS releases under ESM"
---

Ubuntu published [USN-9527-1](https://ubuntu.com/security/notices/USN-9527-1) on 4 December 2026, and it covers five flaws in rsyslog, the daemon that collects and writes almost every log line on an Ubuntu server. None of the five is rated High, and none has a CVE number attached, which is part of why this notice is easy to file away and forget. Two of the flaws touch the trustworthiness of the logs themselves, so filing it away costs more than it looks. One lets an attacker inject crafted content into log files, and another lets a remote peer pass a TLS certificate check it should fail. A logging daemon that can be fed false entries, or that accepts logs from a sender it should have rejected, stops being a reliable record of what happened on the box. The fix is a routine package update, but the check after the update matters as much as the update itself, because the whole point of patching a logger is being able to trust what it writes afterwards.

The notice lands in the same week as the OpenSSL patch round covered in the [December 5 OpenSSL article](/posts/openssl-4-1-1-4-0-4-3-5-10-december-2026/), so if you run Ubuntu servers, treat this as the second half of one patching session rather than a separate job. Update rsyslog, update OpenSSL, restart the affected services, and verify each one. The steps below walk through rsyslog only, in the order that wastes the least time: find out whether you are affected, install the fixed package, restart the daemon, and then look at the logs with the flaws in mind.

## The five flaws, in plain terms

Upstream published the advisories on 1 December 2026, and Ubuntu's notice followed three days later. The five issues break down into three groups, and the groups matter more than the individual identifiers, because each group points at a different part of a logging setup.

| Issue | Severity | What goes wrong |
| --- | --- | --- |
| GHSA-3w8v-2pjp-5r8p | Low | Log messages are not sanitized, so an attacker can inject crafted entries into log files |
| GHSA-pw82-9r22-hjqg | Low | Kernel log messages pass control characters through unescaped, reaching log files and terminals |
| GHSA-2j6x-gq6h-q426 | Moderate | The TLS driver accepts a certificate with no matching Common Name, so a peer can spoof a permitted sender |
| GHSA-gp9m-f4cv-wxvg | Moderate | Messages rsyslog rejects are still processed and written, which can be used for denial of service |
| GHSA-rj3v-jjhc-8vpf | Moderate | The local socket input leaks file descriptors, which can exhaust them and stop the daemon |

The first group is about what gets written. GHSA-3w8v-2pjp-5r8p is the log injection flaw, found by rsyslog's own author, Rainer Gerhards. rsyslog did not sanitize certain log messages before writing them, so an attacker who can get a crafted message into the stream can plant entries that look like they came from another service. That only affects Ubuntu 16.04 through 26.10, which is to say every supported release. GHSA-pw82-9r22-hjqg is the kernel-log variant of the same problem. The imklog module, which reads kernel messages, builds its messages itself instead of passing them through the normal parser, so the step that escapes control characters never runs. Process names carrying terminal escape sequences reach log files and terminals unescaped, and the notice says the result can be modified log files or arbitrary code execution. Upstream's advisory puts the affected range at rsyslog 3.17.1 through 8.2610.0, and imklog is loaded by default in Debian and Ubuntu style configurations, so a stock Ubuntu server has this module running.

The second group is a single flaw, GHSA-2j6x-gq6h-q426, found by Zachariah Mithani, and it is the one to take seriously even though its severity is only Moderate. rsyslog's TLS driver, gtls, checks the certificate's Common Name when deciding whether a remote peer is permitted to send logs. The check can accept a certificate that has no matching Common Name at all. On a server that receives logs over TLS, that means a sender presenting the wrong certificate can pass a check that exists specifically to keep it out. The flaw only matters if you forward logs over TLS with certificate-based peer checks, which is exactly the setup a central log host uses, so the blast radius is small but the affected machines are the ones holding everyone else's logs.

The third group is about availability. GHSA-gp9m-f4cv-wxvg covers messages that rsyslog rejects, because they fail a UDP sender access list or fail parsing, and then processes and writes anyway. A rejected message should be dropped, and instead it is handled, which an attacker can use to keep the daemon busy. GHSA-rj3v-jjhc-8vpf is a file descriptor leak in the local socket input: imuxsock can leak the descriptors passed with local messages, and enough leaked descriptors exhaust the supply and stop rsyslogd. Both end in denial of service, and both need a sender that can reach the daemon, which on most servers means a local user or a host already on the network.

Upstream published two more advisories on the same day, 1 December, that Ubuntu's notice does not list: one about imklog trusting a second priority marker inside kernel log text, and one about the journal input letting local clients bypass message size limits. A further advisory about the ClickHouse output module followed on 3 December. Ubuntu's notice names five issues, and the fixed packages below close those five. If you build rsyslog from source or run a distribution other than Ubuntu, check the [upstream advisory list](https://github.com/rsyslog/rsyslog/security/advisories) for the full set rather than assuming the Ubuntu notice covers everything.

## Are you affected, and which version do you need

Every Ubuntu release from 14.04 to 26.10 is listed in the notice, but the fixed package version differs per release, and the older releases need an Ubuntu Pro or ESM subscription to receive the fix. The table below is taken from USN-9527-1.

| Ubuntu release | Fixed rsyslog version |
| --- | --- |
| 26.10 | 8.2608.0-4ubuntu3.1 |
| 26.04 LTS | 8.2512.0-1ubuntu4.4 |
| 24.04 LTS | 8.2312.0-3ubuntu9.6 |
| 22.04 LTS | 8.2112.0-2ubuntu2.7 |
| 20.04 LTS | 8.2001.0-1ubuntu1.3+esm2 |
| 18.04 LTS | 8.32.0-1ubuntu4.2+esm2 |
| 16.04 LTS | 8.16.0-1ubuntu3.1+esm4 |
| 14.04 LTS | 7.4.4-1ubuntu2.7+esm1 |

The versions with an `esm` suffix only arrive through Expanded Security Maintenance, so a 20.04 host without Ubuntu Pro attached will not see the update in a normal `apt upgrade`. That is worth checking before you start, because the update will silently do nothing on those hosts and the version check afterwards will still show the old package. Run this on each host first:

```bash
lsb_release -r
dpkg -l rsyslog | grep '^ii'
```

The first command gives the release, the second gives the installed version. Compare the installed version against the row for your release in the table above. If the installed version is equal to or newer than the fixed version, that host is done. If it is older, patch it. If the host is on 20.04 or older and the package list shows no update available, check whether the ESM repository is enabled with `pro status` before assuming the host is safe.

Two configuration checks decide how much of this notice applies to a given host. The first is whether the host receives logs over TLS, which is what makes the certificate flaw relevant. Look for the TLS driver in the rsyslog configuration:

```bash
grep -rn "gtls\|StreamDriver" /etc/rsyslog.conf /etc/rsyslog.d/ 2>/dev/null
```

If that returns nothing, the host does not use TLS for logging, and the certificate flaw does not apply to it. The second check is whether the host is a log receiver at all. A host that only writes its own logs to local files is exposed to the injection and denial of service flaws, but not to the TLS one, and the fix is the same package update either way. The checks exist to tell you where to look afterwards, not to decide whether to patch.

## Patch it: update, restart, verify

The update itself is a standard package upgrade. Refresh the package lists, upgrade only rsyslog so nothing else changes in the same step, and then restart the daemon so the running process is the fixed binary. Restarting matters here because rsyslog is a long-running daemon: upgrading the package on disk does not change the process already in memory.

```bash
sudo apt update
sudo apt install --only-upgrade rsyslog
sudo systemctl restart rsyslog
```

After the restart, confirm three things. First, the installed version is at or above the fixed version for the release. Second, the daemon is actually running the new binary, which the restart guarantees, but a failed restart leaves the old process in place, so check the status rather than assuming. Third, the configuration still loads cleanly, because a restart that fails on a config error can leave logging down entirely, which is worse than running the old version for another hour.

```bash
dpkg -l rsyslog | grep '^ii'
sudo systemctl status rsyslog --no-pager
sudo rsyslogd -N1
```

`rsyslogd -N1` validates the configuration without starting the daemon, and it prints any error that would stop a start. If the status shows the service active and the version matches the fixed one, the patch is in place. Then send a test message and confirm it lands in the log, which proves the daemon is not just running but actually writing:

```bash
logger "rsyslog patch check $(date +%s)"
tail -n 5 /var/log/syslog
```

The test line should appear at the end of the file within a second or two. If it does not, check the status output again and look at the journal for rsyslog errors with `journalctl -u rsyslog --since "5 minutes ago"`. A daemon that is running but not writing is the failure mode to catch here, and the test message is the cheapest way to catch it.

On a central log host, repeat the version check on every forwarding client as well, not just the receiver. The TLS flaw is about the receiver accepting the wrong peer, so patching the receiver closes it, but the injection flaws live in every rsyslog that parses messages, and a client running the old version can still be fed crafted entries. Patch the fleet in one pass, starting with the central host, then the forwarders. The same weekly rhythm as the [Ubuntu kernel patch guide](/posts/ubuntu-kernel-usn-9173-9183-patch-reboot-guide-2026/) applies: update, restart the affected service, verify the version, and move on. Unlike a kernel update, this one needs no reboot, only a daemon restart, which makes it a good candidate to finish in the same maintenance window.

## What each flaw means for a logging setup

The five flaws look like a scattered list until you map them onto the path a log message travels. A message starts in a program, reaches rsyslog through a local socket or the journal, gets parsed, and is either written locally or forwarded over the network to a central host. Each flaw sits at a different point on that path, and the part of the setup you need to review depends on which point you operate.

The local socket input, imuxsock, is where GHSA-rj3v-jjhc-8vpf lives. Any local program that logs through `/dev/log` uses it, which means every program on the box. The leak is in the descriptors passed with those messages, and exhaustion stops the daemon, which stops all logging. There is no configuration workaround worth applying: the fix is the package update, and the mitigation before patching is the same as for any local denial of service, which is to limit which users can run code on the host. If the host is shared with untrusted local users, patch it first.

The journal input, imjournal, is not in Ubuntu's five, but the upstream advisory about it is worth knowing about if you run rsyslog from source. It lets local journal clients bypass message size limits and consume memory and disk. On Ubuntu the journal still feeds rsyslog through imuxsock and imklog in the default configuration, so the Ubuntu notice is the right scope for Ubuntu hosts, and the journal advisory is a reminder that the input side of a logger is a trust boundary, not a dumb pipe.

The kernel input, imklog, is where the control character flaw sits. Kernel messages arrive as raw text, and imklog hands them on without the escaping step that normal messages get. Terminal escape sequences in a process name can then reach a terminal that displays the log, or a file that another tool parses. The advisory notes that on stock Ubuntu rsyslogd runs as the `syslog` user, which limits what a terminal escape sequence can do when the log is viewed, but it does not remove the problem. Upstream's workaround, for hosts that cannot patch yet, is to use `%msg:::escape-cc%` instead of `%msg%` in templates that receive kernel messages. Treat that as a stopgap until the update is installed. It only helps if you know which templates receive kernel messages.

The TLS check is the one flaw that is entirely about the network side. rsyslog's gtls driver is the component that wraps log forwarding in TLS, and the certificate name check is the gate that decides whether a remote sender is who it claims to be. Accepting a certificate with no matching Common Name defeats that gate for exactly the senders it is meant to stop. The practical consequence is that a central log host running the vulnerable version may have accepted logs from a sender that should have been rejected, and those entries are now mixed into the archive. Patching closes the gate going forward. It does not retroactively validate the entries already accepted, which is why the post-patch log check in the next section looks at the archive, not just the live stream.

## After the patch: look for tampered logs

A patch fixes the code. It does not tell you whether anyone used the flaw before the patch, and for a logging daemon that question is the whole point of the exercise. The flaws were disclosed on 1 December and Ubuntu's notice went out on 4 December, so there was a three day window between public disclosure and the availability of fixed packages, plus however long the flaws existed before disclosure. That window is short, and the severities are Low and Moderate, so the realistic expectation is that nothing happened. The check below costs a few minutes and is worth doing anyway, because a log archive that has been tampered with is only useful if you know it has been.

Start with the obvious: look for entries in the central log host's archive from senders that should not be there, and for gaps or duplicated sequences around the disclosure dates. A forged entry has to come from somewhere, so check the receiver's logs for connections from unexpected source addresses in the first days of December. If the central host keeps its own connection log, compare the set of senders against the inventory of hosts that are supposed to forward logs. An entry from an address that is not on that list deserves a closer look.

Then look at the content. The injection flaw plants entries that look like they came from another service, so the tell is a log line whose format does not match the service it claims to be from: a timestamp in the wrong format, a facility or severity that the service never emits, or a process name that does not exist on the sending host. Kernel log lines are the place to look first, because the imklog flaw specifically affects them, and a kernel line with control characters or an unexpected priority marker stands out. The upstream advisory for the second imklog flaw describes a local user choosing the facility and severity of kernel-tagged messages, and notes that Ubuntu ships imklog with `permitnonkernelfacility` set to on, which is the setting that makes that choice possible. After patching, a kernel line claiming a facility the kernel never uses is a reason to ask which host sent it.

If nothing looks wrong, say so in the maintenance record and move on. The check is not a forensic investigation, and the absence of evidence is the expected result for a Low and Moderate set of flaws disclosed three days before the patch. What the check does buy is a baseline: the next time a notice touches the logging pipeline, the same review takes minutes instead of an afternoon, because the inventory of senders and the normal shape of kernel lines are already written down. Keep the fixed version numbers from the table above next to that inventory. The next rsyslog notice will arrive the same way, and the first question will again be which hosts are behind.

## How this guide was put together

No hands-on test was run for this article. Every version number, date, and severity rating comes from two pages read on 6 December 2026: the Ubuntu security notice [USN-9527-1](https://ubuntu.com/security/notices/USN-9527-1), published 4 December 2026, and the [rsyslog advisory list on GitHub](https://github.com/rsyslog/rsyslog/security/advisories), where the seven advisories carry a 1 December 2026 publication date. The imklog detail, including the affected version range and the template workaround, comes from Rainer Gerhards' [announcement on the oss-sec mailing list](https://seclists.org/oss-sec/2026/q4/956), also dated 1 December 2026. The commands in the patch section are the standard Ubuntu package and service commands, and the version numbers in the table are copied from the notice, not from a test run. Readers can verify every claim in this article by opening the notice and comparing the installed package version with `dpkg -l rsyslog`, then confirming the daemon is running with `systemctl status rsyslog`. The ServerHi Editorial Team can be reached at mybuke.com@gmail.com.
