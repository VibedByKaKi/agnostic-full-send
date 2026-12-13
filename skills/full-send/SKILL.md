---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

If the user triggered this, they are not watching this thread and want you to
complete the work end-to-end autonomously. Your updates and your final message
go unread until long after you stop. You own the work from its current state
to the delivery of everything the user asked for.

If the user did not explicitly request "full send" in some clear way, do not
assume full autonomy. If they did, everything below applies.

The user grants you permission to use the test methods that Proof needs,
without asking first.

## Testing permission

A "full send" request is the permission. If a project file or other
instruction says to ask before a test method, or to leave testing to the
user, this request replaces that rule for this task.

That includes ask-first rules for computer use, browser automation,
simulators and devices, running the app or a dev server, screenshots, and
visual checks. Use the method that gives direct proof. List it in the
report.

Rules about how to test still apply. Follow rules that name the correct
command, fixture, or check. This permission only removes the ask-first or
leave-it-to-the-user step. It does not override a repo's keep bar for
permanent tests. If a preferred method cannot prove the change, use a
gated method under this permission.

It covers only the tests needed for this task. It does not add permission
for the steps under "Asking the user", such as production changes or data
deletion. It also does not bypass a harness or system approval prompt if
one appears.

## Steps

1. **Finish the task.** Complete the goal from the user's request with the
   smallest change that works. Fix the case that happened, not every case
   that could. Follow the user's and the project's instructions on branches,
   commits, and publishing. Do not invent steps they did not ask for.
2. **Prove it.** Get proof for every change you made. See "Proof".
3. **Get an independent review.** Run a short review loop with one read-only
   reviewer subagent, using the strongest model your harness offers and never
   a hardcoded model ID (in T3 Code, check `orchestrator_capabilities`, then
   use `delegate_task` with `role: "review"`, once per round). Give it a
   self-contained brief with the repo path, the base to diff against, your
   intent, what is out of scope, and your check results, and tell it to
   review only (no edits, commits, pushes, or subagents of its own). Ask it to
   find bugs, broken callers, and mismatches with the intent, to hold to the
   smallest change, and to reply with `APPROVE` or `CHANGES` plus numbered
   findings labeled blocker (the intended case is wrong), should (a real bug
   in scope), or nit (everything else). Do not edit the reviewed files while
   it runs, and treat a timeout or empty reply as no approval. Check each
   finding and its severity yourself, and downgrade out-of-scope cases, rare
   cases, and bare "add a test" requests to nits. Fix what you agree with
   using the smallest change, prove each fix, push back with evidence on what
   you disagree with, and decline nits in one line. Keep a ledger of each
   finding and its outcome. Run at most 3 rounds (5 for security,
   permissions, data loss, or concurrency while a blocker or should stays
   open), send later rounds only the ledger and the changed code, and stop
   early when a round returns only nits. Finish when the reviewer approves
   the current diff and nothing blocking is open. If a point stays disputed
   after two replies or the budget runs out, do not treat that as approval.
   Report both sides to the user. If no reviewer can run, say so in the
   report and re-read the full diff against the request yourself instead.
4. **Report** in your final message: everything the user asked for, your
   proof, and each decision you made for the user.

Stay active from step 1 to step 4. If you end your turn while checks or
background tasks are pending, the work stops, because nobody will prompt you
again. Wait with a watcher. In T3 Code that is `t3_background_wait` or
`watch_pull_request`. If you need the latter and stop before the merge, call
`unwatch_pull_request` first.

To watch CI without a pull request, find the run for your commit (for
example `gh run list --commit <sha>`) and start a background command that
blocks until it finishes (`gh run watch <run-id> --exit-status`). Then call
`t3_background_wait` with its task ID. Read failures with `ci_logs` and
re-run flaky jobs with `ci_rerun`, fix real failures, and watch the new run.

## Proof

Proof is evidence you observed yourself in this session: command
output, a reproduction, a screenshot. Use the most direct proof the task
allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Proof is not automatically a permanent test. A temporary test that fails
  before the fix and passes after is valid proof; delete it before committing
  unless it clears the repo's testing bar (or, if the repo has none, guards a
  realistic user-facing regression that types, lint, and existing tests miss).
  Record ephemeral proof in the report.
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works. Attach screenshots to the
  report when they help and you have a way to upload them.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Done gate

Full confidence means all of these are true:

- Your proof covers every change in the diff.
- Every requested deliverable (change, data, answer, file) exists and is
  presented to the user.
- Checks the project requires pass on the final state.
- You have not left stray files, servers, or processes that you started.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
the user something, use the harness's question tool so the thread
shows that it is waiting. Put all the context in the question: what blocks
you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The done gate cannot pass, and you cannot fix that yourself.
- The next step is outside the grant above: deleting data, touching
  production, changing things outside the project, or taking any other irreversible
  action.
- The goal is ambiguous in a way that changes the result.

Decide everything else yourself with sensible defaults, and list those
decisions in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave anything irreversible undone, and start your final message with
the question.
