# Scheduled tasks

This document covers the Claude scheduled tasks that work on this repo: where their settings
live, the rules for them, and how to change one and check it for drift. The tasks run unattended
and can write to Home Assistant, the UniFi gateway and GitHub, so the repo is their source of
truth and a pull request is how they change.

The tasks are listed in [`.claude/scheduled-tasks.yaml`](.claude/scheduled-tasks.yaml). The
`Daily dependency updates` task works across several repos and is not managed here.

## Where each part lives

Claude has no file format for scheduled tasks, so nothing applies the settings file. A change to
a skill takes effect by itself, and a change to the settings file needs a session to apply it:

| Part | Source of truth | Takes effect |
|---|---|---|
| What the task does | A skill in `.claude/skills/` | On the next run after the merge, because each run clones `main` |
| Name, schedule, repositories, environment, connectors, allowed tools and prompt | `.claude/scheduled-tasks.yaml` | When a session applies it to the task on claude.ai |
| Model | The task on claude.ai | When you change it there |

## Rules

- **Keep the prompt to "load this skill and follow it".** The prompt lives in the Claude account, where a change has no review and no history. The instructions belong in the skill.
- **Attach only the connectors that the skill uses.** Claude attaches every connected connector to a new task by default, and a run can write through each one.
- **Create a Claude Code task with this repo attached, not a Cowork task.** A Cowork task has no checkout, so it can't load the skill or open a pull request, and it comes with tools that control your computer.
- **Use an environment with limited network access** unless the skill needs to reach other hosts.
- **Call GitHub with `gh api` and REST paths in the skill.** Cloud sessions refuse GitHub's GraphQL API, which most `gh pr` and `gh issue` commands use. Something that works on your laptop can fail in a run.
- **Review a change to `.claude/` as you would a change to the live system.** Merging it approves everything that the task then does unattended.

## Change a task

1. Change the skill, the settings file or both in a pull request. If the settings file changes, list the live settings to change in the pull request's body, with their current and new values.
2. After the merge, ask a Claude Code session to apply the settings file. The session updates the task with its `RemoteTrigger` tool. The web page and `/schedule update` also change a task.
3. Read the task back, and compare it with the file as described in [_Check for drift_](#check-for-drift).

To add or replace a task, create it with a prompt that only checks the environment: the repo, the
GitHub commands that the skill uses, and the connectors. Run it, then switch it to the real prompt.
Disable or delete the old task last. Deleting a task also deletes its past runs.

## Check for drift

Ask a Claude Code session to compare the live tasks with the settings file. For each task in the
file, the session reads the live one with `RemoteTrigger` and compares every setting that the file
lists. It also reports a live task that works on this repo and is not in the file.

The session reports each difference and changes nothing until you say which side is right.
