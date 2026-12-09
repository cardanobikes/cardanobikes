# cardanochest

Nate, operator of the **BIKES** Cardano stake pool (bare metal, Chicago). This page collects my post-quantum and cryptography work for Cardano's Plutus: measured costs, test vectors and draft proposals.

**Start here:** [Post-quantum Cardano, today](https://github.com/cardanochest/post-quantum-cardano): what can protect ADA from quantum computers now, what it costs, and what builtins would change.

All costs are measured with the `uplc-judge` from [improve.blue](https://github.com/Ryun1/improve.blue) (Ryun1) using its pinned PV11 mainnet cost model. A transaction's limits are 10B CPU and 16.5M memory.

## Repositories

| Repo | What it is | Headline result |
|---|---|---|
| [plutus-falcon](https://github.com/cardanochest/plutus-falcon) | Falcon-512 signature verification in a Plutus script | 0.560 ADA with ETHFALCON's Keccak-PRNG hash; 1.32 ADA with standard SHAKE256. Both fit one transaction |
| [plutus-keccak-builtin](https://github.com/cardanochest/plutus-keccak-builtin) | Draft proposal for a Keccak-f[1600] permutation builtin | One permutation costs ~0.084 ADA in a script today, so at most 16 fit in one transaction; ML-DSA-44 needs ~99 |
| [plutus-secp256r1](https://github.com/cardanochest/plutus-secp256r1) | Draft proposal for a P-256 (passkey / WebAuthn) signature builtin | One check costs 0.744 ADA in hand-written UPLC and 0.918 ADA (66% of a transaction's memory) in plain Aiken, against ~0.003 ADA for the existing secp256k1 builtin |
| [aiken-wots-c](https://github.com/cardanochest/aiken-wots-c) | WOTS+C one-time signature verifier in Aiken (spike for improve.blue #50) | 0.0780 ADA at S = 640; exact signer grinding table; SHA-256 vs Blake2b-256 compared end to end |
| [kes-pq-header-spike](https://github.com/cardanochest/kes-pq-header-spike) | Working post-quantum KES with ML-DSA-44 leaves, three layouts (spike for improve.blue #51) | 3,924-byte header signature with a hashed leaf key, under the 5,000-byte MBHS-01 cap. Ported as is, cardano-base's CompactSumKES is 5,204 and SumKES 5,364, both over it |
| [cardano-pq-vault](https://github.com/cardanochest/cardano-pq-vault) | Post-quantum vault: each one-time WOTS+C key has its own address, and funds move to a new key on every spend; a WOTS+C take on [HarmonicLabs/winternitz-vault](https://github.com/HarmonicLabs/winternitz-vault), the first Cardano Winternitz vault | 0.0868 ADA to execute per spend, measured with a full ScriptContext; sweeping deposits checks the signature once (two for 0.0903 ADA); about 0.39 ADA in total fees (estimate) |
| [cardano-passkey-wallet](https://github.com/cardanochest/cardano-passkey-wallet) | Script wallet controlled by a passkey (Face ID, Touch ID, security key), with no secp256r1 builtin | 0.732 ADA to execute per spend (52% of a transaction's memory), one passkey check per transaction, checked with a real Touch ID passkey; P-256 alone 0.724 ADA in plain Aiken with inversion hints |
| [cardano-falcon-wallet](https://github.com/cardanochest/cardano-falcon-wallet) | Post-quantum wallet with a reusable address: Falcon-512 (many-time), one signature check per transaction | 0.566 ADA to execute per spend (31% of a transaction's memory) with the ETHFALCON hash; 1.327 ADA with standard SHAKE256 Falcon |
| [cardano-slh-dsa-wallet](https://github.com/cardanochest/cardano-slh-dsa-wallet) | Post-quantum wallet on a final NIST standard (SLH-DSA, FIPS 205, hash-based), reusable address, one signature check per transaction | 0.303 ADA to execute per spend (16% of a transaction's memory); about 0.88 ADA in total fees (estimate) |

## improve.blue challenges

- **aiken-lms** (LMS signatures in Plutus V3): entries `cardanochest-one-stride` (PR #38) and `cardanochest-marker-byte` (PR #42), each audited against an extended set of reject cases beyond the judge's own.
- **plutus-slh-dsa** (SLH-DSA signatures in Plutus V3): entry submitted.

## Credits

The challenges, judge and cost model are by Ryun1 / improve.blue. Each repository lists the papers, specifications and people its work builds on. Research, code and measurements were done with Claude (Anthropic) as an AI assistant.
