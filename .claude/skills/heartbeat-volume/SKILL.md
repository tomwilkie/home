---
name: heartbeat-volume
description: >
  Lower the volume of the nursery heartbeat track by 10%, to wean Kiran off it, and open a pull
  request that updates the documented volume.

  TRIGGER THIS SKILL WHEN:
  - The monthly scheduled task fires
  - User runs /heartbeat-volume
---

# Heartbeat volume

A Claude Code cloud scheduled task runs this skill once a month. Each run lowers the volume by
10% of its value at the time. Merging a change to this skill is Tom's approval for the cuts, so a
run doesn't ask before it changes the volume.

Change one setting in Home Assistant, the volume in the following steps, and nothing else.

## Check that the run can finish

A cut with no pull request leaves the documented volume wrong, so make these checks before you
change anything. Replace `YYYY-MM` with the current year and month:

```sh
git fetch origin
gh api "repos/tomwilkie/home/pulls?state=all&head=tomwilkie:claude/heartbeat-volume-YYYY-MM" \
  --jq '.[] | {number, state, html_url}'
git push --dry-run origin origin/main:refs/heads/claude/heartbeat-volume-YYYY-MM
```

- If the list shows a pull request, this month's cut is done. Stop, and report its link.
- If a command fails, stop, change nothing, and report the error.

## Lower the volume

1. Read `CLAUDE.md` and [_Heartbeat track_](../../../wake-routines.md#heartbeat-track).
2. Read `automation.nursery_sleep_routine` with `ha_config_get_automation`. In the
   `Start the heartbeat` action, find the step with the alias `Set the heartbeat volume`, and read
   its `volume_level`. If the automation or the step is missing, stop and report it.
3. Compare it with the volume in _Heartbeat track_ on `origin/main`. If they differ, and no open
   `claude/heartbeat-volume-` pull request explains why, an earlier run stopped part-way or somebody
   changed the volume. Don't lower it again: go to [_Update the document_](#update-the-document),
   use the live volume as the new one, and say so in the report.
4. Work out the new volume: the current volume times 0.9, rounded to two decimal places. For
   example, 0.39 becomes 0.35. There is no lower limit.
5. Call `ha_get_skill_guide` with no arguments to get the `BestPracticeKey`. Then change that
   step's `volume_level` with `ha_config_set_automation`, using `python_transform`, the
   `config_hash` from step 2 and `MandatoryBPS=false`.
6. Read the automation back, and check that the volume is the new one and nothing else changed.
   If the write failed, open no pull request, and report what went wrong.

## Update the document

1. Create the branch `claude/heartbeat-volume-YYYY-MM` from `origin/main`.
2. In the _Heartbeat track_ section of `wake-routines.md`, set the volume to the new one, whatever
   the document said before. Change nothing else.
3. Run `scripts/check-pii`, then commit with `git -c commit.gpgsign=false commit`. The message is
   `docs(wake): lower the nursery heartbeat volume to NEW`, with the old and new volumes in its
   body, and no `Co-Authored-By` or `Claude-Session` line. Replace `NEW` with the new volume.
4. Push the branch, and open a pull request with the commit message as its title and body. Don't
   name a model, and don't merge the pull request or comment on it. `gh pr create` doesn't work here,
   because [cloud sessions refuse GraphQL](../../../scheduled-tasks.md#rules):

   ```sh
   gh api repos/tomwilkie/home/pulls -f base=main -f head=claude/heartbeat-volume-YYYY-MM \
     -f title="TITLE" -f body="BODY" --jq .html_url
   ```

## Report

End the run with the old volume, the new volume and the pull request's link. If the volume changed
but the pull request failed, say so first, because the document is then wrong.
