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

[Back to portfolio](../README.md)
