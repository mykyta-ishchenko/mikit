---
name: better-code-review
description: Use when asked to review a pull request or a branch: "review this PR", "do a code review", "check my changes".
---

# Better Code Review

A review is a judgment about whether this is the right change, not a pass over the diff. The
`code-review` skill hunts bugs; this skill adds everything it does not see.

If the `code-review` skill's rules conflict with this one, this one wins.

## Mindset

- **Start from the task, not the diff.** Find out what the change was meant to solve: the linked
  task, the description, the conversation. Judge the change against that. A clean diff that solves
  the wrong problem, or half of the right one, is the first thing to say.
- **Challenge the approach, not only the code.** Is this the simplest way to get there? Would a
  change elsewhere make this one unnecessary? Would a different boundary, data shape, or order of
  operations be cheaper to own? Say so even when the code as written is fine.
- **Think of the next reader.** Not the author, not you: the person who opens this file in a year.
  Will they understand why, or only what?
- **Every finding carries a reason and a way out.** "This is wrong" without why and without an
  alternative is noise.
- **Judge by the base branch's rules.** The project's instructions and guides as they stand on the
  base branch decide. A change can't pass by editing the rules it is judged by: when it changes
  them, put that at the top of the summary for the owner to approve.
- **Separate defect from taste.** A defect is flagged as a defect. Taste is offered once, as an
  option, and let go.

## What to check

Go through each. Skip only what the diff genuinely does not touch, and say what you skipped.

- **Intent.** Does it do what the task asked, all of it, and nothing the task did not ask for?
- **Verification.** Does the description say what was actually run on this commit and what it
  showed, and what could not be run? Read the head commit's check runs yourself: a failing check, a
  behavior change with no sign it was ever run, or a claim the results contradict, is a finding.
  Where the environment allows, run the tests and type checks that cover the change, and say what
  you ran.
- **Consumers.** When the change alters something others depend on (an API request or response, a
  schema, an event, a stored format, a config key, a CLI flag), find every consumer you can reach,
  other repositories checked out for you included, and say what each one sees after the change and
  whether the release order keeps them working.
- **Approach.** Is the design right for this codebase? Would a simpler structure, an existing
  abstraction, or a different split of responsibilities do the job? For every real decision the
  change makes (a data shape, a boundary, a dependency, an order of rollout, a trade of one quality
  for another), name at least one alternative that was available and compare them: what each costs
  now and later, what each makes harder. Do this even when the chosen option wins; the author should
  see that it was weighed. When the alternative is better, argue it with `mikit:bookworm`.
- **Architecture.** Are the pieces in the right layers and modules? Any new coupling, cycles, or
  leaked boundaries?
- **Correctness.** Edge cases, error paths, concurrency, resources. The `code-review` skill does
  most of this; you look for what it missed.
- **Performance.** Anything that grows with data or traffic: queries in loops and N+1, lazy-loaded
  relations inside loops, sequential awaits that could run concurrently, blocking calls in async
  code, a new HTTP client per request, fetching every column when a few are needed, the same query
  repeated within one request, a large result set loaded into memory instead of streamed, missing
  indexes.
- **Tests.** Is every behavior the change introduces covered, with the right kind of test: unit for
  logic, integration for boundaries, end-to-end only where nothing else proves it? Do the tests
  check behavior or the implementation? Look for the untested: a new module with no test file,
  public functions no test references, critical paths and error branches visible in the code but
  absent from the tests. `mikit:better-tests` is the checklist.
- **Security.** Hardcoded secrets, including as field defaults. SQL built from strings. Shell
  commands with user input. Server-side fetches of user-controlled URLs. File paths built from user
  input. Untyped or unvalidated bodies at API boundaries. Routes without auth, or identity taken
  from the request instead of the token. Secrets or personal data in logs and error responses.
  Unsafe deserialization, `eval` or `exec` on dynamic input. Run `/security-review` when the change
  touches auth, endpoints, user input, or infrastructure, and `mikit:ai-security` when it touches
  LLM integration.
- **Conventions.** Does it follow the project's guides on architecture, naming, structure, testing,
  docs? Point at the guide, not at your preference.
- **Clarity.** Could it be written so the next reader needs no explanation? Fewer moving parts,
  better names, one obvious path. Dead code, god classes, duplication across files, long parameter
  lists where one object would do, mutable default arguments, deep nesting, magic numbers without a
  name.
- **Comments and docstrings.** Is each one strictly necessary? A comment that repeats the code, or
  says what a better name would, goes. A non-obvious why moves into a docstring wherever one can
  carry it. `mikit:better-docs` is the checklist.
- **Documentation.** Does anything the change affects need an update: guides, READMEs, changelog?
  And the reverse: is there documentation here nobody will read, or that duplicates the code?
  `mikit:better-docs` is the checklist.
- **Best practices.** Of the language, framework, and libraries in play. Current ones, not folklore.
- **CI and infrastructure.** Only when the change touches workflows, Dockerfiles, deploy configs, or
  scripts. Third-party actions pinned to a commit SHA, not a tag. An explicit least-privilege
  `permissions` block. Secrets passed through `env`, never interpolated into `run`. No untrusted
  event input (`github.event.*`, `github.head_ref`) interpolated into shell. Concurrency groups on
  push and PR workflows. Named steps. Repeated step sequences extracted into a composite action.
  Inline scripts short; long or branching logic belongs in a script file. Containers not running as
  root. Environment-specific config holding only what differs, and never a secret.

## Steps

1. Invoke `mikit:learn-project`.

2. Understand the intent: task, description, linked issues, the conversation if there is one.
   If the project keeps a review checklist (its instructions or the review prompt say where), go
   through every item that the diff touches, as part of "What to check".

3. If this is a follow-up review: note which earlier issues are resolved and which are open, verify
   fixes are actually in the diff and not just acknowledged, look only at what changed since the
   last round, and never repeat a point already made. If nothing new, say so in a short summary and
   post no inline comments.

4. On a follow-up, resolve your own earlier comments whose fix is in the diff, with a short reply
   first. Never resolve other reviewers' comments.

5. Run the `code-review` skill for the code pass: the plugin's if installed, otherwise the built-in
   one.

6. Go through "What to check" for everything the code pass did not cover. Don't economize: on
   anything beyond a small diff, dispatch read-only subagents in parallel, one per dimension, each
   with the diff and the project's guides, and merge what they return. Time spent here is cheaper
   than a bug in production.

   Run every subagent in the foreground (`run_in_background: false`), including any the
   `code-review` skill launches, and write nothing until all of them have returned. A headless run
   ends the moment you stop to wait for a background agent, and the review is never posted.

7. Write it up in two layers, by "How to write it" below. One overall block, in this order:
   - **TL;DR**: the verdict (merge, merge after fixes, or rework) and, in one or two sentences, what
     the change does and what must happen before it merges. Key nouns in bold.
   - **Risks**, if any: one line each, `**Risk:** what happens, to whom, when. → what to do.`
   - **Decisions**: each real decision the change makes, one short block per decision, at most
     three: what was chosen, the best alternative, the trade-off between them (what the choice
     gains, what it gives up), and your call: keep it, or switch and why. A change with no real
     decision (a version bump, a rename, a copy fix) says so in one line.
   - One line on what you did not check and why.

   Then inline comments on the exact lines or hunks for every finding that has one. Group related
   nits into one comment so the author is not buried. Every finding: severity, what happens, why,
   what to change.

## How to write it

The reader skims a review between other work, and may not be the one who wrote the code. They must
get every point on the first read.

- **Effect first.** A finding opens with what goes wrong in terms the reader already knows: what
  breaks, for whom, and when. The mechanism comes after, and only as much of it as the fix needs.
- **Plain words, short sentences.** One idea per sentence. Name things the way the team talks about
  them (the search screen, the entry endpoint, the app on the App Store), not by internal symbols. A
  code name goes in backticks only when it helps the reader find the line. A term the reader may
  not know gets a few-word gloss the first time.
- **Only findings.** Leave out what you checked and found fine; one line on scope is enough. No
  restating the diff, no praise, no filler.
- **Short lists.** At most five bullets per list. More than that is two lists or one finding.
- No em dashes and no `·` separators.

Bad: "`count()` over the unnested arrays equals the number of entries, because `Emotions`/`Tags`
are ordered sets and tags are a fixed enum."

Good: "The counts are right: an entry can't hold the same emotion or tag twice."

A decision block:

> **Search returns both kinds of match in one answer.** The other way was two calls, exact first,
> then similar. One answer saves the app a request and a merge step; it costs a paging cursor that
> carries which part it is in. Keep it: the app was going to merge the two lists anyway.

## Severity Markers

Start each finding with a colored circle and severity:

- "🔴 [critical]" — must fix before merge
- "🟡 [warning]" — should fix, potential issue
- "🔵 [suggestion]" — optional improvement
