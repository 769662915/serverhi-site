---
title: "Docker Desktop 4.103 Fixes ECI Device Access"
description: "Docker Desktop 4.103 fixes Enhanced Container Isolation device access, bundles Engine 29.10.2, and adds a Windows installer analytics opt-out."
pubDate: 2026-12-17
coverImage: "./cover.webp"
coverImageAlt: "A laptop on a wooden desk beside stacked cardboard boxes and a locked steel cabinet in soft daylight."
category: "docker"
tags: ["Docker", "Docker Desktop", "containers", "security"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "12 minutes"
prerequisites:
  - "Docker Desktop installed on macOS, Windows, or Linux"
  - "Permission to restart Docker Desktop and recreate local containers"
  - "A Docker Business subscription if you use Enhanced Container Isolation"
osCompatibility:
  - "macOS with Docker Desktop"
  - "Windows with Docker Desktop"
  - "Linux with Docker Desktop"
---

Docker Desktop 4.103 arrived on 15 December 2026. The visible change is a refreshed interface. The change that should decide your upgrade timing sits in the security section of the [Docker Desktop release notes](https://docs.docker.com/desktop/release-notes/): Enhanced Container Isolation, usually shortened to ECI, had left sensitive virtual machine device nodes under `/dev` world-accessible to unprivileged container processes. Version 4.103 fixes that exposure.

That sentence needs careful reading. Docker does not name the device nodes, publish a CVE identifier in the release note, or describe a way to use the flaw. This guide follows the same boundary. It explains why device node permissions matter inside the Docker Desktop virtual machine, who should move first, and how to check that ECI is active after the update. It also covers the bundled component versions and the smaller fixes that affect Windows deployment, loopback ports, and local model work.

If your organisation turns ECI on by policy, treat 4.103 as a security update and schedule it ahead of routine Desktop releases. If you run Docker Desktop without ECI, the bundled Engine update still gives you a reason to upgrade, although the timing can follow your normal patch window. Those two groups should read the same release notes and reach different deadlines.

## How this guide was put together

The version numbers, dates, and behaviour changes in this article come from Docker's own documentation. The main source is the [Docker Desktop release notes](https://docs.docker.com/desktop/release-notes/) entry dated 15 December 2026. The Windows installer flag and the WSL requirement for ECI come from Docker's [Windows installation guide](https://docs.docker.com/desktop/setup/install/windows-install/). The ECI checks come from Docker's [Enable Enhanced Container Isolation](https://docs.docker.com/desktop/enterprise/hardened-desktop/enhanced-container-isolation/enable-eci) page. The bundled Engine details link to the [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/#29102).

The editorial team did not install 4.103 on a test machine for this piece. Nothing here is a measured result, a benchmark, or a claim about how the refreshed interface feels in daily use. Where the release notes give one line, this guide stays close to that line and separates Docker's statement from the operational advice built on top of it.

You can verify the important parts on your own machine. Check the Desktop version in the application, then run `docker version` in a terminal and compare the Engine version with 29.10.2. If ECI is part of your setup, run the user namespace check shown later in this guide and compare the output with the values Docker documents. A version number in a release note tells you what Docker shipped. The commands on your machine tell you what actually landed.

## What the ECI device node fix protects

ECI is a Docker Business feature. Docker describes it as an extra layer that helps stop a malicious workload in a container from compromising Docker Desktop or the host. With ECI on, user containers run in Linux user namespaces. The root user inside a container maps to an unprivileged user inside the Docker Desktop Linux virtual machine. Docker's enablement page gives the mapping as container root `0` to virtual machine user `100000`, with a range of 65536 user IDs for each container.

That mapping is the centre of the design. A process can hold root inside its container while holding ordinary, unprivileged identity in the virtual machine that runs every other container. File permissions, device permissions, and kernel checks in the virtual machine then see the mapped identity. ECI also restricts namespace sharing with the virtual machine. Docker documents that `--pid=host` fails under ECI, and mounting the Docker socket fails unless an administrator has configured an exception for a trusted image.

Device nodes under `/dev` are the files through which Linux programs talk to devices and to some kernel interfaces. Their permission bits decide which users may open them. A sensitive node that is world-accessible can be opened by any local user, including an unprivileged process whose whole containment story depends on being treated as an ordinary user in the virtual machine. That is why the wording in the release note matters even though Docker keeps it short. The flaw sat at the boundary ECI is meant to defend, between a container process and the shared virtual machine around it.

Keep the scope in proportion. The note says unprivileged container processes could access those nodes. It does not say a website visitor, a network attacker, or a person without a container on the machine could reach them. The starting position is code already running in a container on a Docker Desktop machine with ECI enabled. That starting position is common in exactly the environments ECI is sold for: developer laptops running third-party images, build scripts from cloned repositories, test containers, and agent sandboxes. A control bought for untrusted local workloads should not have a permission hole facing those workloads, so the fix deserves priority in that setting.

There is a second ECI fix in the same release, and it points the other way. Sandboxing tools such as bubblewrap, which Docker notes is used by Claude Code's sandbox, could not mount `/proc` inside containers with ECI enabled. Version 4.103 fixes that failure. Read together, the two lines describe a boundary being corrected from both sides. One fix closes access that should never have been open. The other restores a mount that a legitimate sandbox tool needs. Teams that delayed ECI because their sandbox tooling broke have one less reason to keep it off, and teams that already rely on ECI get the permission fix without giving up that tooling.

## Bundled components in 4.103

Docker Desktop is a bundle, and the bundle contents often matter more than the headline version. The 15 December entry lists Docker Offload `v0.8.10`, Docker Agent `v1.170.0`, Docker Model Runner `v1.2.11`, credential helpers `v0.9.14`, and Docker Engine `v29.10.2`. Each of those versions is the one to record in an asset inventory or a change ticket, because support questions usually turn on the component, not the wrapper.

The Engine entry deserves a cross-reference. Engine 29.10.2 was published on 10 December 2026 as a security release, and ServerHi covered it in [Docker 29.10.2 Fixes BuildKit Cache Poisoning](/posts/docker-29-10-2-buildkit-cache-poisoning-2026). Desktop users who skipped that article because they do not manage a standalone Engine should note the connection. Updating Desktop to 4.103 brings that Engine into the Desktop virtual machine. A laptop fleet that builds images from remote Git sources or untrusted contexts therefore picks up the BuildKit fixes through the Desktop update, with no separate Engine installation step.

The previous Desktop release shows why checking the bundle beats checking the calendar. [Docker Desktop 4.102](/posts/docker-desktop-4-102-model-runner-load-mode-2026) changed Model Runner memory flags, and 4.103 moves Model Runner again, to `v1.2.11`, while removing the Diffusers inference backend. Anyone scripting local model runs should read that removal before upgrading. Docker states the backend is removed. It does not offer a migration path in the release note, so a workflow that depends on Diffusers through Model Runner needs a replacement plan or a deliberate decision to stay on an older Desktop for a short, defined period. Staying put has a cost as well, because it also delays the ECI fix and the Engine update. Name the trade-off in the change record rather than letting one workstation drift.

Credential helpers move to `v0.9.14`. The release note gives the version and a link, with no behaviour summary in the entry itself. For an administrator, the practical step is to include that version in post-update checks on machines that pull from private registries, since a credential helper problem usually surfaces as a login failure at the start of the workday. Test one private pull after the update on a pilot machine before pushing the release to a whole team.

## Fixes that change daily troubleshooting

Several smaller fixes in 4.103 remove failure modes that waste time because the error message points at the wrong suspect. The first affects published ports. Publishing the same privileged port, below `1024`, on several loopback IP addresses could fail with `address already in use`. Docker links the fix to issue `docker/desktop-feedback#817`. A developer binding the same low port to two loopback addresses for separate local services could reasonably blame a stale process and spend time hunting for a listener that did not exist. After 4.103, that bind pattern should work as the addresses suggest. If it still fails, the usual checks regain their meaning: list the listening sockets, confirm which process owns the port, and check whether another container published it first.

The second fix concerns administrator-locked proxy settings. Proxy settings locked in the Admin Console were shown as editable in Settings. The display lied, even if the underlying policy held. That kind of interface bug creates support tickets in both directions. Users try to change a setting that appears open, fail, and report that Desktop ignores them. Administrators check the console, see the lock, and cannot reproduce the user's screen. Version 4.103 corrects the display. If your help desk has open tickets about proxy fields that accept edits and then revert, this release is the answer to attach.

Windows deployment gets two changes. The installer now uses less memory while unpacking, which Docker says could make silent installs fail with exit code `2` in memory-restricted deployment environments. Anyone pushing Desktop through device management to virtual desktops or small cloud workstations should care about that line, because exit code `2` during a silent install rarely explains itself. The release also adds a `Share anonymous installer usage data` option to the Windows EXE installer and a `--disable-analytics` command line flag. Docker's Windows installation guide confirms the flag is available with Docker Desktop 4.103 and later, and the release notes add that in-app updates pass the flag when analytics is disabled in the app. For organisations with a policy against anonymous usage data, the flag belongs in the deployment command and in the packaging notes, so the next engineer does not have to rediscover it.

The `WSL is unresponsive` dialog on Windows now gives clearer recovery instructions, including when to select Restart and how to use `wsl --shutdown`. That change will not prevent the underlying WSL failure. It shortens the path from dialog to recovery, which is where most of the lost time sits. One caution belongs in any internal runbook that quotes the dialog: `wsl --shutdown` stops every WSL distribution on the machine, so a developer with a database or a long build running in another distribution should save work first. Docker's dialog can suggest the command. Only the person at the keyboard knows what else is running.

Two remaining fixes are narrower. High CPU use and battery drain could follow a failed Docker Offload cloud sandbox, and 4.103 fixes that drain. A laptop that runs hot after a failed cloud sandbox session is hard to diagnose because the visible workload has already ended. After this update, a repeat of that symptom points elsewhere. The support form link now goes to `app.docker.com/support/desktop` instead of the deprecated `hub.docker.com` address, which matters only when someone follows the old path and lands in the wrong place.

## Upgrade order and rollout notes

Docker rolls Desktop releases out gradually and says updates typically become available within a week of the release date. A machine that does not offer 4.103 on 17 December is behaving as Docker describes. Administrators who need the ECI fix sooner can use the download links and checksums in the release notes rather than waiting for the in-app prompt, then verify the checksum before deployment. That is a reasonable step for a security fix. It is a poor habit for every weekly release, because manual downloads bypass whatever staged rollout protection Docker is applying.

A sensible order starts with machines where ECI is enforced by policy, since those machines carry the exposed configuration. Next come shared build machines and laptops that run untrusted images or agent sandboxes, which pick up both the ECI fix and Engine 29.10.2. General developer machines can follow in the normal wave. Machines with a Diffusers dependency in Model Runner need the conversation described earlier before they move, and the exception should carry an expiry date.

Check the WSL version on Windows machines before blaming ECI for a failed start. Docker's installation guide says Desktop works with WSL 2.1.5 or later, while ECI on the WSL 2 backend requires WSL 2.6 or later, because ECI depends on a Linux kernel of at least 6.3.0 and WSL 2.6 bundles kernel 6.6. A fleet image that pins an old WSL build can therefore run Desktop happily and still fail the ECI requirement. Record both versions in the pilot report.

The release notes also repeat a standing policy worth knowing before you plan a long delay. Docker Desktop versions older than six months from the latest release are not available for download. Pinning an old version for a model backend or an internal tool is a short bridge, not a stable position, because the download disappears and the security fixes accumulate. [Docker Desktop 4.101 and the Docker VMM general availability release](/posts/docker-desktop-4-101-docker-vmm-ga-benchmarks-2026) is a recent example of how quickly the bundle moves under a pinned install.

## Verify the update on your machine

Start with the version you can see. Open Docker Desktop and confirm the application reports 4.103, then run the Engine check in a terminal:

```bash
docker version
```

The server section should report Engine 29.10.2 after the update. If the application updated and the Engine version did not move, restart Docker Desktop fully and check again before filing a report. A client version that changes while the server stays behind usually means the virtual machine did not restart with the application.

For ECI machines, Docker documents a direct user namespace check:

```bash
docker run --rm alpine cat /proc/self/uid_map
```

With ECI on, Docker gives the expected output as `0 100000 65536`, meaning container root maps to unprivileged user `100000` in the virtual machine across a range of 65536 IDs. With ECI off, the output is `0 0 4294967295`, meaning container root maps directly to virtual machine root. That single line separates a machine where ECI is genuinely active from one where the policy exists on paper. Run it on a sample of machines after the rollout, and run it again after any settings change.

Docker also documents a runtime check for a running container:

```bash
docker inspect --format='{{.HostConfig.Runtime}}' <container_name>
```

ECI machines return `sysbox-runc`. Machines without ECI return `runc`. Use a container created after ECI was enabled, because Docker warns that ECI does not protect containers created before the feature was turned on. That warning has a rollout consequence. Turning ECI on and leaving old containers in place gives a false sense of coverage. Docker's enablement steps say to stop and remove existing containers first, then select `Use Enhanced Container Isolation` under Settings and General, then apply and restart. Build that removal into the maintenance window rather than discovering it mid-upgrade.

Administrators enforcing ECI through Settings Management should confirm the setting still shows as enabled and locked after the update, and that new containers pick up the user namespace mapping without manual steps. Docker notes that existing installations must fully quit and relaunch Docker Desktop for ECI settings to take effect, and that restarting from the menu is not sufficient. If a pilot machine shows the policy but the `uid_map` output still shows the unmapped range, a full quit and relaunch is the first correction to try.

Finish with the workloads that prompted the upgrade. Run one build from a remote Git source if your team builds that way, pull one private image to exercise the credential helper, and start one sandbox tool under ECI if bubblewrap is part of your setup. Each check maps to a line in the release notes, so a failure tells you which change to investigate. Record the Desktop version, the Engine version, and the `uid_map` result in the change ticket. Those three facts close the loop between Docker's release note and the machine in front of you.

## Sources

- [Docker Desktop release notes](https://docs.docker.com/desktop/release-notes/), entry dated 15 December 2026, covering version 4.103, the ECI device node fix, bundled component versions, and the gradual rollout policy.
- [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/), for the `--disable-analytics` flag in 4.103 and later and the WSL 2.6 requirement for ECI.
- [Enable Enhanced Container Isolation](https://docs.docker.com/desktop/enterprise/hardened-desktop/enhanced-container-isolation/enable-eci), for the Business subscription requirement, container removal step, and the `uid_map` and runtime verification values.
- [Docker Engine version 29 release notes](https://docs.docker.com/engine/release-notes/29/#29102), for Engine 29.10.2 as bundled in Docker Desktop 4.103.
