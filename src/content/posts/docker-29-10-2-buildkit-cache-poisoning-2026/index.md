---
title: "Docker 29.10.2 Fixes BuildKit Cache Poisoning"
description: "Docker Engine 29.10.2 bundles BuildKit 0.35.2 with nine CVE fixes. Build hosts that accept remote Git sources or untrusted contexts should upgrade first."
pubDate: 2026-12-12
coverImage: "./cover.webp"
coverImageAlt: "A server room workbench with stacked shipping containers and a sealed build cache vault beside a monitor."
category: "docker"
tags: ["Docker", "containers", "security", "CVE"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "12 minutes"
prerequisites:
  - "Shell access to a host running Docker Engine 29.10.x"
  - "Permission to restart the Docker daemon during a maintenance window"
osCompatibility:
  - "Linux distributions running Docker Engine 29.10.x"
---

Docker Engine 29.10.2 was published on 10 December 2026, two weeks after 29.10.1. The [release notes on GitHub](https://github.com/moby/moby/releases/tag/docker-v29.10.2) put almost the whole release under a Security heading. The largest part is a bundled BuildKit update to v0.35.2, which closes nine vulnerabilities in the builder. Around that sit a Windows path-handling fix, a change to how the Docker CLI negotiates TLS, and several dependency updates that each carry their own security fixes.

For a host that only runs containers built elsewhere, this release can wait for the next regular maintenance slot. For a host that builds images, especially a CI runner or a shared build machine that accepts build contexts or remote Git sources from people outside the team that operates it, the order flips. Several of the BuildKit flaws let a crafted build input write outside the builder state directory or poison the build cache so a later build reuses the wrong source. Those two outcomes reach beyond a single failed build, and they are the reason to move this patch up the queue.

## How this guide was put together

This article is based on the vendor release notes for [Docker Engine 29.10.2](https://github.com/moby/moby/releases/tag/docker-v29.10.2) and [BuildKit v0.35.2](https://github.com/moby/buildkit/releases/tag/v0.35.2). The editorial team did not run the new build on a test host for this piece, so nothing here is presented as a measured result. Every version number, CVE identifier, and behavior change below comes from those two primary sources, and each section links back to them.

You can verify the parts that apply to your own machines without trusting this summary. Run `docker version` and compare the Engine version against 29.10.2. Run `docker buildx version` on a build host to see which BuildKit version your builder reports. If your distribution packages Docker under its own version scheme, check the package changelog for the BuildKit 0.35.2 and Go 1.27.5 entries named in the release notes. Where the notes describe a flaw in general terms, this guide stays at that level and covers the defensive side only.

## The BuildKit fixes that matter on a build host

BuildKit is the builder behind `docker build`. In 29.10.2 it moves to v0.35.2, and the Engine notes list nine CVEs fixed by that update: CVE-2026-147362 through CVE-2026-147369, plus CVE-2026-148832. The [BuildKit release notes](https://github.com/moby/buildkit/releases/tag/v0.35.2) group them by what an attacker-supplied build input could do. Reading them that way is more useful than reading the CVE list in numeric order, because the groups map to different exposure profiles.

The first group is writes outside the BuildKit state directory. CVE-2026-147367 covers temporary file writes outside that directory during local source transfers, and CVE-2026-147368 covers writes outside it through invalid local source entries. The BuildKit notes describe the scenario as a malicious client or a crafted local build context redirecting those writes. On a single-user workstation, the person supplying the context is usually the person who owns the machine, so the practical risk is low. On a shared runner that builds pull requests or tenant-supplied Dockerfiles, the context author and the host operator are different people, and a write that escapes the builder state directory lands on a machine the author should have no access to. That difference in who supplies the input decides how urgent this group is for you.

The second group is build cache poisoning through Git sources. Three fixes sit here. CVE-2026-147365 addresses ambiguous Git references that could cause BuildKit to cache the wrong source under a commit. CVE-2026-147366 addresses inconsistent Git tag metadata that could poison the cache and mislead signature verification; the fix verifies that a fetched tag points to the commit the server advertised. CVE-2026-148832 rejects unsigned content appended to signed Git tag messages, so a build that relies on a verified tag message is reading a message that was actually covered by the signature. Cache poisoning is the quiet failure mode in this release. A crashed build announces itself. A poisoned cache entry can sit in place and feed the wrong source into later builds that look successful, which is why teams that build from remote Git URLs should treat this group as the headline even though none of the three flaws crashes anything.

The third group is daemon crashes from malformed input. CVE-2026-147362 covers invalid frontend source policies, CVE-2026-147363 covers malformed protobuf map entries in frontend definitions and build results, CVE-2026-147364 covers invalid OpenTelemetry trace data from build containers, and CVE-2026-147369 covers invalid LLB mount operations from a frontend. Each one lets a crafted build interrupt the builder and the builds running on it. Availability flaws in a builder matter most where one builder serves many jobs. A shared BuildKit instance that a single malformed frontend request can take down becomes a lever for delaying every pipeline queued behind it.

Taken together, the nine fixes share a pattern worth noticing. BuildKit sits at a trust boundary. It parses frontends, local contexts, Git metadata, trace data, and mount definitions, much of it supplied by whoever requested the build. This release is a round of hardening at that boundary: reject the malformed entry earlier, verify the tag against the advertised commit, keep temporary writes inside the state directory. None of the fixes changes the Dockerfile language or the build cache format, so the upgrade should be behavior-preserving for ordinary builds. The one visible change is stricter rejection. A build that previously succeeded by relying on an ambiguous Git reference or an unsigned addition to a signed tag can now fail, and that failure is the fix working as intended. If a pipeline breaks right after the upgrade with a Git source error, check the reference it builds from before rolling back.

## The rest of the security list

Outside BuildKit, the release carries a Windows fix and a set of dependency updates. CVE-2026-115540 fixes Windows junction handling in scoped path resolution by updating `moby/sys/symlink` to v0.3.1, and a separate bug fix restores Windows junction handling in the CLI. Linux-only fleets can skip this line, but mixed estates with Windows build agents should include those agents in the same patch wave rather than treating 29.10.2 as a Linux-only update.

The Docker CLI now enables hybrid post-quantum TLS key exchange by default for its connections. Hybrid here means the key exchange combines a classical algorithm with a post-quantum one, so the connection keeps its current security properties while gaining resistance to a future quantum attacker recording traffic today and decrypting it later. For most operators this is a no-action change. The place it can surface is a registry or daemon endpoint behind an older TLS-terminating proxy that does not understand the larger ClientHello. If CLI connections to a private registry start failing after the upgrade while other clients still connect, that proxy is the first place to look.

The dependency updates each close known flaws. The Go runtime moves to 1.27.5. `golang.org/x/crypto` moves to v0.60.0, with fixes for SSH certificate validation and sanitization of peer-controlled strings, which matters where the CLI or daemon handles SSH-based contexts or registry credentials. `golang.org/x/net` moves to v0.64.0, fixing CVE-2026-97044, excessive CPU use when converting Unicode hostnames to ASCII, and CVE-2026-97047, excessive CPU use when processing HTTP/2 trailers. gRPC moves to v1.85.1, fixing a resource leak when rejecting RPCs through a server-side tap handler. Individually these are minor. Collectively they are a reminder that the daemon and CLI embed a large amount of network-facing library code, and staying current on patch releases is how that code gets its fixes.

Two bug fixes round out the release. Error reporting for failed HTTP connection upgrades now preserves the daemon error message and its classification, which should make CLI failures easier to diagnose. Spurious connection errors when canceling streaming API requests, a regression tied to Go 1.27.2 and later, are fixed. The bundled containerd static binaries move to v2.4.3, and RootlessKit moves to v3.4.0 for rootless installs.

## Who should upgrade first

Priority follows exposure to untrusted build input. Shared CI runners, hosted build services, and any machine that builds Dockerfiles or Git sources supplied by people who do not operate the host belong at the front. The state-directory escapes and the cache-poisoning flaws both assume a hostile or careless build input, and those environments supply exactly that. Teams that build from remote Git URLs with signed tags should be in the same first wave, because two of the fixes change how tag verification behaves.

Developer workstations come next. A workstation usually builds its owner's code, which lowers the risk, but it also builds other people's code often enough through cloned repositories and example projects. Production hosts that only run prebuilt images can take the release in the normal patch cycle. They still benefit from the Go, x/net, and gRPC fixes, since the daemon API is network-facing on many setups, but nothing in this release describes a flaw reachable through simply running a container.

This is the second security patch in the 29.10 line in about two weeks. [Docker 29.10.1 closed a read-only bind mount race in `docker cp`](/posts/docker-29-10-1-cve-2026-135124-docker-cp-readonly-race/), and [29.10.0 changed how loopback registries are treated when insecure registries are configured](/posts/docker-engine-29-10-local-registry-insecure-fix-2026/). If your fleet is still on 29.10.0 or earlier, 29.10.2 collects all three sets of fixes in one upgrade, which is another argument for scheduling it now rather than waiting for a feature release.

## Upgrading and checking the result

Upgrade through the same channel you installed Docker from, whether that is your distribution packages, the Docker package repository, or a configuration management rollout. Restarting the daemon interrupts running containers unless live restore is configured, so schedule the restart rather than letting the package manager trigger it during business hours on a busy host. On build runners, drain the queue or let in-flight jobs finish first. A builder that restarts mid-build fails the job, and a fleet of runners upgraded at once can fail a whole pipeline stage in the same minute.

After the upgrade, confirm three things. First, `docker version` reports Engine 29.10.2 on both client and server sides. Second, `docker buildx version` on build hosts reports a BuildKit version at or beyond v0.35.2. Third, run one ordinary build from a remote Git source and one from a local context, and confirm both complete and produce the expected image. That last check catches the stricter Git reference and tag handling early, in a controlled job, instead of in a release pipeline.

One decision deserves a deliberate answer rather than a default. If cache poisoning is a concern in your environment, consider whether the existing build cache on shared runners should be pruned as part of this upgrade. The fixes stop new poisoning through the paths described. They do not audit cache entries written before the upgrade. Pruning costs rebuild time on the next few jobs. Keeping the cache costs nothing unless an entry was already poisoned. For a runner that builds untrusted input, the prune is cheap insurance. For a workstation that builds only its owner's projects, it is hard to justify. Make the call per environment and write it into the change record either way.

## Sources

- [Docker Engine 29.10.2 release notes](https://github.com/moby/moby/releases/tag/docker-v29.10.2), published 10 December 2026.
- [BuildKit v0.35.2 release notes](https://github.com/moby/buildkit/releases/tag/v0.35.2).
