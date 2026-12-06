# Agent character starter kit

A reusable template for designing original, family-safe agent characters and running them in Grok Bot, AgenC Desktop, Grok Build, or Claude Code.

This kit is original work. It is inspired by the public idea of packaging a character with reference sheets, prompts, and a way to run the character as an agent. It does not copy anyone else's files, story, or prompts.

Use it to invent your own characters, keep their look and voice consistent, and improve them a little every week.

## What is in the kit

- `characters/_template/` — blank character bible, visual reference sheet, and agent brief.
- `characters/example-ward-07/` — one fully filled, original example character named Aurel (designation Ward-07).
- `prompts/` — sample image prompts, short-film shot prompts, and dialogue tests, with `{{placeholders}}` you can swap out.
- `weekly/` — a weekly iteration loop and a log for the first week.

## Weekly iteration loop

1. Pick one character (start with a copy of `_template`, or use Ward-07 as a model).
2. Fill or revise the character bible first: identity, origin, powers and limits, ethics, and voice.
3. Update the reference sheet so the look stays consistent (turnaround, expressions, palette, outfit, props).
4. Refresh the agent brief so the running agent matches the bible.
5. Generate a small set of stills and, if you want, a short sequence of film shots from the prompt files.
6. Run the dialogue tests. Note any time the agent breaks character, gets facts wrong, or steps outside the safety rules.
7. Write the week down in `weekly/` using `WEEK-TEMPLATE.md`. Carry one or two fixes into the next week.

Keep changes small and regular. One clearer expression sheet or one tighter voice rule is enough for a week.

## How to run it in Grok Bot

1. Copy `characters/<your-character>/agent-brief.md`.
2. Create a Grok Bot (or add a skill) and paste the agent brief as the bot description or skill instructions.
3. Keep the character bible and reference sheet nearby so you can paste key lines into a chat if the bot drifts.
4. Use `prompts/agent-dialogue-prompts.md` as your first test set. Ask the same questions after each weekly change.
5. When you iterate, update the brief and paste the new version into the bot or skill. Do not leave an old brief in place.

The brief is written as a system prompt. You can use it as-is or shorten it, but do not drop the safety rules.

## How to run it in AgenC Desktop, Grok Build, or Claude Code

Treat this folder as a project.

1. Copy the kit (or just one character folder) into a new project directory.
2. Point the tool at that directory. Add `agent-brief.md` as the agent or system file for the project. If the tool uses a special filename (for example `AGENT.md` or a Claude Code agent file), copy the brief into that filename and keep a note of where the live copy lives.
3. Leave the bible, reference sheet, and prompts in the same project so the agent can read them while it works.
4. Run the dialogue tests, then any image or shot prompts your tool supports.
5. Log the week in `weekly/`.

AgenC Desktop steps here are general. Their own character kit is not public yet, so use your tool's project and agent-file pattern, and keep this folder's structure.

## Ground rules

- Create original characters. Do not copy living people, trademarks, or someone else's story.
- Keep the work clean and family-safe. No adult, shady, scam, or hateful content.
- Write powers with clear limits. A strong character still tells the truth and refuses harmful requests.
- Do not put real names, emails, phone numbers, addresses, or credentials in character files.
