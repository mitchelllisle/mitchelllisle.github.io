---
layout: post
title: "Monstermash goes post-quantum"
description: A week of alarming cryptography headlines — and what they actually mean for a small NaCl encryption tool.
date: 2026-12-06 00:00:00 +1000
author: mitchell
image: '/images/monstermash-hero.jpg'
tags: [encryption, python, security, post-quantum, NaCl]
tags_color: '#F08238'
---

This past week produced more cryptography headlines than most years combined. If you follow security news you've seen them: a viral claim that RSA-2048 had been broken, an [NSA advisory](https://www.nsa.gov) calling for immediate migration to post-quantum cryptography, and then — the one with real weight — a [joint statement from Anthropic and OpenAI](https://www.anthropic.com/news/joint-statement-cryptography) disclosing that their researchers separately found weaknesses in some of the mathematics underlying widely-deployed public-key cryptography.

Before I explain what I changed in [Monstermash](https://github.com/mitchelllisle/monstermash), it's worth being precise about what we actually know, because the signal-to-noise ratio this week has been poor.

## What we know, and what we don't

**The RSA-2048 "broken" headline is not credible.** It started as an anonymous post on X, amplified without evidence. No research lab claimed it, no factors were published. The largest RSA number factored publicly is RSA-896 — breaking 2048 would be a qualitative leap, not a small step, and would have required an announcement from an institution, not a social media rumour.

**The Anthropic/OpenAI disclosure is real, but deliberately thin.** The joint statement says their researchers found "weaknesses in some of the cryptography that protects the internet," that the weaknesses are in the underlying mathematics, and that they briefed the US government before going public. They explicitly state that NIST's post-quantum standards — ML-KEM, ML-DSA, SLH-DSA — are *not* affected. They are not publishing their methods or exact findings.

What algorithm is actually weakened? They haven't said. Expert reading of the NSA advisory, which singles out 256-bit elliptic curves and was timed to the same disclosure, points at that class — X25519 and P-256 being the most deployed examples. But that is inference from circumstance, not a confirmed claim, and there's a reasonable counterargument that those curves were already outside NSA's approved list. RSA and larger curves (P-384) may also be in scope; we don't know yet.

**"Not an immediate threat" is doing real work in those statements.** The NSA, CISA, and the labs are all saying the same thing: this doesn't mean the internet is broken today. What it does mean is that the "harvest now, decrypt later" threat — where an adversary records encrypted traffic today and waits for the capability to decrypt it — just moved from theoretical to actively motivated. For short-lived data, today's cryptography probably survives. For anything that needs to stay secret for years, the clock started this week.

There will be more disclosure. The joint statement says as much. I'd treat the current situation as a reason to migrate seriously, not as a reason to panic.

## Why this matters for Monstermash

[Monstermash](https://github.com/mitchelllisle/monstermash) has always been a thin wrapper around [PyNaCl](https://pynacl.readthedocs.io/)'s `Box` primitive: X25519 key agreement to establish a shared secret, then XSalsa20-Poly1305 authenticated encryption on the message. The symmetric half — XSalsa20 and Poly1305 — is fine. The key agreement is exactly the class of algorithm this week's advisories are pointing at.

If a conversation or file is encrypted with Monstermash today and someone is recording that traffic, they might be able to decrypt it later. That's the realistic threat model, not "your existing conversations are readable right now."

There's also a subtler structural issue the original design had: Monstermash encrypted with the *sender's* private key and the *recipient's* public key, meaning both long-lived keys were involved in every message. If either key leaks, all past messages encrypted to that recipient are exposed. That's not a property you want for anything sensitive.

The good news is that the fix was already sitting unused in Monstermash's dependency tree. `pyca/cryptography` — the OpenSSL-backed library that was already listed in `pyproject.toml` — ships [HPKE (RFC 9180)](https://www.rfc-editor.org/rfc/rfc9180) with hybrid ML-KEM support as of version 49. No new dependency required.

## What changed

The new release adds a module called `monstermash.pq` and two key types:

**`pq768`** (the new default) — ML-KEM-768 + X25519, HKDF-SHA256, ChaCha20-Poly1305. This is the same hybrid combination deployed by [Cloudflare](https://blog.cloudflare.com/pq-2024/), Chrome, and Firefox. It stays secure unless *both* ML-KEM-768 and X25519 are broken simultaneously. ML-KEM-768 (FIPS 203) is a lattice-based algorithm that is not affected by the Anthropic/OpenAI findings; X25519 is included as a classical hedge in case ML-KEM has its own weaknesses later.

**`pq1024`** — ML-KEM-1024 + P-384, HKDF-SHA384, AES-256-GCM. This avoids 256-bit curves entirely and targets the CNSA 2.0 "high" profile that the NSA recommends for high-value data. Keys and ciphertexts are about 500 bytes larger than `pq768`. For anything that needs to remain confidential for years, this is the right choice.

The old X25519-only ("legacy") mode still works. Existing keys and ciphertexts are unchanged.

### Generating keys

```shell
# Post-quantum by default
monstermash generate

# Explicitly choose the high-security suite
monstermash generate --suite pq1024

# Legacy NaCl for backward compatibility
monstermash generate --suite legacy
```

Output for `pq768` looks like:

```text
-----------------
Private Key (keep it secret, keep it safe)
pq768:3f2a1c...  (2432 hex chars — the ML-KEM seed + X25519 scalar)
Public Key (you can share this one)
pq768:9b4e2d...  (2432 hex chars — the ML-KEM encapsulation key + X25519 public)
-----------------
```

Keys are self-describing: the prefix (`pq768:` or `pq1024:`) tells the encrypt and decrypt commands which path to take, so old and new keys can coexist in the same config file.

### Encrypting and decrypting

The commands are identical to before — the key type is detected automatically:

```shell
monstermash encrypt --profile alice --public-key pq768:9b4e2d... --data "They did the mash"
monstermash decrypt --profile bob --data <ciphertext>
```

The same dispatch applies to the [MCP server]({% post_url 2026-06-23-monstermash-mcp %}): `generate_keypair` now accepts a `suite` parameter and defaults to `pq768`. An AI assistant generating keys today will produce post-quantum keys without any configuration change.

### What the envelope looks like

The v2 ciphertext format is `MM || 0x02 || suite_id || HPKE_output`, all hex-encoded. The 4-byte header is bound into HPKE's `info` field, so it's authenticated: flipping the version byte or the suite ID causes decryption to fail, not silently succeed with wrong output.

v2 is also **anonymous** — no sender private key goes into the encryption. That's a change from v1, but not a real regression: v1 never verified the sender's key either, it just prepended whatever public key the caller provided. The practical effect is that Monstermash no longer even pretends to authenticate the sender. If you need verified sender identity, sign the ciphertext separately with [ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) — the same `pyca/cryptography` library has it.

### A note on key size

A `pq768` public key is about 2,400 hex characters instead of 64. That's roughly 1.2 KB as hex, 600 bytes in raw form. It's large enough to be awkward in a config file or a command-line argument but fine in a file or a profile. If size matters, switching to base64 encoding would cut it by about a third — that's a reasonable future change.

## What you should actually do

If you're using Monstermash for anything that needs to stay private for more than a few months, regenerate your keys with `monstermash generate` and re-encrypt. The old X25519 ciphertexts won't decrypt with the new keys, so keep the old private keys around until you've migrated.

If you're using the [MCP server]({% post_url 2026-06-23-monstermash-mcp %}) with an AI assistant, ask it to regenerate profiles — it will produce `pq768` keys by default. Old profiles in `~/.monstermashcfg` will keep working as-is.

If you're integrating Monstermash as a library, `PQCrypt` mirrors the `Crypt` interface: `PQCrypt.generate()`, `PQCrypt.encrypt(message, public_key)`, `PQCrypt.decrypt(ciphertext, private_key)`.

## A broader point about encryption literacy

If this week's headlines caught you off guard, that's a reasonable reaction — cryptography moves slowly for years and then quickly. It's worth using this as a prompt to re-read the basics.

The NIST post-quantum standards are a good starting point: [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) (ML-DSA), and [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) (SLH-DSA) are all publicly available. The [Cloudflare blog](https://blog.cloudflare.com/tag/post-quantum/) has practical write-ups on how these algorithms behave in real systems. For the original Kyber/ML-KEM motivation, [this overview from the IACR](https://eprint.iacr.org/2017/634) is readable without a PhD.

The key intuition worth internalising: symmetric cryptography (AES-256, ChaCha20, SHA-384) is essentially unaffected by quantum attacks — Grover's algorithm halves the effective key length, so AES-256 becomes AES-128-equivalent under a quantum adversary, which is still fine. The problem is entirely in public-key cryptography: RSA, elliptic curves, and Diffie-Hellman all rely on mathematical problems (factoring, discrete log) that Shor's algorithm solves efficiently. ML-KEM relies on the hardness of lattice problems, which Shor doesn't touch.

The hybrid approach — pairing a post-quantum algorithm with a classical one — is the right migration strategy precisely because neither ML-KEM nor its predecessors have the decades of cryptanalysis that RSA and elliptic curves have. Running both in parallel means a break in either one alone doesn't expose your data.

---

Source and changelog are on [GitHub](https://github.com/mitchelllisle/monstermash). The implementation is in `src/monstermash/pq.py` if you want to read the primitives — it's about 170 lines, all delegating to `pyca/cryptography`.
