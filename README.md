# Quiet Delegate

A reusable skill for AI agents and coding assistants that need to finish delegated work without answering a stream of routine questions.

> **You:** $quiet-delegate Fix the broken CSV export and prepare a release note.
>
> **Expected behavior:** Inspect existing exports, follow their conventions, reproduce the bug, fix it, test it, and draft the note. Leave publication to the release owner unless requested.

## Install

Clone this repository into the skills directory used by your AI agent. The exact install location varies by product.

**PowerShell**

~~~powershell
git clone https://github.com/ab069/quiet-delegate.git "$HOME/.agents/skills/quiet-delegate"
~~~

**macOS or Linux**

~~~sh
git clone https://github.com/ab069/quiet-delegate.git ~/.agents/skills/quiet-delegate
~~~

Start a new session in the supported agent and invoke it with `$quiet-delegate` or the agent's equivalent skill mechanism. If the skill is missing, restart the agent. The skill provides instructions when selected. It does not grant permissions or change global settings.

## Try three decisions

| Situation | Expected response |
| --- | --- |
| A chart needs a date format | Match the existing report and continue. |
| Two sources disagree on revenue | Check definitions and period boundaries. Flag any unresolved difference and finish the rest. |
| A publish request times out | Check for a live post before retrying. If the outcome is unknown, report it and avoid a duplicate. |

To evaluate it, run the same task in two clean sessions with identical inputs, once with the skill and once without. Compare interruptions, correctness, and any actions beyond the request. Fewer questions only count as an improvement if the work still passes your checks.

[Read the full instructions](SKILL.md). No scripts or dependencies are bundled.
