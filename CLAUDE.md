# Graphghan

Read `README.md` for what the repo is and how to run it. `ios/README.md` covers the app.

## Backlog

GitHub Issues is the only backlog. Nothing goes in a TODO file or a spec's follow-ons list
without an issue behind it.

- When Tyler says "log that", "note that for later", "add to the backlog", or describes a bug
  or idea that is not the current task, file an issue with `gh issue create` right then. Do not
  wait for the task to finish, and do not put it in a commit.
- Search first: `gh issue list --search "<words>" --state all`. If one exists, comment on it
  instead of opening another.
- Labels: one type (`bug` or `enhancement`), one area (`ios`, `python`, `site`, `skill`,
  `format`), and for enhancements one stage:
  - `idea`: a sentence. May never happen.
  - `shaped`: what, why, rough size, and what it waits on are written down.
  - `spec`: a design doc exists under `docs/superpowers/specs/`; the issue links to it and the
    doc links back. Ready for `superpowers:writing-plans`.
  - Add `blocked` when it cannot start yet and say why in the body.
- Body shape for enhancements: What, Why, Rough size, Waits on (the Idea template). Bugs:
  Steps, Where, Notes.
- Picking one up: brainstorm from the issue text, move the label to `spec` when the design doc
  lands, and put `Closes #N` in the PR body so the merge closes it.
- A spec's non-goals or follow-ons section lists issue numbers, not prose.
- Issues labelled `testflight-feedback` were opened by the TestFlight import workflow from tester
  submissions. Relabel or retitle freely; do not delete them (the next run would recreate them).

## Pull requests

Every pull request an agent opens is reviewed by a reviewer agent before it is called ready to
merge. CodeRabbit used to do this and is no longer used here (owner's decision, December 2026):
nothing waits on it, and nothing mentions `@coderabbitai`.

- Once the pull request is open, start a fresh agent of the `pr-reviewer` type
  (`.claude/agents/pr-reviewer.md`). If that type is not on offer, start a fresh general agent
  and tell it to follow that file.
- Its brief is the pull request number and nothing else. Not what the change is for, what you
  tested or what you think is risky: it reads the diff and checks the description against it.
  (A second pass, below, also gets the commit the first one read.)
- The reviewer must not be you, and must not be a fork or a continuation of your session. An
  agent that carries your context agrees with you.
- The reviewer posts its own review on the pull request. Do not edit or delete it.
- Answer every finding: the commit that fixes it, or why it stands as it is. A finding on a
  line is answered in its thread. Findings numbered in the review's body have no thread, so
  answer those in one pull request comment, by number. Check a finding against the code before you act on it; the reviewer can be
  wrong, and saying so with the reason is an answer.
- If a `major` finding was fixed, start one more fresh reviewer with the pull request number
  and the commit the first one read. It reviews only what changed since. Stop there; anything
  still open after the second pass is Tyler's to decide.
- The pull request is ready when the `ci` workflow's jobs and Revyl's check are green and every
  finding has an answer. A `CodeRabbit` check, if one still shows, is not one of them. Say so
  with the review's link. If you could not start a reviewer, say that on the pull request
  instead; never call it reviewed.
- A review is a comment. It never approves or requests changes, and no check waits on it, so
  nothing stale can hold a merge.
- Renovate's pull requests are not reviewed this way. Revyl's comments (the `revyl` app) are
  the device review that `README.md` describes, a separate thing; leave them as they are.
- Plans under `docs/superpowers/plans/` and some test comments name CodeRabbit. They record
  what happened then; do not follow them, and do not rewrite them.
