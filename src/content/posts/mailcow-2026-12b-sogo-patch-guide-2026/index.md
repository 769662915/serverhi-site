---
title: "mailcow 2026-12b Fixes Exploited SOGo File Read"
description: "mailcow 2026-12b patches an exploited SOGo file read that can reach every mailbox. Check image tags, update the Docker stack, and rotate the master password."
pubDate: 2026-12-30
coverImage: "./cover.webp"
coverImageAlt: "Rows of mail envelopes beside stacked shipping containers and a padlock on a workbench, warm side light, no readable text"
category: "docker"
tags: ["Docker", "Docker Compose", "security", "patch management", "containers"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "12 minutes"
prerequisites:
  - "Shell access to the host running the mailcow-dockerized stack, with permission to run docker compose"
  - "A current backup of the mailcow installation, or a maintenance window to take one"
  - "Access to mailcow.conf to check whether DOVECOT_MASTER_PASS was set by hand"
osCompatibility:
  - "Linux hosts running mailcow: dockerized with SOGo enabled"
  - "Hosts where SOGo runs outside mailcow, for the exposure check in the last section"
---

mailcow shipped 2026-12b on 28 December 2026, and the release notes open with a warning that leaves little room for scheduling debate. A critical flaw in SOGo, the webmail and calendar service mailcow enables by default, lets anyone read files inside the SOGo container without signing in. The project says the information in those files can give access to every mailbox on the server, that all installations with SOGo enabled are affected, and that it has reports the flaw is already being exploited. The advice in the [official release notes](https://mailcow.email/posts/2026/release-2026-12/) is two words long: update now.

Two details make this update easy to get wrong. The first is timing. mailcow already published two December updates, 2026-12 on 16 December and 2026-12a on 17 December, and neither one contains this fix. A server that was patched twice this month is still exposed until it takes 2026-12b. The second detail is verification. Both the vulnerable and the patched builds report SOGo 5.12.14, because mailcow cherry-picked the fix into its own container image while upstream SOGo has no release with it yet. Checking the SOGo version after the update tells you nothing. Checking the image tags tells you everything. This guide covers the update order, the tag check, the master password step that sits outside the updater, and the two workarounds mailcow offers for servers that cannot update today.

## How this guide was put together

Everything here comes from published material: the [mailcow release notes for 2026-12b](https://mailcow.email/posts/2026/release-2026-12/) and [The Hacker News report from 29 December](http://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html), which compared the container image tags across releases and traced the fix back to the SOPE framework patches. No mailcow host was upgraded for this piece, and no claim below rests on a local test. Where the vendor describes behavior, such as the maintainer reporting that logins and synchronization kept working on two test servers, the text says so.

You can verify your own exposure before touching anything. From the mailcow-dockerized directory:

```bash
docker compose images
grep -E '^(SKIP_SOGO|DOVECOT_MASTER_PASS)=' mailcow.conf
```

The first command lists the image tag each service runs. The second shows whether SOGo is disabled and whether a master password was set by hand. Those two answers decide which sections of this guide apply to your server.

## Why one webmail bug reaches every mailbox

SOGo needs to read and write mail on behalf of signed-in users, so mailcow gives it an internal master credential for Dovecot, the server that stores the mail. Dovecot master users can sign in as any mailbox. That wiring is the bridge between the two halves of the warning. An unauthenticated file read inside the SOGo container is a container problem. Files that reveal or lead to the master credential turn it into a full mail compromise, with no per-user password involved.

The fix in 2026-12b works on both ends of that chain. mailcow applied two patches from SOPE, the framework SOGo is built on, which check resource names and paths and correct URL decoding. That closes the file read route itself. The same update restricts the internal master login, so the automatically generated credential is accepted only from localhost and the SOGo container. Even if a credential leaks some other way, its usable range shrinks.

One part of the chain stays manual. A master password set by hand in mailcow.conf keeps its old, wider reach after the update, which is why mailcow lists changing it as a separate step. If DOVECOT_MASTER_PASS was never set by hand, there is nothing to rotate: mailcow generates a new internal credential each time Dovecot restarts. The grep command above settles which case you are in. Many installations never touch that setting, but the ones that did are exactly the ones where an old, static, widely accepted credential may have been sitting in a file the flaw could read.

The timeline behind the rush is uncomfortable. mailcow says the fix had been public in the SOGo sources for more than three weeks before 2026-12b, with no SOGo release containing it, and notes that scanners can easily pick that up. The two SOPE patches carry 9 December dates, 19 days before they shipped in mailcow. A public fix with no release is a map for anyone comparing source trees, and the exploitation reports suggest someone used it. Credit for the report and the nginx workaround rules goes to a researcher using the handle TeamAggroDEV.

## Check the image tags, not the SOGo version

Because the fix arrived as a cherry-pick, the version number is the same on both sides of the patch. The image tags are where the difference lives:

| Service | Through 2026-12a | In 2026-12b |
| --- | --- | --- |
| sogo-mailcow | `ghcr.io/mailcow/sogo:5.12.14-1` | `ghcr.io/mailcow/sogo:5.12.14-2` |
| dovecot-mailcow | `ghcr.io/mailcow/dovecot:2.3.21.1-6` | `ghcr.io/mailcow/dovecot:2.3.21.1-7` |

Run `docker compose images` in the mailcow-dockerized directory and read the sogo and dovecot rows. If either still ends in the older suffix, the server is running the vulnerable build, whatever the SOGo interface reports. This matters for fleet checks as well. An inventory script that records application versions will happily file a patched and an unpatched mailcow under the same SOGo 5.12.14 line. Recording image tags, or the mailcow release itself, is the only version data that separates them. The same lesson showed up in the [containerd patch cycle](/posts/containerd-2-4-4-checkpoint-pull-patch-guide-2026), where the bundled runc version mattered as much as the headline release.

There is also no CVE identifier to search for yet. The flaw had none assigned as of 29 December, and the five SOGo CVE entries published this month cover older bugs fixed in 5.12.13 on 4 November. One of them, CVE-2026-160955, is a path traversal that needs a signed-in user. A scanner or ticket rule keyed only on CVE IDs will miss this issue entirely, and a search for recent SOGo CVEs will surface the wrong bugs. Track it by the mailcow release number and the image tags instead.

## Update to 2026-12b, then rotate what the updater cannot

The update itself follows the normal mailcow path. Take a backup first if your routine calls for one, then run the updater from the installation directory:

```bash
cd /opt/mailcow-dockerized
./update.sh
```

Adjust the path to wherever the stack lives. The updater pulls the new images and recreates the containers. After it finishes, repeat the tag check:

```bash
docker compose images
docker compose ps
```

You want sogo at 5.12.14-2 and dovecot at 2.3.21.1-7, with both services up. Then handle the credential step. If the earlier grep showed a hand-set DOVECOT_MASTER_PASS, change its value in mailcow.conf to a new random password and apply the change:

```bash
docker compose up -d
```

Treat the old value as compromised if the server was reachable from the internet with SOGo enabled. The flaw reads files without a login, and mailcow.conf is where a hand-set master password lives. Rotating it after patching closes the one route the patch alone leaves open. While you are in the file, confirm SKIP_SOGO is unset or set to n, unless you deliberately run without webmail.

2026-12b carries more than the SOGo fix. mailcow says the update contains further security fixes, with details to follow as security advisories, and the PHP image moves to tag 8.5.14-2. Servers coming from 2026-12 or older also pick up the December PHP security fixes that arrived in 2026-12a. A few behavior changes ride along and are worth knowing before users notice them. Deleting a domain now also deletes its DKIM key, BCC maps, and alias domains, and re-adding the domain creates a fresh DKIM key that needs a DNS update. The backup script now ends with exit code 1 and keeps old backups when part of a backup fails, which changes what monitoring should expect from a failed run. JSON requests to the API now need the Content-Type application/json header, so any script that posts to the API without it will start failing after the update.

## If the update has to wait, pick a workaround with open eyes

mailcow offers two stopgaps for servers that cannot update right away, and they trade different things. The first turns SOGo off:

```bash
# in mailcow.conf
SKIP_SOGO=y
docker compose up -d
```

That stops webmail, CalDAV, CardDAV, and ActiveSync. Mail keeps flowing through Postfix and Dovecot, and users with desktop or mobile IMAP clients keep working. Anyone who relies on the web interface or calendar sync loses it until the update lands. For a small server where the admin is the main webmail user, this is often the cheapest safe option for a day or two.

The second workaround keeps SOGo running behind nginx rules that reject suspicious request patterns with a 403. Create `data/conf/nginx/site.sogo-workaround.custom` with the three rules from the release notes, then restart the stack:

```nginx
if ($request_uri ~* "^[^?]*(\x5c|%5c|%255c|%00)") { return 403; }
if ($request_uri ~* "^[^?]*(/|%2f|%252f)(\.|%2e|%252e){2}(/|%2f|%252f|;|\?|$)") { return 403; }
if ($request_uri ~* "^/*[^/?]*(%2f|%252f)") { return 403; }
```

```bash
docker compose restart
```

These rules block encoded backslashes, null bytes, and directory traversal patterns in the request URI before they reach SOGo. They are a filter in front of a vulnerable service, with the usual limits of that approach. A pattern the rules do not cover still reaches the bug, and the master credential restriction from 2026-12b is absent. Use the rules when webmail downtime is worse than the residual risk, and treat them as a bridge measured in days. Whichever stopgap you choose, remove it once 2026-12b is in: set SKIP_SOGO back, or delete the custom nginx file and restart, so the workaround does not quietly become permanent configuration nobody remembers.

## SOGo outside mailcow has no fixed release yet

The cherry-pick cuts both ways. mailcow users get a patched image today. Anyone running SOGo on its own, from Alinto packages or another distribution, does not. Alinto's release list still ends at 5.12.14 from 24 November, and the SOPE fixes have not shipped in an upstream release. The same file read presumably applies wherever that code runs, although the mailbox-wide impact depends on how each deployment wires SOGo to its mail store. A standalone SOGo with per-user credentials and no master login has a smaller blast radius than mailcow's design. A standalone SOGo holding a Dovecot master credential has the same problem with no patch to apply.

For those servers, the practical options mirror mailcow's workarounds. Restrict who can reach the SOGo interface, ideally to a VPN or an allowlist, or put the same style of nginx filtering in front of it. Then watch Alinto for a release carrying the SOPE patches, and check the version carefully when it arrives, since a release number alone will not prove the patches are inside. SOGo has been targeted before: a zero-click flaw, CVE-2026-8496, was exploited earlier this year and fixed in 5.12.8. Webmail sits on the internet by design, holds session material for every user, and often holds a master credential besides. It earns the same patch urgency as the mail transfer agent itself.

## What to check after patching, given no indicators

The release notes do not say what the exploitation reports contain, how many servers were hit, or whether mail was read. They publish no indicators to search logs against. That limits after-action review to general hygiene rather than a targeted hunt. A few checks still make sense on a server that ran SOGo exposed.

Look at nginx access logs for the patterns the workaround rules block: encoded traversal sequences, backslashes, and null bytes in request URIs aimed at SOGo paths. A burst of those, especially from addresses with no legitimate users, is worth a closer look. Check Dovecot logs for master logins from unexpected sources, and review mailbox login history for accounts that signed in from places their owners do not recognize. Confirm the hand-set master password, if there was one, has actually changed, and consider whether other secrets readable from the SOGo container need rotation. None of this proves a server was clean. It separates servers with visible probing from servers with none, which is the best the published material supports.

The broader habit worth keeping is the tag check. Container stacks patch by replacing images, and a cherry-picked fix inside an unchanged application version is invisible to version-based inventory. Recording `docker compose images` output after each mailcow update, and alerting when the sogo or dovecot suffix falls behind the current release, catches this class of gap. For the Docker side of keeping a stack current, the [Docker Engine 29.10.2 BuildKit fixes](/posts/docker-29-10-2-buildkit-cache-poisoning-2026) cover the builder half of the same discipline: the version that counts is the one the daemon reports after updating.

Update to 2026-12b, verify sogo 5.12.14-2 and dovecot 2.3.21.1-7 in the image list, rotate a hand-set DOVECOT_MASTER_PASS, and clear any workaround you put in place. If SOGo runs outside mailcow on your network, restrict its reach until Alinto ships the fix.
