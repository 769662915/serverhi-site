---
title: "Kubernetes 1.38 kuberc Guide: Safer kubectl Defaults"
description: "kuberc is stable in Kubernetes 1.38. Set safer kubectl defaults, add aliases, and restrict credential plugins with DenyAll or an allowlist."
pubDate: 2026-12-28
coverImage: "./cover.webp"
coverImageAlt: "A workstation desk with a laptop, a small server rack behind glass, and a notebook with a checklist, warm office light, no logos and no readable text."
category: "devops"
tags: ["DevOps", "Kubernetes", "security", "automation"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "20 minutes"
prerequisites:
  - "kubectl v1.38 or later on the workstation you want to configure"
  - "A list of the credential plugins your kubeconfigs actually call, if any"
  - "A non-production context for the first delete and apply checks"
osCompatibility:
  - "Linux and macOS with kubectl v1.38 or later"
  - "Windows with kubectl v1.38 or later"
---

kubectl user preferences graduated to stable in Kubernetes 1.38, and the announcement landed on 21 December 2026. The feature is called kuberc. It gives each person a personal file for command aliases, default flag values, and a policy that controls which credential plugins kubectl may execute, as the [Kubernetes SIG CLI announcement](https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/) describes it.

The timing matters for a practical reason. A kubeconfig tells kubectl where clusters live and how to authenticate. Personal habits used to end up in shell aliases, wrapper scripts, or nowhere at all, which meant the same delete command behaved differently on every laptop. kuberc moves those habits into a file kubectl reads on every invocation. The [v1.38 release post](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/) lists kuberc among the twelve enhancements that reached Stable in this release, after Alpha in v1.33 and Beta in v1.34.

Nothing changes until you create the file. That opt-in design is the whole point, and it shapes the rollout advice below: start with the two recommended defaults, decide the credential plugin policy on purpose, and keep scripts explicit about the flags they depend on.

## How this guide was put together

This is a documentation-based guide. The facts come from the project's own material: the [21 December announcement](https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/), the [kuberc reference](https://kubernetes.io/docs/reference/kubectl/kuberc/), and the [task guide for configuring a kuberc file](https://kubernetes.io/docs/tasks/extend-kubectl/configure-kuberc/). The commands and YAML below follow those pages, with the ordering and the cautions arranged for a team rollout. No cluster was used to produce test results for this article, and no behavior claim here rests on a local experiment.

You can verify each step on your own machine. Check the client version first, generate or inspect the file with `kubectl kuberc view`, and compare the result against the reference. A client dry run confirms that defaults and aliases parse. It does not confirm that a credential plugin is allowed, because a dry run never authenticates. For that check, use a command that talks to a cluster you can afford to fail against, and add `-v=5` when the error message is too thin. If anything here disagrees with the reference, the reference wins.

## What stable changes, and where the file lives

Stable kuberc files use the `kubectl.config.k8s.io/v1` API version with `kind: Preference`. kubectl still reads `v1alpha1` and `v1beta1` files, and both formats are deprecated. Running any `kubectl kuberc set` command migrates an older file to the v1 format automatically, according to the reference. That migration deserves a quick read afterwards, especially in the allowlist, where the old `name` field was deprecated in v1.36 and is gone in v1. Entries there now use `command`.

On Linux and macOS the default location is `$HOME/.kube/kuberc`. On Windows it is `%USERPROFILE%\.kube\kuberc`. The `--kuberc` flag selects a different file, and so does the `KUBERC` environment variable. Selection follows that order, flag first, then the variable, then the default path. kubectl reads one file and does not merge preferences from several locations.

Two consequences follow from that design. Preferences apply no matter which kubeconfig or context you select, because kuberc does not switch by context. A default that suits a staging cluster will also be present when you point at production, so defaults belong on commands where the safer behavior is always welcome. Teams that need different behavior per workflow can keep separate files and select them with `--kuberc` or `KUBERC`.

The file holds preferences only. The reference is explicit that kuberc contains no cluster details, usernames, or passwords. Keep tokens and keys in the kubeconfig or in the provider plugin where they already live. An alias argument is a poor place for a secret, since the file is exactly the kind of thing people copy between machines and commit to a dotfiles repository.

## Start with the two recommended defaults

Run `kubectl version --client` and confirm v1.38 or later. Then run `kubectl kuberc view`. When no file exists, kubectl offers to generate one with the recommended options. Answering yes writes a file that makes `apply` use `--server-side` and `delete` use `--interactive`:

```yaml
apiVersion: kubectl.config.k8s.io/v1
kind: Preference
defaults:
  - command: apply
    options:
      - name: server-side
        default: "true"
  - command: delete
    options:
      - name: interactive
        default: "true"
```

Interactive delete asks for confirmation before removing a resource. Anyone who has deleted the wrong namespace from a tired terminal session understands the appeal, and the announcement frames kuberc as a way to adopt that protection without forcing a breaking change on every kubectl user. Server-side apply moves field merging to the API server and tracks which manager owns each field, which can surface conflicts that client-side apply would quietly absorb. Try that default against a non-production cluster before it becomes muscle memory, particularly where another controller also writes the same objects. Our [Kubernetes 1.38 pod resources guide](/posts/kubernetes-1-38-resource-management-pod-evictions-2026) covers the cluster-side half of this release; kuberc is the workstation half.

Defaults are defaults. A flag typed on the command line takes precedence, so `kubectl delete pod/test-pod --interactive=false` skips the prompt for that one invocation, and `--server-side=false` does the same for apply. Scripts should use that explicitness rather than rely on whatever file happens to sit on the machine. The task guide gives the same advice for automation: pass the options a job depends on, or disable kuberc for the invocation. An interactive delete default inside a pipeline is a job waiting for input that will never arrive.

When you add defaults of your own, use the long option name without dashes, such as `output` rather than `-o`. Each `default` value is a string, so quote values like `"true"` and `"10"`. An unquoted boolean is a common reason a hand-written file fails to load.

## Aliases worth keeping

An alias gives a frequent command a shorter name, with preset options and arguments. The announcement uses a small example:

```bash
kubectl kuberc set --section aliases --name gj --command get --option output=json
```

After that, `kubectl gj` runs `kubectl get` with JSON output as the default. Typing `-oyaml` on the line overrides it for that call. Alias names use letters only and must not collide with a built-in command name, which keeps terminal history readable for the next person.

Two fields handle arguments. `prependArgs` inserts arguments right after the command, which suits a resource shortcut: an alias named `getpods` with command `get`, prepended argument `pods`, and output `wide` expands to a wide pod listing, and you can still add a namespace or a selector when you run it. `appendArgs` adds arguments at the end, including after `--` for commands that pass arguments through.

One rule catches people. Defaults configured for a built-in command do not apply to its aliases. If your `get` default is wide output and your alias should also be wide, set the option on the alias itself. The task guide states this plainly, and it explains most cases where an alias behaves differently from the command it wraps.

Keep aliases boring. A shortcut that hides a namespace or a context makes a destructive command run somewhere the operator did not expect. Leave namespace and context explicit on delete, apply, and scale, and let aliases save keystrokes on reads. Teams using GitOps already accept this split between convenience and intent; the same thinking sits behind the workflow in our [Argo CD 3.6.6 upgrade guide](/posts/argo-cd-3-6-6-helm-schema-ref-upgrade-2026), where the repository states what should run and the tool applies it.

## The credential plugin policy is the security decision

Credential plugins are binaries kubectl executes to obtain credentials for a cluster. A kubeconfig names the executable in its user entry, and until the policy existed there was no way to restrict which binaries could run in that role. Anyone handed a kubeconfig from a pipeline, a ticket, or a colleague ran whatever that field named, with their own privileges. SIG CLI worked with SIG Auth on the policy so the person at the keyboard decides which helpers are acceptable.

There are three values for `credentialPluginPolicy`. `AllowAll` places no restriction on plugins and remains the default for backwards compatibility. An empty or missing policy behaves the same way, identical to Kubernetes versions before 1.35. `DenyAll` permits no exec plugins at all, and the announcement calls it the simplest and recommended option. `Allowlist` permits only binaries that match an entry in `credentialPluginAllowlist`.

```bash
kubectl kuberc set --section credentialplugin --policy DenyAll
```

Start there if you do not know whether your kubeconfigs call plugins. Then run a command that authenticates. If a plugin is required, kubectl fails and the error names what was blocked. Cross-check that name against your provider documentation before allowing it. Managed clusters usually depend on a provider helper, so the reference cautions against leaving `DenyAll` in place there; the expected end state for those environments is a short allowlist:

```yaml
credentialPluginPolicy: Allowlist
credentialPluginAllowlist:
  - command: my-trusted-credential-helper
  - command: /usr/local/bin/my-other-trusted-binary
```

Each entry uses `command`, given as a basename or a full path. A plugin runs when it matches at least one entry, either exactly or after both sides resolve to the same full path. Symlinks and shell globs are not resolved. If the allowlist names a symlink and the kubeconfig names the target, the plugin is refused until the target is listed too. Prefer full paths where your team installs helpers in a standard location, since a basename depends on each machine's `PATH`. Remember also that allowing a binary allows the whole binary. An entry for a cloud CLI permits that program, whatever subcommand the kubeconfig asks it to run.

The configuration errors are deliberate. Setting an allowlist while the policy is anything other than `Allowlist` is an error. So is an `Allowlist` policy with a missing or empty list, and an entry with every field empty. The reference explains the reasoning: a misspelled key should fail loudly instead of leaving someone believing they have an allowlist when they do not. Read those errors as the feature working.

This policy protects the workstation where the file sits. It does not change cluster RBAC, and a person who controls their own file can edit it or set `KUBERC=off`. Treat it as a guard against kubeconfigs of doubtful origin, which is a real exposure on shared jump hosts and CI runners where generated kubeconfigs arrive from automation. That client-side angle complements the control plane patching in our [Kubernetes CVE patch guide](/posts/kubernetes-cve-2026-124275-126533-patch-guide-2026).

## Rolling it out to a team

Version a reference kuberc in the same repository as your other workstation configuration, review changes in pull requests, and distribute it through the dotfiles or machine image pipeline you already use. People who need a local tweak edit their own copy. The team file should carry the two recommended defaults and a credential policy that matches how your clusters authenticate. Aliases can stay personal, since one engineer's shortcut is another's mystery command in a shared terminal recording.

Migrate older files deliberately. Run a `kubectl kuberc set` command, open the result, and confirm the apiVersion reads `kubectl.config.k8s.io/v1` and every allowlist entry uses `command`. Check for the deprecated `name` field by searching the file. Supplying both `name` and `command` in one entry was already an error in the beta format, because these are security-sensitive settings, and the field does not exist in v1 at all.

Editing from the command line has one habit to learn. When an entry for a command or alias already exists, `set` requires `--overwrite` to replace it, and replacing an entry means supplying every option you want to keep. Inspect the saved result with `kubectl kuberc view` rather than assuming the edit landed where you expected, especially when `--kuberc` points at a non-default file.

For scripts and CI, decide once and write it down. Either pass explicit flags for anything the job depends on, or run the job with kuberc disabled. `KUBERC=off kubectl ...` turns preferences off for one invocation, provided you do not also pass `--kuberc`. That comparison is also the fastest troubleshooting step when a command behaves differently on two machines: run it once with preferences and once without, then read the file that `kubectl kuberc view` reports.

## Troubleshooting the first week

Most early problems are mundane. The client is older than v1.38, so the stable format is not understood. The `KUBERC` variable points at a stale file from an earlier experiment, or is set to `off` in a shell profile. The YAML has an unquoted boolean, a short option name, or a duplicated top-level key. The task guide lists these checks in order: client version, selected file path, whether kuberc is disabled, then option names and string values.

Add `--v=5` to a command for diagnostics about how kubectl read the preference file. The announcement points to that verbosity level for the information this feature produces. When a credential plugin is refused, remember that a client dry run will not reproduce the failure, since it never authenticates. Use a real read against a cluster, read the error, and adjust the allowlist only for helpers your provider documents.

A last expectation to set: kuberc will not make a careless command safe. Interactive delete asks once, and a determined operator can still confirm the wrong target. Server-side apply reports ownership conflicts, and someone still has to resolve them. The value here is narrower and more durable. Safer behavior becomes the path of least resistance on every workstation, the list of programs a kubeconfig may launch becomes a reviewed decision, and both live in a small file a team can read in a minute. For a feature that spent three releases in Alpha and Beta, that is a sensible place to land.
