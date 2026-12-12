---
title: "Apache 2.4.72 and USN-9784-1: Patch HTTP/2 Hosts First"
description: "Apache HTTP Server 2.4.72 fixes 14 CVEs, and Ubuntu USN-9784-1 ships the backports. Check HTTP/2, SSLVerifyClient, and your apache2 package version."
pubDate: 2026-12-13
coverImage: "./cover.webp"
coverImageAlt: "A rack-mounted web server beside a workbench with a padlock, network cables, and a printed configuration checklist."
category: "server-config"
tags: ["Linux", "Ubuntu", "security", "CVE", "patch management"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "12 minutes"
prerequisites:
  - "Shell access to a host running Apache HTTP Server or the Ubuntu apache2 package"
  - "Permission to restart Apache during a maintenance window"
osCompatibility:
  - "Ubuntu 26.10, 26.04 LTS, 24.04 LTS, and 22.04 LTS"
  - "Other Linux distributions running Apache HTTP Server 2.4.x"
---

Apache HTTP Server 2.4.72 was released on 9 December 2026 with fixes for 14 security issues: one critical, four important, four moderate, and five low, according to the [Apache HTTP Server security page](https://httpd.apache.org/security/vulnerabilities_24.html#CVE-2026-137827). A day later, Canonical published [USN-9784-1](https://ubuntu.com/security/notices/USN-9784-1) with backported `apache2` packages for Ubuntu 26.10, 26.04 LTS, 24.04 LTS, and 22.04 LTS.

The headline flaw needs a specific configuration, so not every Apache host faces the same urgency. The rest of the release is broader. Several fixes sit in `mod_http2` and `mod_ssl`, two modules that sit on the path of ordinary HTTPS traffic, and a few others touch authentication caching, LDAP authorization, and the event MPM. A server that patched last month for [the 2.4.71 mod_http2 flaw](/posts/apache-httpd-2-4-71-cve-2026-119618/) is back inside the affected range for this round, because 2.4.71 is the top version listed for nearly every issue in 2.4.72.

## How this guide was put together

This article is based on vendor material only: the Apache HTTP Server project's vulnerability list for 2.4.72 and Canonical's USN-9784-1 notice, with the [Debian security tracker page for apache2](https://security-tracker.debian.org/tracker/apache2) as a cross-check for Debian packaging. The editorial team did not run the new build on a test host for this piece, so nothing here is a measured result, a benchmark, or a claim about exploitability beyond what those advisories state. Severity labels below are Apache's own impact ratings, and the project notes that its ratings may vary from platform to platform.

Readers can verify every operational claim on their own machines. `apachectl -v` or `httpd -v` prints the upstream version, `dpkg -l apache2` prints the Ubuntu package version to compare against the table further down, and `apachectl -M` lists loaded modules such as `http2_module` and `ssl_module`. Configuration checks are plain text searches over the Apache config tree for `HostnameLookups`, `Require host`, `SSLVerifyClient`, and `SSLVerifyDepth`. Where an advisory describes a flaw in general terms, this guide stays at that level and covers the defensive side only.

## The critical flaw needs HTTP/2 plus reverse DNS

CVE-2026-137827 is the one critical issue in the release. Apache describes missing synchronization in `mod_http2` in versions 2.4.17 through 2.4.71. Concurrent HTTP/2 requests to a resource that requires a reverse DNS lookup of the client address can corrupt heap memory and crash a child process, possibly leading to remote code execution. The configuration gate matters: only servers with HTTP/2 enabled and a setup that performs reverse DNS lookups, such as `Require host` or `HostnameLookups On`, are affected, per the [Apache advisory](https://httpd.apache.org/security/vulnerabilities_24.html#CVE-2026-137827). All releases of `mod_http2` from GitHub are affected as well, which matters for hosts that built the module separately instead of taking it from a distribution package.

That gate cuts both ways. A host with HTTP/2 on and no reverse lookups is outside the critical flaw's stated conditions, yet the same release contains other HTTP/2 fixes with no such gate. Treating "we do not use `HostnameLookups`" as a reason to skip the update would leave those in place. The practical reading is about ordering: hosts that do reverse lookups on HTTP/2 traffic go first, ideally ahead of the next routine window, and everyone else still patches on a normal but prompt schedule.

There is a configuration check worth doing before the package update lands. Search the config tree, including included files and virtual host blocks:

```bash
grep -RInE 'HostnameLookups|Require[[:space:]]+host' /etc/apache2/ /etc/httpd/ 2>/dev/null
apachectl -M 2>/dev/null | grep -E 'http2|ssl'
```

`HostnameLookups On` also has a performance cost that has nothing to do with this CVE, since every request can wait on DNS. If the setting survives only because logging once wanted hostnames, this release is a reasonable moment to turn it off and log addresses instead. `Require host` rules are different: they are access control, and removing them changes who can reach a resource. For those, the answer is the patched package, not a config edit made under time pressure.

## Four important fixes cluster around HTTP/2 and TLS

The important group is where a plain HTTPS server should look closely. CVE-2026-130807 is a use-after-free in `mod_ssl` during connection shutdown with HTTP/2, affecting 2.4.17 through 2.4.71. Apache says an unauthenticated client can crash a child process or possibly execute arbitrary code by sending a TLS protocol error on an HTTP/2 connection while requests are in progress. Unlike the critical flaw, no reverse lookup or special directive is named in the conditions.

CVE-2026-121991 is a use-after-free in `mod_ssl` tied to per-directory `SSLVerifyClient`, affecting 2.4.26 through 2.4.71. The stated outcomes are a child process crash or an unverified client certificate being accepted for the connection, which would bypass access control based on the certificate's identity. Sites that use client certificates to gate an admin area, an API, or a partner portal should treat this one as more than a crash bug, because the second outcome undermines the control those certificates exist to provide.

The remaining two important issues are denial-of-service flaws in `mod_http2`. CVE-2026-138782, in 2.4.47 through 2.4.71, is a NULL pointer dereference triggered by an HTTP/2 request whose `:method` pseudo-header exceeds `LimitRequestLine` and is not the first field of the header block. CVE-2026-141404, in 2.4.55 through 2.4.71, is a reachable assertion when a crafted HTTP/2 connection sends DATA for a stream that was reset after the client's own GOAWAY, dropping concurrent connections along with the child process. Neither needs authentication, and both are the kind of bug that shows up in production as unexplained child restarts under hostile traffic rather than as a clean error message.

## Moderate and low issues still change the risk picture

Four moderate issues round out the middle of the release. CVE-2026-106165 is a race in `mod_ssl` that can bypass a per-directory or per-location `SSLVerifyClient` requirement, or cause a denial of service, through concurrent HTTP/2 requests on a single TLS 1.2 connection; it affects 2.4.23 through 2.4.71. Read together with CVE-2026-121991, the release contains two separate ways for per-location client-certificate checks to fail open or crash, which strengthens the case for patching certificate-gated sites early even when HTTP/2 reverse lookups are absent.

CVE-2026-128881 sits in `mod_authn_socache`: a race in the cache retrieval path can crash worker processes and, in Apache's wording, probabilistically bypass Basic or Digest authentication to protected resources, when concurrent requests hit the non-thread-safe `shmcb` or `dbm` socache providers. It affects 2.4.0 through 2.4.71, the widest range in the release. CVE-2026-136280 is a race in the event MPM, where sustained keep-alive connections closed while all worker threads are busy can trigger a use-after-free and crash a child process, in 2.4.28 through 2.4.71. CVE-2026-137884 is a use-after-free on shared memory-mapped state in `mod_http2`, reachable through crafted HTTP/2 requests for content produced by an output filter such as `mod_include`, when `EnableMMAP` is on and `H2CopyFiles` is off, in 2.4.55 through 2.4.71.

The five low issues are narrower, and two of them are easy to overlook because they are not network-facing in the usual way. CVE-2026-130902 is a link-following race in the `htcacheclean` utility: a local user with write access to the cache directory can delete files outside it if `htcacheclean` runs as root, affecting 2.4.71 and earlier on Unix. Hosts that run `htcacheclean` from cron as root on a shared machine should check that job after patching. CVE-2026-135118 is incorrect authorization in `mod_authnz_ldap`, but only with both `AuthLDAPCompareDNOnServer ON` and `Require ldap-dn` configured. CVE-2026-140065 lets a client holding a certificate from a trusted CA reach a location restricted by a lower per-directory `SSLVerifyDepth` by presenting a longer chain than that depth allows. The last two, CVE-2026-58577 and CVE-2026-138785, are further `mod_http2` memory and race fixes, in stream user data cleanup and the worker pool allocator.

## Ubuntu package versions to check against

Ubuntu hosts should not compare against the upstream 2.4.72 number. Canonical backports the fixes into each release's existing Apache version, so a fully patched Ubuntu 24.04 host still reports a 2.4.58-based package. [USN-9784-1](https://ubuntu.com/security/notices/USN-9784-1), published 10 December 2026, lists these fixed `apache2` versions:

| Ubuntu release | Fixed apache2 package |
| --- | --- |
| 26.10 | 2.4.68-1ubuntu6.3 |
| 26.04 LTS | 2.4.66-2ubuntu2.10 |
| 24.04 LTS | 2.4.58-1ubuntu8.21 |
| 22.04 LTS | 2.4.52-1ubuntu4.29 |

The update itself is the standard one, followed by a restart so running child processes pick up the new binaries and modules:

```bash
sudo apt update
sudo apt install --only-upgrade apache2
dpkg -l apache2
sudo systemctl restart apache2
apachectl configtest
```

A graceful reload is tempting on a busy site, but a full restart is the cleaner choice for a release that replaces `mod_http2` and `mod_ssl` code. If the restart has to wait for a window, note that installed-but-not-running packages leave the old code serving traffic, so the version check that matters after the window is the running server, not the package database alone. Hosts that terminate TLS elsewhere and run Apache behind a proxy still need the update for the authentication and MPM issues, though their HTTP/2 exposure depends on whether HTTP/2 reaches Apache or stops at the proxy. The earlier guide to [running Nginx as a reverse proxy](/posts/nginx-reverse-proxy/) covers that split, and the [SSL/TLS certificate management guide](/posts/ssl-tls-certificate-management/) is a useful companion for the `SSLVerifyClient` checks mentioned above.

Debian administrators should work from the [Debian security tracker](https://security-tracker.debian.org/tracker/apache2) rather than the Ubuntu table, since Debian's version numbering and release timing differ. The same caution applies to container images: an image pinned to an older `httpd` tag keeps the old code until the image is rebuilt or re-pulled, regardless of what the host package manager has done.

## A sensible order of work

Start with inventory, because the advisories are configuration-gated in ways a version number alone does not show. For each Apache host, record the package version, whether `http2_module` and `ssl_module` are loaded, and whether the config contains `HostnameLookups On`, `Require host`, per-directory `SSLVerifyClient` or `SSLVerifyDepth`, LDAP authorization, or a root-run `htcacheclean` job. That list sorts the fleet into three groups without any guesswork.

Patch first the hosts that combine HTTP/2 with reverse DNS lookups, and any host where client certificates gate access. Patch next the remaining internet-facing HTTPS servers, since CVE-2026-130807 and the two `mod_http2` denial-of-service flaws need no special configuration beyond HTTP/2. Internal-only servers can follow in the regular window, with the `htcacheclean` and LDAP conditions checked while the update is applied.

After the restart, confirm the running version, run `apachectl configtest`, and watch the error log for child process crashes over the next day of traffic. A drop in unexplained restarts is a reasonable thing to look for, given how many of these flaws end in a crashed child. Keep the inventory notes with the change record: if a later advisory gates on the same directives, the fleet is already mapped. Questions about this guide can go to mybuke.com@gmail.com.
