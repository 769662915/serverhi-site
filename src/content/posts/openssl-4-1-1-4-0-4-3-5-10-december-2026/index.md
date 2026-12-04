---
title: "OpenSSL 4.1.1, 4.0.4, and 3.5.10 Patch Four Flaws"
description: "OpenSSL 4.1.1, 4.0.4, and 3.5.10 fix four flaws from the December 1, 2026 advisory. Three Moderate bugs affect 4.x only. Check your branch, then patch."
pubDate: 2026-12-05
coverImage: "./cover.webp"
coverImageAlt: "A server rack in a dim room with a single amber warning light on one unit, cool blue-grey tones, no logos and no readable text."
category: "security"
tags: ["OpenSSL", "CVE", "security", "Linux", "TLS"]
author: "ServerHi Editorial Team"
featured: false
draft: false
difficulty: intermediate
estimatedTime: "20 minutes"
prerequisites:
  - "Shell access to the servers, or a list of the containers and images that bundle OpenSSL"
  - "Permission to upgrade packages and restart the services that link OpenSSL"
  - "A note of which OpenSSL branch each host runs, not only the version on one machine"
osCompatibility:
  - "OpenSSL 4.1, 4.0, 3.5 and 3.0, on Debian, Ubuntu, RHEL-family systems, or from source"
  - "Container images and runtimes that bundle their own OpenSSL copy"
---

On 1 December 2026 the OpenSSL project shipped three patch releases on the same day, 4.1.1, 4.0.4 and 3.5.10, together with a [security advisory](https://openssl-library.org/news/secadv/20261201.txt) covering four new flaws. Three are rated Moderate and live only in the 4.x branches. The fourth is rated Low and reaches 3.5 and 3.0 as well. None of the four is rated High, and the advisory reports no exploitation in the wild, which makes this an ordinary patching week rather than an emergency. It still needs a patch. One of the Moderate flaws affects TLS servers in their default configuration, and the other two sit in code that only exists in the newest branches, so the risk depends entirely on which branch a server runs. The first step is finding out.

The releases also fold in twelve Low-severity issues that OpenSSL had already disclosed in advisories dated 10, 17 and 24 November 2026, according to the project's [announcement on oss-sec](https://seclists.org/oss-sec/2026/q4/952). That is why the version numbers matter more than the count of new CVEs: moving to 4.1.1, 4.0.4 or 3.5.10 closes the four new flaws and the twelve older Low ones in one move. Debian followed on 4 December with [DSA-6682-1](https://lists.debian.org/debian-security-announce/2026/msg00604.html), which fixes the same set of issues for the stable distribution in package version 3.5.10-1~deb13u1.

## The four flaws at a glance

| CVE | Severity | What it does | Affected branches | Fixed in |
| --- | --- | --- | --- | --- |
| CVE-2026-120665 | Moderate | ECH client accepts a certificate for an attacker-chosen domain | 4.1, 4.0 | 4.1.1, 4.0.4 |
| CVE-2026-123780 | Moderate | Repeated ClientHellos grow server memory without limit | 4.1, 4.0 | 4.1.1, 4.0.4 |
| CVE-2026-120667 | Moderate | Crafted DER object over 4 GiB crashes the parsing process | 4.1, 4.0 | 4.1.1, 4.0.4 |
| CVE-2026-120666 | Low | AES-SIV silently skips authentication data supplied late | 4.1, 4.0, 3.5, 3.0 | 4.1.1, 4.0.4, 3.5.10 |

The table shows the split that matters for triage. The three Moderate issues are confined to 4.1 and 4.0, and the advisory states plainly that 3.5, 3.0, 1.1.1 and 1.0.2 are not affected by them. The Low issue is the only one that reaches the 3.5 LTS branch, and it needs an unusual call order to matter. A server on 3.5 has a much smaller problem than a server on 4.x, and a server on an out-of-support branch has a different problem altogether: OpenSSL notes that 3.1, 3.2, 3.3, 3.4 and 3.6 were not analysed at all.

## CVE-2026-120665: the ECH name check can be tricked

Encrypted Client Hello (ECH) lets a TLS client hide the server name it is connecting to. The client fetches an ECH configuration, usually from a DNS HTTPS record, and encrypts the real name inside the handshake. When a server rejects ECH, the client falls back to verifying the server's certificate against the public name in the ECH configuration, so it can fetch a corrected configuration and then abort the handshake. That fallback is where the flaw sits.

The server's first message decides whether ECH was accepted. If that message is a HelloRetryRequest that rejects ECH, the OpenSSL client switches certificate verification to the public name but does not treat the rejection as final. A following ServerHello that signals ECH acceptance then lets the client complete the handshake and report ECH success, while the certificate is still checked against the public name instead of the name the application asked for. The result is that a client can be made to accept a certificate for a domain chosen by an attacker as valid for the server name the application requested.

The attack needs a specific setup. ECH configurations normally come from DNS HTTPS records, which are not authenticated unless DNSSEC is in use, so an attacker who can forge DNS responses to a client can hand it an ECH configuration for which it holds the private key, with a public name for a domain it controls and holds a valid certificate for. The same forged responses can point the client at the attacker's own server, which then sends the HelloRetryRequest followed by the ServerHello. The same logic applies to a client-facing server in a split-mode ECH deployment, which holds the ECH private key and a certificate for the public name but must never be able to impersonate the backend servers.

The exposure is narrow by design. Only TLS clients configured to use ECH are affected. Clients that send only GREASE ECH, the dummy extension used to keep middleboxes from ossifying, are not affected, and servers are not affected at all. ECH support was added in OpenSSL 4.0 and has to be explicitly configured by the application, so most deployments never enable it. The flaw was reported on 15 October 2026 by Anthropic's OSS Scanner, and independently on 17 October by Laurent Gaffie and on 19 October by Igor Morgenstern and Khaled Suliman. It was also found on 16 October by Sabith Saheb as part of a pull request, but was not recognised as a security issue at the time. The fix was developed by Sabith Saheb.

For a server operator, this flaw matters mainly through the clients the server talks to. A fleet of TLS clients built on OpenSSL 4.x with ECH enabled, such as a proxy, a fetcher or a monitoring agent, should be patched. A server that never acts as a TLS client with ECH configured has nothing to do here.

## CVE-2026-123780: repeated ClientHellos eat server memory

This is the flaw that should set the patching order for anyone running a 4.x TLS server. A peer that can make an OpenSSL TLS or DTLS server process repeated ClientHellos on the same connection causes the server to append every message to a per-connection buffer without any limit. An unauthenticated peer can exhaust a server's memory by sending ClientHellos that the server retains, which is a denial of service.

It takes very little setup. OpenSSL keeps a per-connection copy of the inner ClientHello so that ECH can confirm the handshake, but the server appends every ClientHello carrying an encrypted_client_hello extension of type inner to that copy, including ones it goes on to refuse, and the copy is only freed with the connection. Although ECH is only defined for TLS 1.3, this code runs for every ClientHello a server receives, whether or not the server has an ECH configuration and whether or not it supports TLS 1.3. Servers in their default configuration are affected, including TLS 1.2-only servers.

The advisory walks through the paths. By default a TLS 1.2 or DTLS 1.2 server refuses a client-initiated renegotiation with a warning alert and keeps the connection open, so a client that has completed a handshake can repeat this indefinitely. A DTLS server doing cookie exchange reads ClientHellos the same way before the peer's address is validated, as does a TLS 1.3 server that calls SSL_stateless() repeatedly on one SSL object. Servers using DTLSv1_listen() are not affected through the cookie exchange path, but are affected through renegotiation.

There are two limits that keep this from being worse than it is. Each ClientHello can add up to about 128 KB, and the attacker must send as much data as the server retains, so there is no amplification. The memory is also released when the application frees the connection, so the damage is bounded by connection lifetime rather than permanent. Still, a single connection can grow without limit, and no authentication is needed. The flaw was reported on 19 October 2026 by Anthropic's OSS Scanner and on 20 November by Areg Gasparyan, and the fix was developed by Matt Caswell. If a 4.x TLS or DTLS server is exposed to untrusted clients, this is the first item on the list.

## CVE-2026-120667: a heap overflow that needs a 4 GiB input

An application that parses a maliciously crafted DER CRL, certificate or CSR from a buffer larger than 4 GiB may trigger a heap buffer overflow when OpenSSL re-encodes the item's cached encoding. The impact, as the advisory describes it, is a heap out-of-bounds write of attacker-controlled data that crashes the process: a denial of service. The [NVD entry for CVE-2026-120667](https://nvd.nist.gov/vuln/detail/cve-2026-120667) records the same description and the same affected versions, 4.1.0 before 4.1.1 and 4.0.0 before 4.0.4.

The mechanism is an integer width mismatch. ASN1_item_i2d() encodes an item in two passes, sizing the buffer first and writing it second. For an item with a cached DER encoding, ossl_asn1_enc_restore() reports that length through an int while copying the full long value. A cached encoding longer than INT_MAX is reported truncated, so the caller allocates a small buffer and the second pass copies the whole span into it. The cache is kept for the signed parts of CRLs, certificates and CSRs. Parsing a CRL reaches it through d2i_X509_CRL(), and a CRL inside PKCS#7 or CMS triggers it when the container is parsed. Certificates reach it at the first X509_verify() or extension-cache fingerprint, and CSRs at X509_REQ_verify().

The practical bar is very high. The attacker must supply a DER object whose signed part spans more than 2^32 bytes, from a buffer of at least 4 GiB, on a platform with a 64-bit long. The advisory is explicit that the TLS, HTTP CRL fetch, BIO, PEM, decoder and store readers all cap input below 4 GiB, so a normal TLS handshake or certificate fetch cannot reach the bug. It needs an application that reads a large DER object from a file or a buffer directly and hands it to the parser. The advisory also notes that nothing is read out of bounds or returned to the attacker, and the fixed overrun size leaves no partial overwrite to steer, which is why the severity stays Moderate rather than higher. The flaw was reported on 25 October 2026 by Bhabani Sankar Das, and the fix was developed by Nikola Pajkovsky and Bhabani Sankar Das.

Most servers will never meet the trigger conditions. A service that parses untrusted DER from large buffers, such as a certificate authority, a CRL distribution point or a document signing service, should patch promptly. A web server that only does TLS handshakes is not in the affected path, even though it runs the same library.

## CVE-2026-120666: AES-SIV skips late authentication data

The one Low flaw is also the only one that reaches 3.5 and 3.0. An application that passes additional authenticated data to EVP_EncryptUpdate() or EVP_DecryptUpdate() after the plaintext when using AES-SIV may have that data excluded from authentication, while the call still reports success. Data the application intended to authenticate inside a message is silently left unauthenticated, so an attacker can forge the AAD in messages sent or received by such an application.

The cause is ordering inside the cipher. AES-SIV in the default provider is an AEAD mode, and the update calls are expected to fold every piece of additional authenticated data into the S2V state before the tag is computed. When an application supplies AAD after the plaintext, aes_siv_cipher() still hands it to ossl_siv128_aad(), but the tag has already been computed and that state is never read again. The call returns success and leaves nothing on the error queue, so the application has no signal that anything went wrong.

The exposure is limited to applications that use AES-SIV through the default provider and pass AAD in that order. The usual sequence, setting the tag and supplying AAD before the ciphertext, is unaffected, and OpenSSL's own TLS, QUIC and CMS implementations do not use AES-SIV this way. Other AEAD ciphers either reject late AAD or authenticate it. The severity is Low because the flaw depends on an unusual call order chosen by the application, not on a default. It was reported on 22 October 2026 by Jonathan Bateman of the Rochester Institute of Technology, who also developed the fix. The 3.0 fix, version 3.0.24, is available to premium support customers only, since 3.0 is out of public support.

For operators, the question is whether any in-house software uses AES-SIV with that call order. If the answer is unknown, the patch still closes the hole; if the answer is no, the 3.5 upgrade is a routine Low fix bundled with the twelve older Low issues.

## Which branch are you on

The first check is the version string, on every host, not just one:

```bash
openssl version
```

That prints the version of the command-line tool, which is usually the system library. The number alone is not the whole story, because distributions backport security fixes into their own package builds without changing the upstream version. Debian's fixed package for trixie is 3.5.10-1~deb13u1, and that trailing release number is what shows the fix is present. Check the package version with the distribution's own tools, for example `dpkg -l openssl` on Debian and Ubuntu or `rpm -q openssl` on RHEL-family systems, and compare it against the distribution's advisory rather than the upstream number alone.

The branch decides the urgency:

| Branch | New Moderate issues | Fixed release | Notes |
| --- | --- | --- | --- |
| 4.1 | Yes, all three | 4.1.1 | Current branch |
| 4.0 | Yes, all three | 4.0.4 | Current branch |
| 3.5 LTS | No | 3.5.10 (Low fixes only) | The branch most distributions ship |
| 3.0 | No | 3.0.24, premium only | Out of public support |
| 3.1–3.4, 3.6 | Not analysed | None | Out of support, no fix promised |

It is the branch Ubuntu 26.04 LTS and Rocky Linux 10 ship, so a large share of production servers sit on it, and for those servers this advisory is close to a non-event: the three Moderate issues cannot exist on the branch, and the only new exposure is a Low flaw that needs an unusual AES-SIV call order. That does not mean skipping 3.5.10, since it also carries the twelve older Low fixes, but it does mean the 3.5 rollout can follow the normal patching cadence instead of jumping the queue.

The last row is the problem. If a host runs 3.6 or an older 3.x branch, OpenSSL has not analysed whether the flaws apply, and no fix is promised. The correct move is a branch migration to 3.5.10 or 4.1.1.

## How to check and patch

Start with an inventory, because the command-line tool is only one copy of OpenSSL on a host. Web servers, runtimes, language interpreters and containers can bundle their own, and each one needs the same check. A container image built on an older base image keeps the old library until the image is rebuilt, even after the host is patched. Statically linked software needs a rebuild from source. The version string on the host says nothing about the library inside a container or a statically linked binary.

On Debian and Ubuntu, update through the distribution's security repository and confirm the installed package version afterwards:

```bash
sudo apt-get update && sudo apt-get install --only-upgrade openssl libssl3
dpkg -l openssl libssl3 | tail -n +6
```

On RHEL-family systems the equivalent is a `dnf update openssl` followed by `rpm -q openssl`. The package names differ by distribution. The check is the same in each case: the installed release must be at or above the fixed release the vendor published for that branch.

After the package is installed, the services that link the library have to load the new copy. A package upgrade alone does not change a running process. Restart the services that use OpenSSL, including the web server, the reverse proxy, the mail server, the database and the container runtime's dependents, and confirm they came back up. The advisory itself does not state a restart requirement, so this is standard practice for a shared library upgrade rather than a claim from the advisory.

Containers need a rebuild, not a package upgrade inside a running container. Rebuild the image from a base image that already carries the fixed package, push it, and redeploy. A `docker exec` upgrade inside a running container is lost at the next restart and should not be treated as a fix.

One more check belongs in the same pass. Earlier this year the site covered a [critical OpenSSL flaw in PKCS#7 handling](/posts/openssl-cve-2026-45447/), and the pattern there was the same: the library sits underneath almost everything, so the inventory is the work. A [systematic approach to certificate problems](/posts/ssl-tls-certificate-expiry-troubleshooting/) helps when the patch surfaces a certificate error that was previously hidden, and the recent [Ubuntu and Debian NGINX advisories](/posts/ubuntu-usn-9159-1-debian-nginx-cve-2026-123007/) show the same distribution-backport pattern: the fixed package version, not the upstream number, is what proves the patch is installed.

As of 2 December 2026, none of the four CVEs had appeared in CISA's Known Exploited Vulnerabilities catalog, according to a check published that day. That status can change, and the advisory itself reports no exploitation, so the patching window is measured in the normal cycle rather than in hours. The exception is the memory-growth flaw on an exposed 4.x server, which needs no authentication and works in the default configuration. That one is worth scheduling first.

## How this article was put together

No hands-on testing was done for this article. Every version number, CVE ID, severity and affected-branch statement comes from OpenSSL's own security advisory of 1 December 2026, cross-checked against the NVD entry for CVE-2026-120667 and Debian's DSA-6682-1 of 4 December 2026. The claim that none of the four CVEs was in CISA's Known Exploited Vulnerabilities catalog comes from a secondary check published on 2 December 2026 and is dated in the text. Readers can verify the installed version with `openssl version`, compare it against the fixed-release table above, and confirm the distribution package version with their package manager. The twelve older Low issues are listed in the project's oss-sec announcement, which is linked above.

## The takeaway

The three Moderate flaws all live in code that only exists in OpenSSL 4.x: ECH support, which arrived in 4.0, and the ASN.1 caching and transcript handling around it. The 3.5 LTS branch, the one most servers actually run, escapes all three. That split is useful for triage, and it is also a reason to think about branch choice at the next migration: the LTS branch is not only a slower treadmill, it is a smaller target.

OpenSSL is a shared library, so a single version string on a host answers only part of the question. The rest of the answer lives in containers, runtimes and statically linked binaries, and each of those needs its own check. Patch the branch you run, restart the services that link the library, rebuild the images that bundle it, and move any host still on an out-of-support branch to one that receives fixes.
