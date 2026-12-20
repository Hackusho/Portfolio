# Agent Harness — local-first engineering tooling

**Status:** Independent v0.1 prototype, migrated to a private repository in December 2026. This is new code derived from previously discussed workflow requirements, not recovered historical source.

## Implementation

A Python standard-library CLI initializes README, AGENTS and ROADMAP contracts without overwriting existing files; checks contract presence; and validates structured JSON task definitions (objective, constraints, acceptance criteria and stop condition). Initialization is explicit, and the tool never executes shell commands, makes model calls or claims that acceptance criteria passed.

## Evidence

The remote source was inspected at commit `ac7e47c2`. It contains eight files, including nine unittest test methods covering initialization, preservation of existing files, task validation and CLI errors. Prior local verification recorded nine passing tests; a fresh isolated archive run on Python 3.13.5 on December 20, 2026 also passed 9/9. No new cloud verification was performed, and no GitHub Actions runs exist for this repository.

## Limits and next milestone

Document presence does not prove scope approval; task schema validation does not prove execution or quality. Automated agents, independent review and wiki generation are not implemented. Further work should be motivated by actual product needs.

[Back to portfolio](../README.md)
