---
title: "OpenSSH 10.7 Patches Client Flaw, Changes Key Default"
description: "OpenSSH 10.7 fixes a remotely exploitable ssh client flaw and moves ssh-keygen to ECDSA P-384. Check your version, test multiplexing, and pin key types in scripts."
pubDate: 2026-12-31
coverImage: "./cover.webp"
coverImageAlt: "A brass house key and a padlock resting on a dark server rack shelf beside coiled network cables, warm side light, no readable text"
category: "security"
tags: ["SSH", "security", "Linux", "server hardening", "patch management"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "11 minutes"
prerequisites:
  - "Shell access to the Linux clients and servers where you manage SSH"
  - "Permission to check package versions and, when your distribution ships it, install the OpenSSH update"
  - "A test login path that does not depend on the connection you are about to change"
osCompatibility:
  - "Linux hosts and workstations running OpenSSH client or sshd"
  - "Hosts using Kerberos, ProxyJump, agent forwarding, or session multiplexing, for the checks in the later sections"
---

OpenSSH 10.7 arrived on 28 December 2026 with a security list long enough that the project changed its own release plan around it. The [official release notes](https://www.openssh.org/releasenotes.html) describe an unprecedented number of bug fixes, some with security impact, and put a scale on the work: more changes were committed in the two and a half months since 10.6 than in all of 2025. Many reports came from AI models or AI-assisted work, including Anthropic's OSS scanner, alongside community reporters.

For most administrators the practical question is narrower. Which of these fixes touches a normal server, which ones only matter in unusual setups, and what breaks when the update lands? Three security items sit at the top of the list by the project's own ranking. The rest, in its words, have limited impact, are hard to reach in practice, or need rare combinations of configuration and circumstance. Separately, `ssh-keygen` now creates a different kind of key by default, and that change will show up in scripts long before it shows up in any security audit.

## How this guide was put together

Everything below comes from published material: the [OpenSSH 10.7 release notes](https://www.openssh.org/releasenotes.html), the same announcement posted to [oss-security on 28 December](https://www.openwall.com/lists/oss-security/2026/12/28/5), and the [Linux Updates summary from 28 December](https://linuxupdates.org/article/openssh-10-7-released-security-fixes-default-key-change). No host was upgraded for this piece, and no claim here rests on a local test. Where a behavior is described, it is the behavior the release notes document.

You can check your own exposure in a minute. On each client and server you manage:

```bash
ssh -V
grep -R -E 'ControlMaster|ControlPath|ProxyJump|VerifyHostKeyDNS|KerberosAuthentication|GSSAPIAuthentication' ~/.ssh/config /etc/ssh/ssh_config /etc/ssh/sshd_config 2>/dev/null
grep -R 'ssh-keygen' ~/bin /usr/local/bin /etc/cron* 2>/dev/null | grep -v '\-t '
```

The first command gives the version. The second shows whether the configurations named in the top fixes are in use at all. The third finds scripts that call `ssh-keygen` without pinning a key type, which is where the default change will bite. A host running a distribution build may already carry some fixes under an older version number, so the distribution advisory for your release is the final word on any single machine. That was already the pattern with the [OpenSSH 10.6p2 fix for CVE-2026-123158](/posts/openssh-10-6p2-cve-2026-123158-alpine), where the package version mattered more than the upstream headline.

## The three fixes the project singles out

The first is a client bug, which reverses the usual direction of SSH worry. A remotely exploitable use-after-free sat in `ssh` when session multiplexing ran in the non-default `-O proxy` mode and the client connected to a trusted but hostile server (ANT-2026-RUCPB143). Six reporters are credited, Anthropic among them. If your automation never uses `-O proxy`, this specific flaw cannot reach you. If it does, a compromised or malicious server you connect to could attack the machine you connect from, and that machine usually holds the keys to everything else. Avoid that mode against hosts you do not fully trust until the update is in.

The second fix is in `sshd` and concerns Kerberos. Account authorisation through `krb5_kuserok` and the forwarded credential cache now use the principal returned by the KDC rather than the principal the client requested, on both the MIT Kerberos and Heimdal paths (ANT-2026-3F6XE4XU). The old behavior allowed a ticket substitution attack. The preconditions were steep: an on-path attacker between the server and its KDC, valid login credentials of the attacker's own, a KDC that canonicalises principals, and a server that accepts that canonicalisation. Steep preconditions are exactly why Kerberos estates should still care. Those environments run Kerberos because identity accuracy matters there, and a principal mismatch is an identity error even when the attack path is narrow.

The third item is a downgrade rather than a patch. In portable builds, the optional LDNS library for DNSSEC resolution was easy to misconfigure in a way that let a malicious resolver or on-path adversary forge `VerifyHostKeyDNS` trust and impersonate a host (ANT-2026-2R2XS44P). LDNS integration is now experimental. The old `--with-ldns` configure flag no longer enables it; builders who want it must pass `--with-experimental-ldns` and accept a build-time warning. Anyone compiling OpenSSH from source should check which flag their build recipe carries, because a silent change in what a flag does is the kind of thing that surfaces months later as a missing feature.

## Two more server fixes worth checking

Below the top three, two items deserve a look in specific estates. With MIT Kerberos, `KerberosAuthentication` now requires KDC verification against the host keytab (ANT-2026-5T79MXLL). Previously, a missing keytab or one lacking the server principal could allow login spoofing. After the update, that same broken keytab will cause Kerberos password logins to fail instead. That is the safer failure, and it will still generate a support ticket if nobody warned the team. Check the keytab before the package update arrives, while the fix is a configuration task rather than an outage.

The other item closes an algorithm bypass. A client advertising an older banner could trigger the `SSH_BUG_SIGTYPE` compatibility path and authenticate with RSA/SHA-1 even when `PubkeyAcceptedAlgorithms` disallowed it (ANT-2026-H3ABLIMM). Exploiting it required an RSA key already authorised for the user, so this was a policy bypass rather than an entry point. It matters for estates that tightened `PubkeyAcceptedAlgorithms` on paper and assumed the server enforced the list in every case. The compatibility workaround for pre-7.2 clients is gone, so very old clients may lose a path they were quietly using.

The remaining security list is long and mostly hardening: gaps in `@revoked` and `CheckHostIP` enforcement, a stack buffer overflow in `sftp` tab completion, terminal and log control-character injection, username timing oracles on some non-PAM systems, and caps on oversized inputs. None of these needs a separate project. Together they are the argument for taking the update promptly once your distribution ships it, rather than waiting for a feature release to force the issue.

## ssh-keygen now defaults to ECDSA P-384

Running `ssh-keygen` without a type flag now generates an ECDSA key over a 384-bit prime field, NIST P-384, where it previously generated Ed25519. Existing keys keep working. Nothing about logins changes until someone creates a new key and a script goes looking for `id_ed25519` and finds `id_ecdsa` instead, or a provisioning step uploads a key type a downstream system does not accept.

The release notes frame this as the project's initial response to growing uncertainty about classical cryptography, especially finite-field schemes and elliptic-curve cryptography in 256-bit prime fields. The same release adds composite post-quantum signatures combining ML-DSA-87 with ECDSA P-384 (`ssh-mldsa87-p384`, plus certificates), ES384 FIDO/U2F security keys with WebAuthn signature verification, and a default signature preference order that puts the post-quantum hybrids `ssh-mldsa44-ed25519` and `ssh-mldsa87-p384` first. Default non-post-quantum key exchange now prefers `ecdh-sha2-nistp384` and `ecdh-sha2-nistp521` ahead of `curve25519-sha256`.

Read together, the direction is consistent. Where post-quantum options exist, they go first. Where classical algorithms remain, the defaults move to larger margins. The deprecation notices point the same way: the next release disables finite-field Diffie-Hellman by default in the client (the server already does) and disables elliptic-curve Diffie-Hellman below 384 bits by default in the server. A future release begins removing compression support, starting with disabling it by default in the server, because the project says compression's integration with the SSH protocol has produced cryptographic vulnerabilities that do not look reliably fixable. Applications that need compression are advised to implement their own. The `scp -R` remote-to-remote copy flag, warning since 10.6, will eventually be ignored.

For script owners, the immediate task is small. Pin the key type wherever a script depends on it:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
```

Pinning keeps today's behavior explicit and makes a future decision to adopt P-384 or a post-quantum type a deliberate edit. Leaving the type unpinned means the next default change edits your provisioning for you.

## Changes that can break a working setup

A release this size carries incompatible changes, and several are easy to trip over in automation. The calculation of the `%C` and `%j` tokens changed, so existing `ControlPath` multiplexing sockets created by older releases will not match. Stale sockets should be cleared after updating, and odd multiplexing behavior in the first session after the upgrade is a reason to check there before debugging the network. A configured `KnownHostsCommand` that fails to parse or execute is now fatal, where it previously was not. Hostnames and usernames on the command line may no longer contain glob metacharacters such as `*` and `?`, although configuration files still permit them. Multi-component `ProxyJump` specifications may no longer contain shell metacharacters.

On the server side, `sftp-server` on Linux refuses to open files or directories on procfs by default, with a new `-O allow-procfs` option to re-enable it. Forwarded agents can no longer add FIDO keys or remove PKCS#11 providers by default. `PermitListen` now prevails over `GatewayPorts=yes`, which changes the outcome for configurations that set both and relied on the old precedence. Sessions forced to `internal-sftp` no longer execute `~/.ssh/rc` or `/etc/ssh/sshrc` even when `PermitUserRC` is enabled. Lines in `authorized_keys` and `authorized_principals` are capped at 256 KiB, usernames and certificate principals at 64 KiB, and `ssh-agent` holds at most 2,048 identities. Linux shadow password-inactivity expiry (`sp_inact`) is now enforced, and an off-by-one in `sp_expire` is fixed, so accounts expire on the exact date rather than the day after.

Most of these will pass unnoticed on a typical host. The ones with real breakage potential share a trait: they involve a configuration someone set deliberately, such as a jump-host chain, agent forwarding with FIDO keys, or a `KnownHostsCommand`. Those deserve a test login on one machine before the update rolls across a fleet. The same caution applied to the [sudo patch in USN-9928-1](/posts/usn-9928-1-sudo-patch-guide-2026), where the risk sat in defaults people had stopped looking at.

One naming detail will confuse version checks. Because of an oversight, the portable 10.7 release identifies itself as `10.7p2` instead of the usual `10.7p1`. The project released identical tarballs under both names, and the `V_10_7_P1` and `V_10_7_P2` tags point to the same commit. A scanner or inventory script that expects `10.7p1` and flags `10.7p2` as unknown is reporting a labeling quirk, and a host showing `10.7p2` has the release.

## What to do this week

Update through your distribution when it ships 10.7 or backports the fixes, and read its advisory rather than compiling from source for a head start. Distribution builds carry the integration work, and the announcement lists no CVE numbers or severity scores to triage by, which makes the vendor advisory the more useful document for scheduling. No exploitation was reported in the announcement.

While waiting, run the checks at the top of this guide. Note any use of `-O proxy` multiplexing, Kerberos authentication, `VerifyHostKeyDNS`, jump hosts, and agent forwarding, since those decide how urgent the update is and what to test afterward. Pin key types in scripts that call `ssh-keygen`. Look at whether SSH compression or old Diffie-Hellman groups are load-bearing for legacy equipment, because both are on a published path to being off by default.

The larger shift is cadence. The project says it will make more frequent releases for now, getting fixes to users quickly instead of batching them, because bugs found by AI tools are often independently rediscovered by other researchers, which suggests adversaries can find them too. Expect OpenSSH updates to arrive more often than the old rhythm, and plan patch windows that can absorb a security release without treating each one as an emergency. A team that checks versions, pins its key types, and tests its unusual configurations once will find the next few releases routine. That is the outcome this release is asking for.
