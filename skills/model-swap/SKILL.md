---
name: model-swap
description: Run a safe migration when the model behind a production AI feature changes. Use when someone mentions a model deprecation notice, upgrading to a newer model, switching providers, or asks what breaks when we change the model or how to test a model swap.
---

# Model swap

Treat the swap as a release, not a config change. Prompts accumulate tuning for one model's quirks; the next model has different formatting habits, tool-call behavior, refusal lines, and token economics, and none of that shows up in a smoke test.

Walk the user through eight phases and produce a swap plan with owners and dates. Do not jump to the cutover.

## The phases

1. **Inventory**: find every call site by searching the codebase for the model id, not by memory. Flag call sites on floating aliases, which swap without anyone deciding. Include scheduled jobs and background workers.
2. **Baseline**: run the full eval set on the current model and record cost per interaction and p95 latency from real traffic. Without this, nobody can say the new model is better or worse.
3. **Candidate eval**: identical set, new model, nothing else changed. Diff the failures by name in both directions; the same pass rate with a different failing set is a behavior change, not a wash. Must-never cases get zero tolerance.
4. **Prompt regression**: test system prompt lines that patch old-model behavior with and without them. Check output length drift, format contracts (JSON validity, field order), tool-call rate and argument quality, and refusal behavior on adversarial inputs.
5. **Cost and latency delta**: price the swap on the feature's real input-output token mix, never the list price. A cheaper model that writes longer answers can cost more. Surface any increase for approval before cutover.
6. **Staged cutover**: shadow on real traffic, then a small pilot slice with a human reading outputs, then full traffic. The old model stays callable behind a flag.
7. **Rollback gate**: before cutover, write down the metric, the threshold, and who decides. Test the switch back once.
8. **Watch window**: a named owner, a defined window (two weeks is a sound default for customer-facing features), the complaint channel read daily, and every real-world miss added to the regression set before the swap closes.

## Hard rules

- No cutover before phases 1 through 5 are complete.
- The rollback threshold is decided before the cutover, when nobody is defending the migration.
- If no eval set exists, building a minimal one is phase zero, and the deprecation deadline does not change that.

The full checklist with a fill-in worksheet: https://github.com/avilaricardoe/model-swap-checklist
