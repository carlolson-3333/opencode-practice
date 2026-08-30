# AGENTS.md

## Overview
- Minimal practice workspace. No framework, package manager, or build system detected (verified via `ls -la`, `find . -maxdepth 3 -type f`, `git status` — not a git repo).
- No `README*`, `package.json`, lockfile, `opencode.json`/`opencode.jsonc`, CI, or lint/typecheck config exists in `practice/` or `..`.

## Structure
- `practice/` is the working directory (`/home/carl/d/opencode/practice`). Parent `/home/carl/d/opencode/` contains only `practice/`.
- Only file: `start.txt:1` — contains `asdf`.

## Commands
- No build, test, lint, or run commands. No toolchain to install.
- No git history — do not use `git` workflows here unless repo is initialized first.

## Notes for Agents
- File operations are plain filesystem writes — prefer `read`/`write`/`edit` tools; `bash` only for verification.
- Nothing is generated or codegen'd; no env files or services required.
- Keep changes minimal; verify with `read` after write.
