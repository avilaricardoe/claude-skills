---
name: agent-state-handoff
description: Design cross-run state for scheduled or unattended automations. Use when building anything that runs on a schedule (cron, launchd, scheduled agents, recurring jobs) and needs memory between runs, meaning what the last run did, whether it finished, which runs never happened, and which counters carry forward.
---

# Agent state handoff

A scheduled job is amnesiac, and the dangerous failures live between runs: Tuesday's run dies silently, Wednesday's run assumes Tuesday happened, and by Friday the counters are fiction. When building anything scheduled, design the state handoff first, not after the first silent gap.

## The protocol

Give the job one JSON state file, owned by the job alone, and make every run follow this order:

1. **Read the state file before doing anything.**
2. **Check the run date.** If the last expected run's date is missing, previous runs never happened. Branch into an explicit catch-up, or log that the gap is being skipped. Never silently assume continuity.
3. **Check the sentinel.** The state carries a `completed_at` field written only after everything else succeeded. At the start of each run, write the new run date with the sentinel set to null; set it at the very end. A crash anywhere leaves the sentinel null, which the next run can see and treat as "last run died partway, its side effects may be partial".
4. **Verify claims against the owning system.** State saying "posted" or "sent" is the last run's claim. Before building on a claim that matters, confirm it with the system that owns the fact: the platform's API, the sent folder, the calendar. Delivery failures are silent exactly where the job's own logs say success.
5. **Write atomically.** Temp file in the same directory, then rename over the original, so a crash mid-write leaves valid state instead of half a JSON file.

## What goes in the file

Keep it small and human-readable: the agent's name, `run_date`, `completed_at`, the counters this job owns, and just enough identity of the last outputs (an id, a link) to verify claims. Content bigger than a few KB goes in an output directory, referenced by id.

## Rules when writing the code

- Counters the job owns are carried and updated, never recomputed. Numbers another system owns are read from that system every time and never cached in state.
- One writer per state file. Two jobs sharing writable state is how numbers drift.
- Pretty-print the JSON. The state file is the debugging interface when the job's output did not arrive at 7 am.

A reference implementation in about 80 lines of dependency-free Python: https://github.com/avilaricardoe/agent-state-handoff
