---
name: get-appgarden-answers
description: Fetch the answers the AppGarden team has sent back to the user's earlier questions, then walk through each one — replaying the original question, giving the team's answer, and explaining it in depth in plain language with diagrams. Use when the user asks whether AppGarden has answered, wants to check for replies, says "get my AppGarden answers", "did the team get back to me", "any answer from AppGarden yet", or wants help understanding an answer they received.
---

<!-- ⚠ GENERATED from shared/skills/get-appgarden-answers/SKILL.md — do not edit here. Edit the source, then run: node scripts/sync-shared-skills.mjs -->
# Get AppGarden Answers

Fetch the AppGarden team's answers to the user's earlier questions with the MCP tool
**`get_expert_answers`**, then teach each answer back — don't just relay it. The team's
answer is the seed; your job is to make sure the user actually understands it.

The user may not be technical. Speak in plain, everyday, friendly language — same audience
rules as `ask-appgarden-a-question`: no developer jargon unless the user uses it first.

## Fetch

Call **`get_expert_answers`** once. It requires `since` (an ISO-8601 timestamp) and returns
only answers given at or after that moment — the server keeps no memory of what the user has
already seen, so you choose the window:

- Default to the **last 30 days** unless the user names a period ("since last week", "this
  month") — then use that.
- If it comes back empty and the user clearly expected an answer, widen once to **90 days**
  before reporting that nothing has arrived yet.
- It returns the **25 most recent** answers in the window plus a `hasMore` flag. If `hasMore`
  is true, tell the user there are older answers beyond these and offer to narrow by date.
- Identity is resolved server-side from their sign-in — never ask for or pass a name, email,
  or org.

## Present each answer

Work newest first (or start with the one the user asked about). If there are several, cover
the most recent few fully, summarize the rest in a line each, and expand any of them on
request. For each answer you present fully:

1. **Replay the question.** Remind them what they asked, in one or two plain sentences drawn
   from the stored `summary` / `problemStatement`, with roughly when they asked it. They may
   have asked days ago — never assume they remember.

2. **Give the team's answer faithfully.** The answer text and its links are the source of
   truth. Keep the team's meaning intact; include every link they sent.

3. **Then teach it.** Use the team's answer as the prompt for your own deeper, plain-language
   explanation: what it means for *their* situation, why the recommendation makes sense, and
   what they'd do next. **Use a visual or diagram whenever it makes a concept clearer** —
   how pieces fit together, a before/after, a step-by-step flow. Use the richest visual the
   environment supports; a simple ASCII diagram is the floor, not the ceiling.

Keep the two voices separate: make it obvious what **the team said** versus what **you are
adding** as background explanation. Never put words in the team's mouth — if their answer is
short, your explanation can be generous, but the recommendation itself is theirs.

## If it can't be fetched

`get_expert_answers` is served by the AppGarden MCP. Don't fail silently:

- **If the tool isn't connected** — tell the user the AppGarden connection isn't set up in
  their environment yet, and suggest they install/connect the AppGarden plugin.
- **If it errors** — tell them plainly that checking for answers isn't working right now, and
  ask them to contact AppGarden at **ari@appgarden.io** if it persists.
