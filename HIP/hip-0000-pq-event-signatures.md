---
hip: 0000
title: Post-Quantum Event Signatures for Consensus Nodes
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

This HIP proposes moving the signatures that consensus nodes place on gossiped events, and the node keys that produce them, from RSA to a post-quantum signature scheme. Event signatures only protect nodes from each other during gossip and are not published in the block stream, so the scheme can be replaced quickly if it is ever weakened. The HIP affects the consensus node and the event signing certificate that nodes register in the address book through `NodeCreate` and `NodeUpdate` ([HIP-869](./hip-869.md)).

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

- [HIP-869](./hip-869.md): Dynamic Address Book - Stage 1 - HAPI Endpoints

## Copyright/license

This document is licensed under the Apache License, Version 2.0 —
see [LICENSE](../LICENSE) or <https://www.apache.org/licenses/LICENSE-2.0>.
