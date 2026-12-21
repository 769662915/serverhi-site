---
title: "Backstage 1.58.0 Upgrade Guide: Auth and Logging Breaks"
description: "Backstage 1.58.0 breaks backend logging, OpenID tokens, and several build paths. What to fix before upgrading, and how to verify the portal after."
pubDate: 2026-12-22
coverImage: "./cover.webp"
coverImageAlt: "A platform engineer desk with a laptop showing a service catalog grid and a server rack behind glass, warm office light, no logos and no readable text."
category: "devops"
tags: ["DevOps", "Backstage", "platform engineering", "security"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "25 minutes"
prerequisites:
  - "A Backstage app you can build and deploy to a staging environment before production"
  - "Access to the auth backend configuration and any static OAuth clients that call Backstage APIs"
  - "A list of custom plugins, sign-in resolvers, and Winston transports or formats in your app"
osCompatibility:
  - "Node.js ^24.15.0 or ^26.13.0, the supported root range stated in the release notes"
  - "Any Linux host or container platform running a self-hosted Backstage backend"
---

Backstage 1.58.0 shipped on 15 December 2026, and it is a release to schedule rather than absorb through a routine dependency bump. The official [v1.58.0 release notes](https://github.com/backstage/backstage/releases/tag/v1.58.0) list breaking changes in backend logging, OpenID token handling, sign-in resolver schemas, the AWS ALB auth provider, library build entry points, the frontend build system, and the Kubernetes catalog locator. Security fixes for authentication, SCM integrations, Software Templates, TechDocs, and notifications ride along in the same release, so staying on an older line to avoid the breaking work also means staying behind on those fixes.

For a platform team, the practical question is ordering. Several changes fail at startup if the configuration is not updated first, which is the friendly kind of break. Others fail quietly: log lines lose their interpolated values, a Kubernetes cluster disappears from the catalog, or a client keeps sending the wrong token type and gets rejected only when it calls an API. This guide sorts the release into what to change before the upgrade, what to check in staging, and what can wait.

## How this guide was put together

Everything below comes from the project's own material: the [v1.58.0 release notes](https://github.com/backstage/backstage/releases/tag/v1.58.0) on GitHub and the [TechDocs permissions section of the official how-to guides](https://github.com/backstage/backstage/blob/master/docs/features/techdocs/how-to-guides.md#how-to-restrict-access-to-techdocs-using-permissions) that the release notes link to. Nothing here is a hands-on test result. Where the notes describe a startup failure, a renamed option, or a required configuration value, the guide repeats that behavior so you can check your own app against it.

You can verify each item the same way. Search your repository for the identifiers named in each section, such as `handleExceptions`, `lookupStrategy`, or a static client ID of `backstage`, and compare what you find with the release notes. After upgrading in staging, the checks at the end of this article cover sign-in, token use, catalog contents, and log output. If a claim here and the release notes ever disagree, the release notes win, and the version numbers in your `package.json` files are the record of what you actually deployed.

## Authentication changes that can lock people out

The OpenID change deserves first place in the upgrade plan. Authorization code exchanges now return a separate `id_token` whose audience is the client ID and whose nonce matches the authorization request. Clients calling Backstage APIs must use the `access_token`. An exchange without the `openid` scope no longer returns an ID token at all, and access tokens now carry a `client_id` claim that survives refresh.

The failure mode is a client that treats the ID token as an API credential. That pattern worked loosely before; after the upgrade it should be expected to fail, because the ID token is now scoped to the client that asked for it. Inventory anything that talks to Backstage APIs with a token from an authorization code flow, including internal scripts and other portals, and confirm each one sends the access token. Browser sign-in through the portal itself is the easy case. Machine clients with hand-rolled OAuth handling are where this break will surface.

One rename is mandatory before the upgrade starts. The static OAuth client ID `backstage` is now reserved. If a static client in your auth backend configuration uses that ID, rename it in the configuration and in the client application first, or the auth backend will fail to start. That is a hard stop, and it is better to meet it in a config review than in a failed deploy.

Two narrower auth changes follow the same pattern. Custom sign-in resolver factories must now supply option schemas that validate synchronously through Standard Schema and expose draft-07 metadata through Standard JSON Schema. Teams using Zod should move to `zod@^4.2.0` and import `z` from `zod`; the affected built-in auth providers also require Zod 4.2 or later. Existing resolver settings in `app-config.yaml` do not need to change, so the work sits in resolver code rather than configuration.

The `awsalb` auth provider now requires its `signer` option to contain the Amazon Resource Name of the Application Load Balancer that signs its tokens. Add that value before upgrading. A configuration without it fails at startup, and sign-in attempts signed by a different load balancer are rejected. If your portal sits behind an ALB and trusts its headers, this is a small config edit with a large blast radius when forgotten.

## Backend logging loses its Winston assumptions

The default backend and dynamic plugin loggers no longer depend directly on Winston. `DefaultRootLoggerService` and `DefaultRootAuditorService` replace the Winston-named classes, which remain available as deprecated aliases. Custom Winston 3 formats and transports are still supported, so an existing transport does not need to be rewritten on day one.

Two behaviors do change immediately. Printf-style interpolation through a logger's second argument is no longer supported, including with `format.splat()`. Values belong in the message itself, with structured metadata passed separately. Code that logs a format string and expects the logger to fill it in will now emit the raw placeholders, which quietly ruins log searches that depend on those values. A repository search for logger calls with `%s` or `%d` style placeholders is a worthwhile pre-upgrade chore.

Custom transports also lose their process-level side effects. The `handleExceptions` and `handleRejections` flags no longer install process handlers. Attach transports to the root logger to receive Backstage's exception logs, and configure crash reporting, flushing, and exit behavior explicitly. If your current setup relies on a transport to catch unhandled rejections and flush before exit, that responsibility moves into your own backend code in this release. Dynamic plugin production JSON logs now include timestamps, which is a smaller change, but worth telling whoever owns the log parser before the first deploy rather than after.

## Build and CLI changes for plugin authors

Frontend builds now run on Rspack 2. Production builds use the `production` Browserslist configuration, or the environment selected through `BROWSERSLIST_ENV`, including for CSS minification. Review your browser targets when upgrading, because a target list that was previously ignored in some path may now shape the bundle. In development proxy configuration, rename `path` to `context` and remove `logLevel`; the old options still work with warnings. End-to-end tests that look for the development error overlay need the new class name, `rspack-dev-server-client-overlay`, in place of the webpack one.

Library and plugin packages get a stricter entry point rule. Without an `exports` map, the CLI builds from `module`, then `main`, and falls back to `src/index.ts` only when both fields are absent. The build also clears `dist/` before reading source files. Move output paths into `publishConfig` and point the entry fields at source files, for example `"main": "src/index.tsx"`. Backend apps and CLI packages without an exports map still use `src/index.ts`, so the audit applies to libraries and plugins. A package whose `main` points at a built file in `dist/` is exactly the shape this change breaks, and it breaks at build time, where it is cheap to catch.

Three smaller tooling moves round out the section. The ESLint implementation moved from `@backstage/cli-module-lint` to `@backstage/cli-module-eslint`; projects on `@backstage/cli-defaults` receive it automatically, while teams installing CLI modules individually need to add the new package and keep the old one for the shared `repo run lint` target. The configuration factory now lives at `@backstage/cli-module-eslint/config/factory`, and `yarn fix` updates package `.eslintrc.js` files. The CLI Node.js transform hooks file was removed, so anything loading `@backstage/cli/config/nodeTransformHooks.mjs` through `module.register()` should load `@backstage/cli/config/nodeTransform.cjs` with `--require` instead, and drop `--no-require-module` if it is set. OpenAPI test utilities moved to a separate `@backstage/backend-openapi-test-utils` package, added as a development dependency where `wrapServer` is used.

Node.js support itself did not move. The supported root range remains `^24.15.0 || ^26.13.0`, as in v1.57.0, but packages now declare their engines when published, and strict package manager engine checks can reject unsupported versions that previously slipped through. Check the Node version in your build image against that range before blaming the release for an install failure.

## Catalog, Kubernetes, and connections

If you use the `catalog` cluster locator for Kubernetes, list the sources of your cluster definitions under `trustedLocations` before upgrading. That covers your own catalog files, entity providers, and processors. The locator ignores clusters from other locations and logs a warning naming the location, so a missed entry shows up as a missing cluster plus a log line, not a startup error. Clusters from the GKE entity provider and the AWS EKS processor need no configuration.

```yaml
kubernetes:
  clusterLocatorMethods:
    - type: catalog
      trustedLocations:
        - 'url:https://github.com/my-org/infra-catalog/*'
```

The `catalogRelation` locator now matches catalog-sourced clusters by their full entity reference. A component using a short `dependsOn` reference to a cluster in a different namespace needs the full form, such as `resource:default/prod`. Components and clusters sharing a namespace are unaffected, as are clusters that do not come from the catalog. Teams running Backstage as the portal layer over a GitOps setup, the arrangement covered in our [platform engineering overview](/posts/platform-engineering-internal-developer-platform-2026), should check cluster references alongside the trusted locations edit, since both changes touch how clusters appear in the portal.

Connections changed shape as well. URL-based connections in `@backstage/connections` now use `baseUrl` instead of `host`, in configuration and in returned connections, so explicit connection configuration needs a full HTTP or HTTPS URL. Legacy `integrations` configuration converts automatically, base URLs preserve installation context paths, and host matching includes non-default ports. AWS account-based connections are unchanged. Custom connection types replace `lookupStrategy` and `ConnectionLookupStrategy` with `getLookupIdentity`. The same release adds connection support for Argo CD, Datadog, Grafana, Jenkins, Jira, PagerDuty, Snyk, and SonarQube, which pairs naturally with the GitOps tooling in our [Argo CD 3.6.6 upgrade guide](/posts/argo-cd-3-6-6-helm-schema-ref-upgrade-2026).

## TechDocs permissions are opt-in, with sharp edges

TechDocs gains an experimental `techdocs.entity.read` permission. Setting `techdocs.experimentalTechdocsPermissions` requires both catalog entity access and documentation access, including for search results, and the `backstage.io/techdocs-visibility` annotation can mark restricted documentation for permission policies. The [official guide](https://github.com/backstage/backstage/blob/master/docs/features/techdocs/how-to-guides.md#how-to-restrict-access-to-techdocs-using-permissions) spells out the mechanics, and three of them matter for an upgrade plan.

First, the flag defaults to off, so upgrading alone does not change who can read documentation. Second, if your permission policy does not handle `techdocs.entity.read` and falls through to a default allow, enabling the flag changes nothing; the policy has to be written and tested before the flag goes on. Third, the checks run in the TechDocs backend, so documentation fetched directly from a storage bucket or CDN bypasses them entirely. Pointing `techdocs.storageUrl` at the backend endpoint keeps the checks; handing out public object storage URLs does not.

Search results follow the same flag, filtered against `techdocs.entity.read` at query time, with no index rebuild needed when you switch it on. The gate is all-or-nothing per entity, so restricting individual pages inside one documentation site is not supported. For most teams this feature is a follow-up project after the upgrade, not part of it. The upgrade task is simply to know the flag exists and leave it off until the policy work is done.

## Security fixes and the case for moving soon

The release includes security fixes in authentication, SCM integrations, Software Templates, TechDocs, and notifications, and the notes direct operators to upgrade the affected packages to the versions in this release. Auth0 profile caches are isolated by tenant and Cloudflare Access identity caches by token. Signing-key checks reject redirects and enforce response and timeout limits, and token verification warnings no longer log token contents. SCM URL readers reject traversal sequences in repository, owner, and reference components. Updating a catalog location now requires both `catalog.location.create` and `catalog.location.delete`, so grant both to anyone who maintains locations. Scaffolder fetches reject trees containing a `.git` directory, TechDocs publishers reject symbolic links that point outside the generated site, and the default notification email template escapes descriptions and links.

None of that requires action beyond taking the release and adjusting the one permission pair. It does set the tempo. A portal holds catalog data, template actions that can create repositories, and tokens for other systems, which puts it in the same patch-now category as the self-managed GitLab instance in our [GitLab 19.6.3 patch guide](/posts/gitlab-19-6-3-protected-branch-patch-2026). The breaking changes argue for staging time, not for delay.

## Upgrade order and verification

A workable sequence looks like this. Rename any static client using the ID `backstage`, add the ALB signer ARN if you use `awsalb`, and write the `trustedLocations` list before touching package versions, since those three items gate startup or catalog contents. Search the codebase for printf-style logger calls, `handleExceptions`, `lookupStrategy`, and plugin packages whose `main` points into `dist/`. Then upgrade in staging and work through the checks that match your deployment: sign in through each auth provider, call an API with a token from an authorization code flow and confirm the access token is the one being sent, open the Kubernetes tab for a catalog-sourced cluster, and read the backend logs for placeholder strings that should have been values.

Also confirm the mundane parts. The CLI credential store now uses `@napi-rs/keyring`, so Windows and Linux users run `backstage-cli auth login` again; logging out before the upgrade removes the old `keytar` entries. Catalog entity validation and template forms no longer require `'unsafe-eval'` in the Content Security Policy, which is a chance to tighten a header that many portals carry reluctantly. Embedded PostgreSQL is available for local development and tests, and generated apps use it instead of SQLite, which removes one common source of "works in CI, differs locally" drift for new setups.

Rollback deserves a sentence in the change ticket. Because several changes are configuration edits made before the upgrade, rolling back the packages without reverting those edits can leave a portal that starts but behaves differently, particularly around the reserved client ID and ALB signer. Keep the config changes in the same pull request as the version bump, or in a clearly linked one, so the pair can be reverted together. Record the version before, the version after, and the staging checks you ran. That record is what separates a planned platform upgrade from a dependency bump nobody remembers approving.
