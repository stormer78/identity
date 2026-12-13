# did:webvh v1.1 example DID (draft spec)

```
did:webvh:Qmefmv2wCzh1men7uPwe9JZ1fF9nBvuNe4c4r2q5PnS1XY:stormer78.github.io:identity:webvh-v1-1
```

An example DID that follows the **draft** did:webvh v1.1 specification
([decentralized-identity/didwebvh#325](https://github.com/decentralized-identity/didwebvh/pull/325)).
It was generated with [didwebvh-rs](https://github.com/decentralized-identity/didwebvh-rs)
(branch `feat/didwebvh-v1.1`, feature `experimental-v1_1`).

> **Draft.** v1.1 is not a published specification and may still change. A
> did:webvh 1.0 resolver will refuse this log: it has no `updateKeys`, and its
> `method` is `did:webvh:1.1`. That refusal is expected.

| File | |
|---|---|
| [`did.jsonl`](did.jsonl) | the DID log, 4 entries |
| [`did-witness.json`](did-witness.json) | witness proofs for every entry |

## What each entry shows

| # | Signed by | Shows |
|---|---|---|
| 1 | Ed25519 **+** ML-DSA-65 (proof set) | **Creator keys bound into the SCID.** The SCID is computed with `versionId` set to the *signing key string*: both creators' multikeys, sorted, joined by a space. There is no `updateKeys`. `nextKeyHashes` commits to the keys for entry 2. Witnesses are one ML-DSA-44 and one Ed25519 `did:key`, threshold 1. |
| 2 | ML-DSA-65 | **Authorization by hash.** The signer's hash was in entry 1's `nextKeyHashes`. The entry adds a service and commits to new next keys. |
| 3 | ML-DSA-65 **+** ML-DSA-44 (proof set) | **Multiple proofs.** Every proof is verified, and both keys had to be committed. The entry adds an ML-DSA-44 verification method. |
| 4 | ML-DSA-65 | **Witness rotation.** The Ed25519 witness is replaced by an ML-DSA-65 one, the TTL changes, and the entry commits to the keys for the next update. |

Other points this log demonstrates:

- **ML-DSA multikeys are base64url** (`u…`; `ukC…` is ML-DSA-44 and `ukS…` is
  ML-DSA-65), as the W3C Quantum-Resistant Cryptosuites draft requires.
  Ed25519 stays `z6Mk…`. This applies to signers, verification methods and
  witnesses alike.
- **Post-quantum ratchet.** Entry 1 already has an ML-DSA proof, so every later
  entry must have at least one.
- **Used keys are never re-committed.** No key that has signed appears in a
  later `nextKeyHashes`.
- **Cryptosuites:** `eddsa-jcs-2022`, `mldsa44-jcs-2024` and `mldsa65-jcs-2024`,
  each used only with its own key type.
- **Verification methods** here use the long form `did:key:<mk>#<mk>`, as the
  did:webvh v1.1 draft writes it. The later examples
  ([upgrade](../webvh-upgrade/), [10 years](../webvh-v1-1-10y/)) use the
  shorter `#vm` fragment for ML-DSA keys, from
  [w3c-ccg/did-key-spec#78](https://github.com/w3c-ccg/did-key-spec/pull/78).
  didwebvh-rs accepts both.

## Resolve it

```bash
git clone -b feat/didwebvh-v1.1 https://github.com/decentralized-identity/didwebvh-rs
cd didwebvh-rs
cargo run --features experimental-v1_1 --example resolve -- 'did:webvh:Qmefmv2wCzh1men7uPwe9JZ1fF9nBvuNe4c4r2q5PnS1XY:stormer78.github.io:identity:webvh-v1-1'
```
