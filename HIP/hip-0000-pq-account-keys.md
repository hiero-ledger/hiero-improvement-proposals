---
hip: 0000
title: Post-Quantum Keys for Accounts, Tokens and Topics
author: Akram AbouEmara (@akdev), Richard Bair (@rbair23), Leemon Baird (@lbaird), Keith Kowal (@Reccetech), Atul Mahamuni (@atul-hedera), Pratyay Mukherjee (@pratyay85), Jasper Potts (@jasperpotts), Ramkumar Sankar, Rohit Sinha (@rsinha)
working-group: TBD
requested-by: Hashgraph
discussions-to: <URL of the GitHub Pull Request for this HIP>
type: Standards Track
category: Service
needs-hiero-approval: Yes
needs-hedera-review: Yes
status: Draft
created: 2026-12-12
updated: 2026-12-12
---

## Abstract

This HIP proposes adding ML-DSA-87 (FIPS 204, the standardized form of Dilithium Level 5) as a new primitive key type in the HAPI `Key` structure, alongside ED25519 and ECDSA (secp256k1), so that users can protect their assets against quantum attacks. ML-DSA-87 keys can secure accounts, crypto transfers, tokens and topics, either alone or combined with an existing classical key in a threshold key so that both must sign, and existing accounts can rotate to them without changing their account ID. The HIP also defines the transaction size, fee and throttle changes needed for the larger post-quantum keys and signatures; it affects the consensus node, HAPI and the SDKs, and does not cover the use of post-quantum keys through EVM system contracts.

## Motivation

TBD

## Rationale

TBD

## User stories

TBD

## Specification

TBD

### Impact on Mirror Node

TBD

### Impact on SDK

TBD

## Backwards Compatibility

TBD

## Network Optionality

TBD

## Security Implications

TBD

## How to Teach This

TBD

## Reference Implementation

TBD

## Rejected Ideas

TBD

## Open Issues

TBD

## References

- FIPS 204, Module-Lattice-Based Digital Signature Standard: <https://csrc.nist.gov/pubs/fips/204/final>
- [HIP-1086](./hip-1086.md): Jumbo EthereumTransaction
- [HIP-1261](./hip-1261.md): Simple Fees
- [HIP-1300](./hip-1300.md): Increased Transaction Size for Governance Accounts

## Copyright/license

This document is licensed under the Apache License, Version 2.0 —
see [LICENSE](../LICENSE) or <https://www.apache.org/licenses/LICENSE-2.0>.
