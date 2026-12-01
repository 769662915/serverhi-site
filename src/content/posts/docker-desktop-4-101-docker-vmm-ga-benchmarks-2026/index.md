---
title: "Docker Desktop 4.101: Docker VMM Is GA and Twice as Fast"
description: "Docker Desktop 4.101.0 makes Docker VMM generally available, with faster bind mounts, memory returned after jobs, kind 1.37 support, and a network CVE fix. Here is what changed and how to switch."
pubDate: 2026-12-02
coverImage: "./cover.webp"
coverImageAlt: "A laptop on a desk showing container windows beside a small server rack, with a whale-shaped paperweight in the foreground"
category: "docker"
tags: ["Docker", "Docker Desktop", "VMM", "virtualization", "containers", "2026"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: "intermediate"
estimatedTime: "12 minutes"
prerequisites:
  - "Docker Desktop installed on Mac, Windows, or Linux"
  - "Basic understanding of Docker containers"
osCompatibility: ["macOS", "Windows", "Linux"]
---

Docker Desktop 4.101.0 arrived on 30 November 2026, and its headline change is one many users have been waiting for since August: Docker VMM is now generally available. The virtualization layer that ran in beta for months is now the finished product, and Docker published benchmark numbers to go with it. Common real-world tasks run about twice as fast, and memory is returned to the host when containers finish.

The release carries more than the VMM graduation. It adds kind support for Kubernetes 1.37 clusters, a GPU device option on Windows, a fix for a network CVE, and a repair for the containerd image-store bug that hid containers and images after the 4.100 update. Docker Engine 29.10.1 rides along inside it. If you run Docker Desktop on a laptop, this is a release worth reading before you click update.

## What shipped in 4.101.0

The release notes for 30 November 2026 list Docker VMM general availability first, and the rest of the release follows from it. Component versions bundled in 4.101.0 are Docker Engine 29.10.1, Docker Compose v5.8.1, Docker Buildx v0.39.0, runc v1.5.3, Docker Agent v1.162.0, Docker Offload v0.7.76, and credential helpers v0.9.13.

Three additions stand out beside the VMM news. Kubernetes kind clusters at v1.37 and above now work with the v1beta4 config format. On Windows with the WSL 2 backend and an NVIDIA GPU, a new `nvidia.com/gpu` CDI device lets `docker run --device nvidia.com/gpu=all` and other CDI-based tools use the GPU. And CVE-2026-133304 is fixed: Docker Desktop now rejects new networks whose subnet overlaps its internal network, such as `192.168.0.0/16`, along with new containers given a fixed address inside it.

The fix list is long and practical. The one most users will notice is the repair for the 4.100 upgrade bug, where containers and images disappeared from view because the update switched the installation to the containerd image store. The images were hidden rather than deleted, and 4.101.0 restores them. Other fixes cover a kind cluster failing to come up after a restart under Enhanced Container Isolation, a runaway `/initd services` process eating a full CPU core, and Docker Desktop signing users out when a token refresh failed behind a WAF or proxy.

Releases roll out gradually, so 4.101.0 may not appear in your updater the same day it ships. Docker's release notes say the latest version typically becomes available within a week of the release date.

## From beta to general availability

Docker VMM is the virtual machine monitor under Docker Desktop. On Mac and Windows, Docker Desktop runs Linux containers inside a Linux virtual machine, and the VMM creates and manages that VM using the host operating system's virtualization tools. Until now it relied on third-party virtualization technology. Docker VMM replaces that layer with software Docker built itself, tuned for container workloads.

Readers of this site met Docker VMM in August, when it arrived as a beta you could switch to from Docker Desktop 4.86 onward. That earlier guide covered [how to switch to Docker VMM](/posts/docker-vmm-virtualization-engine-2026/) while it was still in preview. The GA release changes the status, not the switching steps, and it adds the part that was missing in August: measured performance figures.

The reason Docker built its own VMM comes down to control. With a third-party layer underneath, fixes and improvements depended on someone else's release schedule. Owning the full stack lets Docker tune file sharing, disk, and memory paths for containers directly, and fix problems in the layer underneath instead of waiting. The same virtualization technology now powers both Docker Desktop and Docker Sandboxes, so one layer covers both products on macOS, Windows, and Linux.

Nothing is forced on existing installs. If you already run Docker Desktop, you stay on your current backend. Docker VMM will gradually become the default for new installs, and the older backends stay supported: Apple's Virtualization framework on Mac, WSL 2 and Hyper-V on Windows, and QEMU on Linux. You can switch to Docker VMM and switch back the same way, and organizations can set the choice through Settings Management.

## The benchmark numbers

Docker's announcement post, published 1 December 2026, puts numbers on the improvement. The headline claim is that common real-world tasks run about twice as fast, with memory automatically reclaimed when containers finish. The detailed figures come from a specific test setup: a MacBook Pro with an M5 Max chip and a Dell XPS 15 with an Intel Core i9-13900H, each with the VM given 18 CPUs and 16 GiB of memory, running the PostHog open-source monorepo as the test project. Every figure is the median of repeated runs.

Bind mounts are where the gains are largest, because a bind mount is how a Compose service or a dev container sees your code. Searching a large codebase for the first time runs 2.6 times faster on Mac. On Windows the same search runs 19.5 times faster than WSL 2 and 7.0 times faster than Hyper-V. Checking out a second working copy with `git worktree add` runs 2.2 times faster on Mac, 6.8 times faster than WSL 2, and 3.7 times faster than Hyper-V on Windows.

| Check | Mac vs. Apple Virtualization | Windows vs. WSL 2 | Windows vs. Hyper-V |
| --- | --- | --- | --- |
| First codebase search | 2.6x | 19.5x | 7.0x |
| Second working copy checkout | 2.2x | 6.8x | 3.7x |
| Many small files and metadata | 2.3x | 4.6x | 6.4x |
| Mixed random reads and writes | 1.7x | 2.1x | 1.2x |
| Random reads from a large file | 1.4x | 3.2x | 4.6x |

The small-file figure matters for everyday development. Installing dependencies means creating, reading, and deleting thousands of tiny files, and that is what `npm install` into `node_modules` or `composer install` into `vendor/` looks like to the file system. Mixed random reads and writes cover builds and test runs that read the source tree and write output back into it, such as `tsc`, `jest`, `pytest`, or `go test`.

Disk speed inside the container improves too, though by less. Each container has its own writable layer on the VM disk for state that only processes inside the container need: database files, caches, logs, temp files, and image layers. Random reads from a large file run 1.4 times faster on Mac, 2.1 times faster than WSL 2, and 1.7 times faster than Hyper-V. Random writes run 1.5 times faster on Mac and 1.3 times faster than both Windows backends. Building an image that copies in a large source tree runs 1.2 times faster on Mac and against WSL 2, and about the same as Hyper-V.

These are Docker's numbers on Docker's hardware, and they deserve that label. The test machines are high-end laptops with 18 CPUs and 16 GiB assigned to the VM, and the PostHog monorepo is a large project. Your numbers will differ, especially on a smaller machine or a smaller codebase. The direction of the results is still useful: bind mounts gain the most, container disk gains less, and Windows gains more than Mac because the previous Windows backends had further to go.

## Memory gets returned after the job

Memory behavior is the second half of the GA story, and for many laptop users it matters more than raw speed. Docker Desktop usually runs in the background while you work, so memory held by its VM is memory your browser, IDE, and other tools cannot use.

Until now, how much memory the VM held depended on the backend. Some backends reserve a fixed amount up front and hold all of it whether containers use it or not. Others start small and grow as containers need more, but keep that memory after the work is done. Docker VMM keeps the grow-as-needed behavior and adds the missing piece: when containers finish, the memory goes back to the machine.

The Windows comparison makes the difference concrete. The Hyper-V backend reserves the VM's full memory allocation up front and holds it the whole time. The WSL 2 backend already reclaims memory, but it does not run a fully isolated VM. Docker VMM gives you WSL 2-style memory behavior with Hyper-V-style isolation, in a standalone VM that Docker creates and manages.

That combination matters for heavy jobs. A large image build, a test suite with its databases, or a local Kubernetes cluster can take the memory it needs while it runs, and the machine gets it back when the job finishes. On a laptop with 16 GiB of RAM, a VM holding several gigabytes after a build finished used to mean closing the browser or restarting Docker Desktop. With Docker VMM, that step should no longer be necessary.

## How to switch and check it worked

If you already read the [Docker VMM switch guide](/posts/docker-vmm-virtualization-engine-2026/) on this site, the steps are unchanged. Update Docker Desktop to 4.101.0 or later first. Then open Docker Desktop, go to Settings, then General, then Virtual Machine Options, and choose Docker VMM. Restart Docker Desktop when prompted. To go back, repeat the same steps and pick your previous backend.

After switching, confirm the version and the backend before you trust the change. The commands below run on the host, not inside a container, and they only read state:

```bash
docker version
docker info --format '{{.ServerVersion}}'
```

`docker version` shows the client and server versions, and the server line should read 29.10.1 after the 4.101.0 update. `docker info` prints the engine details for the running daemon. If you want a quick sense of the memory change, run a memory-heavy job, then watch the host memory figure in your system monitor after the job finishes. Docker Desktop holding close to its idle footprint again is the behavior the GA release promises.

A note on the containerd image store is worth keeping in mind if you updated to 4.100 first. If your containers and images vanished from the dashboard after that update, they were hidden, not deleted, because the update switched the image store. Updating to 4.101.0 restores them. The 4.100 release notes carried a manual workaround, turning the containerd image store setting off and back on, but the 4.101.0 fix makes that step unnecessary.

## The rest of 4.101.0

The VMM graduation gets the attention, but the rest of the release answers questions that have been open for weeks. The kind support for v1.37 clusters using the v1beta4 config format matters if you run local Kubernetes clusters for development, because kind tracks Kubernetes releases closely and the config format changed with it. The ECI fix for kind clusters failing after a restart belongs in the same category: local clusters that survive a Docker Desktop restart without manual repair.

The Windows GPU addition is narrower but useful. With the WSL 2 backend and an NVIDIA GPU, 4.101.0 adds an `nvidia.com/gpu` CDI device, so `docker run --device nvidia.com/gpu=all` and CDI-based tools can use the GPU. This is a WSL 2 backend feature rather than a Docker VMM feature, so check which backend you are on before expecting it to work.

CVE-2026-133304 is the security item in the release. Docker Desktop now rejects new networks whose subnet overlaps its internal network and new containers given a fixed address inside it. The release notes describe the fix in one sentence and give `192.168.0.0/16` as the example range. If you create custom Docker networks with fixed subnets, check them against the internal ranges after updating, and expect creation to fail where it used to succeed silently.

The bundled Engine 29.10.1 is the same release this site covered twice in the last week: first for the [local registry behavior change](/posts/docker-engine-29-10-local-registry-insecure-fix-2026/) in 29.10.0, then for the [docker cp read-only race fix](/posts/docker-29-10-1-cve-2026-135124-docker-cp-readonly-race/) in 29.10.1. Desktop 4.101.0 brings both of those engine changes to Desktop users in one update, so the registry and `docker cp` fixes arrive together with the VMM graduation.

## How this article was put together

No hands-on test was run for this article. Every version number, date, and benchmark figure comes from Docker's own pages, read on 2 December 2026: the [Docker VMM GA announcement](https://www.docker.com/blog/announcing-docker-vmm-ga/) on the Docker blog, published 1 December 2026, and the [Docker Desktop release notes](https://docs.docker.com/desktop/release-notes/) entry dated 30 November 2026. The benchmark figures are Docker's medians from repeated runs on the two machines named in the announcement, and the article repeats them as Docker's figures rather than as independent results.

You can check the comparison on your own machine. Docker published a reproduction guide linked from the announcement post, with step-by-step instructions for running representative checks yourself, including searching and checking out a large repository through a shared folder. The version commands in the previous section are the quickest check that the update landed: `docker version` should show Engine 29.10.1, and the Virtual Machine Options setting should list Docker VMM as the selected backend.

## Who should switch now

Switch now if you spend your day in a dev container or a Compose stack with a large codebase, especially on Windows, where the bind-mount gains are largest and the memory behavior changes the most. Switch now if you have been restarting Docker Desktop to reclaim memory after builds, or if the 4.100 update hid your images and you want the fix.

Wait if your current setup works and you depend on a specific backend behavior. The older backends remain supported, and Docker VMM becomes the default for new installs gradually rather than all at once. There is no deadline in the announcement for existing installs to move. A reasonable plan is to update to 4.101.0, stay on your current backend for a week, then switch to Docker VMM on a quiet day and run your normal workload through it. If a container behaves oddly, the switch back takes the same two clicks, and your images and volumes are untouched by the change.
