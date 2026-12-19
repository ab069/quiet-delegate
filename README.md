# Quiet Delegate

A Codex skill for handing off work without answering a stream of routine questions.

> **You:** $quiet-delegate Fix the broken CSV export and prepare a release note.
>
> **Expected behavior:** Inspect existing exports, follow their conventions, reproduce the bug, fix it, test it, and draft the note. Leave publication to the release owner unless requested.

## Install

Clone this repository into your personal skills directory.

**PowerShell**

~~~powershell
git clone https://github.com/ab069/quiet-delegate.git "$HOME/.agents/skills/quiet-delegate"
~~~

**macOS or Linux**

~~~sh
git clone https://github.com/ab069/quiet-delegate.git ~/.agents/skills/quiet-delegate
~~~

Start a new Codex session and invoke it with `$quiet-delegate`. If the skill is missing, restart Codex. The skill provides instructions when selected. It does not grant permissions or change global settings.

## Try three decisions

| Situation | Expected response |
| --- | --- |
| A chart needs a date format | Match the existing report and continue. |
| Two sources disagree on revenue | Check definitions and period boundaries. Flag any unresolved difference and finish the rest. |
| A publish request times out | Check for a live post before retrying. If the outcome is unknown, report it and avoid a duplicate. |

To evaluate it, run the same task in two clean sessions with identical inputs, once with the skill and once without. Compare interruptions, correctness, and any actions beyond the request. Fewer questions only count as an improvement if the work still passes your checks.

[Read the full instructions](SKILL.md). No scripts or dependencies are bundled.
