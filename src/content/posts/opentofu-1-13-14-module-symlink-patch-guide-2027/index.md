---
title: "OpenTofu 1.13.14 Closes Module Symlink Bypass"
description: "OpenTofu 1.13.14 and 1.12.16 fix GHSA-9jm2-7fph-28cr, a symlink bypass in module installation. Check every tofu binary in CI and pin module sources."
pubDate: 2027-01-03
coverImage: "./cover.webp"
coverImageAlt: "A server room desk with a monitor showing stacked infrastructure module blocks and a padlock, beside a rack of blinking servers."
category: "devops"
tags: ["DevOps", "CI/CD", "security", "patch management", "supply chain"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "12 minutes"
prerequisites:
  - "OpenTofu installed locally or in CI"
  - "A list of the pipelines that run tofu init"
osCompatibility:
  - "Any Linux distribution running OpenTofu"
---

OpenTofu 1.13.14 was published on 28 December 2026, and its release notes contain a single item: it resolves [GHSA-9jm2-7fph-28cr](https://github.com/opentofu/opentofu/security/advisories/GHSA-9jm2-7fph-28cr). The 1.12 line received the same fix as 1.12.16 on the same day. If your team patched promptly during December and landed on 1.13.13 or 1.12.15, that work is not finished. Those versions are the ones this advisory bypasses.

The short version for operators is simple. Upgrade every `tofu` binary that runs `tofu init` against third-party modules, including the copies hiding in CI images and pull request checks. Then pin module sources so a future module release cannot change under you without a visible diff. This guide explains what the three December advisories changed, how to find every OpenTofu installation you own, and which configuration fields make the upgrade stick.

## Three advisories in eleven days

The December sequence matters because each release looked complete at the time. The first advisory, [GHSA-6v8p-grxf-g7q5](https://github.com/opentofu/opentofu/security/advisories/GHSA-6v8p-grxf-g7q5), covered a flaw in module installation. During `tofu init`, a module fetched from a remote source could use filesystem functions while OpenTofu worked out where to fetch a child module from. Content from files on the machine running the command could end up inside a dynamically built source address, which sent that content to whoever controlled the address. The fix confined remote modules to files inside their own package during that early evaluation step, and it disabled the `fileset` function in that mode entirely.

A second advisory, GHSA-3mc8-9hxh-qf8w, followed about a week later. Researchers had found ways around the first set of guardrails using symbolic links and particular filesystem paths. OpenTofu closed some of those gaps in 1.13.13 and 1.12.15.

The third advisory is the one from 28 December. In the project's own words, a few paths were left unprotected after the second fix. The new release resolves every symlink while it parses a module source, so the original guardrails see the real target path and can block filesystem access that falls outside the scope allowed during early evaluation. The [v1.13.14 release page](https://github.com/opentofu/opentofu/releases/tag/v1.13.14) lists no other changes, which makes this an easy patch to schedule. There is no feature work mixed in and nothing to re-learn.

Our take on the pattern is worth stating plainly. Three fixes for one boundary in eleven days suggests the boundary was harder to draw than it first appeared. That is an argument for treating 1.13.14 as the floor, and also for adding the source pinning described below. A patch closes known paths. Pinning limits what a compromised or careless module release can do while you wait for the next patch.

## How early evaluation creates the exposure

Understanding the mechanism helps you judge where the risk actually sits. OpenTofu lets a `module` block compute the source address of a child module from expressions. The project calls this early evaluation, or static evaluation. It runs during `tofu init`, before the operator has had a chance to read the module code that was just downloaded.

Expressions in that mode can call built-in functions. Some of those functions read the local filesystem: `file`, `fileexists`, `fileset`, `filebase64`, `templatefile`, and the hash variants such as `filemd5` and `filesha256`. In a root module you wrote yourself, that behavior is ordinary and useful. In a module that arrived from a remote package minutes earlier, it means unreviewed code can read local files at install time and shape a network request around what it found.

The guardrails from the first advisory apply only where the risk lives. They cover modules that belong to a package installed from a remote source and fetched into the module cache during `tofu init`. The root module keeps its normal behavior, and so do child modules loaded from local paths relative to the root. Filesystem functions also behave normally outside early evaluation, for example during `tofu plan`. The advisory is explicit that operators still need to review external modules after `init` and before commands that act on them.

Two conditions have to hold for the flaw to matter. Your configuration must depend on a remote module, and someone hostile must control the content of that module package. Teams that only use modules written in-house, or third-party modules mirrored into sources they control, face a much smaller exposure. The advisory says those teams may reasonably rely on their publication controls. Everyone pulling public modules into CI should assume the conditions can occur, because a module maintainer account takeover is a known supply chain pattern across package ecosystems.

## Where OpenTofu runs without anyone noticing

The practical problem with patching OpenTofu is inventory. The binary on a developer laptop is easy to find. The copies inside automation are not, and automation is where `tofu init` runs with cloud credentials in the environment.

Start with the obvious places and work outward:

- CI workflow files that install OpenTofu through a setup action, a package manager, or a downloaded archive. The version is often pinned in a variable at the top of the file, which is good news for searching.
- Container images used as pipeline runners, especially images built months ago for a pull request automation tool. These freeze whatever `tofu` version was current on the build date.
- Pre-commit hooks and lint jobs that run `tofu validate` or `tofu init` on every pull request. A validation job feels harmless, yet it still installs modules.
- Version manager files such as `.tool-versions`, and `required_version` constraints inside `terraform` blocks across repositories.
- Atlantis-style servers and internal platform services that run plans on behalf of other teams. One stale binary there serves many repositories.

A repository-wide search catches most of these. From the root of your infrastructure monorepo, or across a directory of cloned repositories, the following searches surface the fields that decide which version runs:

```bash
grep -rn "required_version" --include="*.tf" .
grep -rn "tofu_version\|TOFU_VERSION\|opentofu" .github/ .gitlab-ci.yml 2>/dev/null
grep -rn "1\.13\.\|1\.12\." .tool-versions Dockerfile* 2>/dev/null
```

Adjust the paths to your layout. The point is to produce a list you can check off, because a patch campaign that relies on memory will miss the one image nobody has rebuilt since October.

## Checking and upgrading each installation

On any machine or runner where you have a shell, the version check is one command:

```bash
tofu version
```

The first line of output names the version. Anything below 1.13.14 on the 1.13 line needs the patch, and anything below 1.12.16 on the 1.12 line needs it too. If a system reports a 1.11 or older release, there is no patch on that line. The December fixes went to the two supported lines, so older installations need a minor version upgrade, with the changelog reading that implies. The 1.12 line is supported until 1 February 2027, which is close enough that teams still on it should plan the move to 1.13 during January rather than treating 1.12.16 as a resting place. The 1.13 line runs until 1 August 2027.

Upgrade through the same channel you installed from. Package manager installs update with the package manager, setup actions update by changing the pinned version input, and container images update by rebuilding with the new version and pushing a fresh tag. After each upgrade, run `tofu version` again in the same environment and record the output. A green pipeline run alone does not prove the new binary executed, since caches and image tags can quietly serve the old one.

Then make the floor explicit in configuration. A `required_version` constraint in each root module turns the patch level into something code review can see:

```hcl
terraform {
  required_version = ">= 1.13.14, < 1.14.0"
}
```

That constraint fails fast when an old binary picks up the configuration, which is the behavior you want. It also documents the decision for the next engineer who wonders why the floor sits at a patch release. Teams that manage state backends alongside this work may find our notes on [Terraform S3 state locking](/posts/terraform-remote-state-management) useful, since version floors and backend changes often land in the same maintenance window.

## Pinning module sources while you patch

The advisory includes a workaround for teams that cannot upgrade immediately, and it doubles as good permanent practice. Review the modules you depend on before running `tofu init`, and install them from source addresses that fix the contents with a checksum.

For Git sources, the `ref` argument should name a specific commit rather than a branch or a movable tag. The advisory notes that most Git repositories still rely on SHA-1, which has known weaknesses, so a commit pin is a strong practical control with a theoretical caveat. For OCI distribution sources, the `digest` argument selects a specific manifest checksum. Either way, the module content your pipeline installs changes only when someone edits the pin in a reviewed commit.

Pinning also changes the failure mode of a module compromise. Without a pin, a malicious module release reaches every pipeline on its next `init`. With a pin, it reaches nobody until a human bumps the reference, and that bump shows up as a diff a reviewer can question. Combined with the patched binary, you get two independent controls: the guardrails limit what module code can do during installation, and the pin limits which module code gets installed at all.

If your modules come from a public registry with version constraints, apply the same thinking to the version field. A loose constraint that floats to the newest release on every init gives away the review opportunity that pinning creates. Exact versions, bumped deliberately, cost a little maintenance and buy a clear audit trail. Our [GitOps guide with Argo CD and Terraform](/posts/gitops-argocd-terraform-practical-guide-2026) covers the wider pattern of keeping infrastructure changes reviewable in Git.

## Method and limits of this guide

This article is based on the OpenTofu project's own release page and security advisories, linked at each claim above. The editorial team did not run a vulnerable version against a crafted module, and nothing here is a measured result. The version numbers, dates, and fix descriptions come from the vendor material. The inventory and pinning steps are standard operational practice applied to those facts.

You can verify every load-bearing claim yourself in a few minutes. The release page shows the 28 December date and the single advisory item. The advisory text describes the symlink resolution fix and the workaround. On your own systems, `tofu version` settles which side of the patch line each installation sits on, and the searches above show where versions are pinned. If a claim in this guide and the advisory ever disagree, trust the advisory.

One limit deserves emphasis because the project states it directly. OpenTofu assumes you run `tofu init` in a directory whose contents you trust. The patch makes it safer to install remote dependencies and then inspect the local copies before running anything else. It does not make unreviewed module code safe to plan or apply. Review newly fetched packages after `init`, keep credentials out of jobs that only validate, and treat a module bump with the same attention as a dependency bump in application code. The December patch closes the known symlink paths. The habits around it decide how much the next advisory, whenever it comes, can hurt you.
