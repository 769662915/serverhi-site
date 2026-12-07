---
title: "Docker Desktop 4.102 Replaces Model Runner Flags"
description: "Docker Desktop 4.102, dated 7 December 2026, replaces five Model Runner memory flags with --load-mode and makes swarm init reject overlapping address pools."
pubDate: 2026-12-08
coverImage: "./cover.webp"
coverImageAlt: "A laptop beside stacked shipping containers and a small network switch on a workbench, lit by warm window light"
category: "docker"
tags: ["Docker", "Docker Desktop", "containers", "networking", "2026"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: "intermediate"
estimatedTime: "10 minutes"
prerequisites:
  - "Docker Desktop installed on Mac, Windows, or Linux"
  - "Familiarity with Docker Model Runner or swarm mode"
osCompatibility: ["macOS", "Windows", "Linux"]
---

Docker Desktop 4.102 is a small release with two changes that can break scripts. The entry dated 7 December 2026 in [Docker's release notes](https://docs.docker.com/desktop/release-notes/) says the llama.cpp runtime flags `--mmap`, `--no-mmap`, `--mlock`, `--direct-io`, and `--no-direct-io` in Docker Model Runner are replaced by a single `--load-mode` option. The same entry says `docker swarm init` now rejects default address pools that overlap Docker Desktop's internal network. Neither change will affect a plain `docker run` workflow. Both will affect people who wrote configuration files months ago and have not looked at them since.

The rest of the release is component updates and fixes. There is no new headline feature on the scale of the virtualization change covered in [our Docker Desktop 4.101 article](/posts/docker-desktop-4-101-docker-vmm-ga-benchmarks-2026/). That makes 4.102 easy to skip, and skipping it is fine for a week or two. The reason to read the notes before updating is the flag removal. A Compose file that passes `--mlock` through `runtime_flags` was valid last week. After this update, that spelling is gone.

## What shipped on 7 December

Docker lists the release by date rather than leading with a version banner, so the component list is the clearest record of what changed. Bundled versions in this release are Docker Offload v0.7.88, Docker Agent v1.167.0, the Docker Hardened Images CLI (`dhictl`) v1.0.0, Docker pass v0.4.0, Docker Desktop Build v0.41.0, NVIDIA Container Toolkit v1.20.2, and Docker Model Runner v1.2.10. The `dhictl` version number is worth a glance on its own. A tool that sat at v0.0.12 in the 19 November release reaching v1.0.0 suggests Docker now treats its interface as stable enough to script against, though the release notes do not spell out any compatibility promise.

The Kubernetes image used for kind clusters also moved. The notes list `docker/desktop-cloud-provider-kind:v0.9.1` as an update carrying the latest security fixes. If you run kind clusters through Docker Desktop, the image tag changing under you is normal, and it is also the sort of change that shows up in image pull logs and confuses people who pin digests. Check your pull policy before assuming a cluster broke for another reason.

Fixes in this release are narrow. Images attached to a message in Gordon can be viewed in full again. Step classifications in the build timing and cache charts were missing or wrong, and that is fixed. A backend log that went missing after upgrading to 4.98.0 is restored. Pinned Docker Desktop shortcuts no longer stay behind in the Windows taskbar after an uninstall. The error shown when WSL fails to create its virtual machine with an I/O device error is clearer than before. None of these need action from you. They do explain symptoms you may have already seen and blamed on your own setup.

## The --load-mode change in Model Runner

Docker Model Runner lets you pass parameters to the underlying inference engine as runtime flags, either in a Compose file or through `docker model configure`, as the [configuration documentation](https://docs.docker.com/ai/model-runner/configuration/) describes. Until now, memory behavior was controlled by separate boolean flags. The docs describe `--mlock` as locking the model in memory to prevent swapping, with a warning that it requires sufficient RAM. `--no-mmap` disables memory mapping and may improve performance on some systems. Those two flags, plus `--mmap`, `--direct-io`, and `--no-direct-io`, are the five spellings this release replaces with `--load-mode`.

Collapsing five booleans into one named mode is a sensible design. Boolean flags combine into states nobody intended. A config could ask for memory mapping off and direct I/O on at the same time, and the engine had to pick a winner silently. A single mode value forces the choice to be explicit, and it gives Docker room to add modes later without inventing a sixth flag. The cost lands on existing configuration. Any Compose file, shell script, or saved model configuration that names one of the old flags needs an edit before the model will start the way it did.

There is a catch for anyone writing that edit today. The configuration documentation still lists `--mlock` and `--no-mmap` in its table of common llama.cpp parameters, and it does not yet document the accepted values for `--load-mode`. That lag is common in the first days after a release, but it means you should not guess the value names from memory or copy them from a forum post. After updating, check the local help output for the model commands on your machine and read what your installed build accepts. The release notes establish that the old flags are replaced. They do not publish the new vocabulary, so the installed binary is the authority.

Saved configuration deserves a check as well. The docs say configuration set through `docker model configure` persists until the model is removed, and that setting a value of `-1` resets it to the default. A model you configured in October with `--mlock` still carries that setting. If the runtime rejects the old flag at load time, the failure will look like a model problem rather than a configuration problem. Listing your configured models and reviewing their runtime flags before the update takes a few minutes and saves a confusing debugging session afterward.

A practical search covers most of the risk. Grep your project directories for the five old flag names in Compose files and scripts:

While you are in those files, look at context size settings too. The configuration documentation puts the llama.cpp default context at 4096 tokens, and larger contexts use more memory on top of whatever the model weights already occupy. A machine that ran a model comfortably with memory mapping enabled may behave differently once the load mode changes, because the weights and the context compete for the same RAM. If a model starts swapping after the update, the context size is the first knob to turn down, and the docs note that each additional thousand tokens can require roughly 100 to 500 MB depending on the model. That range is wide, so treat it as a reason to measure on your hardware rather than as a prediction.

```bash
grep -rn -E -- '--(no-)?mmap|--mlock|--(no-)?direct-io' . --include='*.yml' --include='*.yaml' --include='*.sh'
```

Every hit is a place that needs the new spelling once you know the accepted values. Hits in documentation and comments can wait. Hits in `runtime_flags` blocks cannot.

## Swarm address pools get a guardrail

The second breaking change concerns networking. By default, swarm mode uses `10.0.0.0/8` as the address pool for overlay networks, and every network without an explicit subnet gets one allocated from that pool. You can set a custom pool at initialization time with `--default-addr-pool`, as the [swarm mode documentation](https://docs.docker.com/engine/swarm/swarm-mode/) explains, and the [CLI reference](https://docs.docker.com/reference/cli/docker/swarm/init/) lists the mask length flag with a default of 24. The pool is chosen when the swarm is created. Changing it later means recreating the swarm, which is why people copy an init command from a tutorial and reuse it for years.

Docker Desktop 4.102 adds a check at that moment. If the default address pool you pass to `docker swarm init` overlaps Docker Desktop's internal network, the command now rejects it. This follows the change in the previous release, where Docker Desktop started rejecting new networks whose subnet overlaps its internal network, such as `192.168.0.0/16`, along with containers given a fixed address inside it. That earlier change closed CVE-2026-133304. The swarm check extends the same boundary to overlay address pools, which were a remaining way to claim addresses the desktop VM reserves for itself.

For most readers this is a non-event, because the default `10.0.0.0/8` pool is accepted as before. It matters if your init command specifies a pool in the `192.168.0.0/16` range or another range that collides with the internal network. In that case the failure now happens at init time with a rejection, instead of later as strange routing behavior between containers and the host. Failing early is the better outcome. Pick a pool that does not overlap your LAN or the desktop internal range, and write down why you picked it, since the next person to recreate the swarm will need the same command.

Note the scope of the change. The release notes describe a Docker Desktop behavior. They do not announce a matching change for Docker Engine on a Linux server, where there is no desktop internal network to protect. If you run swarm on servers, your init commands keep working as they did. If you prototype swarm stacks on a laptop before deploying them, test the init command on the laptop after updating, because that is where the new rejection lives.

## How this article was put together

This is a document-based summary, and no installation was upgraded or benchmarked to produce it. Every version number, date, and behavior claim above comes from Docker's own pages: the release notes entry dated 7 December 2026, the Model Runner configuration documentation, the swarm mode documentation, and the `docker swarm init` CLI reference. Where the documentation lags the release, as it does for the accepted `--load-mode` values, the article says so instead of filling the gap.

You can verify each claim on your own machine in a few minutes. Compare the version shown in Docker Desktop against the release notes entry for 7 December. Search your Compose files for the five removed flag names with the grep command above. Read the help output for the model configuration commands to see which `--load-mode` values your build accepts. If you use swarm locally, run your usual init command in a throwaway context and confirm whether your address pool is accepted. Those checks settle whether this release touches your setup at all.

## Updating without surprises

Docker rolls releases out gradually, and the notes say updates typically become available within a week of the release date. If 4.102 has not appeared in your updater yet, that is expected rather than a problem with your install. Versions older than six months from the latest release are no longer available for download, which is worth remembering if your team standardizes on a pinned desktop version. Pinning buys stability, and it also sets a deadline.

A short order of operations keeps the update boring. First, grep for the old Model Runner flags and note where they appear. Second, check any saved model configuration you set through `docker model configure`. Third, if you initialize local swarms, confirm your address pool choice. Then update, and start one model and one stack to confirm both still behave. Readers who also run the engine directly may want the background in [our Docker 29.10.1 article](/posts/docker-29-10-1-cve-2026-135124-docker-cp-readonly-race/), since desktop and engine releases have been landing close together this month.

Docker Desktop 4.102 will not change how most people use containers day to day. Its value is in two guardrails: one mode flag where five booleans used to argue with each other, and an early rejection where an overlapping address pool used to fail later and stranger. Update when the rollout reaches you, after the grep.
