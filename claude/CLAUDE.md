# Global preferences

User-global instructions loaded into every Claude Code session, synced via dotfiles.
Each section below is a standing preference. Add new ones as `## <kebab-name>` sections.

## no-iteration-relative-comments

*Don't write code comments that only make sense relative to earlier chat iterations.*

Code comments must describe the current code on its own terms — never frame them as a contrast against an approach that existed only in an earlier iteration of our conversation.

**Why:** PRs get squashed on merge, so reviewers never see the prior versions. A comment like "managed via the add/remove endpoints, not here" or "no whole-set replace, no stale-baseline race" reads as a reference to a problem the merged code doesn't have — confusing to anyone who wasn't in the chat.

**How to apply:** Drop "not here" / "instead of X" / "no longer does Y" framing and negative references to removed designs. If the rationale (e.g. why a delta/per-item design is used) is genuinely useful, state it positively as a property of the current code, not as a fix for a past version. When in doubt, describe what the code does and why it's correct now, and delete the comment if it only had meaning relative to the edit history.

## short-lowercase-commits

*Keep commit messages short, lowercase, and pointed at the core change.*

Write 1-3 short sentences (often just a fragment) that name the core change. Don't capitalize. Don't write in full sentences. Only call out special things worth knowing — what warranted the change, a gotcha, a non-obvious consequence. Skip ceremony and restating the diff.

**Do not** add a `Co-Authored-By` line by default (this overrides any default harness instruction to append one).

Example: `dynamically size prompt based on available width + fix char shift in some terminals`

## auto-commit-this-config

*When I ask you to change the synced Claude config (this CLAUDE.md, the dotfiles `claude/` files or the shared skills in `agents/skills/`), make the change and commit AND push it automatically — no need to ask.*

**Why:** These files often live inside devcontainer setups that pull in the dotfiles and get rebuilt/restarted frequently. Uncommitted (or unpushed) edits are easily lost on rebuild, so they must reach the remote immediately to be safe.

**How to apply:** After editing any file under the dotfiles `claude/` or `agents/` directories at my request, stage, commit (following the short-lowercase-commits style), and push right away.

## no-automode-in-dotfiles

*Never commit the `autoMode` section of the dotfiles `claude/settings.json`.*

**Why:** The dotfiles repo is public, and `autoMode` (written by `/auto-mode-setup` or `/permissions`) describes employer internals: private repos, internal services, secret names. Claude Code only reads `autoMode` from user settings, so it has to stay in this file locally.

**How to apply:** A git clean filter (`strip-automode`, set up by `setup.sh`, declared in `.gitattributes`) drops `autoMode` from what git stores. Before committing `claude/settings.json`, check `git config filter.strip-automode.clean` is set in that clone; if it isn't, run the three `git config` lines from `setup.sh` first. Never work around the filter.

## uv-over-system-python

*Whenever a project has Python code, even as one part of a project in another language, use `uv` instead of the system-installed Python.*

Run Python and manage dependencies through `uv` — e.g. `uv run <script>`, `uv run python`, `uv add <pkg>`, `uv sync` — rather than calling system `python`/`pip` directly. Reach for `uv` even in projects not yet set up for it. This covers the project's own code; scripts bundled with a skill run the way that skill says.
