---
hip: 0000
title: Post-Quantum Block Proofs with an Address Book Chain
author: Akram AbouEmara (@akdev), Richard Bair (@rbair23), Leemon Baird (@lbaird), Keith Kowal (@Reccetech), Atul Mahamuni (@atul-hedera), Pratyay Mukherjee (@pratyay85), Jasper Potts (@jasperpotts), Ramkumar Sankar, Rohit Sinha (@rsinha)
working-group: TBD
requested-by: Hashgraph
discussions-to: <URL of the GitHub Pull Request for this HIP>
type: Standards Track
category: Core
needs-hiero-approval: Yes
needs-hedera-review: Yes
status: Draft
created: 2026-12-12
updated: 2026-12-12
---

## Abstract

This HIP proposes post-quantum block proofs: each block is signed by a list of post-quantum signatures from consensus nodes holding more than half of the network's consensus weight, instead of relying only on the TSS-based proof of [HIP-1200](./hip-1200.md), which is not post-quantum secure. Verifiers trust the nodes' post-quantum signing keys through a chain of address books anchored to the ledger ID. The HIP affects the consensus node and the block proof format of [HIP-1056](./hip-1056.md), and changes how block nodes store, verify and serve block proofs, including self-contained proofs on request.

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

- [HIP-1056](./hip-1056.md): Block Streams
- [HIP-1081](./hip-1081.md): Block Node
- [HIP-1200](./hip-1200.md): The hinTS threshold signature scheme

## Copyright/license

This document is licensed under the Apache License, Version 2.0 —
see [LICENSE](../LICENSE) or <https://www.apache.org/licenses/LICENSE-2.0>.
