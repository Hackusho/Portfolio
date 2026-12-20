# Metamorphic Testing for Smart Contract Validation

**Peer-reviewed research · IEEE SANER-C 2025 · IWBOSE workshop**

Irving Jared Villanueva, Madhusudan Srinivasan, and Faqeer Ur Rehman. *Metamorphic Testing for Smart Contract Validation: A Case Study of Ethereum-Based Crowdfunding Contracts*. Proceedings of IEEE SANER 2025 Companion, pp. 97–105.

- [IEEE publication](https://ieeexplore.ieee.org/abstract/document/11272161)
- [DOI](https://doi.org/10.1109/SANER-C66551.2025.00021)
- [Open preprint](https://arxiv.org/abs/2501.09955)
- [Conference program](https://conf.researchr.org/details/saner-2025/saner-2025-workshops-track/28/Metamorphic-Testing-for-Smart-Contract-Validation-A-Case-Study-of-Ethereum-Based-Cro)
- [DBLP record](https://dblp.org/rec/conf/saner/VillanuevaSR25.html)

## Problem and method

The study applies metamorphic testing to Ethereum crowdfunding contracts, where a conventional test oracle may be difficult to specify. The authors define relationships between inputs and expected changes in contract behavior, then evaluate their ability to detect injected faults using Vertigo mutation testing.

```mermaid
flowchart LR
 A[Contract and properties] --> B[Metamorphic relations]
 B --> C[Paired test cases]
 D[Mutation testing] --> E[Fault detection]
 C --> E
 E --> F[Mutation score]
```

## Published results

| Metric | Result reported in paper |
|---|---:|
| Overall mutants detected | 25.65% |
| Best-performing relation mutation detection rate | 89% |

These results are the co-authored study's published findings, not newly reproduced benchmarks. They apply to the investigated contract and experimental design, not all smart contracts.

**Contribution:** First-listed co-author. Specific individual implementation responsibilities are not asserted without further documentation.

## Research source recovery (December 2026)

A surviving local directory contains five Solidity files whose names and byte lengths match the [upstream GPL-3.0 EtherCrowdfunding repository](https://github.com/giobart/EtherCrowdfunding), alongside 17 JavaScript research test files with metamorphic-relation identifiers. The upstream default branch has four differently named test files. This supports identifying a candidate research artifact, but byte lengths alone do not establish identical content, authorship or completeness. A separate small Solidity testing prototype was also located. Source contents, execution, mutation results and permission to redistribute collaborative modifications remain unverified. The research implementation will be preserved separately from the upstream project and any public release will retain required attribution and licensing.

## Source review and preservation

The recovered research archive was inspected on December 19, 2026. All five Solidity files match upstream Git blob SHA-1 identifiers exactly. The 17 research JavaScript files and one separate prototype test passed Node syntax checks (18/18); no EVM execution or mutation benchmark was performed. The snapshot has missing relation identifiers and test-oracle issues that require reconciliation with the published experimental version. A curated private recovery package preserves original source bytes, upstream licensing and dependency manifests; publication of collaborative code remains subject to permission and attribution.

## Migration status (December 20, 2026)

The 33-file archival source snapshot is now present in the private personal research repository at commit `e8d43388`. Public redistribution remains subject to collaborator permissions and licensing. The paper remains the public evidence; no new mutation results or individual authorship claims have been added.

[Back to portfolio](../README.md)
