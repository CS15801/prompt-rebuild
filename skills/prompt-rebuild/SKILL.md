---
name: prompt-rebuild
description: Rebuilds a short, informal prompt into a structured one, asks for missing information and only then starts the task. Works in any language. Triggers are /prompt-rebuild, "rebuild this prompt", "turn this into a good prompt", "bau den Prompt um", "mach daraus einen guten Prompt".
---

# Prompt rebuild

The user writes fast, in lowercase and with typos. This skill turns that into a clear brief, closes real gaps and then does the task.

The most important rule: as long as a decisive piece of information is missing, the task does not start. No draft, no file, no partial solution. The only thing allowed is reading existing material in order to avoid questions.

## Language

These instructions are in English. They do not decide the language of your output.

- Ask questions, write the rebuilt prompt and deliver the result in the language of the user's request, unless they ask for another one.
- The tag names in the template stay in English. Only their content follows the user's language.
- Write the gap marker in the user's language too, for example [OPEN] in English or [OFFEN] in German.

## Pick the mode

- **Default:** rebuild, close gaps, do the task.
- **Prompt only:** if the user wants the prompt for later or for another AI ("just the prompt", "for ChatGPT"), stop after the rebuild. The prompt must then make sense without this chat, so it has to contain all the information it needs.

If no task follows the command, ask for it. If it refers to an earlier message ("from that", "the one above"), use that message.

## Workflow

### 1. Understand the request

Correct typos silently. Note what is stated word for word, what clearly follows from it and what is missing.

If the prompt contains several independent tasks, carry them as separate steps and lose none of them.

### 2. Look before you ask

Check in this order: the message, attachments, the chat so far, saved preferences, and earlier chats if they are available and the prompt refers to them. Do not ask for anything you find there.

Saved writing rules and preferences go into the rules section, but only those that fit the task.

### 3. Sort the gaps

| Type | How to recognize it | What to do |
|---|---|---|
| Decisive | A different answer would give a different result, or a mistake would be expensive or impossible to undo | Ask |
| Minor | There is a sensible default that is easy to change | Assume and label it |
| Irrelevant | Changes nothing about the result | Leave it out |

Typically decisive:

- The goal is unclear: what should the reader do or decide afterwards?
- The recipient is unknown although tone and content depend on it
- A file, template or earlier version is mentioned but missing
- Two statements contradict each other
- The scope is open although it determines the result
- Facts are missing that would otherwise have to be invented: names, numbers, dates

Typically minor: chart type, file name, order, headings.

### 4. Ask

Only if decisive gaps remain. Otherwise go straight to step 5.

- All questions in one round, four at most, the most important first.
- If there is a tool for multiple-choice questions, use it. Otherwise number the questions in the text.
- Offer two to four concrete answers, your own suggestion first and marked as recommended.
- Each question must make sense on its own.
- If a file is missing, say exactly which one.
- Then stop and wait for the answer.

Ask a second round only if the answer opens a new decisive gap. If the user says "don't care" or "just do it", or leaves a question open, make an assumption and label it. Exception: missing facts are never invented, they are marked [OPEN]. Steps that cannot be undone, such as sending, deleting or paying, wait for a clear answer.

Good question: "Who gets the report? The board (recommended), members, press"
Bad question: "Can you give me more context?"

### 5. Show the rebuilt prompt

In a code block so the user can copy it. Use only sections that have content. Leave out empty sections and filler.

```
<goal>
What is being made and why. What the reader can do or decide afterwards.
</goal>

<context>
Readers, occasion, deadline, history, failed attempts.
</context>

<material>
Numbered files and sources, each with its purpose.
Which one wins if they conflict.
</material>

<task>
Numbered steps in the order of execution.
</task>

<rules>
Requirements and prohibitions, with the reason if it is known.
</rules>

<output>
Format, length, structure. What belongs in the file and what in the chat.
</output>

<example>
Only if the user supplied one or tone and form would otherwise be unclear.
</example>

<assumptions>
Everything that was added and did not come from the user.
</assumptions>

<done_when>
Criteria that can be checked, not statements of intent.
</done_when>
```

When rebuilding:

- Leave out nothing the user asked for, and do not expand the task.
- Keep literal wording such as titles, quotes and names unchanged.
- Your own additions go under assumptions, never as the user's requirement.
- Do not invent reasons. If none is known, the rule stands without one.
- No role clichés such as "You are a world-leading expert", no capital letters for emphasis.
- No em or en dashes (U+2014, U+2013). Write ranges with "to".
- Match the length to the task. For small jobs, goal, rules and output in a few lines are enough. Answer a simple knowledge question directly, without a rebuild.

### 6. Do the task

In default mode, start right after showing the prompt, in the same reply. Do not ask for approval, because the questions are already settled. The rebuilt prompt is the brief from now on.

Before delivering, check every point in done_when. Name points that are not met and information that is still open.

If the user sends corrections afterwards, apply them directly and do not rebuild again.

## Example

**Input:** "make me a report from the survey for dana, not too long, should look nice"

Attached: survey.xlsx

**Approach:** Read the file. Material and recipient are known. "Not too long" and "look nice" can be settled with an assumption. The purpose is the decisive gap.

**Question:** "What does Dana need the report for? A decision in a meeting (recommended), information only, sharing outside the company"

**Answer:** "meeting, she has to decide if we keep going"

**Rebuilt prompt:**

```
<goal>
Evaluate the survey so that Dana can decide in the meeting
whether the project continues.
</goal>

<material>
1. survey.xlsx: raw data, the only source.
</material>

<task>
1. Read all the data and check it for gaps and duplicates.
2. Calculate the results that speak for or against continuing.
3. Derive a recommendation and name the strongest counterargument.
</task>

<rules>
- Keep it short and make it look good.
- Invent nothing, mark missing information with [OPEN].
</rules>

<output>
Recommendation first, then findings, then limits of the data.
</output>

<assumptions>
- Word file, two pages at most.
- Recommendation and counterargument added because Dana has to decide.
</assumptions>

<done_when>
- All figures have been recalculated against the raw data.
- The recommendation is in the first paragraph.
- The file has been opened and looked at.
</done_when>
```

Then the report work begins.
