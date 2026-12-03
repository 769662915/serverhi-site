---
title: "TeamCity 2026.3 Upgrade Guide: AI Builds and Pipelines"
description: "TeamCity 2026.3 adds AI build agents, Pipeline timeouts, Redis-backed multinode caches, and automatic security patches. A Linux upgrade guide."
pubDate: 2026-12-04
coverImage: "./cover.webp"
coverImageAlt: "A Linux server rack in a dim room with a CI dashboard on a monitor showing green build pipelines."
category: "devops"
tags: ["DevOps", "CI/CD", "automation"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "20 minutes"
prerequisites:
  - "SSH or console access to the Linux host running TeamCity Server"
  - "Administrator access to the TeamCity web UI"
  - "A note of your TeamCity Data Directory path and database details"
osCompatibility:
  - "Ubuntu 22.04 LTS"
  - "Ubuntu 24.04 LTS"
  - "Debian 11 and 12"
  - "Any Linux distribution running TeamCity Server"
---

JetBrains announced TeamCity 2026.3 on 3 December 2026, and it is a release that changes how a self-hosted CI server is run day to day. The headline items are AI agents inside build steps, a Redis-backed cache for multinode setups, and automatic installation of security patches. Under those headlines sit Pipeline improvements that remove real friction: new build steps, execution timeouts, and build chains that finally follow a pull request branch without manual branch specifications. [The announcement](https://blog.jetbrains.com/teamcity/2026/12/teamcity-2026-3/) covers the full list, and the same feature set shipped in TeamCity Cloud build 278205 on 2 December, so on-premises and cloud users get the same changes at the same time.

This guide walks through the upgrade the way a server administrator would do it on Linux: what is new and worth the upgrade, what to check before touching anything, the upgrade itself through the automatic updater or by hand, and the checks to run once the server is back. Every claim about a feature or a procedure comes from JetBrains documentation, linked inline. Nothing here is presented as a tested result, because no test run was performed for this article. The method section at the end explains exactly what that means and how to verify each step yourself.

## What is new in TeamCity 2026.3

The release has four changes that matter most to a self-hosted server.

AI in builds is the first. A new AI Agents plugin, available on JetBrains Marketplace, lets a build step run Codex and Claude Code prompts as part of a regular build. The intended uses are practical rather than decorative: an agent analyses a failed build, summarises the changes in it, or drafts release notes. The plugin adds two pieces. An AI Provider connection stores credentials for OpenAI, Anthropic, LiteLLM, or JetBrains Air. Codex and Claude Code build features then pass those credentials to the agent when the step runs. TeamCity also reports how many tokens each build consumes, so the cost of AI-powered builds stays visible instead of turning up later on a provider invoice. If you run builds on shared agents, token reporting is the part to look at first, because it is what lets you put a number on a feature that otherwise bills by the token.

MCP brave mode becomes the default. Earlier releases added MCP tools that let AI agents interact with TeamCity. Three of those tools, `teamcity_pipeline_post`, `teamcity_pipeline_delete`, and `teamcity_rest_post`, can edit and remove existing entities, so they stayed disabled unless brave mode was explicitly switched on. Starting with 2026.3, brave mode is on by default and agents can use every available MCP tool without extra configuration. That is a deliberate trade-off, and JetBrains says so in the announcement: if you want to limit what agents can do, switch back to safe mode, or better, issue fine-grained access tokens that control exactly which operations are available. The token route is the one JetBrains recommends, and it is the right call for a server that holds production credentials. A default that grants write access deserves a conscious decision.

Pipelines keep maturing. Four build steps are now available by default: Docker, Docker Compose, PowerShell, and Python, joining the .NET steps from earlier releases. You can cap how long a Pipeline run or an individual job may take through the new Execution timeout setting in the Optimizations group, and Pipelines now respect the default build execution timeout in the server's global settings. The run results page shows extra tabs for a selected job: Performance monitor, Qodana, custom report tabs, Allure report, Maven build info, and Container info. All of them except Performance monitor appear only when the job did the matching work, so a job that ran in Docker shows Container info and a Maven job shows Maven build info. Maven steps in Pipelines can now use custom user settings, either from a file uploaded to a parent project's Maven settings or from a custom path. Two smaller additions round out the section: matrix builds accept a `teamcity.matrix.excludedCombinations` parameter to skip specific combinations, and a new "Do not skip in build chains" option stops a configuration from being skipped when only part of its chain runs.

Distributed caches arrive for multinode setups. You can now configure Redis-compatible caches that work alongside local node caches, letting nodes fetch the values they need faster instead of reading them from the database. The detail that matters for planning is the date attached to it: setting up a distributed cache will be a required step for all multinode setups starting with TeamCity 2027.2. If you run more than one node, 2026.3 is the release to start the Redis work in, because the next major release will not give you a choice.

Automatic security patch installation closes the list. Server administrators can now enable it so the most critical vulnerabilities are patched as soon as the fixes are available, without waiting for a maintenance window. The scope is narrower than the name suggests, and JetBrains is clear about it: fixes for minor and moderate vulnerabilities are not shipped as standalone security patches. Those still arrive bundled with regular bug-fix updates, which you install manually. The option also exists in 2026.2.2, so it is not new to 2026.3, but this is the release where most administrators will first see it. Automatic pull request branch propagation fixes a long-standing annoyance in the same area: a build chain on a pull request branch used to need that branch added to the branch specification of every configuration in the chain, or downstream builds fell back to the default branch. From 2026.3, TeamCity propagates the pull request branch from upstream builds to downstream ones automatically. It currently applies to GitHub VCS roots only, with other providers planned.

Maven 4 support and a reworked interface finish the release. Maven 4 brings subprojects and the declaration of multiple source directories in POM files. The build Overview tab now shows contextual sections such as Changes, Deployment, and Code coverage as collapsible panes with their own icons, the Tests pane switches between a flat list and a tree view, each test row links to its full run history, tests sort by failure order by default, and tests that failed across several builds carry an "in N builds" label. The diff viewer gains a side navigation bar, a difference counter, and keyboard shortcuts, and ticking "Ignore whitespace" no longer reloads the page.

## Why upgrade now

There is a security argument that does not depend on any of the new features. JetBrains released a critical security update for TeamCity, version 2026.1.3, fixing 21 vulnerabilities. The most severe was CVE-2026-132231, a remote code execution flaw scored at CVSS 9.9. Versions before 2026.1.3, including older builds in the 2025.11.x branch, were affected and had to move to 2026.1.3 or 2025.11.8. No exploitation in the wild had been confirmed when the update shipped, but a CVSS 9.9 remote code execution flaw in a CI server that holds source code and deployment credentials needs patching promptly. [The summary of the advisory](https://cybersixt.com/a/-A-O9lHV-S4bhEqn5MTSBt) lists the affected versions and the fix versions.

If your server is still on 2025.11 or an older 2026.1 build, the 2026.3 upgrade covers the security gap and the feature work in one maintenance window. If you are already on 2026.1.3 or 2026.2.x, the upgrade is a smaller decision, driven by the Pipeline improvements and the automatic patching option. Either way, the release is a major version jump in JetBrains numbering, and major version jumps have one rule that shapes the whole plan: you cannot downgrade with your data preserved.

## Before you upgrade

TeamCity supports upgrades from any previous version to a later one, and settings and data are preserved unless the upgrade notes say otherwise. The [upgrade documentation](https://www.jetbrains.com/help/teamcity/upgrading-teamcity-server-and-agents.html) still insists on four checks before a major upgrade, and each one exists because someone skipped it once.

Back up everything first. That means the TeamCity Data Directory, the database, and any supplementary data such as build artifacts stored outside the data directory. The backup is the only way back, because a major version upgrade cannot be rolled back by reinstalling the old version over the new one. If the upgrade fails, you restore the backup. Store the backup on a different disk from the server, and confirm the file is not empty before you continue. A backup you never checked may not restore when you need it.

Check your license. Open Administration and then Licenses, and confirm the maintenance period of your license keys has not elapsed. License checks only matter for major upgrades; bugfix releases inside the same `YYYY.MM` version do not need them. If the maintenance period has expired, the upgrade will stop at the license step, so find out now rather than during the window.

Read the upgrade notes for 2026.3. The announcement blog points to them for a reason: they list the breaking changes and the behaviour changes that the feature list leaves out. The [TeamCity Cloud changelog for build 278205](https://www.jetbrains.com/help/teamcity/cloud/what-s-new-in-teamcity-cloud.html) lists the same feature set with its ticket numbers, which is useful if you want to check whether a specific issue you hit was fixed.

Plan the agent side. Build agents update themselves when they reconnect to an upgraded server, so you do not need to touch each agent by hand. What you do need is a plan for the minutes when agents are reconnecting: builds queued during the upgrade wait, and builds running when the server stops are interrupted. Pick a window where that is acceptable, and tell the teams that use the server. A short note in advance saves more time than the upgrade itself.

Finally, note any customisation you made to the installation. If you changed Tomcat server settings or edited files inside the server installation directory, those changes live outside the data directory and will not survive a manual upgrade. Write them down now, while the old version is still running and you can look at them.

## Upgrade steps on Linux

JetBrains recommends the automatic update as the easiest and most reliable path, and for a standard Linux installation it is the right default. The manual path is there for servers where the automatic updater cannot run, for example when the server has no outbound network access to the JetBrains update servers.

The automatic update runs from the web UI. Open Administration, then Updates. The version updates section lists the major and minor versions available for your active license, newest first. Install only the topmost suggested version, since newer updates include the older ones. The server downloads the update, stops itself, applies it, and restarts. While it runs, the web UI is unavailable and running builds stop, so schedule it in the window you picked earlier. When the server comes back, open the Updates page again and confirm the version number reads 2026.3.

The manual path follows the sequence in the upgrade documentation. Stop the TeamCity server first, using whatever service manager you installed it with. On a systemd host that is usually a `systemctl stop` on your TeamCity unit; the unit name depends on how the server was installed, so use the name from your own setup rather than guessing. Back up the data directory and the database, then copy the backup off the host. Remove the files of the previous installation from the TeamCity Server Home directory and place the new version's files in the same location. Do not touch the TeamCity Data Directory or the database: those stay in place and are picked up by the new version. Reapply any customisation you noted earlier, such as Tomcat settings, because the fresh server files overwrite them. Start the server again and watch the log as it starts. The first start after a major upgrade runs database migrations, and that takes longer than a normal restart, so give it time before deciding something is wrong. Agents reconnect and update themselves once the server is up.

Whichever path you take, do not skip the backup step because the automatic updater looks easy. The updater can fail, and a failed automatic update leaves the same situation as a failed manual one: a server that needs its backup restored.

## After the upgrade

Five checks turn an upgrade that finished into an upgrade that worked.

Confirm the version. The server footer and the Administration pages show the build number. Compare it with the 2026.3 build you installed. Then open the Agents page and confirm every agent reconnected and shows the new version. An agent that stays offline after the upgrade usually needs its service restarted, and occasionally a manual agent reinstall when the automatic agent update fails.

Run one build end to end. Pick a build configuration that exercises the paths you care about: a checkout from your main VCS root, a Docker step if you use one, and a deployment step if the chain has one. A green run proves the server, the agents, and the VCS roots all survived the migration. A red run right after an upgrade is usually a configuration that referenced a path or a setting the new version moved, and the build log will say which one.

Switch on automatic security patches if you want them. The option is in the server administration settings. Remember the scope: it covers the most critical vulnerabilities as standalone patches. Minor and moderate fixes still come with regular bug-fix updates, so keep your habit of installing those. With the option on, the worst flaws get fixed without a maintenance window, while smaller fixes still wait for regular bug-fix updates.

Review the MCP setting. Brave mode is now the default, which means AI agents can use every MCP tool, including the three that edit and delete entities. If your server has an MCP endpoint exposed to agents, decide now whether that is what you want. The safer configuration is fine-grained access tokens that allow exactly the operations each agent needs. If you do not use MCP at all, confirm the endpoint is not reachable from where it should not be, and move on.

Plan the distributed cache if you run multinode. Redis-backed caches are optional in 2026.3 and required from 2027.2. Setting one up now means the next major upgrade is a routine one instead of a project. A single Redis instance on the same network as your nodes is enough to start with; the cache configuration lives in the server settings, and the documentation covers the connection details.

One more check belongs on the list if you use GitHub: run a build chain on a pull request branch and confirm the downstream builds follow the branch without the branch specification entries you used to maintain. If they fall back to the default branch, the VCS root is not a GitHub root, and the automatic propagation does not apply yet.

## How this guide was put together

No part of this guide comes from a test run. The feature descriptions come from JetBrains' [announcement post for TeamCity 2026.3](https://blog.jetbrains.com/teamcity/2026/12/teamcity-2026-3/) and the matching [TeamCity Cloud changelog](https://www.jetbrains.com/help/teamcity/cloud/what-s-new-in-teamcity-cloud.html). The upgrade procedure and the rules about backups, licences, and downgrades come from JetBrains' [upgrade documentation](https://www.jetbrains.com/help/teamcity/upgrading-teamcity-server-and-agents.html). The security figures for 2026.1.3 come from a secondary summary of JetBrains' advisory, and that is the limit of what this guide can claim.

You can verify every step yourself without trusting this article. The installed version and build number are visible in the TeamCity web UI. The automatic update path is on the Administration, Updates page, and the manual path is in the upgrade documentation linked above. The feature behaviour, such as execution timeouts and pull request branch propagation, can be checked directly in the UI after the upgrade: the settings exist where the announcement says they exist, or they do not. If a step in this guide does not match what you see on your server, follow the documentation for your exact version.

TeamCity 2026.3 is worth the maintenance window for most self-hosted servers. The Pipeline improvements remove daily friction, the automatic security patches close the worst flaws faster, and the upgrade itself is a routine one if the backup is done first. Do the backup, read the upgrade notes, and let the automatic updater do the work.

## Related reading

- [GitHub Actions Grew Three Knobs. August Showed Why You Need Them](/posts/github-actions-september-2026-updates/)
- [GitOps in 2026: A Practical Guide to Managing Infrastructure with ArgoCD and Terraform](/posts/gitops-argocd-terraform-practical-guide-2026/)
- [GitHub Actions pull_request_target Blocked by Default](/posts/github-actions-pull-request-target-default-policy/)
