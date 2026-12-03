---
date: 2026-12-03T15:02:16-03:00
draft: true
title: "Post-Quantum Cryptography in 2026: How to Check and Enable It on Your Servers"
description: "How to check whether your servers and clients use post-quantum cryptography: ML-KEM, X25519MLKEM768, OpenSSL and curl commands, and a migration checklist for 2026."
featured_image: ""
categories:
  - article
tags:
  - post-quantum
  - tls
  - cryptography
  - security
  - homelab
---

Post-quantum cryptography is no longer a research topic. In December 2026, the NSA, CISA and the White House ONCD issued a [joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) urging industry to "expeditiously upgrade" digital infrastructure, and [Cloudflare announced](https://blog.cloudflare.com/project-quantum-leap/) it will complete its own migration to fully post-quantum infrastructure in 2027 — two years earlier than planned. If you run your own servers, this guide shows you how to check whether your connections are already using post-quantum key exchange, and what to do if they are not.

## Why this matters in 2026

The threat model behind the migration is called "store now, decrypt later". An attacker records encrypted TLS traffic today and keeps it until a sufficiently powerful quantum computer exists — then retrospectively decrypts years of VPN, email, and API traffic. Encryption is a one-way street: you cannot re-encrypt data that was already captured.

The December 2026 joint statement from the Office of the National Cyber Director (ONCD), the National Security Agency (NSA) and CISA says recent AI-accelerated research advances "impact the security of some cryptography currently in use," even though they "do not present an immediate and widespread threat." The government concluded it must move faster, and industry should too.

Cloudflare's announcement is the concrete signal for operators: 73% of browser connections to its network are already post-quantum encrypted, and by Q1 2027 it plans to issue post-quantum certificates for the WebPKI. The transition is happening at the protocol layer now.

## What changed: ML-KEM and the hybrid handshake

In August 2024, NIST finalized the first three post-quantum standards — [FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA):

| Standard | Algorithm | NIST level | Used for |
|-----------|-----------|------------|----------|
| FIPS 203 | ML-KEM (formerly Kyber) | 1/3/5 | Key establishment (TLS) |
| FIPS 204 | ML-DSA (formerly Dilithium) | 2/3/5 | Digital signatures |
| FIPS 205 | SLH-DSA (formerly SPHINCS+) | 1/3/5 | Digital signatures (fallback) |

For TLS key exchange, what you will actually see in your logs is the hybrid group **X25519MLKEM768**: the classical X25519 curve combined with ML-KEM-768. The hybrid avoids a single point of failure — if either the classical or the quantum-resistant part is broken, the other still protects the connection.

Two things changed the practical landscape in 2025:

1. **OpenSSL 3.5** shipped native ML-KEM, ML-DSA and SLH-DSA support (the "default" provider), so distributions like Debian 13, Ubuntu 25.04 and later include post-quantum groups out of the box.
2. **Chrome, Firefox and Safari** enabled X25519MLKEM768 by default for TLS 1.3. Your browser-to-server hop is very likely post-quantum today; the server-to-server and client-to-origin hops usually are not.

## How to check your own connections

You do not need to upgrade anything to run these checks — just an OpenSSL 3.5+ binary and curl.

**Check which key exchange group was negotiated against a remote server:**

```bash
echo | openssl s_client -connect example.com:443 -tls1_3 2>/dev/null | grep "Negotiated TLS1.3 group"
```

If the output shows `X25519MLKEM768` (or `X25519MLKEM512` / `MLKEM768` depending on version), the server supports post-quantum key exchange and your client used it. If it shows `X25519` only, the server still runs classical crypto only.

**Force post-quantum and confirm the server accepts it:**

```bash
echo | openssl s_client -connect example.com:443 -tls1_3 -groups x25519mlkem768 2>/dev/null | grep "Negotiated TLS1.3 group"
```

If the handshake succeeds, the server negotiates the hybrid group. If it fails with a "no shared cipher/group" style error, the server does not support ML-KEM yet — this is the compatibility issue to plan around when you enable it server-side.

**Check with curl:**

```bash
curl -sS --curves X25519MLKEM768 -o /dev/null -w "%{http_code}\n" https://example.com/
```

A `200` means the server accepted the post-quantum group. (You can also use `--curves X25519MLKEM512` for the conservative level-1 variant.)

## How to enable post-quantum key exchange on your servers

The good news: for modern TLS stacks, enabling post-quantum key exchange is usually a one-line configuration change, because ML-KEM only affects the key exchange phase of TLS 1.3, not certificates or ciphers.

**Nginx (with OpenSSL 3.5+):**

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ecdh_curve X25519MLKEM768:X25519:secp384r1;
```

**Apache (with OpenSSL 3.5+):**

```apache
SSLOpenSSLConfCmd Curves X25519MLKEM768:X25519:secp384r1
```

**HAProxy (built with OpenSSL 3.5+):**

```
global
    ssl-default-bind-curves X25519MLKEM768:X25519:secp384r1
```

Notes that prevent incidents:

- **Keep the classical curves in the list.** Many legacy clients are pinned to specific groups; dropping X25519 entirely will break connections from older systems.
- **TLS 1.2 does not have the same negotiation mechanism.** ML-KEM in TLS 1.3 has almost no latency cost, but for TLS 1.2 the equivalent post-quantum key agreement requires extra extensions that few clients support. The pragmatic path is TLS 1.3 with the hybrid group.
- **Certificates are still classical.** Server certificates in 2026 are almost all still RSA/ECDSA — post-quantum certificates (Merkle Tree Certificates and ML-DSA chains) are the 2027 phase. Key exchange is the layer you can fix today; authentication is the layer the industry is still standardizing.

## Verification checklist before rolling out

1. Confirm your OpenSSL version: `openssl version` → expect 3.5.x or newer.
2. Check the negotiated group against your own server from an external client, and against a known post-quantum server such as `blog.cloudflare.com` (it negotiates `X25519MLKEM768`).
3. Test with the oldest client you must support (curl with an old OpenSSL, a TLS 1.2-only device, an Android system WebView) and confirm handshakes still succeed after adding the curve list.
4. Watch logs for `sslv3 alert handshake failure` or `unknown group` spikes in the first 24 hours — those indicate clients that cannot do the hybrid group.

## What to watch next

- **Q1 2027** — Cloudflare intends to issue post-quantum certificates; browser trust-store changes will follow.
- **NIST signature standards** — ML-DSA adoption in TLS certificates is the next migration wave after key exchange.
- **Your VPN and tunnel stacks** — WireGuard and SSH are also moving to hybrid key exchange; run the same group checks against those services.
- The NSA/CISA/ONCD joint statement and Cloudflare's timeline are the two documents to track for the official milestones.

The migration to post-quantum cryptography is one of those rare infrastructure changes where the early movers get real protection (harvested traffic) and the late movers only get downtime. The checks above take five minutes and tell you exactly where you stand.

Also read:

- [How to Detect and Block Bot Traffic on Your Self-Hosted Website]({{< relref "posts/detect-block-bot-traffic-selfhosted-guide-2026/" >}})
- [LLM API Security in 2026: How to Inspect AI Traffic and Protect Your Keys]({{< relref "posts/llm-api-security-inspect-traffic-guide-2026/" >}})
- [How to Reduce CVEs in Your Docker Images: Container Security Guide]({{< relref "posts/reducing-cves-container-images-guide-2026/" >}})

---

You can reach out to contact me about this and other topics at <contact@lucasaguiar.xyz>
