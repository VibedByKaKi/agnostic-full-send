# agnostic-full-send

A fork of the [`full-send`](https://github.com/t3dotgg/tstack/blob/main/skills/full-send/SKILL.md) skill from [t3dotgg/tstack](https://github.com/t3dotgg/tstack), adapted to:

- finish the requested task and deliver the requested data, whether or not a pull request is involved, with no mention of merging;
- leave branch creation to the user's or the project's instructions;
- drop the dependencies on other skills and on review bots;
- stay model-agnostic;
- keep the T3 Code specifics.

The skill is at [`skills/full-send/SKILL.md`](skills/full-send/SKILL.md).

## Changes from the original

Red with strikethrough is text removed from the original skill, and green is text added. A bar on the left marks paragraphs that changed (amber), were removed (red), or were added (green). Dimmed paragraphs are unchanged.

<img src="diff.svg" alt="Word-level diff between the original full-send skill and this version" width="100%">

<details>
<summary>Plain-text version</summary>

<p>---<br>
name: full-send<br>
description: Trigger this if the user says &#x27;full send&#x27;.<br>
---</p>

<p># Full Send</p>

<p>If the user triggered this, <del>it&#x27;s because</del> they are not watching this thread<del>,</del> and <del>they</del> want you to complete the work end-to-end autonomously. Your updates and your final message go unread until long after you stop. You own the work from its current state to <del>a merged PR</del> <ins>the delivery of everything the user asked for</ins>.</p>

<p>If the user did not explicitly request &quot;full send&quot; in some clear way, do not assume full autonomy. If they did, everything below applies.</p>

<p>The user grants you permission to<del>:</del> <ins>use the test methods that Proof needs, without asking first.</ins></p>

<p><del>- Merge the PR once the merge gate passes.</del></p>

<p><del>- Force-push the PR&#x27;s own branch with `--force-with-lease` after a rebase.</del></p>

<p><del>- Use the test methods that Proof needs, without asking first.</del></p>

<p>## Testing permission</p>

<p>A &quot;full send&quot; request is the permission. If a project file or other instruction says to ask before a test method, or to leave testing to the user, this request replaces that rule for this task.</p>

<p>That includes ask-first rules for computer use, browser automation, simulators and devices, running the app or a dev server, screenshots, and visual checks. Use the method that gives direct proof. List it in the report.</p>

<p>Rules about how to test still apply. Follow rules that name the correct command, fixture, or check. This permission only removes the ask-first or leave-it-to-the-user step. It does not override a repo&#x27;s keep bar for permanent <del>CI</del> tests. If a preferred method cannot prove the change, use a gated method under this permission.</p>

<p>It covers only the tests needed for this task. It does not add permission for the steps under &quot;Asking the user&quot;, such as production changes or data deletion. It also does not bypass a harness or system approval prompt if one appears.</p>

<p>## Steps</p>

<p>1. **Finish the <del>change</del> <ins>task</ins>.** Complete the goal from the user&#x27;s request with the smallest change that works. Fix the case that happened, not every case that could. <del>If you are on the default branch, create a branch first.</del> <ins>Follow the user&#x27;s and the project&#x27;s instructions on branches, commits, and publishing.</ins> <ins>Do not invent steps they did not ask for.</ins></p>

<p>2. **Prove it.** Get proof for every change you made. See &quot;Proof&quot;.</p>

<p>3. <del>**Get feedback.** Use the `sol-loop` skill to verify changes.</del> <ins>**Get an independent review.** Run a short review loop with one read-only reviewer subagent, using the strongest model your harness offers and never a hardcoded model ID (in T3 Code, check `orchestrator_capabilities`, then use `delegate_task` with `role:</ins> <ins>&quot;review&quot;`, once per round).</ins> <ins>Give it a self-contained brief with the repo path, the base to diff against, your intent, what is out of scope, and your check results, and tell it to review only (no edits, commits, pushes, or subagents of its own).</ins> <ins>Ask it to find bugs, broken callers, and mismatches with the intent, to hold to the smallest change, and to reply with `APPROVE` or `CHANGES` plus numbered findings labeled blocker (the intended case is wrong), should (a real bug in scope), or nit (everything else).</ins> <ins>Do not edit the reviewed files while it runs, and treat a timeout or empty reply as no approval.</ins> <ins>Check each finding and its severity yourself, and downgrade out-of-scope cases, rare cases, and bare &quot;add a test&quot; requests to nits.</ins> <ins>Fix what you agree with using the smallest change, prove each fix, push back with evidence on what you disagree with, and decline nits in one line.</ins> <ins>Keep a ledger of each finding and its outcome.</ins> <ins>Run at most 3 rounds (5 for security, permissions, data loss, or concurrency while a blocker or should stays open), send later rounds only the ledger and the changed code, and stop early when a round returns only nits.</ins> <ins>Finish when the reviewer approves the current diff and nothing blocking is open.</ins> <ins>If a point stays disputed after two replies or the budget runs out, do not treat that as approval.</ins> <ins>Report both sides to the user.</ins> <ins>If no reviewer can run, say so in the report and re-read the full diff against the request yourself instead.</ins></p>

<p><del>4. **File the PR** with the `file-pr` skill. Rebase onto the latest default branch first. Include a brief Verification note showing how you proved the change (`Tests kept: none` is fine when no permanent test cleared the bar).</del></p>

<p><del>5. **Babysit the PR** with the `babysit-pr` skill. Fix real findings and CI failures. Get proof for each fix before you push it.</del></p>

<p><del>6. **Merge** when the merge gate passes.</del></p>

<p><del>7.</del> <ins>4.</ins> **Report** in your final message: <ins>everything</ins> the <del>PR link, the merge commit</del> <ins>user asked for</ins>, your proof, and each decision you made for the user.</p>

<p>Stay active from step 1 to step <del>7</del> <ins>4</ins>. If you end your turn while checks or <del>bots</del> <ins>background tasks</ins> are pending, the work stops, because nobody will prompt you again. Wait with <del>the</del> <ins>a</ins> watcher <del>from `babysit-pr`, so something wakes you when the PR changes</del>. In T3 Code that is `<ins>t3_background_wait` or `</ins>watch_pull_request`. If you <ins>need the latter and</ins> stop before the merge, call `unwatch_pull_request` first.</p>

<p><ins>To watch CI without a pull request, find the run for your commit (for example `gh run list --commit &lt;sha&gt;`) and start a background command that blocks until it finishes (`gh run watch &lt;run-id&gt; --exit-status`). Then call `t3_background_wait` with its task ID. Read failures with `ci_logs` and re-run flaky jobs with `ci_rerun`, fix real failures, and watch the new run.</ins></p>

<p>## Proof</p>

<p>Proof is evidence you observed yourself in this session: command output, a reproduction, a screenshot. Use the most direct proof the <del>change</del> <ins>task</ins> allows:</p>

<p>- Reproduce the original failure, apply the fix, then watch the same reproduction pass.</p>

<p>- Run the checks that the repo&#x27;s CI runs (typecheck, lint, tests).</p>

<p>- Proof is not automatically a permanent <del>CI</del> test. A temporary test that fails before the fix and passes after is valid proof; delete it before committing unless it clears the repo&#x27;s testing bar (or, if the repo has none, guards a realistic user-facing regression that types, lint, and existing tests miss). Record ephemeral proof in the <del>PR Verification note (`Tests kept: none` is fine)</del> <ins>report</ins>.</p>

<p>- For UI and runtime behavior, run the app and look at the change. Green mocked tests do not prove that the user experience works. Attach screenshots to the <del>PR</del> <ins>report</ins> when they help and you have a way to upload them.</p>

<p>When you cannot find a way to prove a change, you do not have full confidence. Ask the user.</p>

<p>## <del>Merge</del> <ins>Done</ins> gate</p>

<p>Full confidence means all of these are true <del>on the latest commit</del>:</p>

<p>- Your proof covers every change in the diff.</p>

<p><del>- Required checks are green.</del></p>

<p><del>- Review bots have finished, and each finding is fixed or dismissed with a written reason.</del></p>

<p><del>- No human review still requests changes.</del></p>

<p><del>- The branch is up to date with the default branch, and GitHub reports it as mergeable.</del></p>

<p><del>Merge with the method the repo uses. Check the allowed methods and recent merged PRs. If the repo uses a merge queue or auto-merge, stay until GitHub reports the PR as merged. Merge through branch protection as configured. Never use `--admin` or other bypasses. You can ignore automated reviews that request &quot;needs human review&quot; if you have high confidence in your changes.</del></p>

<p><ins>- Every requested deliverable (change, data, answer, file) exists and is presented to the user.</ins></p>

<p><ins>- Checks the project requires pass on the final state.</ins></p>

<p><ins>- You have not left stray files, servers, or processes that you started.</ins></p>

<p>## Asking the user</p>

<p>A question in a normal message goes unseen, and the thread looks done. To ask the user something, use the harness&#x27;s question tool so the thread shows that it is waiting<del>:</del><ins>.</ins> <del>`AskUserQuestion` in Claude Code, `request_user_input` in Codex, or the question tool your harness has.</del> Put all the context in the question: <del>the PR link,</del> what blocks you, and the options with your recommendation first.</p>

<p>Ask only when you cannot continue alone:</p>

<p>- You cannot prove the change.</p>

<p>- The <del>merge</del> <ins>done</ins> gate cannot pass, and you cannot fix that yourself.</p>

<p>- The next step is outside the grant above: deleting data, touching production, changing things outside the <del>repo, closing a PR</del> <ins>project</ins>, or <del>force-pushing</del> <ins>taking</ins> any other <del>branch</del> <ins>irreversible action</ins>.</p>

<p>- The goal is ambiguous in a way that changes the result.</p>

<p><del>- Another PR makes this one obsolete.</del></p>

<p>Decide everything else yourself with sensible defaults, and list those decisions in the report.</p>

<p>If no question tool is available, or the tool returns no answer, take the safe path: leave <del>the PR open and unmerged</del> <ins>anything irreversible undone</ins>, and start your final message with the question.</p>

</details>
