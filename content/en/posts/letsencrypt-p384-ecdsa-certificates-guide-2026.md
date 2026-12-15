---
date: 2026-12-15T15:00:00-03:00
draft: true
title: "How to Get P-384 (ECDSA) Certificates from Let's Encrypt [2026]: Certbot, Caddy, Traefik, nginx, acme.sh and Kubernetes"
description: "Complete guide to migrating your Let's Encrypt ECDSA certificates from P-256 to P-384 in 2026: exact settings for Certbot, Caddy, Traefik, nginx, acme.sh, cert-manager, plus renewal pitfalls."
featured_image: ""
categories:
  - article
tags:
  - letsencrypt
  - tls
  - ecdsa
  - certificates
  - homelab
  - security
  - self-hosted
---

If your homelab or website still serves an ECDSA certificate signed with a P-256 key, you are on the clock: Google's Chrome will stop trusting certificate authority keys anchored on P-256 from **March 15, 2027**, and Let's Encrypt now recommends that every ACME client default to requesting **P-384** end-entity keys. The good news: switching costs one line of configuration plus a forced renewal, and Let's Encrypt has been issuing ECDSA P-384 certificates all along — your client just has to ask for one.

This guide covers the exact setting for every major ACME client (Certbot, Caddy, Traefik, nginx, acme.sh, lego, cert-manager and more), what actually changes on the wire, and the pitfalls that make a "simple" migration fail silently.

## Why P-384, and why now

Two announcements landed on the same day, December 3, 2026:

1. The **Chrome Security Team** announced that Chrome will stop trusting CA keys on ECDSA P-256, and "strongly encourage[d] website operators to migrate their own server's keys away from ECDSA P-256".
2. **Let's Encrypt** published its [Cryptographic Algorithm Plans and Recommendations](https://letsencrypt.org/2026/12/03/crypto-algorithms.html), recommending that all ACME clients requesting ECDSA certificates **default to requesting 384-bit certificates**.

P-384 is the ECDSA curve in the NSA's CNSA 1.0 suite — the same suite Google points at for certificate authorities. Every mainstream TLS library has supported it for years, so the change is a configuration change, not an infrastructure change.

Chrome's March 15 rule is about **CA keys**, not your server key. Let's Encrypt's ECDSA intermediates and roots are already P-384: an ECDSA certificate chains through YE1/YE2 → Root YE → ISRG Root X2 → the RSA root ISRG Root X1. No key on that path is P-256, which means an existing Let's Encrypt certificate is **not** affected by the Chrome deadline — whatever key you requested. The key that is still P-256 on most servers is the one at the bottom of the chain: the end-entity key your ACME client generated.

So "getting a P-384 certificate" really means telling your client to generate a P-384 key. The CA will sign it: Let's Encrypt accepts RSA 2048, 3072 and 4096, plus ECDSA P-256 and P-384, and **refuses everything else** — including P-521 and Ed25519, even though some clients offer them.

The timing also matters: [Let's Encrypt is moving to 64-day certificate lifetimes on February 10, 2027](https://letsencrypt.org/2026/10/07/64-day-certs.html). With more frequent renewals, migrating your key type now means you won't have to think about it again mid-2027, when post-quantum Merkle Tree Certificates (ML-DSA) start landing too.

## Client by client: the exact setting

| Client | Setting for P-384 | Default in Dec 2026 |
|--------|-------------------|---------------------|
| **Certbot** | `--key-type ecdsa --elliptic-curve secp384r1` (or both in `cli.ini`) | P-384 from 5.11.0 |
| **Caddy** | `key_type p384` in your site block | P-256 |
| **Traefik** | `keyType: EC384` in the certificate resolver | RSA 4096 |
| **acme.sh** | `--keylength ec-384` | P-384 from 3.1.8 |
| **nginx ACME module** | `key=ecdsa:384` | P-256 |
| **uacme** | `-t EC -b 384` | RSA 3072 |
| **lego** | `--key-type ec384` (CLI) or `certcrypto.EC384` | P-384 from v5.9.0 |
| **CertMagic** | `KeyType: certmagic.P384` | P-256 |
| **Go autocert** | Not possible | P-256, fixed |
| **Node acme-client** | `"P-384"` | RSA 2048 |
| **Rust instant-acme** | `finalize()` with a P-384 CSR | P-384 from 0.8.6 |
| **Rust rustls-acme** | Not possible | P-256, fixed |
| **Java acme4j** | `KeyPairUtils.` with `"secp384r1"` | Your code passes the key |
| **Quarkus / WildFly** | Not possible | RSA 2048, fixed |
| **cert-manager** | `privateKey: {algorithm: ECDSA, size: 384}` | RSA 2048 |

This summary is condensed from the excellent [per-client guide published by SSLBoard](https://sslboard.com/blog/p384-certificates-lets-encrypt.md/) (December 12, 2026), which has a deep-dive page per client. If your stack is not in the table, look for a setting named key type, key algorithm, curve or key length — it is nearly always there. Note that Certbot, acme.sh, lego and instant-acme switched their **default** to P-384 in the first ten days of December 2026, so a plain upgrade may be enough for those.

## The three-step migration

A new setting is not a new key. Most clients only read the key setting when they **order** a certificate — change it today and your server keeps serving the old P-256 key until the next renewal, which for a 90-day certificate can be two months away.

1. **Change the setting** in your client (table above).
2. **Force one renewal** so you do not wait for the natural cycle. A single forced renewal per name is well inside Let's Encrypt's rate limit of five certificates per identical set of names every seven days.
3. **Verify every endpoint that answers for the name.** Visitors get whatever certificate each server actually sends — a forgotten staging host, a second load balancer behind an IPv6 record, or the unused RSA certificate nobody touched will keep serving the old key.

### Be careful with "keep the old key" settings

Three settings deliberately reuse the private key across renewals and will silently keep your P-256 key forever:

- Certbot's `reuse_key`
- Caddy's `reuse_private_keys`
- cert-manager's `rotationPolicy: Never`

uacme behaves the same way by default: it keeps `private/<name>/key.pem` until you delete it or renew once with `-k` (uacme 1.8.0 or later).

## Things that catch people

- **Two certificates per name.** Plenty of servers run an RSA certificate next to an ECDSA one. Migrating the ECDSA one to P-384 leaves the RSA one alone — fine, but do not count the job done after looking at only one certificate.
- **More than one server per name.** Behind a load balancer or a CDN, each address can serve a different certificate. A config change on one box does not reach the others.
- **Small embedded clients.** Some TLS libraries for small devices can be built without P-384. If you serve such devices, keep an RSA certificate alongside the ECDSA one.
- **Keys your CA refuses.** acme.sh, nginx's module, acme-client and cert-manager accept P-521, and Caddy and cert-manager offer Ed25519. Let's Encrypt refuses both, so the order fails — stick to P-384.

## How to verify the migration

Check the key of a served certificate with OpenSSL:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -text | grep -A1 "Public Key Algorithm"
```

You want to see `id-ecPublicKey` with `prime256v1` → still P-256, or `secp384r1` → P-384. Run the same check on your staging host, your IPv6 address and every server behind the load balancer. For a full sweep of every hostname under your domain, SSLBoard's free scan enumerates all subdomains from Certificate Transparency logs and reports the key each endpoint served.

## What to watch next

The Web PKI is in the middle of a deliberate transition. On the immediate horizon: Chrome's P-256 CA deadline (March 15, 2027), Let's Encrypt's 64-day certificates (February 10, 2027, with the last 90-day cert expiring May 11, 2027), its recommendation that RSA clients default to 3072-bit keys, and Merkle Tree Certificates with ML-DSA targeting early February 2027. Each change is a small configuration migration — but as this guide shows, the ones that look small are exactly the ones that get silently skipped.

Also read:

- [LLM API Security in 2026: How to Inspect AI Traffic and Protect Your Keys]({{< relref "posts/llm-api-security-inspect-traffic-guide-2026/" >}})
- [Self-Hosted Mesh VPN in 2026: WireGuard and Headscale Complete Guide]({{< relref "posts/self-hosted-mesh-vpn-wireguard-headscale-guide-2026/" >}})

---

Pode entrar em contato para falar sobre este e outros assuntos no email <contact@lucasaguiar.xyz>
