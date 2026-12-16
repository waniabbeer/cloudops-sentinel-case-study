# CloudOps Sentinel — Incident Response Copilot

On-call site reliability, DevOps, and platform engineers operating 24/7 production commerce services lose critical response minutes hunting across scattered runbooks, rollback procedures, and postmortems to verify which remediation steps apply to a live outage. Traditional search returns partial matches without checking whether evidence is sufficient, while naive assistants risk hallucinating confident instructions from weak context or missing current external guidance when internal documentation falls short.

This repository documents the architecture, empirical evaluation, and engineering trade-offs behind **CloudOps Sentinel**, a Self-RAG incident-response copilot that prioritizes private operational runbooks, validates grounding and usefulness before responding, preserves multi-turn incident context, and falls back to external web search only when internal evidence is insufficient.

## Contents

- **[Architecture Diagram](./architecture.md)** — System components, request and ingestion data flow, and security boundaries showing where sign-in and sensitive-data masking happen (explicitly distinguishing implemented runtime components from planned security controls).
- **[Evaluation Report](./evaluation-report.md)** — Evaluation dataset (`n = 6` logged audit runs), routing and verification metrics, full results table, and five concrete failures encountered and fixed.
- **[One-Page Decision Record](./decision-record.md)** — Architectural choices made, alternatives rejected with rationale, and prioritized improvements given more time.
