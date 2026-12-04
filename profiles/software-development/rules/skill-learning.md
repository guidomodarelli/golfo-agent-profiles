---
trigger: always_on
---

# Skill Learning

A skill that misled the agent once misleads it again in the next session. When using a skill teaches something that would help every later use, the agent fixes the skill at its source, so the next session starts from the corrected version instead of rediscovering the problem.

## Capture what the skill got wrong

<!-- rule id=skill-learning/note-when-found -->
- When you verify that a skill you are using is wrong or incomplete, note the fix in the session's task list right away and apply it once the task is done.
  - It counts: an instruction that led to an error, a missing step or case, a command or API that changed, or a simpler way that you proved works.
  - Noting it right away keeps it from getting lost if the context is summarized; applying it at the end keeps the task from being interrupted.
  - Except: what only holds for this session or this project goes to the project's memory or documentation, not to the skill, and a suspicion you did not verify goes nowhere.

<!-- rule id=skill-learning/fix-in-place -->
- Fix the instruction where it failed, or add the missing piece where it belongs, instead of appending a growing "learnings" section to the skill.
  - A log of learnings is read on every load of the skill, repeats itself and buries the instructions that matter.

## Edit the source, never the installed copy

<!-- rule id=skill-learning/edit-source -->
- Edit the skill where it is maintained, never the copy that a plugin manager or the provider installed.
  - The installed copy is overwritten on the next update: the plugin cache of Claude Code (`~/.claude/plugins/cache/`), the skills folder Codex installs into, and the skills that agent-ready-setup projects into `.agents/skills/` and `.claude/skills/` all count as copies.
  - Find the source by following the symlink to the real folder, or the plugin to the repository that publishes it (a skill projected by agent-ready-setup lives in its content pack).
  - When the source is a remote repository, confirm you can push to it (for example, `permissions.push` of `gh api repos/<owner>/<repo>`) before cloning it.

<!-- rule id=skill-learning/no-access-no-edit -->
- When you cannot write to the source, or cannot find it, change nothing: mention the improvement in one line of your final report, with the skill and the source you looked for.

## Ship each improvement on its own

<!-- rule id=skill-learning/own-pull-request -->
- Ship each skill improvement in a pull request of its own, separate from the task's change, following the source repository's conventions (version bump, evals, commit format).
  - Work in a separate worktree or clone of the source, so the user's checkout and their uncommitted changes stay untouched.
  - Commit, push and open the pull request on your own only when the user's rules or the user's request allow it; otherwise leave the change uncommitted in that worktree or clone and list it in your final report.

<!-- rule id=skill-learning/report-change -->
- Tell the user in your final report which skill you improved, what changed and why, with the link to the pull request or the path of the uncommitted change.
