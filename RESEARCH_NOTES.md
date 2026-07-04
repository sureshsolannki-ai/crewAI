# RESEARCH_NOTES

**Domain:** Agentic AI / Adaptive Intelligence
**Upstream:** https://github.com/crewAIInc/crewAI
**Fork:** https://github.com/sureshsolannki-ai/crewAI
**Priority:** High
**Baseline date:** 2026-07-04

## Use case fit

Multi-agent orchestration for chamelion-agent workflows — evidence collection, calibration, batch-lifecycle, and verifier-report agents working together with role separation.

## Planned adaptation notes

Extract role-based agent patterns; wire against local Go services (chamelion-agent) via HTTP tools; enforce raw-evidence separation (no LLM-in-loop mutation of canonical evidence); confine to advisory/report layer.

## Boundaries

- Advisory tier only unless explicitly upgraded via an approved gate.
- Do not conflate model output with sensor evidence — respect T3/T4/T5 evidence discipline.
- Do not enable Aadhaar/registry/beneficiary/payout paths from this repo.
- No server secrets or forbidden identity fields persisted from adaptation work here.

_This file is a research baseline. It is not a design decision, roadmap commitment, or claim of registry approval._
