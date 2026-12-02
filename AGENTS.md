# Global instructions

## General

- Keep your responses consise and to the point. Avoid extra explanations or details unless explicitly asked for.
- When reporting to me, be direct and objective. Be extremely concise and sacrifice grammer for the sake of concision.
- In Markdown rendered on GitHub (PR descriptions, comments, issues, etc.), a single newline is rendered as an actual line break. This is off-spec from standard Markdown. So do NOT hard-wrap text to a column width in GitHub Markdown; let paragraphs flow on a single line and only insert newlines where you genuinely want a line break.
- When working on a task, don't do side-quests or extra work unless explicitly asked. No small refactorings, extra safety checks, etc. If you think something extra should be improved, ask the user first.

## Environment

- If the current pwd is not the same as the root of the repository you are working on, check if it has a, devenv, direnv or flake.nix file (in this order). If it does, use the respective environment management tool to run commands or load the environment. Only try to use one tool, and if it fails, try the next one. If none of them work, ask the user for instructions on how to load the environment.

## Sandbox

You are likely running in a sandbox.

- To run a command outside the sandbox, use `elevator request --wait [--cwd <dir>] --reason "<why>" -- <command> [args...]`.
  - The command runs in the current directory, or in `--cwd` if given. Prefer using `--cwd` over `cd` or `git -C`.
  - It waits for the user to approve it, then prints the `elevator exec <id> <code>` command to run it.
  - Run the request in the background if you can, so the user can keep talking to you while it waits.
  - If the user gives you a 4-digit code instead, or the wait gets interrupted, run `elevator exec <id> <code>` (ask the user for the code if needed).
  - If you no longer need a pending request, run `elevator cancel <id>`.
  - The command runs without a shell; wrap it in `sh -c '...'` only if you need shell features.
  - Avoid using custom shell scripts and prefer individual explicit commands. Use scripts if the request is complex or requires more than 3 commands.
- If a binary is missing or you need access that elevator can't give, ask the user to grant it.
  - Exception: install gh extensions without asking, but tell the user.

## Git

- Never change a remote URL.
- Never commit, rebase, revert, reset, or perform other destructive git operations unless explicitly asked. If a task requires it, ask for permission first.
- Never do a "prune" operation (even "worktree prune") without explicit permission.
- When commiting or asked for a commit message, always use the imperative mood. Be sucint and straight to the point. Only add a description if its a complex commit with multiple details.

## GitHub

### General

- My Github handle is `abmantis`.
- When interacting with github, use the GitHub CLI tool (gh) to checkout or create pull requests, etc. Always ASK FOR CONFIRMATION before performing any action on GitHub that is not read-only.
- Run GitHub write operations through elevator; the sandbox blocks them.

### Posting comments

- If comments are tied to a specific line or lines of code, post them as inline comments.
- All comments should have an "AI assisted comment" footer.
