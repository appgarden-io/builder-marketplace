---
name: create-app
description: Create and deploy a new AppGarden App for a Builder — generate the App from the Template, register it, push it live, and start a local preview to build against. Fetches the Builder's Client coordinates from the AppGarden Builder MCP (never guesses them). Use when someone wants to create, scaffold, or start a new app — triggers on "create an app", "new appgarden app", "make me an app", "scaffold an app", "start a new project".
---

# Create App

Create a new AppGarden App for a Builder and get it live, then leave a local preview running so the
two of you can start building it together. You run everything in the Builder's own environment. The
AppGarden Builder MCP creates the app's home for you (via `create_app_repo`) and hands back a
credential, which you write into the Builder's local git so their computer can save and publish changes;
you then register the app (via `register_app`) so AppGarden knows it and lets it go live.
This skill stores no Cloudflare credentials and stores nothing about the Builder server-side itself — it
only fetches the Builder's Client coordinates from the AppGarden Builder MCP, registers the new app,
and runs commands locally.

## Talk to the Builder like they're not technical

The Builder is not a developer. Speak in plain, everyday, friendly language at all times.

- **Run every command yourself.** Never ask the Builder to type, paste, or read a command.
- **No developer jargon.** Avoid words like "repository", "commit", "deploy", "Worker", "subdomain",
  "branch", "push", "clone", "command line", "terminal", "config". Say "app", "name", "web address",
  "set it up", "go live".
- **Ask exactly one question at a time**, then stop and wait for the answer. Never batch questions or
  present a numbered list of them.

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
The deep build conversation happens later, once a live preview is running (Step 6).

## Step 3 — Agree on a name (ask one question, then wait)

Ask the Builder what they'd like to call the app. The name becomes part of the app's web address, so it
can only use **lowercase letters, numbers, and hyphens**, must **start and end with a letter or
number**, and must be **1 to 63 characters** long.

- One name is not available: **`home`** — AppGarden reserves it for the Client's app homepage. If they
  pick it, tell them gently that that name is reserved and help them choose another.
- If their answer doesn't fit, gently suggest a tidied-up version (make it lowercase, turn spaces into
  hyphens) and confirm it with them before continuing.
- Let them know plainly: **the name can't be changed once the app is created** — it's the web address.

## Step 4 — Create the app (run these yourself, in order)

First, ask AppGarden to make the app's home. Call the MCP tool **`create_app_repo`** with the confirmed
name as `slug` — that's the only thing you pass; AppGarden works out the rest. Do not show or explain
this to the Builder.

```
create_app_repo({ slug: "<name>" })
```

Branch on the result before doing anything else:

- **`{ status: "created", cloneUrl, credential }`** → continue with the steps below.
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

Next, register the app with AppGarden. Registration is what lets the app go live and show up in the
Client's app list, and it must happen **before** the first `git push` below. Call the MCP tool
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

Once the app is registered, set up the Builder's local git so it can save the `credential` that
`create_app_repo` returned, then bring the app down to their computer. **Handle the `credential` only
as described in the SECURITY RULES below — never put it in a command argument, a URL, or any printed
text.** Run all of this yourself, silently:

1. Turn on git's saved-sign-in store, then write the credential in safely (see SECURITY RULES). In short:

   ```
   git config --global credential.helper store
   git credential approve <<'EOF'
   protocol=https
   host=github.com
   username=x-access-token
   password=<the credential value from create_app_repo>
   EOF
   ```

   The credential value goes on **stdin** via the heredoc — never as a command argument, never echoed.

2. Bring the app down using the **clean** `cloneUrl` exactly as returned (it has no credential in it —
   git's saved store supplies the sign-in automatically):

   ```
   git clone <cloneUrl>
   cd <name>
   npm install
   git commit --allow-empty -m "chore: initial deploy"
   git push
   ```

- The clone creates a `./<name>` folder; the `cd` moves into it, so the install, commit, and push run
  inside it. (Step 6 starts the preview from a config written at the **session root** — the parent of
  `./<name>` — not from this folder, because the preview tool is pinned to the session root. See Step 6.)
- Use **npm**, not pnpm — the app uses npm.
- The empty commit is **required** — it is what starts the first build, so never skip it.
- **The automatic setup (CI) is managed by AppGarden.** If `git push` is rejected with an error about
  refusing to create or update workflows, or about a missing `workflow` permission, that is **expected**
  and already handled — AppGarden owns the app's automatic setup, so the Builder's sign-in deliberately
  can't touch it. Don't treat this as a real failure: tell the Builder plainly that the automatic setup
  is managed by AppGarden and everything is fine, and carry on.
- For **any other** failed command, **stop**. Tell the Builder plainly that something went wrong and
  share the exact error message so they can pass it on for help. Do not try to fix it yourself or invent
  another approach.

### Security rules for the credential (non-negotiable)

The `credential` from `create_app_repo` is a real sign-in to the Builder's GitHub account (it does not
expire — it stays valid until revoked). Handle it like a password:

- **Never** put it in the clone URL, in any command **argument**, or in anything you echo or print. Clone
  with the **clean** `cloneUrl` exactly as returned.
- Write it into git's saved store **without it ever appearing on a command line** — pipe a credential
  record into `git credential approve` on **stdin** (the heredoc above), with `protocol=https`,
  `host=github.com`, `username=x-access-token`, and `password=<the credential value>`. The token only
  ever travels on stdin.
- An acceptable alternative: write the single line `https://x-access-token:<credential>@github.com` into
  `~/.git-credentials` directly (as file contents, not on a command line), then run
  `git config --global credential.helper store`. Pick **one** mechanism — don't do both.
- Either way, once the store holds the credential, `git clone` and the later `git push` both sign in
  automatically with no re-prompt.

## Step 5 — Let them know it worked

Once it's pushed, tell the Builder — in plain language — that their app is being set up now and will be
ready in a few minutes at **`https://<name>.<appsDomain>`** (using the confirmed name and the
`appsDomain` from `get_my_client`). Then open their new project page for them at
`https://github.com/<githubOrg>/<name>` so they can find it later.

## Step 6 — Start a live preview and hand off to building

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
   computer, and share the address it prints (for example `http://localhost:5173`). This is where the two
   of you will build and improve the app together from here.
