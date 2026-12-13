# did:webvh 1.0 → 1.1 upgrade example (draft)

```
did:webvh:QmVhNJMDPm5pT4vbuMAraffyWpymbyCgsgLqsyWXXi8vMK:stormer78.github.io:identity:webvh-upgrade
```

A DID created under **did:webvh 1.0** and upgraded in place to the
**draft did:webvh 1.1**
([decentralized-identity/didwebvh#325](https://github.com/decentralized-identity/didwebvh/pull/325)).
The SCID does not change. It was generated with
[didwebvh-rs](https://github.com/decentralized-identity/didwebvh-rs)
(branch `feat/didwebvh-v1.1`, feature `experimental-v1_1`).

| # | `method` | Signed by | Shows |
|---|---|---|---|
| 1 | 1.0 | Ed25519 (`updateKeys`) | A normal v1.0 DID with pre-rotation. `nextKeyHashes` commits to entry 2's key. One Ed25519 witness. |
| 2 | 1.0 | Ed25519 (pre-rotated) | A v1.0 rotation: the committed key is revealed in `updateKeys`, and entry 3's key is committed. Adds a service. |
| 3 | **1.1** | Ed25519, the key hashed in the v1.0 `nextKeyHashes` | **The upgrade.** It sets `method: did:webvh:1.1` and has no `updateKeys`. Because v1.0 pre-rotation was active, the signer is authorized by its hash in the v1.0 `nextKeyHashes`. The entry commits to an ML-DSA-65 key and adds an ML-DSA-65 assertion key to the document. |
| 4 | 1.1 | ML-DSA-65 | **The first post-quantum entry.** From now on every entry needs a post-quantum proof. The witness becomes an ML-DSA-44 key. |
| 5 | 1.1 | ML-DSA-65 **+** ML-DSA-44 (proof set) | Two committed keys sign together. The entry commits to the keys for the next update. |

The keys of entries 1–3 (including the v1.0 `updateKeys`) are *used keys*.
v1.1 never lets them be committed again.

ML-DSA keys are base64url multikeys (`ukS…`/`ukC…`). Their verification
methods use the fixed fragment `#vm` (`did:key:ukS…#vm`), as proposed in
[w3c-ccg/did-key-spec#78](https://github.com/w3c-ccg/did-key-spec/pull/78),
so each proof doesn't repeat the ~2.6 KB key.

> **Draft.** A did:webvh 1.0 resolver stops at entry 3 because it doesn't
> recognize `did:webvh:1.1`. That is the expected behaviour for a
> resolver that doesn't support the new version.

## Resolve it

```bash
git clone -b feat/didwebvh-v1.1 https://github.com/decentralized-identity/didwebvh-rs
cd didwebvh-rs
cargo run --features experimental-v1_1 --example resolve -- \
  'did:webvh:QmVhNJMDPm5pT4vbuMAraffyWpymbyCgsgLqsyWXXi8vMK:stormer78.github.io:identity:webvh-upgrade'
```
