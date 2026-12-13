# Ten years of a did:webvh 1.1 DID (draft), post-quantum throughout

```
did:webvh:QmbDfMQinXQRboEjBvDM75DSZH5cikhEsjXnAWjEbuZ79p:stormer78.github.io:identity:webvh-v1-1-10y
```

A **simulated** ten-year history of a DID under the **draft did:webvh 1.1**
([decentralized-identity/didwebvh#325](https://github.com/decentralized-identity/didwebvh/pull/325)).
It has 120 monthly log entries, signed with **ML-DSA-65** throughout. The
`versionTime`s are simulated monthly dates (the 1st of each month, Dec 2016
– Nov 2026). The log was generated in one run.

It was generated with
[didwebvh-rs](https://github.com/decentralized-identity/didwebvh-rs) (branch
`feat/didwebvh-v1.1`, feature `experimental-v1_1`).

What happens each month:

- **Key rotation.** The key whose hash was committed the month before signs
  the entry. The entry commits to two fresh keys, a primary and a backup.
  There is no `updateKeys`, and no key ever signs twice.
- **Witness rotation.** There are 4 ML-DSA-65 witnesses with a threshold of
  3. One witness is replaced every 6 months.
- **Document key rotation.** Each January the DID document's assertion key
  is replaced (`#key-2017`, `#key-2018`, …).

| | |
|---|---|
| Log entries | 120 |
| [`did.jsonl`](did.jsonl) | ~1.5 MB, about 12.9 KB per entry. That includes an ML-DSA-65 key in the DID document of every entry. |
| [`did-witness.json`](did-witness.json) | ~174 KB. One proof per witness covers every earlier entry. |

## Compared with did:webvh 1.0

The same scenario run under 1.0 and 1.1 with ML-DSA-65 keys
(`generate_history --spec`, with no document key) gives:

| | 1.0 | 1.1 |
|---|---|---|
| `did.jsonl` | 2.14 MB | 1.16 MB (**−45%**) |
| `did-witness.json` | 230 KB | 167 KB (−27%) |
| Verify the full history | 1.8 s | 0.14 s |

The savings come from three changes:

1. **No `updateKeys`.** v1.0 republishes the full ML-DSA-65 keys every month.
2. **The `#vm` fragment.** did:key verification methods use the fixed
   fragment `#vm` from
   [w3c-ccg/did-key-spec#78](https://github.com/w3c-ccg/did-key-spec/pull/78),
   so each proof doesn't repeat the ~2.6 KB key.
3. **base64url multikeys.** These are required by the W3C Quantum-Resistant
   Cryptosuites draft and are fast to decode. The base58 keys that v1.0 uses
   cost about 1.5 ms each to decode at this size, which is most of the
   difference in verification time.

## Resolve it

```bash
git clone -b feat/didwebvh-v1.1 https://github.com/decentralized-identity/didwebvh-rs
cd didwebvh-rs
# the log is ~1.5 MB; the resolver's default download limit is 200 KB
cargo run --release --features experimental-v1_1 --example resolve -- --max-size-kb 4000 \
  'did:webvh:QmbDfMQinXQRboEjBvDM75DSZH5cikhEsjXnAWjEbuZ79p:stormer78.github.io:identity:webvh-v1-1-10y'
```
