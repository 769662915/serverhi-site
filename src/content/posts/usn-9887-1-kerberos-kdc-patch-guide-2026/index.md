---
title: "USN-9887-1: Patch Kerberos KDCs, Then Restart"
description: "Ubuntu USN-9887-1 fixes six Kerberos flaws in the KDC and admin server. Check auth_to_local rules, iprop, and your krb5 package versions before you restart."
pubDate: 2026-12-24
coverImage: "./cover.webp"
coverImageAlt: "A server rack with a brass key and ticket stubs on a workbench beside network cables and a configuration checklist."
category: "server-config"
tags: ["Linux", "Ubuntu", "security", "CVE", "patch management"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "12 minutes"
prerequisites:
  - "Shell access to an Ubuntu host running a Kerberos KDC, admin server, or Kerberos client libraries"
  - "Permission to restart Kerberos services during a maintenance window"
osCompatibility:
  - "Ubuntu 26.10, 26.04 LTS, 24.04 LTS, and 22.04 LTS"
  - "Ubuntu 20.04 LTS and 18.04 LTS with Ubuntu Pro"
---

Canonical published [USN-9887-1](https://ubuntu.com/security/notices/USN-9887-1) on 18 December 2026 with Kerberos updates for Ubuntu 26.10 down through 14.04 LTS. The notice covers six CVEs. Four of them sit in the Key Distribution Center, one affects rule-based local authorization mappings, and one affects the administration server when incremental propagation is in use. That spread matters for scheduling. A client-only host and a realm's primary KDC both receive package updates, and they do not carry the same exposure while the update waits.

Kerberos servers are easy to leave out of a patch round because they rarely show up in web traffic graphs. They still decide who gets tickets for SSH, NFS, databases, and internal web services. A KDC that can be crashed from the network, or one that keeps checking passwords after a lockout should have stopped it, belongs near the front of the queue. This guide works through the six flaws in the order an administrator can check them, then gives the fixed package versions and the restart step Canonical calls for.

## How this guide was put together

The facts here come from two primary sources. Canonical's [USN-9887-1 notice](https://ubuntu.com/security/notices/USN-9887-1) is the source for the six CVE descriptions, the affected Ubuntu releases, and the fixed package versions. The [MIT Kerberos 1.22 release page](https://web.mit.edu/kerberos/krb5-1.22/) is the source for the upstream fix release, 1.22.4 on 14 December 2026, and for the 1.22.5 follow-up four days later. No Kerberos realm was set up for this article, and nothing below is a measured result or a claim about how hard any flaw is to trigger in a given network.

Readers can check every operational claim on their own hosts. `dpkg-query` prints the installed package versions to compare with the table in this guide. Plain text searches over `/etc/krb5.conf` and `/etc/krb5kdc/kdc.conf` show whether `auth_to_local` rules or incremental propagation settings exist. `systemctl status` shows which Kerberos units are running. Where the advisories describe a flaw in general terms, this guide stays at that level and covers the defensive side only.

## Two flaws need no account at all

CVE-2026-137717 is the most direct problem in the set. Canonical says the KDC did not properly limit the number of preauthentication data elements processed in a single request, and a remote attacker could use that to crash the KDC. MIT's release notes describe the same fix as preventing a stack exhaustion denial of service involving a large number of padata requests. Preauthentication happens before a user has proven anything, so the request path is reachable by anyone who can reach the KDC port. Realms that expose KDCs to a campus network, a VPN range, or the public internet should treat this one as the scheduling driver.

CVE-2026-138338 works on the same preauthentication path with a quieter effect. The KDC did not stop verifying preauthentication data elements after the first failure. Canonical says an attacker could bypass account lockout protections by sending multiple elements in a single request. Lockout policies are often the control that makes online password guessing slow enough to notice. If your realm relies on lockout counts in `kdc.conf` as its main brake on guessing, the patch restores a control you may already count in audits and incident reviews. Check the failed-login counters after the restart as well, because a period of bypassed lockout would also mean the counters understate guessing activity.

## Ticket handling and cross-realm trust

CVE-2026-131918 concerns the ticket-granting service. Under certain circumstances the KDC skipped TGS authenticator checksum validation. Canonical says a remote attacker who recorded a TGS request could possibly get the KDC to issue tickets with attacker-chosen parameters, falsify KDC log messages, or create false S4U2Proxy evidence tickets. The recording requirement limits who can attempt this, and the log falsification angle is the part administrators should sit with. KDC logs are usually treated as the record of who asked for what. A flaw that can put false entries in that record weakens later investigations even where no service accepted a bad ticket.

CVE-2026-144713 is the configuration-sensitive flaw in the set. Kerberos did not properly handle zero bytes in principal components when evaluating rule-based local authorization mappings. An attacker controlling a connected realm could bypass access controls and impersonate users from other realms, according to Canonical. MIT describes it as an `auth_to_local` matching bug that could allow impersonation by a rogue KDC in a connected realm. Two conditions have to hold for this to matter: your servers use rule-based `auth_to_local` mappings, and your realm trusts another realm whose KDC you do not control. A single isolated realm with simple mappings faces less risk here. A federation with a partner organization, a university, or an acquired company is exactly the shape this flaw needs.

CVE-2026-144714 needs an authenticated attacker. The KDC did not properly limit realm lengths or component counts while traversing hierarchical realm trees, so an authenticated user could make it consume excessive memory. Authenticated denial of service still counts on a KDC, because every login in the realm waits behind that process. It ranks below the unauthenticated crash for ordering, and it still argues against leaving replica KDCs on older packages after the primary is patched.

## The admin server flaw hides in iprop

CVE-2026-144716 affects the Kerberos administration server. It did not properly check service principal name lengths when authenticating incremental propagation requests. Canonical says an authenticated attacker with access to a specially named principal key could gain unauthorized access to Kerberos database contents, including encrypted key data. Incremental propagation, usually shortened to iprop, keeps replica KDC databases in sync with the primary. Realms that run a single KDC with full database dumps, or that do not run `kadmind` at all, have less exposure. Realms with iprop replicas should check which principals hold keys that can talk to the admin server, because the database contents at stake include the encrypted keys the whole realm depends on.

This is also the flaw that makes the package list in the notice worth reading closely. The update covers `krb5-kdc` and `krb5-admin-server` together with the `libkdb5` and `libkrb5-3` libraries. Patching only the KDC package on a host that also runs the admin server leaves half the notice unapplied. The same habit applies to client hosts. A file server or login host that only carries `libkrb5-3` still receives an update, and the `auth_to_local` mapping flaw is evaluated on the server side where local accounts are matched, which is often an application host rather than the KDC itself.

## Check your configuration before the window

Start by finding out which Kerberos roles each host actually runs. Package presence alone overstates the picture, since client libraries arrive as dependencies of unrelated tools.

```bash
dpkg-query -W krb5-kdc krb5-admin-server libkrb5-3 2>/dev/null
systemctl status krb5-kdc krb5-admin-server --no-pager
ss -lunpt | grep -E ':(88|749|464)\b'
```

Port 88 is the KDC, 749 is the admin server, and 464 is the password change service. A host listening on 88 goes into the first patch group. A host listening on 749 goes with it, since the admin server holds the database side of the realm.

Next, look for the two configuration features that raise the stakes of specific CVEs:

```bash
grep -R "auth_to_local" /etc/krb5.conf /etc/krb5.conf.d/ 2>/dev/null
grep -R "iprop" /etc/krb5kdc/kdc.conf 2>/dev/null
grep -R "maxlife\|lockout" /etc/krb5kdc/kdc.conf 2>/dev/null
```

Rule-based `auth_to_local` entries, the ones starting with `RULE:`, combined with a cross-realm trust point at CVE-2026-144713. An `iprop_enable` setting points at CVE-2026-144716. Lockout settings confirm how much your realm leans on the control CVE-2026-138338 bypasses. None of these searches proves a host is exploitable. They tell you which hosts to patch first and which logs to review afterward. ServerHi's earlier [Apache USN-9784-1 guide](/posts/apache-2-4-72-usn-9784-1-patch-guide-2026) used the same ordering approach for a web server update, and the [curl USN-9886-1 guide](/posts/usn-9886-1-curl-patch-guide-2026) covers the client-library side of a similar Ubuntu round.

## Fixed versions by Ubuntu release

Canonical backported the fixes, so the version numbers stay on each release's existing base. Compare `dpkg-query` output against this table rather than against the upstream 1.22.4 number.

| Ubuntu release | Fixed krb5 version |
| --- | --- |
| 26.10 | 1.22.1-3ubuntu2.2 |
| 26.04 LTS | 1.22.1-2ubuntu4.4 |
| 24.04 LTS | 1.20.1-6ubuntu2.13 |
| 22.04 LTS | 1.19.2-2ubuntu0.13 |
| 20.04 LTS | 1.17-6ubuntu4.11+esm2 (Ubuntu Pro) |
| 18.04 LTS | 1.16-2ubuntu0.4+esm7 (Ubuntu Pro) |

The notice also lists 16.04 LTS and 14.04 LTS builds for Ubuntu Pro subscribers. A KDC still running on a release that old has a larger problem than this one notice, and the patch round is a good moment to put its migration on the calendar with a date attached.

Apply the update with the package manager so dependencies move together:

```bash
sudo apt update
sudo apt install --only-upgrade krb5-kdc krb5-admin-server libkrb5-3
dpkg-query -W krb5-kdc krb5-admin-server libkrb5-3
```

Adjust the package list to what the host has installed. Asking apt to upgrade a package that is absent can pull in a fresh install on some configurations, which is rarely what a KDC maintenance window needs. On replica KDCs, patch and restart one replica at a time and confirm clients can still obtain tickets from the remaining servers before moving to the next. The primary KDC and admin server go last in most realms, after the replicas prove the new packages behave.

## Restart, then prove tickets still flow

Canonical's notice ends with an instruction that is easy to skip: after a standard system update, restart Kerberos to make all the necessary changes. A running KDC keeps the old code in memory until it restarts, so an updated package with an unrestarted daemon is still the vulnerable version for network purposes.

```bash
sudo systemctl restart krb5-kdc krb5-admin-server
systemctl status krb5-kdc krb5-admin-server --no-pager
kinit your-admin-principal
klist
```

A successful `kinit` against the patched KDC, followed by a service ticket request for something ordinary like SSH, proves the basic path. Then check the pieces your configuration audit flagged. Confirm a cross-realm principal still maps to the intended local account if you use `auth_to_local` rules. Confirm iprop replicas report successful propagation after the admin server restart. Watch the KDC log for a stretch after the window, looking for the crash pattern CVE-2026-137717 describes and for failed preauthentication bursts that lockout should now cut off.

If a restart goes wrong, the rollback question is mostly about service rather than packages. Downgrading Kerberos packages reopens the six flaws, so treat a downgrade as a temporary measure with a ticket open against it. A replica that fails to start can stay out of the DNS or `krb5.conf` KDC list while you read its logs, provided the remaining KDCs carry the load. That option is the practical reason to patch replicas before the primary.

## One upstream detail worth knowing

MIT shipped krb5 1.22.5 on 18 December 2026, the same day Canonical published the Ubuntu notice. That release fixes a regression introduced in 1.22.4 itself: a password change request could trigger a free of an invalid pointer in `kadmind`, tracked as CVE-2026-155441. Administrators building Kerberos from upstream source should take 1.22.5 rather than stopping at 1.22.4. Ubuntu packages are backports onto older bases, and USN-9887-1 lists the six CVEs above without mentioning CVE-2026-155441, so this guide makes no claim about that regression on Ubuntu builds either way. Anyone running a self-built `kadmind` beside Ubuntu clients should check which side of that line their binary sits on.

The practical order for most realms is short. Patch hosts listening on port 88 or 749 first, with cross-realm trusts and iprop pushing a host up the list. Restart the daemons, prove a ticket exchange works, and review KDC logs for the period before the patch, keeping in mind that one flaw in this set could falsify log entries. Client libraries follow in the normal round. Kerberos rarely asks for attention, and this notice is a reminder that the quiet servers still need a place in the schedule.
