# Prompt Rebuild

**English** | [Deutsch](README.de.md)

A Claude skill that turns a quick, messy prompt into a structured brief, asks about what is missing and then does the task.

You type "make me a report from the survey for dana, not too long". Claude reads the attached file, notices that the purpose is missing, asks one question with suggested answers, shows the rebuilt prompt and starts working.

## What it does

1. Checks the message, attachments, chat and saved preferences before asking anything.
2. Sorts the gaps. Decisive ones become questions, minor ones become labeled assumptions, the rest is dropped.
3. Asks once, four questions at most, each with concrete answers to pick from.
4. Shows the rebuilt prompt in a code block, with everything it added listed under `<assumptions>`.
5. Does the task and checks the result against `<done_when>`.

Missing facts are marked `[OPEN]` instead of invented. Sending, deleting and paying wait for a clear answer.

## Before and after

Prompt, with a survey file attached: *"make me a report from the survey for dana, not too long, should look nice"*

Without the skill, Claude starts right away. It guesses what Dana needs, picks length, structure and format itself and delivers something like:

> **Survey Report: Executive Summary**
> This report provides a comprehensive overview of the survey results, highlighting key findings, trends and recommendations...

With the skill, Claude first asks the one question that decides the result:

> What does Dana need the report for? A decision in a meeting (recommended), information only, sharing outside the company

Then it shows the rebuilt prompt, shortened here, and only then does the work:

```
<goal>
Evaluate the survey so that Dana can decide in the meeting
whether the project continues.
</goal>

<rules>
- Keep it short and make it look good.
- Invent nothing, mark missing information with [OPEN].
</rules>

<assumptions>
- Word file, two pages at most.
</assumptions>
```

The outputs above are written to illustrate the difference, not copied from one specific run. The full template is in [`SKILL.md`](skills/prompt-rebuild/SKILL.md).

## Installation

**Claude app (web, desktop):** download [prompt-rebuild.zip](https://github.com/CS15801/prompt-rebuild/raw/main/dist/prompt-rebuild.zip) and upload it as a skill in Claude's settings. **Claude Code:** run `git clone --depth 1 https://github.com/CS15801/prompt-rebuild.git && mkdir -p ~/.claude/skills && cp -r prompt-rebuild/skills/prompt-rebuild ~/.claude/skills/`. Then start any request with `/prompt-rebuild`.

## Languages

The instructions are in English. Questions, prompt and result come in the language you write in. Only the tag names stay English.

## Usage

```
/prompt-rebuild make me a report from the survey for dana, not too long
```

If you only want the prompt, for example for another AI, say so:

```
/prompt-rebuild just the prompt, for ChatGPT: ...
```

## Limits

The skill slows small things down. For a simple question it is meant to answer directly, without a rebuild.

It bans em and en dashes in the rebuilt prompt. That is a house rule. To drop it, delete the line in step 5 of `SKILL.md`.

## License

[MIT](LICENSE)
