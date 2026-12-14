# Shared agent skills

Run `./bootstrap agents` on each Mac. It installs Skills Manager and OpenSpec with
Homebrew, links each shared skill into `~/.agents/skills`, repairs Claude
availability, and runs the separate Codex plugin sync. It does not update skill
contents.

Keep `~/.agents` as a local directory. Rex.app and Gortex install their own
skills. After upgrading OpenSpec with Homebrew, run `openspec update` to refresh
its local skills and Claude links.

Keep `tandoor-recipe-import` in Git as a personal skill. Skills Manager reports
it as untracked because it has no upstream declaration. Do not prune it.

Use the `dotfiles-skills` Zsh alias to target [skills.json](skills.json) and the
Git checkout. Plain `skills` targets the machine-local directory.

```sh
dotfiles-skills outdated
dotfiles-skills diff --fetch tdd
dotfiles-skills sync --dry-run
dotfiles-skills update
git diff --stat -- agents/skills
```

`update` refreshes all upstream sources and writes changes into the shared
checkout. Review and commit the resulting files. A new machine may lack the
baseline for an older copy. Inspect the diff before replacing it. `sync --force`
affects the whole scope.

After adding or removing a skill, run `~/.dotfiles/agents/bin/link-skills`
on each machine. It links every shared skill, including personal skills, into
both `~/.agents/skills` for Codex and `~/.claude/skills` for Claude Code. It
removes stale links owned by dotfiles and leaves app-installed directories
alone.
