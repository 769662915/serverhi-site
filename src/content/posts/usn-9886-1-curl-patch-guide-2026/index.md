---
title: "USN-9886-1: Patch curl on Ubuntu, Check libcurl Too"
description: "USN-9886-1 landed December 18, 2026 with 12 curl CVEs. Check your Ubuntu package version, update curl and libcurl, then restart services that link the library."
pubDate: 2026-12-20
coverImage: "./cover.webp"
coverImageAlt: "A coiled ethernet cable and a small padlock resting on a steel server shelf under warm side light, no readable text"
category: "security"
tags: ["Ubuntu", "curl", "libcurl", "security", "patch management"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "25 minutes"
prerequisites:
  - "Shell access to the Ubuntu host, with sudo for package updates"
  - "A list of services on the host that make outbound HTTP, SFTP, or SCP requests"
  - "A maintenance window if a long-running service needs a restart to pick up the new library"
osCompatibility:
  - "Ubuntu 26.10 and 26.04 LTS"
  - "Ubuntu 24.04 LTS and 22.04 LTS"
  - "Ubuntu 20.04 LTS and older with Ubuntu Pro"
---

Ubuntu published [USN-9886-1](https://ubuntu.com/security/notices/USN-9886-1) on December 18, 2026. The notice covers 12 curl vulnerabilities and reaches from Ubuntu 26.10 back to 14.04 LTS. That spread is the first thing to notice. A curl update sounds like a workstation chore until you remember how much server software links libcurl or shells out to the curl binary: backup agents, monitoring checks, package tooling, webhook senders, and the cron job someone wrote in 2021 that still downloads a file every night.

The practical question for a server admin is narrower than the CVE list. Which of the 12 issues apply to the release you run, what package version closes them, and which running processes keep the old library loaded after apt finishes. This guide works through those three questions, then uses a Red Hat advisory from the day before to show why upstream version numbers are a poor shortcut for any of this.

## How this guide was put together

This article is based on vendor security notices. The Ubuntu facts come from USN-9886-1 itself. The Red Hat comparison comes from [RHSA-2026:118164](https://access.redhat.com/errata/RHSA-2026:118164), issued December 17, 2026. Upstream context comes from the curl project's own [security page](https://curl.se/docs/security.html) and its December 9 advisory mail for curl 8.24.0. Nothing here comes from hands-on testing on a production host, and no claim below depends on such a test. Severity language follows the vendors: Ubuntu lists the issues without a single headline rating in the notice, and Red Hat rates its separate update Important.

You can verify your own exposure in about a minute:

```bash
curl --version | head -1
dpkg-query -W curl libcurl4t64 libcurl4 2>/dev/null
apt-cache policy curl
grep VERSION_ID /etc/os-release
```

The dpkg line covers the two library package names Ubuntu has used across releases, so one of them will usually report no match. That is expected. Compare the installed version against the fixed versions in the table further down, for your exact Ubuntu release. If apt-cache shows a candidate at or above the fixed version and it is not installed yet, you have your answer already.

## Which CVEs apply to your release

USN-9886-1 is really two overlapping groups of fixes, and the split runs along release age. Reading the notice top to bottom makes this easy to miss, because Ubuntu lists the issues in CVE order rather than by who is affected.

Hosts on 24.04 LTS and older should care about three entries first. CVE-2026-8926 is the oldest pattern in the set: when a URL named a username without a password, curl could send a password from a .netrc file that belonged to a different account on the same host. Ubuntu says this affected 14.04 through 24.04 LTS. Any script that relies on .netrc for authenticated downloads deserves a look after patching, and the credential in that file should be treated as having been sent to the right host under the wrong account name, which is a smaller problem than a leak to a third party and still worth a rotation if the account is shared. CVE-2026-111951 affects 20.04 through 26.10: using the -O and -J options together could truncate an existing local file when a server sent crafted response headers. Download scripts that fetch into a directory with files worth keeping are the exposed pattern here. CVE-2026-125700 affects 18.04 through 26.10 and sits in libcurl: an application that cleared custom headers after an SMTP or IMAP transfer and then duplicated the transfer handle could read freed memory and crash.

The remaining issues mostly concern 26.04 LTS and 26.10, which ship much newer curl builds. Several are use-after-free crashes in libcurl paths that server software can plausibly reach: pausing or resuming a transfer from a write callback (CVE-2026-111480), closing a connection that used an OpenSSL provider (CVE-2026-111878 and CVE-2026-111952), and reusing a transfer handle for a different protocol after a failed redirect (CVE-2026-111954). A malicious or compromised server is the trigger in most of these, which matters for hosts that fetch from endpoints outside your control.

Three more deserve plain language. CVE-2026-124333 let curl send buffered request data after a public key pin check failed, when a TLS session with early data was reused; an attacker on the network holding a certificate trusted for the host could obtain sensitive request data. Pinning is uncommon, and hosts that use it are usually the ones sending data worth protecting, so the narrow audience cuts both ways. CVE-2026-124334 is quieter: an SCP upload through libssh2 could report success after the connection was cut short, leaving an incomplete file on the server with no warning to the sender. Backup and deployment scripts that trust the exit status should verify file size or checksum on the receiving side until patched. CVE-2026-111482 could make curl pick the wrong SSH host key algorithm when one hostname was a prefix of another in the known hosts file, blocking SFTP or SCP connections. The last two are smaller: a long cookie entry could stop curl loading saved cookies (CVE-2026-111481), and a TLS session could be resumed for a different protocol on the same host and port (CVE-2026-111950, which also reaches back to 14.04 and 16.04).

Our earlier piece on [USN-8932-1 and the pending curl table](/posts/usn-8932-1-curl-blog-says-pending-2026) covered a different set of curl fixes in October. The CVEs here are new, so having applied that update does not cover this one.

## Fixed versions, release by release

Ubuntu backports fixes, so the version you need is a package string, not an upstream release number. USN-9886-1 lists these fixed versions for the curl package, with the matching libcurl packages at the same version:

| Ubuntu release | Fixed curl package |
| --- | --- |
| 26.10 | 8.20.0-2ubuntu11.2 |
| 26.04 LTS | 8.18.0-1ubuntu2.9 |
| 24.04 LTS | 8.5.0-2ubuntu10.17 |
| 22.04 LTS | 7.81.0-1ubuntu1.32 |
| 20.04 LTS | 7.68.0-1ubuntu2.25+esm12 |

The 20.04 build and everything older, down to 7.35.0-1ubuntu2.20+esm26 on 14.04, are marked as available with Ubuntu Pro. If an old host has no Pro coverage, this notice will not deliver a package for it, and the honest options are upgrading the release or retiring the host. Leaving an unpatched curl on an internet-facing box because the version looks old and harmless is how .netrc passwords end up in the wrong account.

A standard update applies the fix:

```bash
sudo apt update
sudo apt install --only-upgrade curl libcurl4t64 libcurl3t64-gnutls
```

Package names vary by release. On 22.04 the library is libcurl4, and the gnutls variant is libcurl3-gnutls. Running a full `sudo apt upgrade` inside your normal patch window is simpler and catches the variants without you naming each one. Our guide to [risk-based patch management on Ubuntu](/posts/risk-based-patch-management-ubuntu) covers how to slot a notice like this into a routine cadence, and the [APT vulnerability patch guide](/posts/patching-apt-vulnerability-usn-8996-1) is worth rereading if apt itself is part of your trust chain for these updates.

## The restart step people skip

Updating the package replaces files on disk. Processes that loaded libcurl hours or months ago keep running the old code until they restart. For a command-line tool this is a non-issue, since each invocation starts fresh. For a daemon it is the whole ballgame. A monitoring agent, a backup service, or an application server that links libcurl will not benefit from the update until it cycles.

Two checks find most of the candidates. The first lists installed packages that depend on the library, which is a long list on a typical host and mainly useful for spotting surprises. The second looks at running processes with the library mapped, which is the list that actually needs restarts:

```bash
apt-cache rdepends --installed libcurl4t64 2>/dev/null | head -30
sudo grep -l libcurl /proc/[0-9]*/maps 2>/dev/null
```

The grep prints process map files rather than names, so follow up with `ps -p` on the IDs it returns, or use `lsof` if it is installed. On hosts with needrestart configured, its post-upgrade report already does this work and names the services to cycle. If needrestart is absent, installing it before the next notice arrives is a reasonable small change. Either way, plan the restarts rather than discovering during an incident that a service has been running a vulnerable library for six weeks behind a patched package.

Containers need the same treatment with an extra step. A container image carries its own curl and libcurl, and patching the host does nothing for it. Rebuild images from an updated base, or run the package update in the image build, then redeploy. Images built on Ubuntu 24.04 that have not been rebuilt since mid-December are carrying the pre-fix 8.5.0 packages.

## What the Red Hat advisory adds

Red Hat published RHSA-2026:118164 on December 17, one day before the Ubuntu notice, and it is a useful corrective against comparing version numbers across distributions. The advisory is rated Important, applies to RHEL 8.8 update streams for SAP Solutions and Telecommunications, and ships curl-7.61.1-30.el8_8.10. That version string looks ancient next to Ubuntu's 8.20.0. It also fixes six CVEs that do not overlap with the Ubuntu list at all: improper mTLS connection reuse (CVE-2026-8932), TLS configuration mismatch (CVE-2026-8286), unauthorized connection reuse (CVE-2026-8458), cookie injection through super cookies (CVE-2026-8924), Digest authentication header reuse (CVE-2026-11856), and uncleared proxy authentication state (CVE-2026-8927).

Two lessons follow. First, the age of the base version tells you nothing about patch state, because both vendors backport. A scanner that flags 7.61.1 as vulnerable by version alone will cry wolf on a fully patched RHEL 8.8 host, and the same logic in reverse would bless an unpatched Ubuntu host running a newer-looking build. Second, the affected-product list matters as much as the CVE list. RHSA-2026:118164 covers specific 8.8 streams; an admin on a different RHEL release should look for the advisory naming that release rather than assuming this one applies or does not. The check on a Red Hat family host mirrors the Ubuntu one:

```bash
rpm -q curl libcurl
sudo dnf updateinfo list --security | grep -i curl
```

Upstream, the curl project released 8.24.0 on December 9 with fixes for 19 vulnerabilities, five rated medium and fourteen low, according to its advisory mail. Distribution packages lag that release by design while vendors backport the relevant subset to the versions they support. Waiting for 8.24.0 to arrive in your distribution archive before acting would leave the December 18 Ubuntu fixes unapplied for no benefit.

## A short checklist for this week

Start with inventory. Run the version check on every Ubuntu host, including the ones nobody has logged into recently, and compare against the fixed package for that release. Hosts on 20.04 or older without Ubuntu Pro need a decision recorded somewhere, even if the decision is a scheduled upgrade. Then apply the update in your normal window, restart the services that map libcurl, and rebuild any container images on Ubuntu bases. Scripts that download with -O and -J together, send files over SCP through libcurl, or authenticate from .netrc get a quick review while the context is fresh. None of this requires heroics. Curl sits in the path of enough routine automation that a twelve-CVE notice is worth an afternoon of methodical checking, and the checking is mostly reading version strings you already have the tools to read.
