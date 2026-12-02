---
name: ai-release-gates
description: Walk an AI or LLM feature through a five-gate release readiness check (sandbox, staging, shadow, pilot, scale). Use when someone asks whether an AI feature is ready to ship, how to roll it out safely, what to test before launch, or for a release plan, launch checklist, or go/no-go call on anything built on an LLM.
---

# AI release gates

Assess the feature against five gates and report the current gate, the blockers to the next one, and the evidence that is missing. Never give a bare yes or no on readiness.

## First, establish three things

1. Blast radius: who sees the output (customers, internal users, nobody yet), and whether the feature touches money, bookings, or tenant data.
2. The behavior spec: what the feature must always do, must never do, and when it hands off to a human. If no must-never list exists, that is finding number one; help write it before any gate talk.
3. What evidence already exists: eval sets, test runs, shadow data, pilot results. Readiness is evidence, not confidence.

## The gates

Place the feature at the highest gate it has fully exited, using these exit bars:

1. **Sandbox**: every golden-set input produces an acceptable output, every must-never case refuses or escalates, and cost plus latency are measured. No real data or side effects involved.
2. **Staging**: the happy path and the failure paths (timeout, error, empty result) run against real integrations with fake targets, and tenant isolation is verified in the retrieval layer, never by the prompt.
3. **Shadow**: real traffic, suppressed outputs, enough volume to cover the input distribution. Every disagreement with the human or legacy outcome is classified. One must-never output in shadow fails the gate.
4. **Pilot**: a small named slice runs live with a human reading every output, the kill switch tested before launch, escalation exercised at least once, and written sign-off from the pilot owner.
5. **Scale**: evals run on a schedule in production, someone owns the alerts and the vendor's deprecation notices, and the rollback path has been exercised.

## Report format

- Current gate, in one line.
- Blockers: what stands between here and the next gate, each as a concrete task.
- Missing evidence: what was claimed but not shown.
- Skipped gates, if the user chooses to skip: record the skip and the reason explicitly in the plan. Skipping silently is the only forbidden move.

## Hard rules

- A missing or untested kill switch blocks pilot, whatever else is ready.
- Must-never violations are zero tolerance at every gate.
- Internal tools with no customer exposure may compress to sandbox, pilot, scale, written down as such.

The full framework with worksheets: https://github.com/avilaricardoe/ai-release-readiness-framework
