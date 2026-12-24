---
title: "containerd 2.4.4 Patches Checkpoint and Pull Flaws"
description: "containerd 2.4.4, 2.3.9, and 2.0.15 fix three CVEs in checkpoint restore and image pulls. Which hosts are exposed, and how to verify the upgrade."
pubDate: 2026-12-25
coverImage: "./cover.webp"
coverImageAlt: "Stacked shipping containers beside a server rack with a padlock on the workbench, warm side light, no readable text"
category: "docker"
tags: ["containerd", "containers", "security", "CVE", "patch management"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "15 minutes"
prerequisites:
  - "Shell access to a Linux host or Kubernetes node running containerd, with permission to update the runtime package"
  - "A maintenance window for restarting containerd on each node or host"
  - "An inventory of which registries your nodes pull from, including private mirrors"
osCompatibility:
  - "Linux hosts running containerd 2.0, 2.3, or 2.4"
  - "Kubernetes nodes using containerd through the CRI plugin"
---

containerd shipped three patch releases on 22 December 2026: [2.4.4](https://github.com/containerd/containerd/releases/tag/v2.4.4), 2.3.9, and 2.0.15. Each one fixes the same three security issues, tracked as CVE-2026-156993, CVE-2026-156994, and CVE-2026-53490. The three flaws sit in different parts of the daemon, and they do not expose every installation in the same way. One affects checkpoint restore through the `ctr` command line tool and standalone client integrations. The other two affect image pulls, which puts ordinary Kubernetes nodes in scope.

That split is the useful way to plan the upgrade. A cluster operator who only runs containerd under Kubernetes can skip the checkpoint question and go straight to pull behavior. A team that restores containers from checkpoint images with its own tooling has an extra inventory job, because the advisory warns that containers already restored from untrusted checkpoints may need to be recreated. This guide works through each flaw, the fixed version for each branch, and the checks that confirm what a host runs after the update.

## How this guide was put together

Everything below comes from the containerd project's own publications: the [v2.4.4 release notes](https://github.com/containerd/containerd/releases/tag/v2.4.4) and the three advisories, [GHSA-mg9q-2m7w-vv47](https://github.com/containerd/containerd/security/advisories/GHSA-mg9q-2m7w-vv47) for the checkpoint issue, [GHSA-pg7v-24wh-2qrv](https://github.com/containerd/containerd/security/advisories/GHSA-pg7v-24wh-2qrv) for the unpacking issue, and [GHSA-f8w3-6xjc-xvf6](https://github.com/containerd/containerd/security/advisories/GHSA-f8w3-6xjc-xvf6) for the pull destination issue. Severity labels follow the advisories. No test host was upgraded for this piece, and nothing here is a measured result. Where an advisory describes impact in general terms, this guide stays at that level and covers versions, configuration, and verification.

You can check your own exposure with a few commands before scheduling anything:

```bash
containerd --version
ctr version
kubectl get nodes -o wide
runc --version
```

The first two report the daemon and client versions on a host. The kubectl output includes a container runtime column for each node, which is the fastest way to see how many nodes still run an older build. The runc check matters because 2.4.4 also updates the bundled runc binary, covered near the end of this guide.

## The fixed versions, by branch

All three advisories name the same fixed releases. If you run the 2.4 branch, the target is 2.4.4. On 2.3, the target is 2.3.9. On the 2.0 long-term support branch, the target is 2.0.15. Staying on your current branch is enough; none of the fixes requires a minor-version jump.

The affected ranges differ slightly per flaw. The checkpoint issue and the pull destination issue cover 2.0.0 up to before 2.0.15, 2.3.0 up to before 2.3.9, and 2.4.0 up to before 2.4.4. The unpacking issue starts later, at 2.0.13 on the 2.0 branch and 2.3.6 on the 2.3 branch, with the same upper bounds. In practice the distinction rarely changes the decision, since one update closes all three. It does matter for audit records. A host on 2.3.5 was never exposed to the unpacking flaw, and a compliance report can say so accurately.

Hosts on older branches such as 1.7, 2.1, or 2.2 have no fixed release in this round. Those lines are outside the project's supported set, so the path forward is a branch upgrade rather than a patch. That is a larger change, with configuration format differences to review, and it deserves its own maintenance plan instead of being folded into a patch window.

## CVE-2026-156993: checkpoint restore trusted the checkpoint

The highest-rated flaw, CVE-2026-156993, carries a High severity label. When containerd restores a container from a checkpoint image, the checkpoint metadata can carry runtime path specifications. Older versions trusted those paths instead of restricting execution to registered runtime names. A crafted checkpoint could therefore make containerd run an arbitrary host binary with daemon privileges during restore.

The scope is narrower than the headline. The advisory states that Kubernetes deployments using the CRI plugin are not affected, because the CRI service does not consume runtime configurations from checkpoint metadata. The exposed paths are standalone containerd client integrations and the `ctr` CLI when they restore runtime settings from untrusted checkpoint images. If your only contact with containerd is through Kubernetes, this CVE is not your problem. If you run a platform that snapshots and restores containers, or a tool that accepts checkpoint images from tenants or external sources, it is the first item to close.

Two actions follow. Update to the fixed release for your branch, and review what you have already restored. The advisory notes that recreating existing containers restored from untrusted checkpoints may be necessary to remove persisted runtime configurations. That second step is easy to miss, because the upgrade alone does not clean up configuration that a bad restore already wrote. Until the update lands, the workaround is to restore only from trusted checkpoint images, and for client API users, to specify the container runtime explicitly instead of taking it from checkpoint metadata.

## CVE-2026-156994: repetitive manifests could exhaust node memory

The second flaw, CVE-2026-156994, is rated Moderate and applies to Kubernetes nodes directly. containerd did not enforce concurrency limits when unpacking images that contain multiple manifests sharing a configuration. Pulling an image built with repetitive manifests could spawn an unbounded number of goroutines and consume excessive host memory. The advisory spells out the cluster consequence: resource exhaustion on a node can starve co-located components such as the kubelet and delay or block pod startup.

The trigger is an untrusted image, so exposure depends on who can get an image pulled onto your nodes. A cluster that only runs images from a controlled internal registry, with admission policy enforcing that, has a smaller window. A multi-tenant cluster where tenants can reference arbitrary public images has a larger one. The advisory workaround matches that reading: restrict pod images to trusted registries with admission controllers. That control is worth having regardless, and it buys time if node upgrades have to wait for a maintenance window.

For the upgrade itself, plan node by node. Restarting containerd on a Kubernetes node is a routine operation, but it still belongs in a window where pods can be drained or rescheduled according to your cluster policy. After each node returns, confirm the runtime version in the node listing and watch pod startup on that node before moving to the next one.

## CVE-2026-53490: image pulls now check where requests go

The third flaw, CVE-2026-53490, is rated Low, and its fix changes default behavior in a way operators should test. During an image pull, containerd follows URLs supplied by the registry or the image manifest: redirects, token realms, and layer locations. Older versions did not validate where those URLs pointed. An untrusted registry could steer a node into sending requests to internal or node-only endpoints, and if such an endpoint returned a token, containerd could send that value back to the registry.

The advisory also bounds the impact. These requests carry no custom headers, so an endpoint protected by a session header, such as a cloud metadata service using IMDSv2, does not hand over a usable credential this way. Exposure needs a reachable endpoint that answers without separate credentials or custom headers and returns a standalone token. That is a specific configuration, which is why the rating is Low. Node-local token services and internal proxies without authentication are the setups to look for.

The fix integrates a new library, `github.com/containerd/callscreen`, and turns on a destination policy by default across the daemon transfer service, local CRI image pulls, `ctr`, and `containerd-stress`. For each pull or push, the policy classifies the first responding IP address, usually the registry or a configured mirror, records the URL scheme, and then restricts subsequent requests to public IP addresses or the same address class. It also refuses to downgrade from https to http along the way.

That default can surprise private infrastructure. A public registry that redirects layer downloads to a private address range will now fail. A mirror setup that starts on https and hands off to an http endpoint will fail too. Before a wide rollout, pull your standard images through your standard mirrors on one staging node and confirm the pulls still complete. If a legitimate setup breaks, the advisory documents two opt-out settings. Setting `enforce_destination_policy = false` under `[plugins."io.containerd.transfer.v1.local"]` covers daemon transfer-service operations, including CRI transfer-service pulls. Setting `enforce_local_pull_destination_policy = false` under `[plugins."io.containerd.cri.v1.images"]` covers local CRI pulls. Treat an opt-out as a temporary measure with a note explaining which internal endpoint needs it, because it reopens the behavior the fix closes.

The workarounds listed in the advisory remain good practice after the upgrade. Admission control over which registries tenants may reference, egress rules that block sensitive internal and metadata endpoints, policy enforcement on any outbound proxy, session headers on metadata services, and authentication on node-local token services all reduce the value of a hostile registry. Our earlier guide to [Docker 29.10.2 and its BuildKit cache poisoning fix](/posts/docker-29-10-2-buildkit-cache-poisoning-2026) covers the build side of the same trust question.

## The rest of the 2.4.4 release

The security fixes headline the release, and the remaining changes are worth a quick scan before upgrading. A data race across concurrent image pulls is fixed for configurations still using the deprecated `registry.mirrors` setting, with HTTP connections reused properly in that path. Configured `pod_annotations` and sandbox annotations are now passed to the sandbox controller, which matters if you rely on annotations reaching the sandbox and noticed them missing. A `sync_fs` unpack option was added to the transfer plugin. Default `conf.d` imports are loaded again, and config dump and migrate report missing import files instead of passing over them. Shim cleanup no longer leaks shim processes and containers.

One line deserves a second look. The 2.4.4 notes say the bundled runc binary was updated to v1.6.1, citing CVE-2026-133553. Readers of our [runc and crun tmpcopyup guide](/posts/runc-crun-tmpcopyup-shared-volume-fix-2026) will recognize that CVE number from the crun side of that story, while runc 1.6.1 itself fixes CVE-2026-151720. The practical point stands either way: if you install runc separately from containerd, check `runc --version` on its own and update it through its own channel. A containerd upgrade does not refresh a standalone runc package.

## A short upgrade checklist

Start with inventory. Record the containerd version on every host and node, the branch each one follows, and whether anything restores containers from checkpoint images outside Kubernetes. That last answer decides whether the checkpoint cleanup step applies to you.

Then test on one node. Update the package, restart containerd, and pull the images your workloads actually use, including anything served by a private mirror or an internal registry with redirects. Confirm pods start and the node reports the new runtime version. If pulls fail with destination errors, read the error against the policy rules before reaching for the opt-out settings; a mirror that redirects across address classes is a configuration finding, not just an upgrade obstacle.

Roll out branch by branch, keeping each host on its current minor line: 2.0 hosts to 2.0.15, 2.3 hosts to 2.3.9, 2.4 hosts to 2.4.4. Hosts on unsupported branches get a separate upgrade plan. After the rollout, re-run the version checks and keep the output with your change record. For clusters, the node listing gives you the same evidence in one place.

Finally, revisit the controls the advisories recommend as workarounds. Registry admission policy, egress rules for metadata endpoints, and authentication on node-local services are cheap to keep and they cover the next pull-side flaw as well. The December control-plane patch round, covered in our [Kubernetes CVE guide](/posts/kubernetes-cve-2026-124275-126533-patch-guide-2026), made a similar point from the API server side: version numbers close known holes, and the surrounding policy decides how much a new one can reach.
