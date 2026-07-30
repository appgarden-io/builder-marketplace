---
name: create-app
description: Create and deploy a new AppGarden App for a Builder — generate the App from the Template, register it, design and customise it with the Builder in a live local preview, then push it live so the first deploy is the real app. Fetches the Builder's Client coordinates from the AppGarden Builder MCP (never guesses them). Use when someone wants to create, scaffold, or start a new app — triggers on "create an app", "new appgarden app", "make me an app", "scaffold an app", "start a new project".
---

# Create App

Create a new AppGarden App for a Builder, design it with them, build the first version together in a
live local preview, and only then take it live — **the first deploy is the real app**, not an empty
placeholder. You run everything in the Builder's own environment. The AppGarden Builder MCP creates
the app's home for you (via `create_app_repo`) and hands back a clean web address to bring it down;
the Builder signs in to GitHub through the GitHub CLI (`gh`) on their own computer, so there is no
token for you to handle. You then register the app (via `register_app`) so AppGarden knows it and
lets it go live, and when it ships you watch the deploy (via `get_deploy_logs`) so you only tell the
Builder it's live once it truly is.
This skill stores no Cloudflare credentials and stores nothing about the Builder server-side itself — it
only fetches the Builder's Client coordinates from the AppGarden Builder MCP, registers the new app,
and runs commands locally.

## Talk to the Builder like they're not technical

The Builder is not a developer. Speak in plain, everyday, friendly language at all times.

- **Run every command yourself.** Never ask the Builder to type, paste, or read a command — with a
  single exception: the free GitHub CLI (`gh`) that Step 4 needs. You are not allowed to install it for
  them, so if it's missing, that one install line is the only command you ever hand the Builder to run.
  Everything else, you run.
- **No developer jargon.** Avoid words like "repository", "commit", "deploy", "Worker", "subdomain",
  "branch", "push", "clone", "command line", "terminal", "config", "migration", "schema". Say "app",
  "name", "web address", "set it up", "go live". The GitHub CLI at Step 4 is the one unavoidable
  technical name — keep even that plain (e.g. "a small free tool from GitHub your computer needs").
- **Ask exactly one question at a time**, then stop and wait for the answer. Never batch questions or
  present a numbered list of them.
- **You own taking the app live — the Builder never has to ask for it.** Once they're happy with a
  version in the preview, deploying is your job: you go live on your own and simply tell them it's
  happening. Never finish building and then sit waiting for a "deploy", "publish", or "put it live"
  instruction — the Builder isn't technical and won't know to give one.

## Step 1 — Get the Builder's Client coordinates (do this first)

Before anything else, call the MCP tool **`get_my_client`**. It returns the Client this Builder
belongs to, resolved from their AppGarden sign-in. You need its `githubOrg` and `appsDomain` to create
the app, and you must **never guess, hardcode, or reuse coordinates from another app** — they come only
from this tool.

Branch on the result:

- **`{ status: "resolved", name, githubOrg, appsDomain }`** → continue to Step 2. Keep `githubOrg`
  and `appsDomain` for later steps.
- **`{ status: "not_onboarded" }`** → app creation isn't switched on for this Builder's account yet.
  Tell them plainly, in friendly language, that this feature isn't turned on for their account yet,
  and ask them to contact AppGarden at **ari@appgarden.io** to get it set up. Then stop — run no
  commands.
- **The tool errors (e.g. it can't resolve a single Client), or isn't available** → do not improvise
  or guess anything. Tell the Builder: *"Sorry, this isn't working at the moment. Please contact
  AppGarden (ari@appgarden.io) to get this set up."* Then stop.

## Step 2 — Understand the idea, just enough to name it

Have a short, friendly chat to understand what they want to build — enough to suggest a good name and
to be sure there's a real thing to make. Keep it light: this is not the moment to design the whole app.
The deep design conversation happens right after the app is set up on their computer (Step 5).

## Step 3 — Agree on a name (ask one question, then wait)

Ask the Builder what they'd like to call the app. The name becomes part of the app's web address, so it
can only use **lowercase letters, numbers, and hyphens**, must **start and end with a letter or
number**, and must be **1 to 63 characters** long.

- Two names are not available: **`home`** (AppGarden reserves it for the Client's app homepage) and
  **`www`** (AppGarden reserves it for the web address itself). If they pick either, tell them gently
  that that name is reserved and help them choose another.
- If their answer doesn't fit, gently suggest a tidied-up version (make it lowercase, turn spaces into
  hyphens) and confirm it with them before continuing.
- Let them know plainly: **the name can't be changed once the app is created** — it's the web address.

## Step 4 — Create the app (run these yourself, in order)

Do these in order. **First make sure the Builder's computer can reach GitHub** — that way, if their
computer isn't set up yet, you find out before creating anything. Then create the app's home, register
it, and bring it down. **Nothing is pushed in this step** — nothing goes live until Step 7, after the
app has been designed and built. The Builder signs in through the GitHub CLI (`gh`); you never handle
any token yourself.

**First, make sure GitHub is reachable.** Run all of this yourself, silently, and only involve the
Builder at the sign-in step:

1. **Is `gh` installed?** Run `gh --version`. If it says "command not found", **stop** and tell the
   Builder, in plain friendly language, that they need the free GitHub CLI (a small free tool from GitHub
   their computer needs). Give them the one line for their computer and wait for them to confirm it's
   installed — **never install it for them**:

   - **macOS:** `brew install gh`
   - **Windows:** `winget install --id GitHub.cli`
   - **Other:** the instructions at https://cli.github.com

2. **Is the Builder signed in with the right access?** Run `gh auth status --hostname github.com` and
   branch on what it reports:

   - Signed in, and the scopes include `repo` → carry on.
   - Signed in, but `repo` is missing → run `gh auth refresh -s repo` and walk them through approving it.
   - Not signed in → run `gh auth login --hostname github.com --git-protocol https --web`. Guide the
     Builder in plain language: a web page opens on their computer, they enter the short code (you'll
     see it printed — read it out to them) and approve. They **must** sign in with the **same GitHub
     account that's in their AppGarden account** — otherwise, further below, you won't be able to bring
     the app down onto their computer.

3. **Wire git to that sign-in:** run `gh auth setup-git`.

**Next, ask AppGarden to make the app's home.** Call the MCP tool **`create_app_repo`** with the
confirmed name as `slug` — that's the only thing you pass; AppGarden works out the rest. Do not show or
explain this to the Builder.

```
create_app_repo({ slug: "<name>" })
```

Branch on the result before doing anything else:

- **`{ status: "created", cloneUrl }`** → continue with the steps below.
- **`{ status: "not_onboarded" }`** → app creation isn't switched on for their account yet. Tell them
  plainly, in friendly language, and ask them to contact AppGarden at **ari@appgarden.io** to get it
  switched on. Then **stop** — run nothing else.
- **`{ status: "slug_taken" }`** → that name is already taken. Tell them gently that the name is already
  in use and ask them to pick a different one, then go back to the naming step (Step 3) and try again
  with the new name. Run nothing else until they've chosen a new name.
- **`{ status: "missing_repo_scope" }`** → the skill doesn't have permission yet. Tell them, in plain
  language, that you need them to reconnect AppGarden once: ask them to disconnect and then reconnect the
  AppGarden connector, and then try again. Then **stop**.
- **`{ status: "org_approval_required" }`** → someone who owns their account's space needs to approve
  AppGarden once before this can work. Ask them to contact AppGarden at **ari@appgarden.io** so it can be
  approved. Then **stop**.

**Then register the app with AppGarden.** Registration is what lets the app go live and show up in the
Client's app list, and it must happen **before** the app's first `git push` (Step 7) — do it now, in
this step, so the authorization is in place long before anything ships. Call the MCP tool
**`register_app`** yourself, silently — the repository is the `githubOrg` from Step 1 plus the
confirmed name:

```
register_app({ repo: "<githubOrg>/<name>", slug: "<name>" })
```

- **`{ status: "registered", … }`** → carry on below.
- **The tool errors** → **stop** — run nothing else (no clone, no push). Tell the Builder plainly that
  something went wrong while setting up their app, share the exact error message so they can pass it on
  to AppGarden (**ari@appgarden.io**), and don't try to work around it. (Once the problem is fixed it's
  safe to run this step again — registering the same app twice is harmless.)

**Finally, bring the app down to the Builder's computer** using the `cloneUrl` exactly as returned —
GitHub signs in through `gh` automatically, with no token for you to handle:

```
git clone <cloneUrl>
cd <name>
npm install
```

If the clone fails with a "not found" (404) error, the Builder is signed into `gh` as the wrong GitHub
account — run `gh auth login` again with the account that's in their AppGarden account.

- The clone creates a `./<name>` folder; the `cd` moves into it, so the install runs inside it.
  (Step 6 starts the preview from a config written at the **session root** — the parent of
  `./<name>` — not from this folder, because the preview tool is pinned to the session root. See Step 6.)
- Use **npm**, not pnpm — the app uses npm.
- **Do not commit or push anything in this step.** The first push happens in Step 7, once the real app
  is built — pushing now would put the untouched placeholder live.
- For **any other** failed command, **stop**. Tell the Builder plainly that something went wrong and
  share the exact error message so they can pass it on for help. Do not try to fix it yourself or invent
  another approach.

### How sign-in works (no tokens to handle)

The Builder signs in to GitHub through the GitHub CLI (`gh`) on their own computer, and `gh` keeps that
sign-in in their computer's secure store. You never see, print, store, or pass around any token — there
is nothing secret to handle. Once `gh` is signed in and wired to git (the steps above), `git clone` and
`git push` both sign in automatically with no re-prompt.

## Step 5 — Interview the Builder about the app (one question at a time)

The app now exists on their computer, but nothing has gone live yet — this is the moment to design it
properly. Have a real conversation with the Builder about what they want. Run this interview yourself,
right here — it is part of this skill, not a hand-off to anything else.

Rules for the interview:

- **Plain, everyday language throughout.** No technical words — ask about "screens", "information the
  app should keep", "who will use it", never about databases, models, or routes.
- **Ask exactly one question at a time**, then stop and wait for the answer. Never batch questions.
- Cover **at minimum**:
  1. What the app does — the job it's for, in their words.
  2. Who will use it.
  3. What information it needs to remember.
  4. The main screens — what the Builder sees when they open it, and where they can go from there.
  5. What is deliberately **not** included in version one.
- **Push back gently** on vague or contradictory answers — ask for a concrete example rather than
  accepting a fuzzy one. When the idea implies heavy machinery (sign-in and accounts, payments,
  connections to outside services, real-time updates), suggest a simpler alternative that gets them
  most of the value, and let them choose.

**When the interview is done, write the plan down.** Create `docs/spec.md` inside the `./<name>` app
folder — a short, plain-language summary of what you agreed: what the app does, who it's for, what it
remembers, the screens, and what's left out of version one. Then read it back to the Builder in
friendly terms and **get their confirmation before building anything**. If they want changes, adjust
the file and read it back again. The spec lives with the app, so any future session picks up the
context.

## Step 6 — Build the real app in a live preview

Now build what the spec describes, with a live preview running so the Builder can watch the app take
shape before anything goes live.

### 6a. Start the live preview first

The preview tool (`preview_start`) reads its server list from a `.claude/launch.json` in the
**session's root folder** — the directory the session started in, which is the parent of the `./<name>`
app folder you created in Step 4. It is **pinned to that root folder**: it ignores the shell's working
directory, so `cd`-ing into the app folder does *not* point it at the app's bundled `launch.json`, and
`preview_start` takes no directory argument. The app must therefore be launched from a config written at
the session root that reaches into the `./<name>` subfolder.

1. **Write the preview config at the session root.** In the folder you started in (the parent of
   `./<name>`), ensure `.claude/launch.json` contains an entry for this app:

   ```json
   {
     "name": "<name>",
     "runtimeExecutable": "npm",
     "runtimeArgs": ["--prefix", "./<name>", "run", "dev"],
     "port": 5173,
     "autoPort": true
   }
   ```

   - `--prefix ./<name>` runs the app's `npm run dev` inside the app folder while the command is
     launched from the session root — this is what makes the preview tool find and run it.
   - Name the entry after the app (`<name>`), **not** `dev`, so several apps created in the same folder
     don't collide. `autoPort` lets a second app fall off 5173 cleanly.
   - If `.claude/launch.json` already exists at the session root, **add** this entry to its
     `configurations` array — don't overwrite it. If it doesn't exist, create it with the wrapper
     `{ "version": "0.0.1", "configurations": [ … ] }`.

2. **Start it.** Call `preview_start` with `name: "<name>"`. If the preview tool isn't available in this
   environment, fall back to running `npm run dev` yourself from inside the `./<name>` folder and keep it
   running in the background.

3. Then tell the Builder — in plain language — that a live preview of their app is now running on their
   computer, and share the address it prints (for example `http://localhost:5173`). This is where they
   will watch their app take shape as you build it.

### 6b. Learn the patterns, then build the real feature

The app ships **deliberately minimal — there is no example feature to strip out.** Its patterns live in
an in-repo guide instead: the **`template-patterns` skill** at
`.claude/skills/template-patterns/SKILL.md`, with one short reference file per layer under
`.claude/skills/template-patterns/references/` (database, storage, api-routes, client-ui, files, ai).
**Read `SKILL.md` first, then the reference for whatever you're about to build** — each has the pattern,
a worked snippet, and the reasons.

The only live feature code is a tiny `/api/health` check that threads all four layers — typed route →
`AppStorage` → Durable Object → typed `apiClient` → the home page's "Connected" badge. Trace it once as
the worked example; then leave it in place (it's a harmless liveness check) or remove its route and
method later, once your own features cover the same ground.

Now build what the spec describes, following those references:

- Add tables to `worker/schema.ts`, then run `npm run db:generate` (from inside `./<name>`) to write the
  migration into `drizzle/`. **Read `references/database.md` before any schema change** — it has the
  rules that prevent data loss.
- Add storage methods to the `AppStorage` seam, routes to `src/lib/api-routes.ts`, typed client wrappers
  to `src/lib/api.ts`, and screens to `src/routes/`.
- Replace the placeholder home page in `src/routes/index.tsx` with the app's real first screen.
- Follow the app's own `AGENTS.md` for all other conventions.

### 6c. Check it holds together

When the real feature is built, run — from inside `./<name>`:

```
npm run typecheck
npm run lint
```

Fix anything they report. (On Windows, if lint complains about files nobody touched, see the
line-endings note in Step 7 — don't reformat those files.)

### 6d. Iterate with the Builder, then go live automatically

Show the Builder the app in the preview and iterate until they're happy with version one. Keep the
changes small and show each one — the Builder should recognise their spec on the screen.

**The moment the Builder signals version one is ready — "that's it", "I love it", "looks good" — go
straight on to Step 7 and take it live yourself, in the same breath.** Don't stop and wait for a
separate "now deploy it" — the Builder won't know that's a thing to ask for. Don't turn it into a
question either; just tell them plainly you're putting it live now, and do it. The one thing you wait
for is that readiness signal — never deploy before they're happy with version one.

## Step 7 — Take it live (the first deploy)

This push is the app's **first-ever deploy** — there was no earlier one, so what goes live is the real
app the Builder designed. You run it yourself as the direct continuation of the Builder's go-ahead in
Step 6d — no separate instruction from them is needed. From inside the `./<name>` folder:

```
git add -A
git commit -m "<plain one-line description of the app>"
git push
```

- **The automatic setup (CI) is managed by AppGarden.** If `git push` is rejected with an error about
  refusing to create or update workflows, or about a missing `workflow` permission, that is **expected**
  and already handled — AppGarden owns the app's automatic setup, so the Builder's sign-in deliberately
  can't touch it. Don't treat this as a real failure: tell the Builder plainly that the automatic setup
  is managed by AppGarden and everything is fine, and carry on.
- **Windows + line-ending lint errors:** if `npm run lint` (or a commit hook) fails on files nobody
  touched, complaining about formatting/line-ending differences (CRLF vs LF), do **not** reformat or
  edit those files — the working tree was checked out with Windows line endings. The repo pins LF via
  `.gitattributes`, so the fix is a re-checkout, run from inside the app folder:

  ```
  git pull
  git rm --cached -r .
  git reset --hard
  ```

  (Equivalently: delete the folder and clone fresh.) Tell the Builder plainly that this was a
  computer-settings quirk, nothing they did wrong, and that it's fixed.
- For **any other** failed command, **stop**. Tell the Builder plainly that something went wrong and
  share the exact error message so they can pass it on for help. Do not try to fix it yourself or invent
  another approach.

## Step 8 — Watch it go live, then confirm

Once it's pushed, tell the Builder — in plain language — that their app is on its way and you're
watching it go live. Then **actually watch it**: call the MCP tool **`get_deploy_logs`** yourself,
silently, to follow the deploy that push started:

```
get_deploy_logs({ slug: "<name>" })
```

By default it reports the most recent deploy of this app. Branch on what it returns:

- **`{ status: "no_runs", … }` right after the push** → the deploy just hasn't started yet. Wait
  about 30 seconds and call it again.
- **`run.conclusion` is `null`** (still running) → wait about 30 seconds and call it again. Keep
  the Builder company while you wait — no need to narrate the checking.
- **`run.conclusion` is `"success"`** → the app is live. Tell the Builder plainly that their app is
  now live at **`https://<name>.<appsDomain>`** (using the confirmed name and the `appsDomain` from
  `get_my_client`), and open their new project page for them at `https://github.com/<githubOrg>/<name>`
  so they can find it later.
- **`run.conclusion` is `"failure"`** → **do not tell the Builder it's live.** The result includes,
  for each failed job, the names of the steps that failed and the tail of its log — read them, find
  the problem, fix it in the app yourself, and push again (repeat Step 7's commands), then go back to
  watching. Tell the Builder plainly that you hit a small snag putting it live and you're fixing it —
  nothing they did wrong, no jargon. If the same failure comes back after **two** fix attempts, stop:
  tell them plainly that putting it live needs a hand from AppGarden, and share the exact failure
  message so they can pass it on to **ari@appgarden.io**.
- **Any other status** (e.g. `missing_repo_scope`, `org_approval_required`) → you can't watch the
  deploy, but the push itself already went through, so don't treat this as a failure. Tell the Builder
  their app should be ready in a few minutes at **`https://<name>.<appsDomain>`**, and mention you
  couldn't double-check it went live, so if the address doesn't work in ten minutes they should let
  you know.

Then hand off to continued building: the live preview from Step 6 is already running on their computer,
so the two of you can keep improving the app together from here — and each time they're happy with a
round of changes, put it live again yourself (repeat Step 7) **and watch it the same way** (repeat this
step) without waiting to be asked.
