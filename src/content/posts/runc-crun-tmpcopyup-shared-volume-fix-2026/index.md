---
title: "runc and crun Fix tmpcopyup Shared-Volume Flaws"
description: "runc 1.6.1, 1.5.4, and 1.4.5 fix CVE-2026-151720 in tmpcopyup, and crun 1.32 fixes a similar race. Podman and CRI-O hosts with shared volumes should check first."
pubDate: 2026-12-21
coverImage: "./cover.webp"
coverImageAlt: "Two stacked shipping containers sharing one open storage crate on a server room workbench, with a padlock resting beside it."
category: "docker"
tags: ["containers", "security", "CVE", "Linux", "patch management"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "12 minutes"
prerequisites:
  - "Shell access to a Linux host running Podman, CRI-O, Buildah, or Docker"
  - "Permission to update the container runtime package and restart containers"
osCompatibility:
  - "Linux distributions packaging runc or crun"
---

Two container runtimes shipped fixes for the same corner of mount setup this week. The [runc changelog](https://raw.githubusercontent.com/opencontainers/runc/main/CHANGELOG.md) dates runc 1.6.1, 1.5.4, and 1.4.5 to 17 December 2026, and each one closes a high-severity flaw tracked as CVE-2026-151720. The [crun 1.32 release notes](https://raw.githubusercontent.com/containers/crun/main/NEWS) carry a fix for CVE-2026-133553, a separate flaw in the same feature. Both problems sit in `tmpcopyup`, an option that copies existing directory contents into a fresh tmpfs mount while a container is being created.

The practical question for most readers is narrower than the headlines suggest. Docker itself does not use `tmpcopyup`, according to the [runc advisory](https://github.com/opencontainers/runc/security/advisories/GHSA-xvf6-j2xc-68w3). Podman and CRI-O do, in configurations many people run by default. So the upgrade order depends on which engine starts your containers and which runtime sits underneath it. This guide works through that decision, the fixed versions for each branch, and the checks that confirm what your host actually runs.

## How this guide was put together

Everything here comes from the projects' own publications. The runc side rests on the [GHSA-xvf6-j2xc-68w3 advisory](https://github.com/opencontainers/runc/security/advisories/GHSA-xvf6-j2xc-68w3) and the [runc changelog](https://raw.githubusercontent.com/opencontainers/runc/main/CHANGELOG.md). The crun side rests on the [GHSA-pr58-cg48-f76c advisory](https://github.com/containers/crun/security/advisories/GHSA-pr58-cg48-f76c) and the [crun NEWS file](https://raw.githubusercontent.com/containers/crun/main/NEWS). The editorial team did not install the new runtimes on a test host for this piece, and nothing below is a measured result or a reproduction attempt. Where an advisory describes impact in general terms, this guide stays at that level and covers the defensive side: versions, configuration, and verification.

You can check the claims against your own machines with three commands. `runc --version` and `crun --version` report the runtime binaries on the host. `podman info` shows which OCI runtime Podman is configured to use. Compare those outputs with the fixed-version table further down. A package manager saying an update is available tells you what your distribution offers. The version commands tell you what is installed right now.

## What tmpcopyup does during container creation

When a container gets a tmpfs mount over a directory that already holds files, those files would normally disappear behind the new mount. `tmpcopyup` exists to prevent that surprise. Before the container's root filesystem becomes final, the runtime copies the mountpoint's existing contents into the tmpfs, so the application still sees the files it expected, now living in memory-backed storage.

That copy happens early, while the runtime process still operates with host privileges and the host root filesystem is still in view. This timing is the heart of both flaws. A copy routine running as host root has to be careful about where each file it reads and writes really lives. If something else can change the directory tree while the copy is in progress, the runtime may end up reading or writing somewhere outside the container it is creating.

The other ingredient is a shared writable volume. If one running container can write into the same directory tree that holds another container's tmpcopyup mountpoint, it can alter entries during that early copy window. Both advisories describe races of this kind. Neither flaw needs extra Linux capabilities or host mounts beyond the shared volume itself, which is what makes the combination worth taking seriously on multi-tenant hosts. Our earlier piece on [Docker volume management](/posts/docker-volume-management/) covers how easily volumes end up shared between unrelated services.

## The runc flaw: a copy walk that followed symlinks

The runc advisory explains that its tmpcopyup implementation copied the mountpoint's contents using a path-based tree walk that followed symlinks. Because the copy runs before `pivot_root`, while the host root is still the reference point, a symlink swapped into the tree during the walk could point the copy at host files. The advisory describes two directions of harm. Host files could be copied into the new container's tmpfs, where whoever controls that container could read them. Files could also be created or overwritten on the host with content and permissions chosen by the container doing the swapping. The worst case the advisory names is overwriting arbitrary host files, which could lead to code execution on the host.

Two conditions have to line up. The container being started needs a tmpfs mount with `tmpcopyup`, and another container needs write access to the directory holding that mountpoint, typically through a shared volume. The advisory also notes that a failed attempt mostly results in the second container failing to start, so the attempt can be repeated each time such a container starts. That retry property matters for risk assessment. A race that can be attempted again on every container start is a different problem from a race that gets one chance.

Credit for the report goes first to Lei Wang and Huanzhang Lin of NebulaLab at HuaweiCloud, with several other reporters listed in the advisory, including Anthropic's OSS Scanner. The path-based copy itself is old code. The advisory traces it to a 2016 change first released in runc v1.0.0-rc3, which explains the wide affected range in the table below.

## The crun flaw: a second lookup by name

crun had a similar weakness with a different mechanism. Its advisory describes a time-of-check to time-of-use race: after attaching the tmpfs, crun resolved the destination path a second time by name and copied into whatever that lookup returned, without confirming the result was the new tmpfs. A container sharing a writable volume with the one being created could change a path component between the two lookups and redirect the copy. Since crun also runs as host root in rootful setups, image files could be copied over host files, including entries under `/proc/sys` and files in volumes another container had mounted read-only.

The crun advisory lists the same three ingredients as the runc one, phrased from the attacker's side: a running container under someone's control, a writable volume shared with the container being created, and a tmpcopyup tmpfs whose destination leads into that volume. It gives two concrete shapes, Podman's `--read-only` mode when an image symlinks a directory such as `/var/tmp` into the shared volume, and a `--tmpfs` path pointed inside the shared volume. The fix in crun 1.32 stops looking up the mount destination by name after mounting it. The release notes add that the same correction covers the recursive mount options such as `rro` and `rnosuid`, plus the notify socket mount, which shared the lookup pattern.

## Who is affected, engine by engine

This is where the two advisories save many readers an emergency change window. The runc advisory states plainly that Docker, containerd (including containerd under Kubernetes), nerdctl, and BuildKit do not use `tmpcopyup`. A host that only runs Docker is therefore not exposed through this option, even though a runc binary is present on the system. That is a useful contrast with the BuildKit issues covered in our [Docker 29.10.2 article](/posts/docker-29-10-2-buildkit-cache-poisoning-2026/), where the builder itself was the exposed component.

Podman is the main case to check. Per the advisory, Podman uses `tmpcopyup` by default for `--tmpfs` and `--mount type=tmpfs`, for the tmpfs mounts it adds when you pass `--read-only`, and in systemd mode. Plenty of hardened Podman setups use `--read-only` precisely because it feels safer, and those setups get tmpcopyup mounts without anyone typing the option. CRI-O uses it for containers running systemd and when `read_only = true` is set in `crio.conf`, which brings Kubernetes nodes running CRI-O into scope. Buildah only uses it when a build explicitly asks, with `RUN --mount=type=tmpfs,tmpcopyup` in a Containerfile.

One more layer decides which advisory applies to you. Podman, CRI-O, and Buildah are only affected by the runc flaw when configured to use runc as the runtime. Many Podman installations default to crun instead, and those hosts fall under the crun advisory. Checking which runtime your engine actually invokes is therefore the first step, ahead of any package update.

## Fixed versions and what else changed

| Runtime | Affected versions | Fixed in |
| --- | --- | --- |
| runc 1.6.x | 1.6.0-rc.1 to 1.6.0 | 1.6.1 |
| runc 1.5.x | 1.5.0-rc.1 to 1.5.3 | 1.5.4 |
| runc 1.4.x | 1.0.0-rc3 to 1.4.4 | 1.4.5 |
| crun | 0.9 through 1.31 | 1.32 |

The runc project says 1.3.x and earlier branches are no longer supported and will not be patched. A host still running runc 1.3 or older has no fixed release to move to within its branch, so the update there is a branch upgrade, and it should be planned as one rather than treated as a routine patch.

The runc fix changes tmpcopyup behavior in ways that could surface in odd workloads. The copy no longer follows paths inside the directory being copied, and the changelog notes the copied tree depth is now limited by the number of open files, roughly 500 levels at a limit of 1024, since each level holds two file descriptors. A directory entry that appears twice because something modified the tree mid-copy is now an error instead of being quietly handled. FIFOs and sockets are now copied where they previously caused an error. For ordinary application directories none of this should register. A workload that copies a very deep tree into a tmpfs, or that mutates the source directory while containers start, is the kind that might notice.

The 1.5.4 release carries extra fixes worth knowing about if you are on that branch. It bundles a dependency update closing CVE-2026-135844, a medium-severity issue where parsing user and group files allowed unbounded reads, so an image with a huge `/etc/passwd` could make `runc init` consume excessive memory and CPU while looking up a home directory. Version 1.5.4 also starts refusing some configurations that were previously accepted silently, including a read-only rootfs without its own mount namespace and using `/` as the container rootfs. Those refusals are deliberate hardening, and a container that fails to start after the update with a message along those lines is hitting the new guardrail rather than a regression.

## Checking and updating your hosts

Start by identifying the runtime each engine uses. On a Podman host, `podman info` reports the OCI runtime name and path. On any host, `runc --version` and `crun --version` show what is installed, and your package manager shows which package owns each binary. Distribution packages sometimes carry backported fixes under their own version numbers, so if the version looks old but the package is current, read the package changelog for CVE-2026-151720 or CVE-2026-133553 before concluding anything.

Then update through the channel that installed the runtime, whether that is the distribution package, a vendor bundle for CRI-O nodes, or a static binary you manage yourself. After updating, run the version commands again and confirm the output matches the fixed column of the table. New containers started after the update use the new binary. Containers already running were created by the old one, and since the vulnerable code runs during creation, the exposure window is about future container starts. On a host where untrusted workloads share volumes, recreating long-lived containers during the same maintenance window is still a reasonable way to close out the change cleanly.

While you wait for a package, the advisories offer workarounds that reduce exposure. Avoid `tmpcopyup` for mountpoints inside volumes shared with other containers. With Podman, where tmpcopyup is the default for `--tmpfs`, adding the `notmpcopyup` option turns it off for that mount, as in `--tmpfs /data/sub:notmpcopyup`. The broader rule is to stop sharing writable volumes between containers of different trust levels, including containers started from untrusted images. Running rootless, or using user namespaces where the host root user is not mapped into the container, limits which host files the copy could reach. The runc advisory is clear that this limits impact rather than fixing the flaw. Our [rootless Docker setup guide](/posts/docker-rootless-mode-setup/) walks through that mode if you want it as a longer-term posture.

## A short priority order

Hosts that combine Podman or CRI-O, a rootful runtime, and writable volumes shared across trust boundaries should move first. That combination matches the advisories' preconditions exactly, and the retry-on-every-start property means time works against you. Hosts running the same engines with only trusted workloads and no shared writable volumes can take the update in the normal patch cycle, since the preconditions are absent. Docker-only and containerd-based hosts can treat this as routine maintenance, because those engines do not use the affected option at all.

The lasting lesson is about defaults. `tmpcopyup` arrived silently inside flags people chose for safety, such as `--read-only`, and the copy it performs runs with host privileges before the container boundary is fully in place. Knowing which runtime your engine invokes, and which mount options your hardening flags imply, is the sort of inventory that turns the next advisory like this into a quick check instead of an investigation.
