[![BIKES Cardano stake pool](assets/bikes-header.png)](https://www.cardanobikes.com)

# BIKES Cardano Stake Pool

Nate, operator of the **BIKES** Cardano stake pool (bare metal, Chicago). This page collects my post-quantum and cryptography work for Cardano's Plutus: measured costs, test vectors and draft proposals.

## Delegate to BIKES

Ticker **BIKES** · `pool1xdgzul0qespnz56zzrckwf4hcryyql9ypc4tya2dlu9a22h43ag`

[cardanobikes.com](https://www.cardanobikes.com) · [pool.pm](https://pool.pm/pool1xdgzul0qespnz56zzrckwf4hcryyql9ypc4tya2dlu9a22h43ag) · [Cexplorer](https://cexplorer.io/pool/pool1xdgzul0qespnz56zzrckwf4hcryyql9ypc4tya2dlu9a22h43ag)

## Post-quantum work

**Start here:** [Post-quantum Cardano, today](https://github.com/cardanobikes/post-quantum-cardano): what can protect ADA from quantum computers now, what it costs, and what builtins would change.

All costs are measured with the `uplc-judge` from [improve.blue](https://github.com/Ryun1/improve.blue) (Ryun1) using its pinned PV11 mainnet cost model. A transaction's limits are 10B CPU and 16.5M memory.

## Repositories

| Repo | What it is | Headline result |
|---|---|---|
| [plutus-falcon](https://github.com/cardanobikes/plutus-falcon) | Falcon-512 signature verification in a Plutus script | 0.560 ADA with ETHFALCON's Keccak-PRNG hash; 1.32 ADA with standard SHAKE256. Both fit one transaction |
| [plutus-keccak-builtin](https://github.com/cardanobikes/plutus-keccak-builtin) | Draft proposal for a Keccak-f[1600] permutation builtin | One permutation costs ~0.084 ADA in a script today, so at most 16 fit in one transaction; ML-DSA-44 needs ~99 |
| [plutus-secp256r1](https://github.com/cardanobikes/plutus-secp256r1) | Draft proposal for a P-256 (passkey / WebAuthn) signature builtin | One check costs 0.744 ADA in hand-written UPLC and 0.918 ADA (66% of a transaction's memory) in plain Aiken, against ~0.003 ADA for the existing secp256k1 builtin |
| [aiken-wots-c](https://github.com/cardanobikes/aiken-wots-c) | WOTS+C one-time signature verifier in Aiken (spike for improve.blue #50) | 0.0780 ADA at S = 640; exact signer grinding table; SHA-256 vs Blake2b-256 compared end to end |
| [kes-pq-header-spike](https://github.com/cardanobikes/kes-pq-header-spike) | Working post-quantum KES with ML-DSA-44 leaves, three layouts (spike for improve.blue #51) | 3,924-byte header signature with a hashed leaf key, under the 5,000-byte MBHS-01 cap. Ported as is, cardano-base's CompactSumKES is 5,204 and SumKES 5,364, both over it. Whole headers measured too: post-quantum cold keys fit (4,234 bytes) with a hash of the cold key in the header and the operational certificate on chain |
| [cardano-pq-vault](https://github.com/cardanobikes/cardano-pq-vault) | Post-quantum vault: each one-time WOTS+C key has its own address, and funds move to a new key on every spend; a WOTS+C take on [HarmonicLabs/winternitz-vault](https://github.com/HarmonicLabs/winternitz-vault), the first Cardano Winternitz vault | 0.0868 ADA to execute per spend, measured with a full ScriptContext; sweeping deposits checks the signature once (two for 0.0903 ADA); 0.377–0.389 ADA in total fees on preprod; v5 adds an owner-key path that the quantum canary closes (0.223 ADA on preprod) |
| [cardano-passkey-wallet](https://github.com/cardanobikes/cardano-passkey-wallet) | Script wallet controlled by a passkey (Face ID, Touch ID, security key), with no secp256r1 builtin | 0.365 ADA to execute per spend with half-size verification (26% of a transaction's memory), 0.63 ADA in total fees on preprod; a spend approved with a real Touch ID passkey; v2 is also its own stake and DRep credential. Not post-quantum on its own; v4 closes the passkey path once the quantum canary is claimed and adds a WOTS+C recovery key (0.474 ADA recovery sweep on preprod) |
| [cardano-falcon-wallet](https://github.com/cardanobikes/cardano-falcon-wallet) | Post-quantum wallet with a reusable address: Falcon-512 (many-time), one signature check per transaction | 0.566 ADA to execute per spend (31% of a transaction's memory) with the ETHFALCON hash, 0.94 ADA in total fees on preprod; 1.327 ADA with standard SHAKE256 Falcon; v2 is also its own stake and DRep credential |
| [cardano-slh-dsa-wallet](https://github.com/cardanobikes/cardano-slh-dsa-wallet) | Post-quantum wallet on a final NIST standard (SLH-DSA, FIPS 205, hash-based), reusable address, one signature check per transaction | 0.303 ADA to execute per spend (16% of a transaction's memory), 0.89 ADA in total fees on preprod; v2 is also its own stake and DRep credential: on preprod it delegated, registered as a DRep, voted and withdrew with one key |
| [cardano-lms-wallet](https://github.com/cardanobikes/cardano-lms-wallet) | Post-quantum wallet on LMS hash-based signatures (RFC 8554), reusable address, 1,024 spends per key, with the leaf index kept on chain so a leaf can't sign twice | 0.097 ADA to execute per spend; 0.424–0.457 ADA in total fees on preprod, the cheapest reusable post-quantum wallet here |
| [cardano-dual-pq-wallet](https://github.com/cardanobikes/cardano-dual-pq-wallet) | Post-quantum wallet that needs two signatures from two families on every transaction: Falcon-512 (lattice) and SLH-DSA (hash-based, FIPS 205), so funds stay safe if either family falls | 0.864 ADA to execute per spend (57% of a transaction's CPU, 48% of its memory), 1.71 ADA in total fees on preprod; also its own stake and DRep credential |
| [cardano-hfwatch](https://github.com/cardanobikes/cardano-hfwatch) | Hard-fork readiness read straight from your own node's database: the share of blocks and active stake signalling the next protocol version. No db-sync, no APIs, no dependencies | Two mainnet epochs in about 2 seconds; live for the Dijkstra hard fork at [cardanobikes.com/hardfork.html](https://www.cardanobikes.com/hardfork.html) |
| [cardano-pool-pq-registry](https://github.com/cardanobikes/cardano-pool-pq-registry) | A stake pool commits to a post-quantum key now, signed by its cold key, in transaction metadata; only the registered post-quantum key can replace it (experimental convention, one-file Python tool) | About 190 bytes and 0.17 ADA for a commitment, 0.53 ADA with the key and its proof; on preprod a forged second registration was ignored |
| [cardano-quantum-canary](https://github.com/cardanobikes/cardano-quantum-canary) | A secp256k1 bounty nobody holds the key to, and a gate whose cheap Ed25519 path closes once the canary is claimed | 0.215 ADA a spend through Ed25519 while the canary stands, 0.921 ADA through SLH-DSA after; claimed and closed on preprod. Every wallet above is gated on it (LMS, SLH-DSA and Falcon v4, passkey v4, vault v5) |

## improve.blue challenges

- **aiken-lms** (LMS signatures in Plutus V3): record held by `cardanochest-marker-byte` (PR #42), after `cardanochest-one-stride` (PR #38). Each was audited against an extended set of reject cases beyond the judge's own.
- **plutus-slh-dsa** (SLH-DSA signatures in Plutus V3): record held by `cardanochest-shared-prefix` (PR #37).
- **mldsa44-verify** (ML-DSA-44 verification in C): three promoted records, `cardanobikes-sparse-ct1` (#89), `cardanobikes-early-hints` (#91) and `cardanobikes-sparse-ct1-2` (#93, 2.69×). Others have built on them since.
- **plutus-ml-dsa-44** (ML-DSA-44 in Plutus V3): `cardanobikes-try2-20261210` (#57) was promoted at 28.6×. Others have built on it since.

## Credits

This account was formerly **cardanochest**: improve.blue records, submission ids and the wallets' on-chain domain tags keep that name.

The challenges, judge and cost model are by Ryun1 / improve.blue. Each repository lists the papers, specifications and people its work builds on. Research, code and measurements were done with Claude (Anthropic) as an AI assistant.
