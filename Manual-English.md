> Hybrid OS 0.41.0 manual. Also in `hyt` (`g h`) and at https://hyos.coody.app/manual/. This page is generated from the manual shipped with Hybrid OS; edits made here are replaced with the next version.

# Hybrid OS manual

Everything Hybrid OS does, one short chapter per area.

## Getting started

Hybrid OS keeps your projects, experiments and AI agents organised on your own computer. It has three parts: `hybridd` (the daemon, a program that runs in the background), `hy` (commands you type) and `hyt` (the screen you use every day).

```bash
brew install coodyapp/tap/hybrid-os
hy doctor
hy daemon start
hyt
```

**In hyt**

- `1` to `0` open the first ten screens. `g` and then a letter opens any screen, for example `g p` for Projects.
- `Tab` goes to the next screen. `j` and `k` move down and up a list. `Enter` opens the details and `Esc` goes back.
- `/` filters the list you are looking at.
- `?` shows the keys of the current screen. `:` opens a search box with every screen and action.
- `g h` opens this manual. There, `j` and `k` pick a chapter, `PgUp` and `PgDn` scroll, and `L` switches the language (your choice is remembered).
- `q` closes hyt. The daemon keeps running.

**In the terminal**

- `hy doctor` checks your computer and changes nothing.
- `hy daemon start` starts the daemon. `hy daemon stop` stops it.
- `hy tui <screen>` opens hyt directly on one screen. Typing only `hy` also opens hyt.
- `hy version` shows the version you have.

**Good to know**

- The daemon never starts by itself. You start it when you want it.
- The bottom line of hyt always shows the keys that work right now.
- This manual is also on the Hybrid OS site, at hyos.coody.app/manual, and in the GitHub wiki, at github.com/coodyapp/hybrid-os/wiki.
- The next chapter explains how to install on macOS and on Linux.
- The first time, hyt plays a short opening animation and then a guided setup in seven short steps: it starts the daemon, checks this computer, and helps you create a workspace and choose your folders. A bar and a list show where you are; `Enter` does what the step asks, `←` and `→` move between steps, and `s` skips it. Press `m` there to read this manual. Settings (`g s`) can turn the animation off.

## Install

Hybrid OS runs on macOS with Apple Silicon and on Linux (x86_64 and arm64, glibc 2.28 or newer). The daemon `hybridd`, `hy` and `hyt` are installed together and must stay in the same folder.

**On macOS**

```bash
brew install coodyapp/tap/hybrid-os
```

- You need Homebrew, from brew.sh. The command installs `hybridd`, `hy` and `hyt`.
- Without Homebrew, the releases page also has a file for macOS. It works like the Linux file below; check it with `shasum -a 256 -c` instead of `sha256sum -c`.
- Macs with an Intel chip have no download yet.
- The Desktop app is a separate download (see the Desktop app chapter).

**On Linux**

The simplest way is the installer on the site. It picks the file for your computer (x86_64 or arm64), checks it against its `.sha256` file and puts the three programs in `~/.local/bin`:

```bash
curl -fsSL https://hyos.coody.app/install.sh | sh
```

You can read the installer first: open hyos.coody.app/install.sh in a browser. With Homebrew on Linux, the macOS command works too. To do it by hand, download the file for your computer from the releases page, github.com/coodyapp/hybrid-os/releases, and put the three programs in a folder on your `PATH`:

```bash
sha256sum -c hybrid-os-<version>-x86_64-unknown-linux-gnu.tar.gz.sha256
tar -xzf hybrid-os-<version>-x86_64-unknown-linux-gnu.tar.gz
cd hybrid-os-<version>-x86_64-unknown-linux-gnu
install -m 755 hybridd hy hyt ~/.local/bin/
```

- On an arm64 computer, use the file with `aarch64` in its name. `uname -m` tells you which one you have.
- Each file has a `.sha256` file next to it. The first line above checks that the download is complete and unchanged.
- The Linux programs have not been tested on a real Linux computer yet.

**After installing**

- `hy version` shows the version. `hy doctor` checks your computer and `hy daemon start` starts the daemon. Then type `hyt`.

**Update and remove**

- With Homebrew: `brew upgrade hybrid-os`, then `hy daemon stop` and `hy daemon start`. `brew uninstall hybrid-os` removes the programs.
- Without Homebrew: stop the daemon, replace the three files with the new ones and start it again. To remove, stop the daemon and delete the three files.
- Removing the programs keeps your data: settings in `~/.config/hybrid-os`, the database and backups in `~/.local/share/hybrid-os`, logs and the screen state in `~/.local/state/hybrid-os`. Delete these folders yourself only to start from zero.

## Updates

Hybrid OS can tell you when a new version is out. It never updates itself: it tells you what to run.

**In hyt** (`g s`, the Settings screen)

- Check for updates: `Enter` or `Space` turns it on. Then, once a day at most, the daemon asks the Hybrid OS site which version is the newest. The guided setup offers it too, with `u`.
- `c` checks right now, even with the option off.
- When a newer version exists, the top line shows `↑` and the version, and the About screen (`g b`) says how to update.

**In the terminal**

- `hy update check` asks the site now and says whether a newer version exists and how to get it.
- `hy update status` shows what the daemon learned last time, without asking again.

**Good to know**

- It is off by default. Nothing is asked until you turn it on or run `hy update check`.
- Only the daemon asks, and it asks only which version is the newest: nothing about you or your computer is sent.
- To update, follow the Install chapter: `brew upgrade hybrid-os`, or the new file from the releases page, then `hy daemon stop` and `hy daemon start`.

## Workspaces

A workspace is a box that groups your projects, for example one for work and one for personal things.

**In hyt** (`2` or `g w`)

- `n` creates a workspace.
- `Enter` makes the other screens show only the selected workspace. `x` shows all workspaces again.
- `A` archives the selected workspace.
- `/` filters the list.

**In the terminal**

- `hy workspace list` lists your workspaces.
- `hy workspace create <name>` creates one.
- `hy workspace archive <workspace>` archives one.

**Good to know**

- Archiving only changes a label inside Hybrid OS. No file is deleted.

## Discovery

Discovery looks inside the folders you choose (called roots) and lists what it finds. You decide what becomes a project.

**In hyt** (`5` or `g i`)

- `h` and `l` switch tabs: Suggestions, Candidates, Roots, Moves. `S` starts a scan.
- Roots: `n` adds a folder, `X` removes it, `I` imports the roots written in `config.toml`, `K` cleans up items that have been missing for a long time.
- Suggestions: `a` accepts, `s` says the folders do not belong together, `i` ignores. `H` shows past decisions and `u` undoes one.
- Candidates: `a` attaches the folder to a project.
- Moves: when a folder was moved or renamed, `a` links it to its project again (Reassociate) and `x` rejects the proposal.

**In the terminal**

- `hy discoveries add-root <path> --workspace <workspace>` adds a folder to look into.
- `hy projects scan` starts a scan of your roots.
- `hy discoveries suggestions` lists suggestions. `hy discoveries accept <suggestion-id> --name <name>` accepts one as a new project.
- `hy discoveries list` lists the candidates (folders found but not attached).
- `hy discoveries matches` lists moved or renamed folders. `hy discoveries reassociate <id>` links one again.
- `hy discoveries import-roots` and `hy discoveries compact` show a plan first. Add `--yes` to apply it.

**Good to know**

- Nothing is attached automatically. A scan only reads: it never writes inside your folders.
- Reassociate only updates the records of Hybrid OS. Nothing on disk is moved.
- Removing a root does not touch the folder.

## Projects

A project is one or more folders you chose to follow. Hybrid OS shows what is inside and how its Git repository is doing.

**In hyt** (`3` or `g p`)

- `Enter` opens the details. `h` and `l` switch tabs: Overview, Resources, Git.
- Resources tab: `x` detaches a folder from the project.
- Git tab: `v` switches between three views. Status lists the changed files: `d` shows the diff (what changed) of a file and `D` shows the staged diff. History lists the commits, and more load as you go down. Branches lists the branches with their last commit and how far ahead or behind they are; `a` adds the remote ones.
- While the Git tab is open it updates by itself: a commit, a checkout or an edited file shows up within a second. The tab says `● live`. `r` refreshes by hand.
- `A` archives the project.
- `R` runs agents, `O` opens a session and `C` scans the project for CVEs. See those chapters.

**In the terminal**

- `hy projects list` lists your projects. `hy projects show <project>` shows one.
- `hy projects attach <candidate-id> --new <name>` turns a discovered folder into a new project.
- `hy projects detach <project> --resource <resource>` removes a folder from a project.
- `hy projects archive <project>` archives a project.
- `hy projects git <project>` shows the Git state. `hy projects diff <checkout-id> <path-token>` shows the diff of one file.
- `hy projects log <project>` lists the commits, one page at a time (`--cursor` shows the next). `hy projects branches <project>` lists the branches; add `--remote` for the remote ones.
- `hy projects watch <project>` prints a line each time the folder changes, until Ctrl-C.

**Good to know**

- The Git view is read-only. Hybrid OS never commits, pushes or changes your repository.
- Detach and archive do not delete any file.
- Watching only notices that something changed; Hybrid OS then reads the Git state again. At most 8 folders are watched at the same time.
- To attach a folder in hyt, use the Candidates tab of Discovery.

## Experiments and promotion

An experiment is a try-out folder found under an experiments root. Promotion turns an experiment into a real project.

**In hyt** (`4` or `g e`)

- `h` and `l` switch tabs: Experiments, Plans, Promotions.
- `p` promotes the selected experiment: fill in the form, read the plan, then `a` approves and runs it.
- `A` archives the experiment.
- Plans tab: `v` checks a plan again and `X` cancels it.
- Promotions tab: `c` cancels a running promotion. If one stopped halfway, `i` inspects it, `p` files a recovery plan and `E` approves and runs it.

**In the terminal**

- `hy experiments list` lists your experiments.
- `hy experiments promote <experiment-id> --name <name> --workspace <workspace> --strategy <strategy>` creates a plan. The strategy is keep, move or copy.
- `hy promotions plans show <plan-id>` shows a plan.
- `hy promotions execute <plan-id> --approval <approval-id>` runs an approved plan.
- `hy promotions list` lists promotions. `hy promotions show <operation-id>` shows one.
- `hy promotions recovery inspect <operation-id>` explains what happened to a promotion that stopped halfway.

**Good to know**

- An experiment is never promoted or deleted automatically.
- Promote only creates a plan. Nothing is moved or copied until you approve it.
- If a promotion stops halfway, Hybrid OS does not repair it alone. It shows what happened and asks for a new approval.

## Approvals and audit

Sensitive actions wait for your yes. The audit is the history of who changed what.

**In hyt** (`8` or `g a`)

- `a` approves and `x` rejects the selected request, after a preview.
- `v` shows the whole request.
- `E` approves and continues the action right away (agent and permission requests only).
- `C` withdraws a pending request.
- `L` opens the audit log. There, `o` filters by outcome and `F` opens more filters.

**In the terminal**

- `hy approvals list` lists what is waiting for you.
- `hy approvals show <approval-id>` shows one request.
- `hy approvals approve <approval-id>` approves it. `hy approvals reject <approval-id>` rejects it.
- `hy audit list` shows the history, newest first.

**Good to know**

- Only a person can approve. Agents cannot approve anything, not even their own requests.
- An approval is valid for one exact action, is used once and expires after some time.
- When a command answers that it needs an approval, approve it and repeat the command with `--approval <approval-id>`.

## Permissions

Permissions are rules that make Hybrid OS stricter than usual, or more relaxed for a short time.

**In hyt** (`g l`)

- `A` creates a rule.
- `R` revokes the selected rule.
- `e` explains what Hybrid OS would decide for an action, and why.
- `H` shows all rules, including expired and revoked ones.

**In the terminal**

- `hy permissions list` lists the active rules.
- `hy permissions create --effect <effect> --reason <reason>` proposes a rule.
- `hy permissions revoke <policy-id>` revokes a rule.
- `hy permissions explain <method>` shows what would be decided. It runs nothing.

**Good to know**

- Creating or revoking a rule needs an approval. The first call files the request. Repeat it with `--approval <approval-id>`.
- A rule that relaxes something always has an end date. Destructive actions never become automatic.

## Backups

A backup is a copy of the database of Hybrid OS (`hybrid.db`). It holds the records of Hybrid OS, not your project files.

**In hyt** (`6` or `g o`, the Doctor screen)

- `b` creates a backup now.
- `[` and `]` choose a backup.
- `v` verifies the chosen backup.

**In the terminal**

- `hy backup create` creates a backup now.
- `hy backup list` lists the backups, newest first.
- `hy backup verify <name>` checks that a backup is intact.
- `hy backup restore <name>` shows what a restore would do. Add `--yes` to really restore.

**Good to know**

- Restore only works with the daemon stopped. Run `hy daemon stop` first.
- You cannot restore from hyt. Use the terminal.
- Before Hybrid OS upgrades its database, it makes a backup by itself.

## Dependencies

Dependencies are the other tools Hybrid OS can use, such as ai-memory, ai-jail, yazi, tmux and the agent programs. Here you find them, choose which copy to use and, if you want, install a private copy.

**In hyt** (`0` or `g n`)

- `d` looks for the tools on your computer and checks them.
- `[` and `]` choose an installation. `s` selects it.
- `I` plans an install, `u` an update and `b` a rollback (going back to the previous version). `Enter` on the plan approves and applies it.
- `O` shows the operations, `T` the running services and `M` the state of ai-memory.
- `c` compares what is installed with the lock (your reviewed list), without using the network.

**In the terminal**

- `hy dependencies list` lists the known tools.
- `hy dependencies doctor` finds and checks the installations.
- `hy dependencies select <dependency> --installation <installation>` chooses which copy to use.
- `hy dependencies install --plan <dependency>` plans a private install. `hy dependencies apply <plan-id> --approval <approval-id>` applies it.
- `hy dependencies runtimes list` lists the running services.
- `hy dependencies memory status` shows the state of ai-memory.

**Good to know**

- Hybrid OS never changes a tool that you or the system installed. It only installs private copies, with a plan and an approval.
- Downloads are off by default, and the lock starts empty: nothing can be installed until you add entries to it.
- Starting ai-memory as a service is off by default (`allow_managed_services`). Services you started yourself are listed, never stopped or changed.

## Agents

Agents are AI coding programs, such as Claude Code and Codex. Hybrid OS runs them on a separate copy of your project, and you review the result before anything reaches your files.

**In hyt** (`7` or `g r` for Runs, `g t` for Integration)

- In Projects, `R` opens the step-by-step form: write the task, choose the input, read the plan, approve.
- In Runs, `i` inspects a Run, `e` shows its events, `v` shows the patch (what the agent changed) and `c` cancels it. `T` shows the tasks.
- `m` marks finished Runs and `I` plans their integration (joining the results).
- In Integration, `d` shows the diff of one Run and `v` the combined result.
- `V` runs the checks you declared, and `a` applies the result to your project after your approval.

**In the terminal**

- `hy agents list` shows the agents and whether a Run can start.
- `hy agents task create --project <project> --title <title>` creates a task.
- `hy agents snapshot plan --project <project> --checkout <checkout>` freezes the input the agent will receive.
- `hy agents group plan --snapshot <snapshot> --task <task>` plans the Runs. `hy agents group enqueue <plan-id> --approval <approval-id>` starts them.
- `hy agents runs` lists the Runs. `hy agents diff <run-id>` shows what one Run changed.
- `hy agents integrate plan --project <project> --checkout <checkout> --run <run-id>` plans the integration. `hy agents integrate apply <plan-id> --approval <approval-id>` applies it.

**Good to know**

- A Run works in an isolated clone (its own copy). It never writes to your project.
- Applying a result only changes files in your working folder. It never stages, commits, stashes or pushes.
- Starting agents needs an opt-in in `config.toml`: `allow_unverified_adapters`, and `allow_unsandboxed` where there is no verified sandbox (a locked box for the program), as on Linux.

## Sessions

A session opens an agent inside your own tmux (a tool that keeps terminal windows alive), so you can talk to it directly.

**In hyt** (`g x`)

- `o` opens a session: pick the project and the agent, read the preview, approve. In Projects, `O` does the same.
- `f` takes you to the selected session.
- `R` opens the form again with the same project and agent.
- `F` forgets the session: it leaves the list and tmux is not touched.
- `X` closes the session, after your approval.
- The list puts first the agents that need you: an approval, a question, then a new result. `⚑` marks them, the AGENT STATE column says what each agent is doing, and the Sessions menu entry counts them.
- Settings › Notify me also sends a desktop notification when an agent needs you or finishes.

**In the terminal**

- `hy sessions backends` shows whether tmux is ready.
- `hy sessions list` lists the sessions.
- `hy sessions open --project <project> --agent <agent>` shows a preview and opens the agent.
- `hy sessions focus <link-id>` takes you to a session.
- `hy sessions forget <link-id>` hides it. `hy sessions close <link-id>` closes it.
- `hy sessions wait <link-id> --for needs_approval` waits until the agent reaches that state.

**Good to know**

- Sessions are off by default. Turn them on with `enabled = true` under `[sessions]` in `config.toml`, then restart the daemon.
- A session is not a supervised Run. The agent works in your real project folder, with your permissions, outside the sandbox.
- The agent runs with its own login (subscription or API key) and its own configuration. Hybrid OS only adds a settings file made for that session, so the agent can say when it is working, waiting for you or done. It never sends your prompts or the agent's answers. Turn it off with `hooks = false` under `[sessions]`.
- Hybrid OS never types into a session. It reads the screen only if you set `screen_state = true` under `[sessions]`, and keeps nothing of it.

## Tasks

A task gives an agent a job in its own copy of your project: a Git worktree (a second working folder of the same repository) on a branch of its own. You keep working in your folder; the result reaches it only when you approve it.

**In hyt** (`g x`)

- `n` starts a task: pick the project and the agent, write a title and, if you want, the first request, read the preview, approve. One approval covers the branch, the worktree and the agent session.
- Open tasks appear at the top of the Sessions list, with what the agent is doing. `⚑` marks the ones waiting for you.
- `f` takes you to the task's session.
- `I` prepares bringing the result back. Review the changes and apply them in Integration (`g t`), after your approval.
- `U` resumes the agent's conversation after a restart, in the same folder.
- `D` discards the task: the worktree is removed and the branch stays.

**In the terminal**

- `hy tasks new --project <project> --agent <agent> --title <title> --prompt <request>` shows a preview and starts the task.
- `hy tasks list` lists the open tasks. `hy tasks show <task-id>` shows one.
- `hy tasks integrate <task-id>` prepares bringing the result back. Then `hy agents integrate preview <plan-id>` shows the changes and `hy agents integrate apply <plan-id>` applies them.
- `hy tasks resume <task-id>` resumes the conversation. `hy tasks discard <task-id>` discards the task.

**Good to know**

- Tasks need sessions turned on (`enabled = true` under `[sessions]`).
- The branch is called `hy/<name>`. The worktrees live in the Hybrid OS data folder; `tasks_root` under `[sessions]` changes the place.
- If you choose another folder in `tasks_root`, it must be a real folder (not a link), owned by you and closed to other users. If it is not, the task is refused and the message names the folder to fix. If the problem is the permission, `chmod 700 <folder>` solves it.
- The task starts from your last commit. Changes you have not committed stay out of it.
- Bringing the result back changes only files in your folder. Hybrid OS never commits, merges or pushes; you can also merge the branch yourself.
- Discard refuses while the session is open and while the worktree has work that is not saved in a commit. Ignored files in the worktree are deleted with it.
- Resuming works for Claude Code for now.

## Connectors

Connectors bring information from outside. Today there is GitHub, for reading only: repository, issues, pull requests and workflow runs.

**In hyt** (`9` or `g c`)

- `p` shows the providers. There, `e` turns one on, `x` turns it off, `K` stores your token and `n` connects an account.
- On a connection, `a` grants a read permission and `b` binds a repository to a project.
- `o` reads the selected repository.
- `v` verifies the connection.
- `D` disconnects and `Z` clears the saved copies of what was read.

**In the terminal**

- `hy connectors enable <provider> --workspace <workspace>` turns a provider on for a workspace.
- `hy connectors secret-store` shows the command that stores your token.
- `hy connectors connect <provider> --workspace <workspace> --secret-service <service> --secret-account <account>` connects an account.
- `hy connectors grant <connection> <capability>` grants a read permission.
- `hy connectors bind <connection> --project <project> --repo <repo>` binds a repository to a project.
- `hy connectors read <binding> <collection>` reads it. `hy connectors list` lists your connections.

**Good to know**

- Your token stays in the secret store of your system (the password vault). It is never typed into `hy` and never saved in `config.toml`.
- Connectors only read. Hybrid OS writes nothing to GitHub.
- Disconnecting does not cancel the token at GitHub. Do that on GitHub if you need to.

## CVEs

A CVE is a publicly known security flaw. Hybrid OS shows a feed of new CVEs and can check whether the packages of your projects are affected.

**In hyt** (`g v`)

- `u` shows only unread items, `h` only the ones that affect your projects, and `s` filters by severity.
- `m` marks an item as read and `M` marks all.
- `S` fetches new items now. `P` turns the automatic fetch on or off.
- `C` scans all projects. It first shows exactly what would be sent.
- `O` switches between the feed and the scan reports.

**In the terminal**

- `hy cve feed` shows the feed. `hy cve show <id>` shows one item.
- `hy cve sync` fetches new items now.
- `hy cve polling <state>` turns the automatic fetch on or off.
- `hy cve scan --project <project>` scans one project. It shows the list that would be sent, then asks.
- `hy cve reports` lists the scan reports. `hy cve status` shows the state of the feed.

**Good to know**

- CVEs are off by default. Nothing goes to the network until you turn on the `cve-now` provider with `hy connectors enable <provider> --workspace <workspace>`.
- A scan sends only the name and version of packages that come from public registries, and only after you confirm the list. No file, path or project name is sent.

## Skills

A skill is a folder of instructions that an agent can use. Hybrid OS lets you review a skill, trust it and choose where it is available.

**In hyt** (`g k`)

- `A` adds a source (a folder with skills). `O` shows the sources.
- `S` scans the source again.
- `v` shows the content for review.
- `t` trusts the reviewed version, `u` suspends it and `X` revokes it.
- `b` makes a trusted skill available everywhere, in a workspace or in one project. `U` undoes that.

**In the terminal**

- `hy skills add-source <path>` registers a folder of skills. `hy skills scan <source>` reads it.
- `hy skills list` lists the skills. `hy skills revision <revision> --content` prints one for review.
- `hy skills trust <revision> --digest <digest>` trusts that exact version.
- `hy skills bind <skill> --revision <revision> --scope <scope>` makes it available.
- `hy skills effective --project <project>` shows which skills a project gets.

**Good to know**

- Hybrid OS never runs a skill. It only reads the files and compares them.
- Trust is for one exact version. If the files change, the new version starts as not reviewed.
- An agent only gets the skills you name when you plan its Run.

## MCP servers

An MCP server is a small local program that gives tools to agents. Hybrid OS keeps a list of servers and of the tools you reviewed.

**In hyt** (`g m`)

- `A` registers a server. Nothing is started.
- `t` trusts the configuration. `e` turns the server on and `x` turns it off.
- `R` starts the server only to read its list of tools (the catalog). This needs an approval.
- `v` shows the items of the catalog and `a` approves the catalog.
- `c` classifies one tool so that agents can use it. `D` checks the server without starting it.

**In the terminal**

- `hy mcp register <key> --executable <path>` registers a server. `hy mcp list` lists them.
- `hy mcp trust <server> --digest <digest>` trusts the configuration.
- `hy mcp refresh <server>` starts the server and reads its catalog (needs an approval).
- `hy mcp approve <catalog> --digest <digest>` approves a catalog.
- `hy mcp classify <catalog> --tool <tool> --effect <effect> --digest <digest>` allows one read tool in agent Runs.
- `hy mcp doctor <server>` checks a server without starting it.

**Good to know**

- Registering starts nothing. A server only starts with your approval.
- Approving a catalog does not make its tools usable. Each tool must be classified, and only reading tools are accepted.
- No password or token of your computer is passed to an MCP server.

## Health and status

Here you see whether everything is working and what is waiting for you.

**In hyt** (`1` or `g d` for Dashboard, `6` or `g o` for Doctor, `g b` for About)

- Dashboard shows the daemon and the numbers of each area, such as projects and pending approvals. `S` starts the daemon and `X` stops it, after a confirmation.
- `V` on the Dashboard shows the versions.
- Doctor lists every check with a hint. `r` runs the checks again and `c` shows the capabilities.
- About shows the versions, the licence and the paths in use.

**In the terminal**

- `hy status` shows in a few lines the daemon and what needs you. `hy status --short` prints one line.
- `hy doctor` checks your computer and changes nothing.
- `hy daemon status` asks the daemon how it is.
- `hy capabilities` lists what this daemon can do here, and why not when it cannot.
- `hy events tail` shows the events as they happen. Add `--follow` to keep watching.

**Good to know**

- All of this is read-only. Checking never changes anything.
- When the daemon is down, hyt stays open and reconnects by itself when the daemon is back.

## Settings

Your own preferences are on the Settings screen of hyt. The settings of the daemon live in one text file, `config.toml`, and there is no editor for it yet.

**In hyt** (`g s`)

- Skip intro: `Enter` or `Space` turns the opening animation off or on again. It is saved only for you, in `ui-state.toml`, and the Desktop app follows it too.
- With Skip intro on, `hyt --intro` still plays the animation once. The guided setup is not affected.
- Check for updates: once a day at most, the daemon asks the Hybrid OS site for the newest version (see the Updates chapter). `c` checks now.
- Notify me: a desktop notification when an agent in a session needs you or finishes. It names the agent and the project only. Off by default.
- `j` and `k` choose the row.

**Good to know**

- The file is usually `~/.config/hybrid-os/config.toml`. If it does not exist, Hybrid OS uses the defaults.
- Hybrid OS never creates or changes this file. You edit it yourself.
- After a change, restart the daemon with `hy daemon stop` and `hy daemon start`. `hy doctor` tells you if the file has a problem.

## Desktop app

The Desktop app is a window for macOS that shows the same information as hyt.

**Good to know**

- It runs on macOS with Apple Silicon. It is a separate download from the releases page.
- It is read-only: you look at lists and details. To approve or change something, use `hyt` or `hy`.
- It needs `hybridd` installed. On the first run it helps you start the daemon, create a workspace and add a root, always with a confirmation.

## Shell completions

Completions let your shell finish `hy` commands when you press `Tab`.

```bash
hy completions zsh > ~/.zfunc/_hy
source <(hy completions bash)
```

**In the terminal**

- `hy completions <shell>` prints the script for your shell: bash, zsh, fish, elvish or powershell.

**Good to know**

- The command only prints text. It installs nothing: you choose where to save the script.

## What Hybrid OS never does on its own

Hybrid OS shows and proposes. You decide. These rules hold everywhere.

**Good to know**

- It never attaches a folder to a project. A scan only reads and lists.
- It never promotes, moves, copies or deletes an experiment or a project folder without a plan you approved.
- It never commits, pushes or changes your Git repositories. Agent results only reach your working folder when you apply them.
- It never lets an agent write to your project during a Run. Each Run works in its own isolated clone.
- It never runs a skill, and never starts an MCP server, a session or a managed service without your approval.
- It never sends anything to the network unless you turned that feature on. Connectors and CVEs are opt-in, and tokens stay in the secret store of your system.
- It never installs or updates a tool by itself, and never touches a tool you installed.
- It never approves for you. Only a person can approve, and every change is written to the audit.
