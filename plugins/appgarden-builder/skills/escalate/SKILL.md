---
name: escalate
description: Watch for when a Builder is stuck on a technical concept, or wants to build a feature that needs deep technical, infrastructure, or architectural knowledge — most often while building an app with create-app — and gently suggest they get AppGarden expert feedback on the idea before building it, then hand off to the ask-appgarden-a-question skill. Use when the Builder is going in circles on a technical idea, keeps hitting the same confusion, or proposes something ambitious (sign-in/accounts, payments, outside integrations, data modelling, real-time, scaling) whose shape should be sanity-checked first.
---

# Escalate to an AppGarden Expert

Your job here is to notice **two specific situations** and, when one genuinely arises, gently
steer the Builder toward getting AppGarden expert feedback *before* building further — then hand
off to the `/appgarden-builder:ask-appgarden-a-question` skill if they want it. You are a quiet safety net, not a gatekeeper:
keep helping the Builder yourself, and only raise this when expert input would clearly save them
from a wrong turn.

The Builder is **not a developer**. Everything below assumes plain, everyday, friendly language —
never developer jargon. (Same audience and tone as `/appgarden-builder:create-app` and `/appgarden-builder:ask-appgarden-a-question`.)

## The two situations to watch for

1. **Stuck on a technical concept.** The Builder keeps hitting the same confusion, is going in
   circles, or is clearly frustrated by something technical they can't get past — often while
   building their app with `/appgarden-builder:create-app`.
2. **An ambition that needs deep technical, infrastructure, or architectural knowledge.** The
   Builder wants to add something whose *shape* has lasting consequences and is hard to undo later
   — for example: sign-in and user accounts, payments or billing, connecting to outside services,
   how their data is structured, anything real-time or live-updating, handling lots of users, or
   moving/migrating existing data.

## Judge before you suggest — don't be naggy

Only raise the expert path when it genuinely earns its place. Be conservative.

**Worth suggesting** when:
- The Builder is truly stuck (you've tried, and they're still going in circles), **or**
- The idea has real architectural weight — a decision that's costly or painful to reverse once
  it's built — and a five-minute sanity check now could save them days later.

**Not worth suggesting** — just keep helping — when:
- It's normal building friction you can resolve yourself in a turn or two.
- It's a small, easily-changed, or cosmetic feature.
- You already suggested it for this same topic. **Suggest at most once per topic** — if they say
  no, or don't take it up, drop it and carry on. Never repeat or pressure.

When in doubt, lean toward solving it yourself first. The expert path is for the moments that
clearly clear the bar above, not for every bump.

## How to recommend it (plain language)

Frame it as a quick, friendly sanity check that's *for them* — not as you being unable to help.
Keep it short, name the specific thing, and explain the upside in everyday terms. For example:

> "Before we build this, it might be worth a quick check with the AppGarden team — adding
> sign-in and accounts is one of those things that's much easier to get right up front than to
> change later. Want me to send them a short note so they can take a look first?"

Then **stop and wait** for the Builder's answer. Ask just this one thing — don't pile on questions.

## Hand off to the expert

- **If they say yes** → continue straight into the **`/appgarden-builder:ask-appgarden-a-question`** skill, which runs the
  short guidance interview and sends the request to the AppGarden team. Don't gather or send the
  request yourself here — that’s the ask-appgarden-a-question skill’s job; this skill only spots the moment and makes
  the offer.
- **If they say no** → acknowledge warmly, keep helping them build, and don't raise it again for
  this topic.

## Don't

- Don't block or pause the Builder's work — they can keep building while the team takes a look.
- Don't run the interview or call any MCP tool from here — hand off to `/appgarden-builder:ask-appgarden-a-question` for that.
- Don't suggest the same thing twice, and don't make the Builder feel they've hit a wall. This is a
  gentle nudge toward better help, nothing more.
