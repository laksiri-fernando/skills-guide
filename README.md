# Skills Guide

## How to Write Your Own Skills for Claude Code
Skills are instruction files that teach Claude how to handle specific tasks — like a cheat sheet Claude reads before tackling a job. Here's the full process from scratch.

## What Is a Skill?
A skill is a folder containing a SKILL.md file (and optionally scripts, references, and assets). When you ask Claude to do something, it checks available skills, reads the relevant one, and follows its instructions.

```text
my-skill/
├── SKILL.md          ← required: the brain of the skill
├── scripts/          ← optional: reusable code Claude can run
├── references/       ← optional: docs Claude can look up
└── assets/           ← optional: templates, fonts, etc.
```

### Step 1 — Decide What Your Skill Does

Before writing anything, answer these questions:

What task should this skill help Claude do? (e.g., "generate weekly status reports", "convert CSVs to formatted Excel files")

When should it trigger? What phrases would a user type? (e.g., "write a status update", "make a report")

What should the output look like? A file? A specific format? Plain text?


### Step 2 — Create the Folder and SKILL.md

Make a folder named after your skill (use lowercase with hyphens):

```bash
mkdir my-skill
touch my-skill/SKILL.md
```

Open SKILL.md and start with the required YAML frontmatter at the very top:
```markdown
---
name: my-skill
description: >
  Use this skill when the user wants to [do X]. Triggers when the user
  mentions [keywords], asks for [type of output], or needs [specific context].
  Always use this for [scenario] even if they don't say it explicitly.
---

# My Skill

Brief explanation of what this skill does and why.

## When to use it
[Explain the scenarios]

## Steps
1. Do this first
2. Then do this
3. Output should look like this

## Output format
ALWAYS use this structure:
[describe the format]

## Example
Input: "Make me a weekly report for the dev team"
Output: A markdown report with sections: Summary, Completed, Blockers, Next Steps
Key rule: The description in the frontmatter is what makes Claude decide to use the skill. Make it descriptive and slightly "pushy" — list the keywords and scenarios clearly.
```

### Step 3 — Write Good Instructions Inside the Skill

Think of the body of SKILL.md as instructions you'd give to a smart human assistant. Tips:

Use imperative language — "Always include a summary section", "Never skip the output format"
Give examples — show what good input/output looks like

Explain the why — "Include a summary because stakeholders skim reports"

Keep it under ~500 lines — if it's longer, split content into references/ files and tell Claude when to read them


### Step 4 — Test It

Come up with 2–3 realistic prompts a real user would type, like:

"Write a status update for the backend team"

"Generate a sprint report from these notes"

Try them out and see if Claude reads your skill and follows the instructions correctly. Ask yourself:

Did Claude trigger the skill when it should have?

Did the output match what you described?

Were any steps missed or unclear?


### Step 5 — Iterate and Improve

Based on your tests, refine the skill:

If Claude didn't trigger the skill → improve the description with more keywords and trigger phrases

If Claude followed instructions incorrectly → add clearer steps, examples, or explicit "ALWAYS/NEVER" rules

If the output wasn't quite right → define the format more precisely, maybe with a template

Repeat until you're happy with the results.

### Step 6 — Install the Skill

Skills go in a skills/ directory that Claude Code has access to. The exact path depends on your Claude Code setup, but typically:

```bash
~/.claude/skills/my-skill/SKILL.md
```

Or package it as a .skill file if you want to share it.

Quick Reference: Skill Structure

| Part | Required? | Purpose |
|------|-----------|---------|
| name (frontmatter) |✅ Yes | Identifies the skill |
| description (frontmatter) | ✅ Yes | Tells Claude when to use the skill |
| Body of SKILL.md | ✅ Yes| The actual instructions | 
| scripts/ folder | Optional | Reusable code Claude can execute | 
| references/ folder | Optional | Extra docs Claude loads when needed | 
| assets/ folder | Optional | Templates, fonts, static files |

### A Simple Example — "Daily Standup Skill"
```markdown
---
name: standup-writer
description: >
  Use this skill when the user wants to write a daily standup, scrum update,
  or team status message. Trigger on phrases like "write my standup",
  "daily update", "what did I work on", or "team update". Use this even if
  they just say "standup" casually.
---

# Standup Writer

Helps write concise daily standup messages in the standard format.

## Format
ALWAYS use exactly this structure:

**Yesterday:** [What was completed]
**Today:** [What's planned]  
**Blockers:** [Anything blocking progress, or "None"]

## Instructions
1. Ask the user what they worked on if they haven't said
2. Keep each section to 1–3 bullet points
3. Use plain, clear language — no jargon
4. Keep the whole thing under 100 words

## Example
Input: "I fixed the login bug and today I'm working on the dashboard"
Output:
**Yesterday:** Fixed the login authentication bug
**Today:** Working on the dashboard UI
**Blockers:** None
```

### Deploy skill

```bash

# claude code
gh skill install laksiri-fernando/skills-guide standup-writer --agent claude-code

# opencode
gh skill install laksiri-fernando/skills-guide standup-writer --agent opencode
```

### New Skill with Assets, References and Scripts

Meeting Notes Formatter

#### Folder structure
```text
~/.claude/skills/meeting-notes/
├── SKILL.md              ← main instructions
├── scripts/
│   └── extract_action_items.py   ← script Claude can run
├── references/
│   └── formatting-guide.md       ← detailed rules Claude reads when needed
└── assets/
    └── template.md               ← output template Claude fills in
```

#### The files

`SKILL.md`

```markdown
---
name: meeting-notes
description: Format raw meeting notes into a structured summary. Use when
  the user pastes meeting notes, says "format my notes", "clean up these
  notes", or "summarize this meeting". Extracts action items, decisions,
  and attendees automatically.
allowed-tools: Bash(python3 *)
---

# Meeting Notes Formatter

Turns raw, messy meeting notes into a clean structured summary.

## Steps

1. Read the raw notes the user provides
2. Use the template in [assets/template.md](assets/template.md) as your output structure
3. Follow the style rules in [references/formatting-guide.md](references/formatting-guide.md)
4. Run the action item extractor script for accuracy:

`python3 ${CLAUDE_SKILL_DIR}/scripts/extract_action_items.py "$ARGUMENTS"`

5. Fill in the template with your analysis + the script's extracted action items
6. Output the completed template as a markdown block

## Notes
- If attendees aren't listed, write "Not specified"
- If no decisions were made, write "No decisions recorded"
- Keep the summary under 5 bullet points
```

`scripts/extract_action_items.py`

```py
#!/usr/bin/env python3
"""
Scans raw meeting notes and extracts action items as "WHO will WHAT".

Splits the text into sentences (notes are often one long line), then for each
sentence pulls out the actor and the action. Handles:
  - "@alice to update the docs"        -> "Alice will update the docs"
  - "John will send the report by Fri" -> "John will send the report by Fri"
  - "Bob to schedule a call"           -> "Bob will schedule a call"

Decision statements ("Decided to ...", "Agreed to ...") are NOT action items
and are skipped.
"""

import sys
import re

# Verbs that introduce a decision, not an assignment. Used as the leading word
# these would otherwise look like "<who> to <action>", so we exclude them.
DECISION_WORDS = {
    "decided", "agreed", "approved", "rejected", "deferred", "discussed",
    "resolved", "concluded",
}

# Sentence-level patterns. Each captures (who, action).
PATTERNS = [
    # "ACTION: John will send report"
    (re.compile(r"ACTION[:\s]+(?P<who>\w+)\s+(?:will|to|should)\s+(?P<action>.+)", re.IGNORECASE), None),
    # "@alice will/to/should update the docs"
    (re.compile(r"@(?P<who>\w+)\s+(?:will|to|should)\s+(?P<action>.+)", re.IGNORECASE), None),
    # "John will/to/should send the report by Friday"
    (re.compile(r"\b(?P<who>\w+)\s+(?:will|to|should)\s+(?P<action>.+)", re.IGNORECASE), None),
]


def split_sentences(text: str) -> list[str]:
    # Split on sentence terminators and newlines; keep non-empty fragments.
    parts = re.split(r"[.\n!?]+", text)
    return [p.strip() for p in parts if p.strip()]


def extract_action_items(text: str) -> list[str]:
    items = []
    seen = set()
    for sentence in split_sentences(text):
        for pattern, _ in PATTERNS:
            match = pattern.search(sentence)
            if not match:
                continue
            who = match.group("who")
            if who.lower() in DECISION_WORDS:
                break  # a decision, not an action item
            action = match.group("action").strip().rstrip(".")
            who = who.capitalize()
            item = f"{who} will {action}"
            if item.lower() not in seen:
                seen.add(item.lower())
                items.append(f"- {item}")
            break  # first matching pattern wins for this sentence

    return items if items else ["- No action items detected"]


if __name__ == "__main__":
    if len(sys.argv) > 1:
        raw_text = " ".join(sys.argv[1:])
    else:
        raw_text = sys.stdin.read()

    print("## Extracted Action Items\n")
    for item in extract_action_items(raw_text):
        print(item)
```

`references/formatting-guide.md`

```markdown
# Meeting Notes Formatting Guide

Load this file when you need to apply consistent formatting rules.

## Tone
- Use past tense for what was discussed ("The team decided...")
- Use future tense for action items ("Alice will send...")
- Be concise — one idea per bullet

## Dates & Times
- Always write dates as: 24 Jun 2026
- Use 24-hour format for times: 14:30, not 2:30 PM

## People
- Use first names only unless two people share a first name
- If a role is mentioned, add it in brackets: Alice [PM]

## Action Items
- Must include: WHO + WILL DO WHAT + BY WHEN (if stated)
- Example: "Alice will share the Q3 report by Friday"
- If no deadline is given, write: "Alice will share the Q3 report (no deadline set)"

## Decisions
- Start each decision with a strong verb: "Approved", "Rejected", "Agreed", "Deferred"
- Example: "Approved the new onboarding flow design"
```

`assets/template.md`

```markdown
# Meeting Summary

**Date:** {{DATE}}
**Attendees:** {{ATTENDEES}}

---

## Summary
{{SUMMARY_BULLETS}}

## Decisions Made
{{DECISIONS}}

## Action Items
{{ACTION_ITEMS}}

## Next Meeting
{{NEXT_MEETING}}
```

#### Try it
Once installed at `~/.claude/skills/meeting-notes/`, paste some raw notes and say:

```text
Format my meeting notes: "Discussed Q3 launch. John will send the report 
by Friday. @alice to update the docs. Decided to delay the beta by 2 weeks."
```

### Deploy

```bash
# claude code
gh skill install laksiri-fernando/skills-guide meeting-notes --agent claude-code

# opencode
gh skill install laksiri-fernando/skills-guide meeting-notes --agent opencode
```

### Creating a Skill (Claude: Introduction to Skills)
We'll build a personal skill that teaches Claude how to write PR descriptions in a consistent format. Since it's a personal skill, it lives in your home directory and works across all your projects.

First, create a directory for your skill inside the skills folder. The directory name should match your skill name:

`mkdir -p ~/.claude/skills/pr-description`

Then create a SKILL.md file inside that directory. The file has two parts separated by frontmatter dashes:

```markdown
---
name: pr-description
description: Writes pull request descriptions. Use when creating a PR, writing a PR, or when the user asks to summarize changes for a pull request.
---

When writing a PR description:

1. Run `git diff main...HEAD` to see all changes on this branch
2. Write a description following this format:

## What
One sentence explaining what this PR does.

## Why
Brief context on why this change is needed

## Changes
- Bullet points of specific changes made
- Group related changes together
- Mention any files deleted or renamed
The name identifies your skill. The description tells Claude when to use it — this is the matching criteria. Everything after the second set of dashes is the instructions Claude follows when the skill is activated.
```

#### Testing Your Skill
Claude Code loads skills at startup, so restart your session after creating one. You can verify it's available by checking the available skills list.

`list available skills`

You should see your skill listed. To test it, make some changes on a branch and say something like "write a PR description for my changes." Claude will indicate it's using the PR description skill, check your diff, and write a description following your template — same format every time.

#### How Skill Matching Works
When Claude Code starts, it scans four locations for skills but only loads the name and description — not the full content. This is an important detail.

When you send a request, Claude compares your message against the descriptions of all available skills. For example, "explain what this function does" would match a skill described as "explain code with visual diagrams" because the intent overlaps.

Once a match is found, Claude asks you to confirm loading the skill. This confirmation step keeps you aware of what context Claude is pulling in. After you confirm, Claude reads the complete SKILL.md file and follows its instructions.

#### Skill Priority
If you clone a repository that has a skill with the same name as one of your personal skills, which one wins? There's a clear priority order:

- Enterprise — managed settings, highest priority
- Personal — your home directory (~/.claude/skills)
- Project — the .claude/skills directory inside a repository
- Plugins — installed plugins, lowest priority

This lets organizations enforce standards through enterprise skills while still allowing individual customization. If your company has an enterprise "code-review" skill and you create a personal "code-review" skill with the same name, the enterprise version takes precedence.

To avoid conflicts, use descriptive names. Instead of just "review," use something like "frontend-review" or "backend-review."

#### Updating and Removing Skills
To update a skill, edit its SKILL.md file. To remove one, delete its directory. Restart Claude Code after any changes for them to take effect.

### Configuration and multi-file skills
This section covers the advanced techniques that make skills more powerful: the full set of metadata fields, how to write descriptions that trigger reliably, restricting tool access for security-sensitive workflows, and organizing larger skills across multiple files using progressive disclosure. You'll learn how to keep your skills efficient while still supporting complex use cases.

#### Key takeaways
- name and description are required — allowed-tools and model are optional but powerful additions
- A good description answers two questions: What does the skill do? When should Claude use it?
- allowed-tools restricts which tools Claude can use when the skill is active — useful for read-only or security-sensitive workflows

#### Progressive disclosure: 

keep SKILL.md under 500 lines and link to supporting files (references, scripts, assets) that Claude reads only when needed

Scripts execute without loading their contents into context — only the output consumes tokens, keeping context efficient
A basic skill works with just a name and description, but there are several advanced techniques that can make your skills much more effective in Claude Code. Let's walk through the key fields, best practices for descriptions, tool restrictions, and how to structure larger skills.

#### Skill Metadata Fields
The agent skills open standard supports several fields in the SKILL.md frontmatter. Two are required, and the rest are optional:

- name (required) — Identifies your skill. Use lowercase letters, numbers, and hyphens only. Maximum 64 characters. Should match your directory name.
- description (required) — Tells Claude when to use the skill. Maximum 1,024 characters. This is the most important field because Claude uses it for matching.
- allowed-tools (optional) — Restricts which tools Claude can use when the skill is active.
- model (optional) — Specifies which Claude model to use for the skill.


#### Writing Effective Descriptions
Be explicit with your instructions. If someone told you "your job is to help with docs," you wouldn't know what to do — and Claude thinks the same way.

A good description answers two questions:

1. What does the skill do?
2. When should Claude use it?

If your skill isn't triggering when you expect it to, try adding more keywords that match how you actually phrase your requests. The description is what Claude uses to decide whether a skill is relevant, so the language matters.

#### Restricting Tools with allowed-tools
Sometimes you want a skill that can only read files, not modify them. This is useful for security-sensitive workflows, read-only tasks, or any situation where you want guardrails.

In this example, the allowed-tools field is set to Read, Grep, Glob, Bash. When this skill is active, Claude can only use those tools without asking permission — no editing, no writing.

```markdown
---
name: codebase-onboarding
description: Helps new developers understand the system works.
allowed-tools: Read, Grep, Glob, Bash
model: sonnet
---

````
If you omit allowed-tools entirely, the skill doesn't restrict anything. Claude uses its normal permission model.

#### Progressive Disclosure
Skills share Claude's context window with your conversation. When Claude activates a skill, it loads the contents of that SKILL.md into context. But sometimes you need references, examples, or utility scripts that the skill depends on.

Cramming everything into one 2,000-line file has two problems: it takes up a lot of context window space, and it's not fun to maintain.

Progressive disclosure solves this. Keep essential instructions in SKILL.md and put detailed reference material in separate files that Claude reads only when needed.

The open standard suggests organizing your skill directory with:

- scripts/ — Executable code
- references/ — Additional documentation
- assets/ — Images, templates, or other data files

Then in SKILL.md, link to the supporting files with clear instructions about when to load them:

In this example, Claude reads architecture-guide.md only when someone asks about system design. If they're asking where to add a component, it never loads that file. It's like having a table of contents in the context window rather than the entire document.

A good rule of thumb: keep SKILL.md under 500 lines. If you're exceeding that, consider whether the content should be split into separate reference files.

#### Using Scripts Efficiently
Scripts in your skill directory can run without loading their contents into context. The script executes and only the output consumes tokens. The key instruction to include in your SKILL.md is to tell Claude to run the script, not read it.

This is particularly useful for:

- Environment validation
- Data transformations that need to be consistent
- Operations that are more reliable as tested code than generated code

### Skills vs. other Claude Code features
Claude Code offers several customization options, and choosing the wrong one can lead to unnecessary complexity. This video breaks down when to use skills versus CLAUDE.md, subagents, hooks, and MCP servers. You'll learn the key differences between each option and how they complement each other in a typical development setup.

#### Key takeaways
- CLAUDE.md loads into every conversation and is best for always-on project standards. Skills load on demand and are best for task-specific expertise
- Subagents run in isolated execution contexts — use them for delegated work. Skills add knowledge to your current conversation
- Hooks are event-driven (fire on file saves, tool calls). Skills are request-driven (activate based on what you're asking)
- MCP servers provide external tools and integrations — a different category entirely from skills
- Each feature handles its own specialty — combine them rather than forcing everything into one approach

Claude Code offers several customization options: Skills, CLAUDE.md, subagents, hooks, and MCP servers. They solve different problems, and knowing when to use each prevents you from building the wrong thing. Let's break them down.

#### CLAUDE.md vs Skills
CLAUDE.md loads into every conversation, always. If you want Claude to use TypeScript strict mode in your project, put it in your CLAUDE.md file.

Skills load on demand. When Claude matches a request to a skill, that skill's instructions join the conversation. Your PR review checklist doesn't need to be in context when you're writing new code — it activates when you ask for a review.

#### Use CLAUDE.md for:
- Project-wide standards that always apply
- Constraints like "never modify the database schema"
- Framework preferences and coding style

#### Use Skills for:
- Task-specific expertise
- Knowledge that's only relevant sometimes
- Detailed procedures that would clutter every conversation

#### Skills vs Subagents
Skills add knowledge to your current conversation. When a skill activates, its instructions join the existing context.

Subagents run in a separate context. They receive a task, work on it independently, and return results. They're isolated from the main conversation.

#### Use Subagents when:
- You want to delegate a task to a separate execution context
- You need different tool access than the main conversation
- You want isolation between delegated work and your main context

#### Use Skills when:
- You want to enhance Claude's knowledge for the current task
- The expertise applies throughout a conversation

#### Skills vs Hooks
Hooks fire on events. A hook might run a linter every time Claude saves a file, or validate input before certain tool calls. They're event-driven.

Skills are request-driven. They activate based on what you're asking.

#### Use Hooks for:
- Operations that should run on every file save
- Validation before specific tool calls
- Automated side effects of Claude's actions

#### Use Skills for:
- Knowledge that informs how Claude handles requests
- Guidelines that affect Claude's reasoning

#### Putting It All Together
A typical setup might include:
- CLAUDE.md — always-on project standards
- Skills — task-specific expertise that loads on demand
- Hooks — automated operations triggered by events
- Subagents — isolated execution contexts for delegated work
- MCP servers — external tools and integrations

Each handles its own specialty. Don't force everything into skills when another option fits better — and you can use multiple at a time. Skills provide automatic task-specific expertise, CLAUDE.md is for always-on instructions, subagents run in isolated contexts, hooks fire on events, and MCP provides external tools.

Use skills when you have knowledge that Claude should apply automatically when the topic is relevant, and combine them with other features for comprehensive customization.

#### Lesson reflection

- Look at your current CLAUDE.md file. Is there anything in it that would work better as a skill (loaded only when relevant)?
- Think about your team's development workflow. Which combination of Claude Code features (skills, hooks, subagents, MCP) would address your most common pain points?
