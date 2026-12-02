# Claude Skills for AI Delivery

Four Agent Skills that teach Claude the delivery methods I use to run production AI: release gates, model swaps, agent state, and readable agent reports. Each one is the working version of a method published in my repos, packaged so Claude applies it in your sessions without being asked twice.

A skill is a folder with a SKILL.md inside: instructions Claude loads when your task matches the skill's description. You keep working the way you work; the skill changes what Claude does when the moment comes.

## The skills

- **ai-release-gates**: when you ask whether an AI feature is ready to ship, Claude walks it through the five-gate readiness check (sandbox, staging, shadow, pilot, scale) and tells you the current gate, the blockers, and the missing evidence.
- **model-swap**: when a model deprecation lands or you consider switching models, Claude runs the eight-phase swap runbook instead of treating it as a config change.
- **agent-state-handoff**: when you build anything that runs on a schedule, Claude designs the cross-run state properly: sentinel discipline, missed-run detection, and atomic writes, instead of hoping every run succeeds.
- **readable-agent-reports**: when your automation sends a human a message, Claude formats it to be digestible in five seconds: headline, a few labeled bullets, and one next action, instead of a wall of text.

## Install

For Claude Code, copy the skill folders into your skills directory:

```bash
git clone https://github.com/avilaricardoe/claude-skills
cp -r claude-skills/skills/* ~/.claude/skills/
```

Use `.claude/skills/` inside a project instead if you want them scoped to one repo. Any platform that supports Agent Skills can use the same folders.

Or install as a Claude Code plugin:

```
/plugin marketplace add avilaricardoe/claude-skills
/plugin install ai-delivery-skills@avilaricardoe
```

## Where the methods come from

Running AI voice and chat agents in production for real businesses, plus the scheduled agents that run my own operations. The long-form versions live in their own repos: [ai-release-readiness-framework](https://github.com/avilaricardoe/ai-release-readiness-framework), [model-swap-checklist](https://github.com/avilaricardoe/model-swap-checklist), [agent-state-handoff](https://github.com/avilaricardoe/agent-state-handoff), and [ai-incident-taxonomy](https://github.com/avilaricardoe/ai-incident-taxonomy).

Maintained by Ricardo Avila. I work as an AI delivery lead and senior TPM in Austin, TX; more at [512ai.co](https://512ai.co).
