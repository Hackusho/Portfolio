# Pirate Nation — Full-stack product engineering

**Evidence:** [Public engineering case study](https://github.com/PrimalTree/pirateNation/blob/main/docs/PORTFOLIO.md).

The project combines Next.js public and administrative routes, Supabase-backed data, asynchronous score polling, polls, sponsorship and donation features. The worker prototype explores scheduling, retries and deduplication.

```mermaid
flowchart LR
 A[Fan interface] --> B[Next.js]
 C[Administration] --> B
 B --> D[API and authentication]
 D --> E[Supabase]
 F[Score polling] --> E
```

**Next evidence:** reproducible build, durable queue, authorization and payment integration tests, screenshots and deployment verification.

[Portfolio](../README.md)
