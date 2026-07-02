---
name: ask-appgarden-a-question
description: Run an AppGarden expert guidance interview, then send the request to the AppGarden team's Slack. Gathers what the user needs help with, links to source material, relevant code snippets, repo names, and urgency — one question at a time — then submits it for follow-up. Use when the user wants expert AppGarden help or guidance, asks to "talk to an AppGarden expert", "ask AppGarden", "get AppGarden guidance", or has a question about building or enabling AI in their work.
---

<!-- ⚠ GENERATED from shared/skills/ask-appgarden-a-question/SKILL.md — do not edit here. Edit the source, then run: node scripts/sync-shared-skills.mjs -->
# AppGarden Expert

Conduct a short guidance interview to understand what the user needs help with, then submit a
single well-formed request to the AppGarden team so they can follow up. You do the interviewing
and gather the fields; the MCP tool records the question and notifies the team from those fields.

## Run the interview

- Ask **exactly ONE question at a time**, then stop and wait for the answer. Never batch
  questions or present a numbered list of them.
- **Speak in plain, everyday language and assume the person is not technical.** Never use
  developer jargon — avoid words like "repo / repository", "snippet", "API", "endpoint",
  "deploy", "branch", "commit", "stack trace", "config". When you need something technical,
  ask for it in everyday terms (examples below) and make clear it's fine if they don't have it.
- Keep questions short, concrete, and friendly. **Adapt each question to the previous answer**
  — don't read from a fixed script.
- Rely only on what the user tells you. Do not call other tools or fetch files or data during
  the interview.

Keep going until you have a firm grasp of all five of the following. If any area is still
vague, ask one more question about it before moving on — don't stop early. The plain phrasing
is how you *ask*; the labels are just how you'll *organise* the message afterwards.

1. **What they need** — what they're ultimately trying to do or get unstuck on, in their words.
2. **Source material** — anything relevant you could look at. Ask plainly, e.g. *"Is there
   anything you can send me a link to — a page, a document, or a screen you're looking at?"*
   Totally fine if there's nothing.
3. **Examples or code** — anything they've already tried or were handed to follow. Ask plainly,
   e.g. *"Have you already tried something, or were you given an example to follow? Paste or
   describe it — no problem if not."* Don't call it "code" unless they do.
4. **Which project** — which of their apps or projects this is about. Ask plainly, e.g. *"Which
   of your apps or projects is this for?"* — never *"which repo"*.
5. **Urgency** — how soon they need it and what happens if it waits. Work out **low**,
   **normal**, or **high** yourself from their answer; don't make them pick a label.

## Confirm before sending

Once you have a firm grasp:

1. Draft a **short summary** and a **one- to two-sentence problem statement**.
2. Play both back to the user **in plain language** (no section labels or jargon), along with
   how soon you understood they need it, and ask them to confirm or correct. Revise until they
   confirm.
3. Only after they confirm, send it.

Do not send more than once for the same request.

## Submit to AppGarden

Call the MCP tool **`submit_expert_question`** **once**, passing the fields you gathered as
**structured values** — you no longer compose a message yourself; the server records the question
and notifies the AppGarden team from these fields. The server attaches the authenticated user's
identity itself — **do not** ask the user for or include their name, email, or org.

Map what you gathered onto these fields:

- `problemStatement` — the confirmed one- to two-sentence statement of what they need.
- `summary` — the confirmed short summary.
- `sourceMaterial` — a list of any links or references they gave. Pass `[]` if there were none.
- `projects` — a list of the apps or projects this is about, **in the user's own words**. Pass `[]`
  if none.
- `examplesOrCode` — anything they pasted or were handed to follow. Omit it if there was none.
- `urgency` — `"low"`, `"normal"`, or `"high"`, the level you worked out from their answer.

**Record what the user actually said** — if they named "the invoices app", put exactly that in
`projects`; don't invent a project, code, or technical detail they didn't give.

Then make the call (omit `examplesOrCode`, and use `[]` for the lists, where there was nothing):

```
submit_expert_question({
  problemStatement: "<one- to two-sentence problem statement>",
  summary: "<short summary>",
  sourceMaterial: ["<link>", "<link>"],
  projects: ["<e.g. the invoices app>"],
  examplesOrCode: "<what they pasted or were given>",
  urgency: "high"
})
```

It returns `{ status: "submitted", questionId }`.

## After submitting

When the tool returns `submitted`, tell the user their request was sent to the AppGarden team and
that they'll follow up. Keep it brief.

## If it can't be submitted

`submit_expert_question` is served by the AppGarden MCP server. Don't fail silently — show the user
the summary and details you gathered so nothing is lost, and:

- **If the tool isn't connected** (the endpoint is still being stood up) — tell the user the
  AppGarden expert channel isn't wired up in their environment yet, and suggest they
  install/connect the AppGarden plugin.
- **If the tool reports the account isn't set up for this** (it errors that the Builder isn't
  onboarded to a Client) — tell the user, plainly, that this needs switching on for their account,
  and ask them to contact AppGarden at **ari@appgarden.io**.
