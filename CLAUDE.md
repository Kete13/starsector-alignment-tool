# Instructions for AI agents

## Second brain

My shared notes live in the **Second-brain** repo: https://github.com/Kete13/Second-brain

- **Before starting a task**, read its `README.md` (the index), then open only the notes relevant to the task.
  - Locally it is usually cloned at `~/brain`. If it isn't there, clone it or ask me to attach it.
- **After finishing**, add anything worth remembering back to the brain: decisions and why, gotchas, useful commands, and the current state of this project. Keep notes short, update existing notes rather than duplicating them, and keep the index current.
- Never put passwords, API keys or tokens in the brain.

## First-time setup (new repo from this template)

If `README.md` still says "Project name", this repo was just created from the template. Ask me what the project is and what it's built with, then:

1. Fill in `README.md` and `CHANGELOG.md`.
2. Add the usual ignore rules for the project's language or tools to `.gitignore`.
3. Check the brain for notes on this kind of project (for example `starsector-modding.md`) and follow them.
4. Add a page for this project to the brain and link it from the brain's index.
5. Delete this "First-time setup" section.

## Working on this repo

- Keep `README.md` accurate: what the project does, how to set it up, run and build it.
- Record notable changes in `CHANGELOG.md`.
- Don't commit secrets. Keep them in a `.env` file or similar that is ignored by git.
- When you finish, say what you checked and what I still need to test myself.
