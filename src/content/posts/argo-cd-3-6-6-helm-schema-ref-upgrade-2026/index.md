---
title: "Argo CD 3.6.6: Helm Schema $ref Fix and Upgrade Guide"
description: "Argo CD 3.6.6 ships Helm 4.3.3, which refuses external $ref in values.schema.json. Check your charts before upgrading from 3.6.4."
pubDate: 2026-12-11
coverImage: "./cover.webp"
coverImageAlt: "A Linux server rack beside a desk monitor showing a GitOps deployment pipeline with green sync status blocks."
category: "devops"
tags: ["DevOps", "GitOps", "Kubernetes", "CI/CD"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "15 minutes"
prerequisites:
  - "kubectl access to the cluster running Argo CD"
  - "A list of the Helm charts your Applications render"
osCompatibility:
  - "Any Linux distribution running Argo CD on Kubernetes"
---

Argo CD 3.6.6 was published on 10 December 2026, and the version number needs a short explanation before anything else. There is no 3.6.5 release to upgrade from or to. The project tagged 3.6.5, the release build failed, and 3.6.6 carries every change that was planned for it. If you run the 3.6 line, the move is from 3.6.4 straight to 3.6.6. The [full changelog between the two tags](https://github.com/argoproj/argo-cd/compare/v3.6.4...v3.6.6) lists 19 commits across 66 files.

Most of those commits are ordinary patch-release material. One of them deserves attention before you apply the new manifests. Argo CD bundles Helm for rendering charts, and this release moves that bundled Helm from 4.3.2 to 4.3.3. Helm 4.3.3 is a security release, and it changes how chart schema files are handled. Applications whose charts reference an external schema file will stop generating manifests after the upgrade, with an error that points at the chart rather than at Argo CD. This guide covers the skipped version, the Helm change and how to check your charts for it, the rest of the bug fixes, and the upgrade itself.

## Why there is no Argo CD 3.6.5

The release notes state the reason plainly. Version 3.6.5 was tagged but never published because its release build failed: the pinned Go base image was missing the `linux/ppc64le` platform. No container images, no CLI binaries, and no GitHub release exist for 3.6.5. Anyone searching for that version to pin it in a manifest or a Helm values file will find nothing to pin.

The fix in 3.6.6 is a repin of the `golang:1.27.5` base image to a digest that includes the `linux/ppc64le` platform, alongside an update of the Go toolchain group to v1.27.5. That is build plumbing, and it has no effect on a running cluster. It matters for one practical reason. Automation that watches for new Argo CD releases and opens a pull request per version may have a gap in its history, and a human reading the version sequence may wonder whether a release was pulled for a defect in the product. It was a packaging failure. The same pattern hit the older supported lines in the same week: 3.5.12 and 3.4.18 were published on 9 December, following unpublished 3.5.11 and 3.4.17 tags. If you run 3.5 or 3.4, your target patch versions are those two.

## The Helm 4.3.3 change you need to check first

Argo CD renders Helm charts with its bundled Helm binary, so a Helm behavior change becomes an Argo CD behavior change on upgrade. Helm 4.3.3 fixes [GHSA-93vf-7wpc-3qjq](https://github.com/helm/helm/security/advisories/GHSA-93vf-7wpc-3qjq), an advisory covering Helm 4.0.0 through 4.3.2 and Helm 3 up to 3.22.1. The problem sits in JSON Schema validation, which Helm runs by default during `install`, `upgrade`, `template`, and `lint`. When a chart ships a `values.schema.json` file, Helm resolves `$ref` references inside it using loaders for the `http`, `https`, and `file` schemes.

That resolution step is where the risk lived. A chart could point a `$ref` at a URL chosen by the chart author, and Helm would fetch it from the network position of the machine running Helm. Inside a cluster, that machine is the repo-server pod, which can often reach internal services that a chart author cannot. The advisory also describes memory exhaustion, because the HTTP loader read the response body with no size limit, and local file reading through `file://` references. The fetched content went to the schema parser rather than back to the chart author, so the advisory classifies the network side as limited blind SSRF. Even with that limit, a chart that can make your repo-server issue requests to internal addresses is a chart with more reach than it should have. There is a second, quieter problem: a remote schema is not covered by the chart version or its provenance signature, so the referenced file can change or disappear and break installs of an already published chart.

Helm 4.3.3 and 3.22.2 close this by denying external `$ref` resolution unconditionally. References to `http://`, `https://`, and `file://` targets fail closed. References within the same document, written as `#/...`, keep working. The Argo CD release notes carry a warning about the operational side of this fix: applications that render a chart with an external schema reference, including references inside subcharts, fail manifest generation with the error `external schema $ref resolution is not supported: <url>`.

Two ways out exist, and they are not equal. The proper fix is in the chart: inline the referenced definitions into `values.schema.json` so the schema is self-contained. If you consume a third-party chart, that means waiting for or requesting an updated chart release. The workaround available today is to set `spec.source.helm.skipSchemaValidation: true` on the Application. The release notes are explicit about the cost. That setting turns off all schema validation of the chart values. Helm offers no option that keeps validation running while allowing external references. Schema validation catches misspelled value names and wrong types before they reach the cluster, so switching it off for an application removes a real guardrail. Treat it as a temporary measure for the specific applications that break, and track the chart fix separately.

Checking whether you are affected takes a few minutes. Search the charts your applications use, including vendored subcharts, for schema files:

```bash
find . -name values.schema.json -print
grep -rn '"$ref"' --include=values.schema.json .
```

Read every `$ref` value in the results. A value starting with `#/` is a same-document reference and is fine. A value starting with `http://`, `https://`, or `file://` will fail under Helm 4.3.3. The Helm advisory suggests two more things to treat as suspicious while you are in these files: a `$id` set to an absolute URL, and a `$schema` value that is not a standard `json-schema.org` schema URL. If you render charts in CI with a standalone Helm binary, the same check applies there, and the equivalent workaround flag is `--skip-schema-validation` on `install`, `upgrade`, `template`, and `lint`. Our earlier piece on [Helm chart practices](/posts/kubernetes-helm-chart-best-practices/) covers chart hygiene more broadly, and schema files belong on that checklist now.

## The rest of the 3.6.6 fixes

Nine bug fixes ride along with the Helm update. A few of them address symptoms that operators actually notice.

The controller now rewrites unchanged cache keys after Redis loses its data. Argo CD uses Redis as a cache, and when that cache empties, for example after a Redis restart without persistence, stale key state could leave the controller working from an incomplete picture. A related fix refreshes TTLs when the two-level cache skips identical writes, which stops entries from expiring earlier than their content warrants. In the gitops-engine, `GetManagedLiveObjs` no longer copies the whole cluster cache, a change aimed at memory and CPU use on large clusters.

ApplicationSets get a fix for negative `maxUpdate` values: the controller now admits one application instead of stalling. If you use progressive syncs with a percentage-based `maxUpdate` that computes to a negative number on a small set, this is the fix that unblocks the rollout. Health assessment gets a grace window for transient HPA metric failures, so a HorizontalPodAutoscaler whose metrics briefly fail to read does not flap the application health status.

Two fixes touch Helm and project handling. Helm now uses the configured proxy for Azure ACR workload identity authentication, which matters in environments where registry traffic must go through a proxy. Negated namespaces are now applied to project destinations selected by name, tightening AppProject destination checks for projects that exclude namespaces with a negation pattern. The web UI also receives two corrections: it passes the application project when loading repository revisions and Helm charts, and it re-renders on navigation that changes only the query string.

None of these change configuration formats. Under the project's [versioning rules](https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/overview/), a patch release introduces no breaking changes, and upgrading within the 3.6 line needs no special instructions. The Helm schema behavior is the exception in practice, and it comes from the bundled dependency rather than from Argo CD itself.

## Upgrading to 3.6.6

Before applying anything, run the schema check above against the charts your applications render, and note which applications, if any, need the `skipSchemaValidation` workaround or a chart update first. Check your current version so the change is recorded:

```bash
argocd version
kubectl -n argocd get pods
```

The upstream manifests for this release install with server-side apply. For a standard install:

```bash
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.6/manifests/install.yaml
```

For a high-availability install, use the HA manifest set instead:

```bash
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.6/manifests/ha/install.yaml
```

The `--server-side --force-conflicts` flags are required because some Argo CD CRDs exceed the size limit for client-side apply. The upgrading documentation also recommends applying the whole manifest set even when a release only changes images, since manifest changes can carry parameter modifications that an image-only bump would miss. If you install through the community Helm chart, the chart version and the Argo CD version are different numbers, so check the chart changelog for the release that ships Argo CD 3.6.6 rather than guessing. If you manage Argo CD itself through Argo CD, which our [GitOps setup guide](/posts/argocd-gitops-kubernetes-setup-guide-2026/) walks through, the upgrade is a version pin change in the repository that defines the Argo CD application, followed by a sync you watch closely.

After the rollout, confirm the new version is running and that applications still generate manifests:

```bash
kubectl -n argocd rollout status deployment/argocd-server
argocd version
argocd app list
```

Pay attention to applications in an error state after the upgrade. A manifest generation error naming an external schema `$ref` is the Helm change surfacing, and the fix is the chart update or the temporary `skipSchemaValidation` setting described earlier. All Argo CD container images are signed with cosign, and provenance is generated for images and CLI binaries that meet the SLSA Level 3 specification, so teams that verify signatures can check the new images the same way they checked the old ones. Readers who want the wider context of running Argo CD alongside Terraform can compare notes with our [GitOps practical guide](/posts/gitops-argocd-terraform-practical-guide-2026/).

## Method and sources

This article is based on vendor documentation and release material, with no test installation performed for it. The version facts, the skipped 3.6.5 explanation, the Helm warning, and the bug fix list come from the Argo CD 3.6.6 release notes and the linked tag comparison. The security details come from the Helm advisory GHSA-93vf-7wpc-3qjq. The install commands and versioning rules come from the Argo CD upgrading documentation. You can verify each claim yourself: open the tag comparison to see the commit list, read the advisory for the affected Helm ranges, and run the `grep` search over your own charts to see whether any schema file references an external URL. That last check is the one that decides whether this patch release is a routine apply for your cluster or a small project involving chart updates first.
