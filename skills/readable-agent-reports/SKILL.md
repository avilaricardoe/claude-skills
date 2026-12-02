---
name: readable-agent-reports
description: Format any message an automation sends a human, such as alerts, status reports, scheduled job summaries, and notification emails. Use when writing code or prompts that send reports or notifications to a person, when automated messages read as walls of text, or when designing what an alert should say.
---

# Readable agent reports

A report a human cannot digest in five seconds is a failed delivery, whatever it says. When writing anything an automation sends a person, apply this shape on every channel, and build it into the sending code or prompt so it holds when nobody is watching.

## The shape

1. **Headline**: one line in plain words saying what happened or what is needed. Urgency goes first when it exists: "Act now", "Decision needed", or "FYI". The reader should know from this line alone whether they can ignore the rest.
2. **Bullets**: three or four at most, one fact each, with a bold label first ("Who", "Why", "Cost", "Link"). Links get a short label, never a bare URL mid-sentence.
3. **Call to action**: one closing line, `Next: <the one thing, who does it, by when>`, or `Next: nothing, FYI`. Every report ends with exactly one of these.

Whatever needs the human goes on top. Detail, logs, and raw output go below it, in a thread, or behind a link, never interleaved.

## Rules

- A message that needs nothing from the reader is the headline plus at most one bullet.
- Use the channel's native formatting (Slack markup, HTML email, push notification fields). A plain-text dump into a rich channel is a failed delivery, not a fallback.
- Piled-up sentences, pipe-separated strings, and paragraphs over two lines all fail the five-second test; rewrite them as labeled bullets.
- One message per event. Updates about the same event go in the thread or edit, not as a new top-level message.
- Numbers beat adjectives: "3 of 14 failed" over "several failures".
- Never bury an error in a success-shaped message. If the run partly failed, the headline says so.

## When writing the sending code

Make the shape a function or template the automation must pass through, not a style suggestion in a prompt. Enforce the limits in code where possible: headline length, bullet count, the presence of a `Next:` line.
