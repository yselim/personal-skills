---
name: new-task
description: Start a task in its own worktree(s) and its own VS Code window. Fable designs the data model and writes a short plan that is one to-do list (request summary, the list, then one section per item in the same order) (skipped for trivial tasks such as CSS, small UI or text changes); always stop after the plan and wait for my go-ahead; Opus implements; Fable reviews; commit and push the branch (no merge, no PR) and notify me.
argument-hint: <feature description | path to my notes .md>
disable-model-invocation: true
---

Feature request: $ARGUMENTS

This flow overrides my "no commits" preference: commit and push the branch here. Never merge, never push to main, never open a PR.

**Models**
- ARCHITECT = `fable`: the best available model. It does the data design, planning and review. Change it here when a better model ships.
- BUILDER = `opus`: implementation.

**Priority:** stored data structure comes before everything else. UI and frontend bugs are cheap to fix later. A bad field, collection or table is expensive and permanent. Data design must be future-proof and obsessively careful, as a senior database architect would write it.

**One task = one VS Code window.** I run several tasks in parallel, so each task lives in its own VS Code window and its own Claude chat. The window from which I type `/new-task` only launches the task (phase A). All work and every conversation about the task happen in the task window (phase B).

**Which phase?**
- **Phase B:** this session's working directory is inside a `.claude/worktrees/<name>` folder, or the workspace is a `/Users/y.selimdogan/Desktop/NEMROOT/workspaces/*.code-workspace`, and `$ARGUMENTS` names this task's file. Skip to step 2.
- **Phase A:** otherwise.

## Phase A: launch (in the window where I typed the command)

### 1. Task file, worktrees, window
1. **Name:** pick a kebab-case `<name>` and a branch `feat|fix|chore|refactor/<name>` from the request.
2. **Task file:**
   - **I attached or named an existing `.md` file:** that file is the task file. Leave it as it is.
   - **Otherwise:** create `/Users/y.selimdogan/Desktop/NEMROOT/notes/<MMDDHHmm>-<name>.md`, with the timestamp from `date +%m%d%H%M`. Don't put "plan" in the name. Put my request in it under a `## Request` heading. That raw text is only a hand-over to phase B, which replaces it with a short summary (step 2b).
3. **Repos:** decide which repos the task obviously touches.
   - Always include the repo I ran the command from.
   - Add sibling repos under `/Users/y.selimdogan/Desktop/NEMROOT/github repos/` or the mobile app in `/Users/y.selimdogan/Desktop/NEMROOT/NemrootApp` only if the request clearly needs them.
   - Phase B can add more later.
4. **Worktree in each repo,** all with the same branch and the same `<name>`:
   - Run `git -C <repo> fetch origin <default branch>`. The default branch comes from `git -C <repo> symbolic-ref refs/remotes/origin/HEAD`.
   - `git -C <repo> worktree add -b <branch> <repo>/.claude/worktrees/<name> origin/<default branch>`
   - Copy `.env` / `.env.local` (whichever exist) into it.
   - Install dependencies with the repo's own tool: `pnpm install --frozen-lockfile`, `npm ci`, `yarn --frozen-lockfile`, or `go mod download`. Use real `node_modules`, never a symlink.
   - `git -C <worktree> branch --unset-upstream`
   - **Exception, the mobile app (`/Users/y.selimdogan/Desktop/NEMROOT/NemrootApp`): never create a worktree.** It is 8-9 GB (`node_modules`, `ios/Pods`, native builds), and a copy is hard to run. Use a regular branch in the existing checkout:
     1. Check `git -C <app> status --porcelain`. If anything is uncommitted, stop and ask me. Never stash, reset, or check out over my changes.
     2. If the checkout is on another task's branch (not the default branch), stop and ask me. Only one task uses the mobile app at a time.
     3. Otherwise run `git -C <app> fetch origin <default>`, `git -C <app> checkout <default>`, `git -C <app> pull --ff-only`, `git -C <app> checkout -b <branch>`, then `git -C <app> branch --unset-upstream`.
     4. Write the mobile branch into the task file's **Repos** line, so anyone can see which task is using the checkout.
     5. Leave its dependencies as they are, unless the task changes `package.json`.
5. **Workspace file:** create `/Users/y.selimdogan/Desktop/NEMROOT/workspaces/<MMDDHHmm>-<name>.code-workspace`.
   - List the launching repo's worktree **first**, so the Claude extension uses it as the primary folder.
   - Then list the other worktrees, each named `<repo> · <name>`. The mobile app is listed as its own checkout path, named `NemrootApp · <branch>`.
   - Set `"settings": { "window.title": "<name> — ${activeEditorShort}" }`, so the window title shows which task it is.
   - Example:

```json
{
  "folders": [
    { "name": "nemroot-fe-next · <name>", "path": "/Users/y.selimdogan/Desktop/NEMROOT/nemroot-fe-next/.claude/worktrees/<name>" },
    { "name": "integration_management_service · <name>", "path": "/Users/y.selimdogan/Desktop/NEMROOT/github repos/integration_management_service/.claude/worktrees/<name>" }
  ],
  "settings": { "window.title": "<name> — ${activeEditorShort}" }
}
```

6. **Open the window:** `code -n "<workspace file>" "<task file>"`. This opens the workspace in a new window with the task file already open in its editor. Always open exactly **one** window per task, however many repos it has.
7. **Stop here.** Do no planning or coding in this window. End with:
   - the task name and branch;
   - the worktree paths and the workspace file;
   - the line to paste into the Claude chat of the new window: `/new-task <task file path>`.

## Phase B: the task (in the task's own window)

All of the steps below run here. Use absolute paths and `git -C` rather than `cd`.

**Adding a repo later:** if the plan or the work shows that another repo needs changes:
1. Create its worktree as in step 1.4, with the same `<name>` and branch. For the mobile app, follow the exception there: a branch, not a worktree.
2. Add it to this task's `.code-workspace` file. VS Code picks up the change without reopening.
3. Never open a second window.

## 1b. Trivial task? Skip the plan
Decide this first, from the request and a quick look at the code.

- **Trivial:** CSS or layout tweaks, small UI changes, text or translation changes, and similar. It stores no new data, changes no API or cross-repo contract, and touches a few files in one repo.
- **Trivial → skip step 2 and step 3's questions.** No ARCHITECT plan, no data model section. The task file still gets the step 2b layout, written by you without the ARCHITECT: the request summary replacing my `## Request` text, the **Repos** line, and a to-do list of `[x] Review data structure changes: no database structure change`, one or two work items, and `Finish`. Then wait for my go-ahead as in step 3; on it, go to step 4 and give the BUILDER the summary instead of a plan.
- Steps 5 to 8 still run. The review covers the diff only.
- **Not trivial after all:** if the work turns out to need a stored-data change, another repo, or a product decision, stop implementing and go back to step 2.
- If unsure whether it is trivial, treat it as not trivial.

## 2. Plan (ARCHITECT)
One Agent with subagent_type `Plan`, model ARCHITECT, read-only. Brief it with:
- the request, word for word: the task file's `## Request` section, or my own notes in it (read it before step 2b replaces it);
- the worktree paths;
- "read CLAUDE.md first";
- "trace the real code paths, including sibling repos under /Users/y.selimdogan/Desktop/NEMROOT/github repos/ that read or write the same data".
- "return the plan as step 2b describes: one to-do list with a section per item, in caveman style, as short as it can be. Give the full 2a reasoning apart from the plan, so I can check it; it does not go into the file."

### 2a. Data model: the core of the plan, studied most carefully
- **Current state:** read the existing types (`src/types.ts`), the Firestore read/write helpers, `firestore.rules`, and every repo that reads or writes the affected documents or tables.
- **Changes:** list every new or changed Firestore collection or subcollection, document path, field, SQL table or column, and index. For each, give:
  - name, type, nullability and default;
  - example value;
  - owner: which service writes it and which ones read it;
  - why it is shaped this way.
- **Design checks.** Justify each answer:
  - Reuse an existing field, or add a new one?
  - Naming consistent with neighbouring fields?
  - Enum vs boolean: will a third state come later?
  - Timestamps and who/what wrote them (audit)?
  - Per-org scoping and security rules?
  - Query patterns and indexes needed?
  - Document size and fan-out limits?
  - Denormalization and how copies stay in sync?
  - Deletion and retention?
  - Multi-language?
  - Template/copy flows (does create-organization copy it)?
  - Mock-admin writes?
  - Mobile app and other services reading it?
- **Migration:** which existing docs or rows are affected, and the backfill needed (script, order, idempotency, dry run). Is it backward compatible with old clients and the other services during rollout? What is the deploy order: rules, backend, frontend?
- **Rejected alternatives:** each with one line on why.
- If there are no data changes, say "No stored-data changes" and why.
- All of this is the ARCHITECT's work. How much of it is written into the task file is set in step 2b.

### 2b. Plan file layout
- Write the plan into the task file. Never create a second file.
- **My own words don't stay in the file.** Replace the `## Request` section (or my notes) with a summary you write. No `## Request` heading, no quotes of my text.

**What the file is for.** I work on several tasks a day and keep switching between their windows. When I come back to this file, I must see in a few seconds where I am, what is next, and what I can skip. So:
- **The whole plan is one to-do list.** Every decision, review and piece of work is a numbered item. Nothing sits outside the list: no separate Risks, Details, Notes or Open questions section, no legend, no "how to read this" line.
- **Short.** Aim for a file I can read in two minutes. Write only what I need to decide, or what the BUILDER needs to build. Leave out anything the code already shows, how you found things, and reasoning that changes no decision.
- **Each work item stands alone.** It can be built, checked and left on its own, so I can stop after any item and continue another day.

**The file has three parts, in this order:**

1. **Title and summary.** What I asked for, in 2 to 5 short lines or bullets. Keep every requirement, name, number, URL and image link from my text. Then one line: `**Repos:** <repo> (+ <repo>, ...) · branch <branch>`. The `end-task` skill reads that line; the mobile app's branch goes there too. The why of each repo does not go here (see the item below).
2. **To-do list.** One numbered list of checkboxes under a `## To-do` heading. Every item is one short line. Items, in this order:
   - **Only if there are open questions:** `[ ] Resolve open questions`.
   - **Always:** `[ ] Review data structure changes`. With no Firestore or SQL structure or schema change, write it ticked, with no section below: `[x] Review data structure changes: no database structure change`.
   - **Only if a repo other than the launching one will change:** `[ ] Review other repos that will be updated`.
   - **Only if you made an artifact** (see below): `[ ] Review artifact about <what it shows>: <url>`.
   - **The work items,** in the order to do them. Mark an item I may skip with `(optional)` at its end.
   - **Last, always:** `[ ] Finish`. Its section names only what applies to this task: for example adding the Selena help skill to prod Firestore `agent_skills` (after my OK), the feature announcement entry, a backfill to run, the deploy order, and last "run `/end-task`, then close this window".
3. **One section per to-do item,** below the list, in exactly the list's order. The heading is the item's number and text, word for word: `## 3. Review other repos that will be updated`. An item that needs no explanation gets no section. When items are added or removed, renumber the list and the headings together.
   - **Done sections move to the bottom.** Right below the to-do list I must see the section of the current item, the first one not ticked. So whoever ticks an item `[x]` moves its section, in the same edit, to the end of the file under a `## ---- DONE ----` heading. Create that heading when the first section moves.
   - Under DONE the sections keep their headings and text, in list order. Nothing is deleted or shortened: the approved data model stays readable there.
   - An item written already ticked goes straight under DONE, if it has a section. `[~]` does not move a section. An item that is unticked again gets its section back in its place above.
   
   What each section holds:
   - **Resolve open questions:** each question with its options and the recommended one. Nothing else.
   - **Review data structure changes:** the 2a result, cut down to what I must approve:
     - one row per new or changed collection, field, table, column or index: name, type, default, example value, who writes it and who reads it;
     - the existing data affected, the backfill and the deploy order;
     - only the design checks whose answer is not obvious or carries a risk, one line each. The ARCHITECT still works through all of them; the routine answers stay out of the file;
     - a rejected alternative only if it was a real contender, in one line.
   - **Review other repos that will be updated:** only the repos that will change, one bullet each, in this form: `- <repo> (new worktree): <what changes there and why it must change>`.
     - The label in brackets says how the task gets the repo: `(new worktree)` for a worktree this task creates or created, `(branch, no worktree)` for the mobile app.
     - Never list repos that don't change: no "No change" line, no separate line about worktrees.
     - List the repos in deploy order when the order matters, and say so in one line above the bullets.
   - **A work item:** what to build, the main files, and how to tell it is done. At most about 6 bullets. A risk goes here, under the item it belongs to, as one bullet starting with `Risk:`.
   - **Finish:** the closing steps as a short checklist.

Skeleton:

```markdown
# <Task title>

<summary, 2 to 5 lines>

**Repos:** nemroot-fe-next (+ integration_management_service) · branch `feat/<name>`

## To-do
1. [ ] Resolve open questions
2. [ ] Review data structure changes
3. [ ] Review other repos that will be updated
4. [ ] <work item>
5. [ ] <work item> (optional)
6. [ ] Finish

## 1. Resolve open questions
...
## 2. Review data structure changes
...
## 3. Review other repos that will be updated
...
## 4. <work item>
...
## 6. Finish
...
```

The same file after items 1 to 3 are ticked:

```markdown
## To-do
1. [x] Resolve open questions
2. [x] Review data structure changes
3. [x] Review other repos that will be updated
4. [ ] <work item>
5. [ ] <work item> (optional)
6. [ ] Finish

## 4. <work item>
...
## 6. Finish
...

## ---- DONE ----

## 2. Review data structure changes
...
## 3. Review other repos that will be updated
...
```

- **Artifact (optional):** when a new UI proposal or a complex data structure change is easier to judge as a picture, make a Claude artifact for it (a mock-up, a diagram of the data and its flows) and put its link in the to-do list as above. The Plan agent can't publish, so you make it after its plan comes back. Don't make one for a task that reads fine as text.
- **Caveman style** for the whole file. The rules are the caveman plugin's (`caveman:caveman`), spelled out here so they hold even while caveman is off in the session:
  - Fragments, not sentences. Plain, common words. Drop articles, filler and hedging ("just", "basically", "I think"). Arrows for flow (`A → B`). One fact per bullet.
  - **What stays in the file stays exact.** Field and collection names, types, defaults, example values, file paths, commands, ids, numbers and the words "not", "never", "no", "only" are never changed or rounded. A data-model row keeps all its columns.
  - Code, paths, commands and error messages verbatim, in backticks.
  - **Not caveman:** anything written for someone else (an email, a help-skill text, a story note, a UI string). Those stay in normal prose.

## 3. Gate: always stop after the plan
**Never start implementing on your own.** The pasted `/new-task <task file>` only fills the plan. After writing it, stop and wait until I say to implement ("start implementing", "go", or similar). Answering the questions below, or approving the data model, the other repos or the artifact, is not that go-ahead: update the plan and wait again.

**The go-ahead can be for part of the plan** ("do item 4", "items 4 and 5"). Then steps 4 and 6 run for those items only: build them, check them, tick them, tell me which item is next, and stop. Steps 5, 7 and 8 run once every work item is ticked, or earlier when I ask.

**When I come back to the task** (a new message after a break, "where are we?", "continue"): first say in one line which item is next, the first one not ticked, and whether it waits on me.

Before stopping, ask me with AskUserQuestion (at most 4 per call, the recommended option first and labelled "(Recommended)", each question understandable on its own) when any of these is true:
- **There are stored-data changes.** First show a compact summary: each new or changed collection, field, table or column with its type; affected existing data; the backfill needed; and the deploy order. Then ask for approval, with options such as "Approve as designed (Recommended)" or alternatives the architect weighed.
- **The plan has open questions.**
- **Another repo will be updated.** Name each repo and why, and ask whether that is right.
- **The to-do list has an artifact to review.** Give its link and ask whether it is right.

After I answer:
- **Revise the plan itself** (summary, to-do items, their sections) so it reads as if it had been written that way, and delete the answered question. Don't record my answers one by one anywhere.
- Tick `Resolve open questions` when none are left, and remove its empty section. Tick `Review data structure changes` when I approve the data model, `Review other repos that will be updated` when I approve the repos, and the artifact item when I approve the artifact.
- Each tick moves that item's section under `## ---- DONE ----` (step 2b).
- A question that comes up later goes into the `Resolve open questions` section, and the item is added back as item 1 (renumber) or unticked.

Never guess a default for an open question. If there are no data changes, no open questions, no other repo and no artifact, ask nothing: say the plan is ready and what its first work item is, then wait for my go-ahead.

This holds for trivial tasks too (step 1b): write the short task file, then wait.

## 4. Implement (BUILDER)
Only after my go-ahead (step 3).
- Agent of type general-purpose, model BUILDER. Give it the task file path, every worktree path, and the item numbers to build when my go-ahead named only some.
- Its rules:
  - Follow each repo's CLAUDE.md / AGENTS.md.
  - Implement the data model **exactly as approved**. Any deviation means stop and report back; don't improvise.
  - Write backfill scripts but never run them against prod.
  - Mark items in the task file as it goes: `[~]` when it starts one, `[x]` when it is done. With each `[x]`, move that item's section to the bottom under `## ---- DONE ----` (step 2b).
  - Don't commit, and don't write to prod.
  - Report pre-existing issues; don't fix them.
  - Finish with each repo's check command (`pnpm run c` here). Lint errors that the default branch also has don't count.

## 5. Review (ARCHITECT)
- A fresh Agent with model ARCHITECT. Give it:
  - the request summary from the top of the task file;
  - the approved `Review data structure changes` section (under `## ---- DONE ----` once ticked);
  - each worktree's diff (`git -C <wt> diff origin/<default>...HEAD` plus the uncommitted diff).
- Don't give it the plan's other conclusions.
- Review order:
  1. **Stored data:**
     - writes match the approved model;
     - no unplanned fields;
     - correct types and defaults;
     - rules and indexes;
     - backfill correctness and idempotency;
     - old clients and other services still work;
     - cross-repo contracts match;
     - no path that corrupts existing data, including stale tabs during rollout.
  2. Correctness bugs and regressions.
  3. CLAUDE.md violations (mock admin, i18n, auth guards, v2 page snapshots, Selena skills).
- Send findings you confirm back to the BUILDER agent (SendMessage) to fix. Re-review only if the fixes were large.
- If a finding needs a product or data decision, stop and ask me as in step 3.

## 6. Verify
- In each worktree, run the repo's check and build. For this repo that's `pnpm run c` and `pnpm build`.
- Pre-existing lint errors that the default branch also has are OK; say so.
- On failure: fix it, or stop and tell me. Never skip a failing step.

## 7. Commit and push
- In each worktree, one commit per logical change, under 72 chars, ending with the attribution lines from the system reminder.
- Titles: this repo uses `[Dashboard] feat|fix|chore: ...`. Other repos follow their own `git log` style.
- `git -C <wt> push -u origin <branch>` in each repo. No PR, no merge.
- Leave the mobile checkout on the task's branch. Switching it back is my call; mention it in step 8.

## 8. Notify me
- Send a PushNotification: "<name> pushed, ready for review".
- Then a final message with:
  1. **Data changes** first: fields, collections, tables and columns; backfill to run; deploy order (rules, backend, frontend); manual prod steps.
  2. Branch and commits, per repo.
  3. Changed files, per repo.
  4. Review findings and how each was handled.
  5. Other things I must do by hand.
  6. The task file path, and what is still open in the to-do list's last item.

## Closing
When the task is done, say "close the task" (or `/end-task`): the `end-task` skill checks merge/push state, removes worktrees, branches and the workspace file, and marks the task file DONE.
