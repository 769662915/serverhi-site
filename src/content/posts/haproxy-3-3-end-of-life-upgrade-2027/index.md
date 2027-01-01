---
title: "HAProxy 3.3 End of Life: Upgrade to 3.4 LTS"
description: "HAProxy 3.3 support ends in early 2027. Check your branch, pick 3.4 LTS or 3.5, validate the config, and reload without dropping traffic."
pubDate: 2027-01-02
coverImage: "./cover.webp"
coverImageAlt: "Load balancer server rack with network cables and amber status lights in a data center"
category: "server-config"
tags: ["HAProxy", "load balancing", "reverse proxy", "patch management", "Linux"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "20 minutes"
prerequisites:
  - "Shell access to each host or container running HAProxy"
  - "A copy of the current HAProxy configuration and certificates"
  - "A maintenance window or a second node that can take traffic"
---

HAProxy 3.3 has reached the end of its support window, and hosts still running that branch need a move planned now rather than after the next security advisory. Lifecycle trackers put the end of life date at January 1, 2027, with 3.3.21 from December 23, 2026 as the last update on the branch, according to [TecAdmin's HAProxy 3.3 page](https://tecadmin.net/software/haproxy/3-3/). The project's own branch table is less precise. It lists 3.3 as a stable branch released on November 26, 2025 with end of life in 2027-Q1, and 3.3.21 as the latest version, per [haproxy.org](https://www.haproxy.org/). Where the two disagree on the exact day, the official table is the one to trust. Either reading leaves the same operational answer. The branch is closing, and the sensible destination for most servers is HAProxy 3.4 LTS.

That recommendation follows from how HAProxy numbers its branches. Even-numbered branches are long term support releases maintained for five years. Odd-numbered branches are stable releases maintained for 12 to 18 months, aimed at operators who upgrade often and can roll back if a change misbehaves. The project states that policy plainly on its home page, and the current table shows what it means in practice: 3.4 is LTS until 2031-Q2, 3.2 is LTS until 2030-Q2, and 3.5, released December 2, 2026, is a stable branch until 2028-Q1. Moving from 3.3 to 3.5 buys roughly a year before the same conversation returns. Moving to 3.4 buys until 2031.

## What the dates actually say

Start with the conflict, because upgrade tickets get written from dates. TecAdmin, drawing on endoflife.date and vendor announcements, says HAProxy 3.3 reached end of life on January 1, 2027 and no longer gets security updates. Its release details list a November 26, 2025 release, a final update of 3.3.21 on December 23, 2026, and about 13 months of support in total. The same page points readers to 3.4 LTS, supported until April 1, 2031, with 3.4.11 also dated December 23, 2026.

The official table on haproxy.org rounds those dates to quarters. It shows 3.3 ending in 2027-Q1, 3.4 LTS ending in 2031-Q2, and 3.5 ending in 2028-Q1. It also shows every maintained branch receiving a changelog entry on December 23, 2026, which matches the final 3.3.21 release the trackers recorded. A quarter is not a day, so a careful reading is that 3.3 support ends sometime in the first quarter of 2027, and January 1 is the trackers' rendering of that window. Teams with a compliance deadline should quote the official quarter and still schedule the work in January. Waiting for a precise final day gains nothing, because a branch in its last quarter receives fixes only until the maintainers stop, and no new feature work is coming to justify staying.

There is a second date worth putting in the same ticket. HAProxy 2.6, an older LTS branch now in critical-fixes-only mode, ends in 2027-Q2 according to the official table, with 2.6.39 as its latest release. Any estate old enough to have 3.3 in one corner may well have 2.6 or 2.8 in another. The inventory step below should record every branch it finds, not only the one in the headline.

## Choosing between 3.4 LTS and 3.5

For a typical production load balancer, 3.4 LTS is the default answer. It was released June 3, 2026, its latest bug fix release at the time of writing is 3.4.11, and its support runs to 2031-Q2. The 3.4 release brought dynamic backends that can be created and deleted from the CLI, finer CPU topology control, per-stream buffer sizes, stronger HTTP/2 flood protection, ACME improvements including DNS-01 and dns-persist-01, and an OpenTelemetry filter, according to the release summary on haproxy.org. Those are useful gains over 3.3, and they arrive on a branch that will keep receiving backported fixes for years. The project also stresses staying on the highest bug fix release within a branch, so the target is 3.4.11 or later, not an early 3.4.x package that happens to be in a repository.

HAProxy 3.5 is the choice when a specific feature pays for a shorter support window. [HAProxy Technologies' announcement](https://cdn.haproxy.com/blog/announcing-haproxy-3-5) describes HTTP hardening profiles that control how unusual HTTP messages are handled on the client and server sides, native decompression for traffic exchanged between HAProxy instances, automatic low-latency forwarding for server-sent event streams, named default-server lines, automatic HTTP 103 Early Hints, and a split between filter configuration and filter enablement. The hardening profiles deserve a test pass of their own, since stricter defaults can reject or sanitize messages that legacy backends used to accept. That testing cost is reasonable for a team that wants the feature. It is wasted effort for a team that only needs a supported branch.

One more consideration separates the two. Skipping from 3.3 to 3.5 crosses two branch boundaries at once, so configuration warnings, deprecated keywords, and changed defaults from both releases land in a single change window. Moving to 3.4 crosses one. Our earlier [HAProxy load balancing guide](/posts/haproxy-load-balancing) covers the baseline configuration most readers will be carrying across, and the smaller jump keeps that configuration easier to reason about during validation.

## How this guide was put together

This article is based on vendor documentation and lifecycle records, not on a benchmark or a lab upgrade run for this piece. The branch dates, latest versions, and support policy come from the official table and release summaries on haproxy.org. The exact January 1 date and the final 3.3.21 release date come from TecAdmin's lifecycle page, which cites endoflife.date and vendor announcements, and the article flags where that source is more precise than the official table. The 3.5 feature descriptions come from HAProxy Technologies' own announcement. Nothing here claims a measured upgrade time, a throughput change, or a compatibility result for any particular configuration.

Readers can verify every load-bearing claim on their own hosts. The version commands in the next section show which branch a binary belongs to. The configuration check command shows whether the new binary accepts the existing configuration before any traffic moves. The branch table at haproxy.org shows the support window for the destination branch. If a distribution package reports a version that does not match the upstream table, the distribution changelog is the document that explains the difference, since distributions backport fixes without changing the upstream version number.

## Step 1: inventory every HAProxy you run

Run the version check on each host, container image, and appliance that terminates traffic. A single forgotten node behind a DNS record is enough to keep an unsupported branch in production.

```bash
haproxy -v
haproxy -vv | head -n 20
```

The first command prints the version and release date. The second prints build options, including the TLS library and enabled features such as QUIC or Lua. Record both. An upgrade that changes the TLS library or drops a compiled-in feature can alter behavior even when the configuration file is untouched, and the build options output is where that difference shows up first. If HAProxy runs in a container, check the image tag and the binary inside it, because a tag named latest says nothing about the branch. If it runs under systemd, confirm which binary the unit executes, since a manually installed build in /usr/local/sbin can shadow the packaged one.

Classify each result by branch. Anything on 3.3 goes into the upgrade set. Anything on 2.6 goes into a second set with a 2027-Q2 deadline. Anything on 3.4 or 3.2 LTS needs only its latest bug fix release. That classification, with hostnames attached, is the document the rest of the work hangs from.

## Step 2: get the new package from a source that follows the branch

The HAProxy project suggests using the version that comes with the operating system when the distribution follows the official maintenance cycle. That condition matters. A distribution that ships 3.3 and will not move to 3.4 during its own release life leaves the host stranded on the closing branch, no matter how promptly it applied 3.3.x updates. Check what your distribution offers before assuming an ordinary package upgrade solves the problem.

```bash
apt-cache policy haproxy
dnf info haproxy
```

On Debian and Ubuntu family systems the first command shows the installed and candidate versions. On RHEL family systems the second shows what the enabled repositories carry. Compare the candidate branch with the destination you chose. If the candidate is still 3.3, the options are the HAProxy project's own packages, a newer distribution release, or building from source with the same options the current binary reports. Each option has a maintenance owner. Pick the one your team will still be updating in two years, and write that choice into the runbook next to the branch deadline.

Whatever the source, install the new binary beside the old one first where the packaging allows it, or stage it on a canary node. The goal is to run the new binary against the production configuration while the old binary still serves traffic.

## Step 3: validate the configuration with the new binary

HAProxy can check a configuration without starting. Run that check with the new binary against the exact files production uses, including any included directories, map files, and certificate bundles.

```bash
/usr/sbin/haproxy -c -f /etc/haproxy/haproxy.cfg
```

A clean exit means the configuration parses. Warnings deserve reading rather than dismissal, because the 3.3 release summary already noted dropped deprecated keywords and new config trap detection, and each branch since has added its own. A warning about a keyword that will be removed is a task for this change window, while the context is fresh. Pay attention to anything touching TLS settings, stick tables, and health checks. Session persistence behavior is covered in our [HAProxy sticky sessions guide](/posts/haproxy-sticky-sessions-config), and a silent change there shows up as users being logged out rather than as an error in a log.

Then run the new binary on a test port or a canary node with real backend pools and synthetic requests. Confirm that backends pass health checks, that TLS handshakes complete with the certificates in place, and that the stats socket or stats page reports the expected servers. Send requests that exercise the features your configuration actually uses, such as ACL routing, header rewriting, rate limiting, or HTTP/2 to backends. A configuration that parses can still route wrongly, and the canary is where that surfaces cheaply.

## Step 4: reload, watch, and keep the rollback short

With validation done, the production change is a package install followed by a reload rather than a restart, so existing connections drain instead of dropping.

```bash
sudo systemctl reload haproxy
haproxy -v
```

After the reload, watch the error log, backend health state, response codes, and connection counts for at least one traffic peak or a defined soak period. Compare those numbers with the same window from the previous day. A branch upgrade should be boring in the graphs. New 503 responses, flapping health checks, or a rise in TLS handshake failures are rollback triggers, and deciding those triggers before the change keeps the decision calm during it.

Rollback means reinstalling the previous package or pointing the unit back at the previous binary, then reloading again. Keep the old package file and the pre-change configuration copy until the soak period ends. Because 3.3 remains functional even though its support window has closed, a rollback is safe as a short-term retreat. It is not a destination. A rolled-back host goes back into the upgrade set with the reason recorded, so the next attempt fixes the actual blocker instead of rediscovering it.

## After the upgrade

Close the loop in the inventory. Record the new branch, the exact version, the package source, and the support end date for each host: 2031-Q2 for 3.4 LTS, 2028-Q1 for 3.5. Set a reminder well before that date, and a second reminder for the next bug fix release check, since staying current within the branch is where most security value sits. The December 23, 2026 changelog entries across every maintained branch show how regularly those fixes arrive.

The wider lesson from the 3.3 window is about branch selection at install time. A stable branch installed in late 2025 needed replacing a little over a year later, while the LTS branch released six months after it runs until 2031. For infrastructure that is painful to change, the even-numbered branch is the calmer default, and the odd-numbered branch is a deliberate choice made for a feature. Hosts that move to 3.4 LTS now will not need this conversation again until the next decade is in sight.
