---
name: bootstrap-project
description: Scaffold a new project/experiment repo with a consistent standard setup - git, uv (Python) or cargo (Rust), prek+betterleaks hooks, justfile, .gitignore with secrets excluded, README + AGENTS.md. Use when starting a new project, running /init on an empty repo, or when the user says "set up the project" / "new experiment" / "new Rust project".
---

# Bootstrap a new project

Set up every new repo the same way, in one pass, without asking about each piece.

## Standard scaffold

1. **git init** if not already a repo.

   Pick the language from what the user asked for or what is already in the repo, then follow step 2 (Python) or step 3 (Rust) and skip the other. Skip both for any other language.

2. **Python projects: uv, never system Python.**
   ```bash
   uv init  # or create pyproject.toml manually
   uv venv  # .venv in project root
   ```
   Then replace the generated `pyproject.toml` with **`assets/pyproject.toml`** (in this skill dir): fill in `name`, `description`, and `dependencies`; keep the pytest + ruff config block verbatim. It's **application-style** (no `[build-system]`), which is the default. Only add a build backend + `[tool.hatch...]`/`[project.scripts]` if the user actually wants an installable package.
   Type hints, PEP 8, docstrings. Linter/formatter is **ruff** with `select = ["ALL"]` and the Google docstring convention, already configured in the template, including the ignores for formatter conflicts and test files.
   ⚠️ Do NOT use `httpx`. Prefer `requests`/`aiohttp` (or stdlib) as appropriate.
   ⚠️ Scaffold config and tooling only. Do NOT write application `.py` modules unless asked.

3. **Rust projects: cargo, with the lints on from the first commit.**
   ```bash
   cargo init          # binary; use `cargo init --lib` for a library
   ```
   Then replace the generated `Cargo.toml` with **`assets/Cargo.toml`** (in this skill dir): fill in `name` and `description`; keep the `[lints]` and `[profile.release]` blocks verbatim. It forbids `unsafe`, denies `clippy::all`, and warns on `clippy::pedantic`. It's **application-style** (`publish = false`). Only drop that line and add `license`/`repository` if the user wants to publish the crate.
   Copy **`assets/rust-toolchain.toml`** to the project root. It pins `stable` and installs `clippy` and `rustfmt` for anyone building with rustup.
   Add dependencies with `cargo add <crate>`, never by typing a version from memory. Commit `Cargo.lock`.
   Keep the `src/main.rs` (or `src/lib.rs`) that `cargo init` wrote, since the project doesn't build without it. Write no other modules unless asked.
   Seed the justfile (step 6) with these recipes:
   ```just
   build:
       cargo build
   run *args:
       cargo run -- {{args}}
   test:
       cargo test
   lint:
       cargo fmt --all -- --check
       cargo clippy --all-targets -- -D warnings
   fmt:
       cargo fmt --all
   ```
   The `prek-setup` skill (step 4) adds the `cargo fmt` commit hook when it finds `Cargo.toml`, so run it after this step.
   Before finishing, run `just lint`, `just test`, and `just build`. All three must pass on the fresh scaffold.

4. **Git hooks:** run the `prek-setup` skill (prek + betterleaks, `prek install -f`, `prek run --all-files`).

5. **.gitignore:** copy **`assets/gitignore`** (in this skill dir) to the project root as `.gitignore`, replacing any `.gitignore` that `cargo init` wrote. It's the toptal/VSCode generator output (visualstudiocode + macos + dotenv + python) and already covers `.env`, `.venv`, `target/`, caches, build artifacts, etc. Its bottom "Custom rules" section adds the secret/credential excludes the generator omits (`*.pem`, `*.key`, certs, `credentials.json`, SSH keys). Keep those, and verify the secret block survived the copy. Add any project-specific downloaded third-party repos/assets there too.

6. **justfile** at the project root. Use `just` for common actions. Seed it with whatever applies: `build`, `test`, `run`, `lint`. Keep recipes short. If the project runs a dev server, give it its own port (not a framework default like 3000, 5173, or 8000), so one project's service worker or cache can't take over another's on the same localhost port. Record the port in AGENTS.md.

7. **README.md + AGENTS.md:**
   - README: what this is, how to set up and run. Assume a fresh machine, so setup instructions must actually work from a clean clone.
   - AGENTS.md: project purpose, commands, gotchas. Keep it current and easy to append to, since sessions end with doc updates. Also create `CLAUDE.md` containing just `@AGENTS.md` so Claude Code, Codex, and Copilot all read the same instructions.

8. **Secrets pattern:** create `.env.example` with placeholder names. Tell the user to put real values in `.env` themselves. Never ask them to paste credentials into the chat.

9. **Optional (ask only if ambiguous): devcontainer.** Ask with the question tool (`AskUserQuestion` in Claude Code, or your tool's equivalent; plain text only if there is none). If the user wants one: use the current official Claude Code devcontainer docs (https://code.claude.com/docs/en/devcontainer), remove the network firewall, include the `gh` CLI, and forward dev-server ports so localhost inside the container is reachable from the laptop.

## Finish

- If the `mattpocock-skills` plugin is installed and the repo has a GitHub or GitLab remote, suggest running `/setup-matt-pocock-skills` to configure the issue tracker and labels. Tell it to put its `## Agent skills` block in `AGENTS.md`, not `CLAUDE.md`, so `CLAUDE.md` stays a bare `@AGENTS.md` import.
- If running in Claude Code, suggest `/claude-automation-recommender` for project-specific automations.
- Make the first commit only when the user asks.
