# Commit Message Guide

This guide explains how changes get into this repository: commits, pull requests, merges, and releases. It applies to everyone who works here, people and AI assistants alike. If you only remember three things, make them these:

1. **A commit message explains why the change was made and how it works**, not just what changed. The diff already shows what changed.
2. **Nothing reaches `main` except through a reviewed pull request.** Anyone working on the maintainer's behalf, which mostly means AI assistants, gets explicit approval before each commit, push, merge, or tag.
3. **A release is a version tag**, and in a repository that publishes packages, pushing it publishes them permanently.

[CONTRIBUTING.md](CONTRIBUTING.md) is the friendly introduction for contributors; this guide is the full reference.

**How this guide is organized.** Part 1 is how the maintainer works in any repository, and can be copied to another one with only the repository name in its commands changed. Part 2, [This repository](#part-2-this-repository), covers what's specific to smoke-docs: its own commit types, the CI checks, and how milestones are marked. Both parts come from the maintainer's repository template, which keeps Part 1 the same everywhere; Part 2 is filled in for each repository. The examples follow a hypothetical chart library, described under [Examples](#examples).

Placeholders in angle brackets, such as `<number>`, stand for real values; they're never typed literally.

# Part 1: How changes are made

## The one rule

**A commit message records why a change was made and how it works, not just what changed.**

Only the message can explain the problem being solved, the reasoning behind the approach, the alternatives that were turned down, and what a reviewer should watch for. A message that only restates the diff ("Update expr.py", "Fix tests") has failed, however accurate it is. A future reader, whether a person or an AI being caught up, should be able to understand the change from the message alone, without the conversation it came from. That's the opposite of the one-line summaries commit tools generate automatically.

## Approval comes first

This section describes how the maintainer runs the repository. Nothing changes in its branches, tags, or releases without his explicit approval. For outside contributors that happens naturally: their pull requests are merged only after review, and the rulesets enforce the rest. The detail below is for whoever acts in the repository itself on his behalf, which in practice usually means an AI assistant he has delegated work to: it asks first, every time. Such assistants also follow [AGENTS_MAINTAINER.md](AGENTS_MAINTAINER.md).

### What needs approval

Before each of these actions:

- creating a commit;
- pushing a branch or a tag;
- opening a pull request, or materially editing its description;
- merging a pull request;
- creating, pushing, or deleting a tag;
- publishing a release;
- deleting a branch (other than GitHub's automatic deletion of a feature branch after an approved merge), or rewriting anything that has already been pushed.

One approval can cover several actions in a row, such as "commit, push, and open the pull request", but only when the maintainer approves that named sequence. Approving a message or a description doesn't, on its own, authorize anything else.

### What to show when asking

Show the repository, the target branch, pull request, or tag, the action, the exact staged changes or commit range, the complete message or description, and the results of the checks. For a merge, also show the pull request number, the base and head branch names and their commit SHAs, the combined tree SHA, the merge method, and the check results for that tree. For a tag, show the version and the exact commit it will point to.

### If anything changes

Check everything again just before acting. If anything material has changed, such as the content, the scope, the target, or a check result, stop and ask again. A merge approval covers exactly the approved base and head commits: if either has moved, even when the pull request's diff looks the same, check the combined result again and ask again. That doesn't require rebasing the feature branch.

Some things are never done, whatever is approved: amending or rebasing published commits, force-pushing, bypassing a ruleset, slipping in unrelated changes, or turning on auto-merge. If something seems to need history rewritten, stop and let the maintainer decide.

### Afterward

Report what happened: the commit SHA, the branch, the pull request number or tag, and whether verification passed. If something fails partway through, report what has already happened before attempting anything else.

### Saving the approved text

Save the approved complete message as UTF-8 with LF line endings, no byte-order mark, and one final newline, in the ignored `.local/` folder. Commit it with `git commit --cleanup=verbatim -F .local/<approved-message-file>`. Plain `-F` lets Git tidy whitespace and blank lines; `--cleanup=verbatim` keeps the text exactly as approved. Merges on GitHub use the same file, split into a subject and a body (see [Merging on GitHub](#merging-on-github)).

### Outside contributors

Outside contributors, and the AI assistants they use, commit and push freely in their own forks and open pull requests without asking first. Nothing they propose is merged until the maintainer has reviewed and approved it.

**A small fix from an outside contributor doesn't need this guide's full format.** A clear subject line, such as `docs: fix a typo in the install steps`, and the short pull request template are enough. The maintainer squash-merges such a contribution and writes the full message then, as [Squash merges](#squash-merges) describes, keeping the contributor as the commit's author. The full format is for substantial changes, for the maintainer's own work, and for every commit message and pull request an AI assistant writes, whoever it's working for.

## Branches and pull requests

The repository has one permanent branch, **`main`**, which always holds finished, reviewed work. Every change reaches it through a pull request, and a release is an annotated tag on a commit of `main`, such as `v0.2.0`. There's no `develop` branch and no release branch. For a repository with one maintainer, a second long-lived branch only adds a pull request and a merge commit to every release without adding a review the maintainer hasn't already done; a tag marks a release just as precisely.

Nobody commits directly to `main`. The one exception is the setup commit of a new repository (see [Setting up a new repository](#setting-up-a-new-repository)).

### The workflow

1. **Start a feature branch from the latest `main`.** Name it with the commit type, a slash, and a short lowercase description with dashes, such as `feat/python-package`, `fix/tofixed-halfway-rounding`, or `docs/contributing-guide`. Don't reuse a branch after it has been merged; start a new one.
2. **Commit on the feature branch.** Make each commit one logical step with its own full message, because the commits are what lands on `main`. Work done in the repository on the maintainer's behalf is approved commit by commit.
3. **Open a pull request into `main`.** The maintainer reviews it and chooses how it's merged:
   - A **rebase merge** is the normal method. GitHub replays the branch's commits onto `main` one by one, so each commit, with its approved message, becomes part of `main`'s history, and no merge commit is added. Every commit on the branch must therefore already meet this guide.
   - A **squash merge** is used only when the maintainer chooses it, for a branch of rough, work-in-progress commits that aren't worth keeping one by one. They become one commit on `main`, with a new message written for it (see [Squash merges](#squash-merges)).

   GitHub then deletes the feature branch automatically if it's in this repository. A branch in a contributor's fork belongs to them; never try to delete it.
4. **Release, when the maintainer decides, by tagging a commit on `main`** (see [Releasing](#releasing)).

## Writing a commit message

### The subject line

Ordinary commits use one of these forms, based on [Conventional Commits](https://www.conventionalcommits.org/) with a few stricter local rules:

- `type: description`
- `type(scope): description`
- `type!: description` or `type(scope)!: description`, for a breaking change

The description is a specific, lowercase, imperative phrase ("add", "fix", "remove", not "added" or "adds"), and a blank line follows the subject. Keep the subject to **72 characters or fewer**, because `git log --oneline` and GitHub's commit list cut off longer ones. Make it specific enough that someone scanning the log knows what the commit is about. A squash commit's subject ends with its pull request number, as in `(#12)`, within the 72 characters; a rebase-merged commit's doesn't, because GitHub already links it to its pull request.

| Type        | Use it for |
|-------------|------------|
| `feat:`     | A new package, or a new capability. |
| `fix:`      | A bug fix. |
| `test:`     | Adding or improving tests, with no change to what the code does. |
| `docs:`     | READMEs, this guide, and other documentation. |
| `style:`    | Formatting-only changes, such as whitespace, line breaks, or line endings, with no change in meaning. |
| `refactor:` | Restructuring code without changing what it does. |
| `perf:`     | A change made to improve speed or memory use. |
| `build:`    | Package manifests, lockfiles, dependencies, versions, and the development environment. |
| `ci:`       | Automated checks, such as GitHub Actions. |
| `chore:`    | Housekeeping: `.gitignore`, `.gitattributes`, renames, file moves. |
| `revert:`   | Undoing an earlier commit. The body names the commit being reverted and explains why. |

A repository can add types of its own for the kinds of content it holds, such as `notes:` for session notes in a documentation repository; they're listed in Part 2, under [Commit types and scopes](#commit-types-and-scopes), and follow the same rules.

When a commit is about one part of the repository, name that part in parentheses as the scope; this repository's scopes are listed under [Commit types and scopes](#commit-types-and-scopes). If a commit really fits two types, choose the one that matters most to a later reader. If it's really two unrelated changes, split it into two commits.

**Breaking changes.** A commit that breaks documented behavior, such as renaming a public function, changing a default, or raising the minimum supported language version, puts `!` immediately before the colon, as in `feat(python)!: rename load_config to read_settings`, and also has a `BREAKING-CHANGE:` line saying what breaks and what users need to do. Conventional Commits allows either marker on its own; this repository requires both. The `BREAKING-CHANGE:` line goes at the start of the footer block, and it's spelled with a hyphen: Git doesn't accept a space in a trailer's name, so `BREAKING CHANGE:` would stop Git from reading the footer as trailers, and the `Co-Authored-By` lines after it would be lost. If the explanation runs past one line, indent each continuation line by one space, which is how Git continues a trailer.

### The body

The body is plain text, wrapped at about 80 columns so it reads comfortably in a terminal. File paths, URLs, and commands are never broken across lines, even when they run past 80 columns. Bullets are fine; tables and Markdown bold or italics aren't, because commit messages are read as raw text.

Every commit, including a squash commit, uses these sections, in this order. Each heading is a title line, then a line of hyphens the same length, then a blank line.

1. **Summary**: two to four sentences on what the commit does and why it matters.
2. **Files Changed**: every file the commit touches, one per line, marked with Git's status letters: `A` added, `M` modified, `D` deleted, `R` renamed (old path, then new).
3. **Why**: the problem or need behind the change, and the context a reader needs to make sense of it.
4. **What Changed**: what each file or area now does differently, grouping small related files where that reads better.
5. **How It Works**: the approach, the design decisions, and the alternatives that were considered and why they lost.
6. **Testing**: exactly what was checked, by which tests or by hand, and what wasn't. Never claim a check that didn't happen.
7. **Follow-Up**: anything left open, needing a decision, or planned next. Write `None.` if nothing is left.

In a very small commit, such as a typo fix, sections that would only say "nothing" can be left out. Summary, Files Changed, and Why are always there, even if each is a single sentence.

The **footer block** comes last, after a blank line: any `BREAKING-CHANGE:` line first, then the trailers, with no blank lines between them. To confirm Git reads the block, commit and run `git log -1 --format=%(trailers)`; it should list every line of the block.

### Length

A message is as long as it needs to be to explain the change, and no longer. A one-line typo fix might need a few sentences in all; a bug fix usually needs a few paragraphs on what went wrong, why, and how the fix prevents it; a new package or a significant design change needs the full reasoning, approach, alternatives, and testing. When in doubt, explain more, but never pad: every sentence should tell the reader something true and useful.

### The AI trailer

Every commit made by or with an AI assistant ends with a trailer naming it, and its model when known. Never guess a model or an email address.

```text
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

```text
Co-Authored-By: ChatGPT <noreply@openai.com>
```

These lines are an attribution convention; they don't promise that GitHub links them to an account. Human co-authors keep their credit too, with the address they've chosen to make public, which is often their GitHub-provided noreply address. When several assistants contributed, add one line for each, with the one that prepared the final commit first among the AI lines. Never publish other tool-generated lines, such as session links, conversation IDs, or tokens: this is a public repository, and such links can point to private conversations. A commit with no AI involvement has no AI trailer.

## Pull request descriptions

A pull request description is an engineering handoff, not a release note. It should give a reviewer everything needed to evaluate the whole change, including the important reasoning and validation from its commits, and it should stand on its own, so it can later be handed to an AI assistant to restore the full context. It doesn't need to repeat every commit.

The repository has two pull request templates, each explaining its sections with examples where they're filled in, so a contributor can follow them without this guide. The default, `.github/pull_request_template.md`, is short, for small changes. The detailed one, `.github/PULL_REQUEST_TEMPLATE/detailed.md`, is for substantial changes, and for every pull request an AI assistant prepares, because it's the full handoff a later reader needs; GitHub fills it in when `template=detailed.md` is added to the address of the page that opens the pull request, after a `?`, or after an `&` if the address already has a `?`. A few rules make both work:

- **It's Markdown, not a commit message.** Each ordinary prose paragraph is a single unwrapped line, and lists, code blocks, and tables keep their structure.
- **Fill in every section that applies.** For one that doesn't, write "Not applicable" and why; for something unresolved, write "TBD", what's missing, and who will resolve it. Type, scope, and platform checkboxes just mark what applies. Acceptance, test, and safety checkboxes are different: tick one only when its condition has been met on the revision under review, and explain any left unticked as failed, not run, or not applicable.
- **Keep validation performed separate from validation still needed**, and never claim a test that didn't happen.
- **Check the commit range before writing it.** Fetch the main repository, then run `git log origin/main..HEAD --oneline` and `git diff --name-status origin/main...HEAD` on the feature branch (in a fork, use `upstream` in place of `origin`). The range must contain only the work expected for this pull request. `main` moving ahead isn't by itself a reason to rebase the branch: update it only when conflicts or checks require it, and only with the maintainer's approval, because it rewrites commits that may already have been reviewed.
- **When reviewing an existing pull request, use its actual refs**, not your current checkout. Get its base and head SHAs from GitHub, fetch the head with `git fetch origin refs/pull/<number>/head`, check that it matches the reviewed head SHA, and use `git log <base-sha>..<head-sha> --oneline` and `git diff --name-status <base-sha>...<head-sha>`.
- **Link issues.** "Closes #12" closes the issue when the pull request merges into `main`; "Related to #12" only links it.

Opening or materially editing a pull request on the maintainer's behalf needs approval, like a commit.

## Squash merges

When the maintainer chooses a squash merge, the squash commit is the permanent record of the change on `main`, so it follows every rule in this guide.

- **Never accept GitHub's suggested squash message as it stands.** It's prefilled with the pull request's title and description, which are Markdown, with emoji headings, checkboxes, and unwrapped lines. Treat them as raw material and rewrite them in this guide's commit format.
- **Write it from the net change.** Keep everything that still matters: the problem, the final approach, the significant alternatives and why they were rejected, the risks, the final validation, any earlier failures that explain the approach, and the open work. Leave out intermediate details that no longer affect understanding, and say so when a later result superseded an earlier one. Files Changed lists the net result of the whole pull request.
- **End the subject with the pull request number**, as in `fix(python): round halfway values in toFixed as V8 does (#12)`.
- **Keep everyone's credit.** Check the authors and trailers in the pull request's actual range, for example with `git log --format=fuller <base-sha>..<head-sha>`, and keep one `Co-Authored-By` trailer for every material contributor, human or AI, without duplicates. Use the address each person has chosen to publish; if it's unclear, ask rather than guessing.
- **It goes through the same approval** as any other commit message.

A rebase merge needs no new message: each commit keeps the message approved when it was made.

## Merging on GitHub

Merges into `main` happen on GitHub, because the ruleset allows nothing else. The steps below make sure that what's merged is exactly what was approved and tested.

1. **Check the pull request on GitHub just before merging**, not just your local copy:

   ```bash
   gh pr view <number> --repo JJoeFowler/smoke-docs --json state,isDraft,baseRefName,baseRefOid,headRefName,headRefOid,isCrossRepository,mergeStateStatus,statusCheckRollup,commits
   ```

   It must be open, not a draft, target `main`, have the approved head and base, and pass its required check. If either SHA differs from the approval, stop and ask again, and don't run any other merge in between. (`--match-head-commit`, below, protects only the head; nothing on the command line can lock the base.)

   Then work out the result the merge will produce. Fetch `main` and the pull request's head and check them against the approved SHAs. In a throwaway worktree at the approved base, run `git cherry-pick <approved-base-sha>..<approved-head-sha>`, which replays the commits the way a rebase merge does, and stop if it reports a conflict. Record the resulting tree with `git rev-parse HEAD^{tree}`, and review it with `git diff <approved-base-sha> HEAD` and `git diff --name-status <approved-base-sha> HEAD`. A squash merge produces the same tree.

   The passing CI runs must have tested this tree, not just the head, and must actually have run, not just shown a skipped or neutral result. When the branch already starts at the current `main`, the head's own tree is the result. Otherwise, if CI hasn't tested the current combination, run the checks in the throwaway worktree and record that as local validation; the GitHub checks must still pass.

2. **For a squash merge, split the approved message** into its subject and a body-only file, because `gh pr merge` takes them separately, and passing the whole message as the body would repeat the subject. Work on bytes, so nothing converts LF to CRLF, and reject a malformed file rather than repairing it after approval. Run this from the repository's root folder; every approved message, body file, set of release notes, and review packet stays in the ignored `.local/` folder, never staged.

   ```python
   from pathlib import Path

   approved_message = Path(".local/approved-message.txt").read_bytes()
   approved_message.decode("utf-8")  # fails if the file isn't valid UTF-8
   if (
       approved_message.startswith(b"\xef\xbb\xbf")
       or b"\r" in approved_message
       or not approved_message.endswith(b"\n")
       or approved_message.endswith(b"\n\n")
   ):
       raise ValueError(
           "The approved message must be UTF-8 with LF endings and one final newline"
       )
   subject_bytes, separator, body_bytes = approved_message.partition(b"\n\n")
   if (
       not separator
       or not subject_bytes.strip()
       or b"\n" in subject_bytes
       or b"\x00" in approved_message
       or not body_bytes.strip()
       or body_bytes.startswith(b"\n")
   ):
       raise ValueError("Expected one subject line, one blank line, and a body")
   Path(".local/approved-body.txt").write_bytes(body_bytes)
   print(subject_bytes.decode("utf-8"))
   ```

3. **Merge**, using only the command for the approved method:
   - Rebase merge: `gh pr merge <number> --repo JJoeFowler/smoke-docs --rebase --match-head-commit <approved-head-sha>`
   - Squash merge: `gh pr merge <number> --repo JJoeFowler/smoke-docs --squash --subject "<approved subject>" --body-file .local/approved-body.txt --match-head-commit <approved-head-sha>`

4. **Verify the result.** Fetch `main` and find the commits the merge added after the approved base:

   ```bash
   gh pr view <number> --repo JJoeFowler/smoke-docs --json state,mergedAt,mergeCommit,baseRefName,headRefName,headRefOid
   git fetch origin main
   git log --format="%H %P" --reverse <approved-base-sha>..origin/main
   git rev-parse "origin/main^{tree}"
   ```

   The state must be `MERGED`. After a rebase merge, `main` must have gained exactly the pull request's commits, in the same order, each with one parent, the first one's parent being the approved base. Their SHAs are new, because GitHub replays them, but each one's message and changes must be the approved ones. After a squash merge, `main` must have gained exactly one commit, whose parent is the approved base. Either way, the final tree must match the tree that was checked. A mismatch is an incident: report it at once, and stop all further merges, tags, and releases.

   To compare a stored message exactly, read it from the raw commit object, because `git log --format=%B` adds a newline of its own:

   ```python
   import subprocess
   from pathlib import Path

   commit_sha = "<resulting-commit-sha>"
   commit_object = subprocess.check_output(["git", "cat-file", "commit", commit_sha])
   # The commit's headers end at the first blank line; the message follows it.
   stored_message = commit_object.split(b"\n\n", 1)[1]
   if stored_message != Path(".local/approved-message.txt").read_bytes():
       raise ValueError("The stored commit message differs from the approved text")
   ```

   After a rebase merge, compare each new commit's message with the branch commit it replays. Report any difference to the maintainer, including any normalization GitHub applied, and never rewrite protected history to fix a message. For local commits, also check the message and tree against what was approved before pushing, because a hook can change either.

## Privacy before pushing

The repository is public, and everything pushed to it stays visible, including commit metadata. Deleting something in a later commit doesn't remove it from history.

- **Commit identity.** Before making commits or annotated tags, set the public name and GitHub-provided noreply address to attach to them: `git config --local user.name "<public name>"` and `git config --local user.email "<GitHub noreply address>"`. Use another address only if its owner has deliberately made it public. The maintainer's account keeps its email private and blocks pushes that would expose it. The identity GitHub records on the commits it creates or replays when merging is checked during setup and after each merge.
- **Check the whole outgoing history, not just the final diff.** Look at every new commit's author, committer, message, trailers, and changes, including content that was added and later removed. `git log --format=fuller <base>..HEAD` shows identities and messages, and `git log -p --diff-merges=first-parent <base>..HEAD` shows each commit's changes. Check binary files and attachments separately, and for an annotated tag, check its tagger with `git cat-file -p <tag>`.
- **For a repository's setup commit**, which has no earlier history to compare against, review the whole staged tree, every staged file, and the proposed identity and message. Check the push URL too, and never show a URL containing credentials.
- **Check pull request text and attachments** for credentials, personal email addresses, private paths, and private data.
- **If something sensitive has already been pushed**, stop and tell the maintainer.

## Repository protection

`main` is protected by a GitHub ruleset that:

- requires a pull request for every change, with no bypass for anyone, including the maintainer;
- blocks force pushes and branch deletion;
- requires a linear history, so `main` never contains merge commits;
- allows rebase merges, and squash merges for the branches the maintainer chooses to squash; merge commits are turned off;
- requires zero approving reviews while there's a single maintainer, because GitHub doesn't let a pull request's author approve it. The maintainer's approval is still mandatory; it just isn't recorded as a GitHub review;
- requires the single `all checks` status check, once it exists;
- requires all review conversations to be resolved before merging.

A second ruleset protects **release tags**, matching `v*`: nobody can update or delete one, and only the maintainer can create one, because a published tag is what the release was built from.

Leave **"Require branches to be up to date before merging" off.** It makes GitHub ask for the feature branch to be updated before every merge, which rewrites or adds to commits that have already been reviewed; instead, the combined result is checked just before merging, as described above. Don't use a merge queue or auto-merge. GitHub's automatic deletion of merged branches is on. GitHub Copilot may review pull requests automatically; that's advice, not a gate.

### One required check

Each language's CI jobs run only when a change touches something they depend on. Path filters and required checks don't mix on their own: if a workflow is filtered out with an `on: paths:` setting, GitHub never starts it, and a pull request that requires one of its checks waits forever for a result that never comes.

So the workflow always starts, and the skipping happens inside it. A first job runs `tools/ci/decide_jobs.py`, which lists the files the change touched by comparing it with its base commit in Git, and decides which language jobs the change affects. A job it doesn't select is skipped by its `if:` condition, which GitHub counts as passed. Because a skip passes, the script fails instead of skipping whenever the repository contradicts its template answers: the answers file disagrees with the workflow, a language was removed or the kind or license changed since the base commit, or a project is incomplete, such as one whose manifest was deleted. Its documentation lists every case. A final job named `all checks` runs after all the others, even when they're skipped or failed (`if: always()`), and fails unless every job it waits on either passed or was skipped for that reason. `all checks` is the only status check the ruleset requires. Every pull request that runs the workflow then gets one combined result, whatever it touches, and jobs can be added to or removed from the matrix without touching the ruleset.

A few things can still leave `all checks` pending or missing, and none is a pass:

- **A skip instruction**, such as `[skip ci]` in a commit message, stops the workflow from running at all. Never use one in this repository.
- **A first-time contributor's pull request from a fork** waits until the maintainer approves its workflow run in the Actions tab. Approve it only after reading what the pull request changes in `.github/workflows/` and `tools/`, because the checks run the pull request's own versions of them.
- **A merge conflict, or an invalid workflow file**, stops GitHub from running the checks; fix it and push again.
- **A cancelled or timed-out run.** Every job has a time limit, so a stuck one ends instead of holding the pull request; rerun the newest run once the cause is fixed.

The checks test the pull request as GitHub merges it with `main` at the time they run. The ruleset doesn't require the branch to be up to date, so if `main` or the pull request's branch moves on after the approved run, the maintainer stops before merging. **Re-running the old run proves nothing new**: a re-run reuses the commits of the event that started it. Instead, get a new pull request run on the current merge, by pushing to the branch with the contributor's agreement or by closing and reopening the pull request, check its base and head, and approve again. CI's first job also stops a run whose merge commit isn't built on its base. A manual run from the Actions tab tests the branch it's started on, not the pull request's merge. With up-to-date checks left off, this is a step the maintainer takes, not something GitHub enforces.

The required check is switched on only after the workflow that reports it has run successfully on a real pull request; switching it on earlier would block the first pull request. Until then, checks are reported as not yet available, never as passed.

### Supply-chain rules for the workflows

The automated checks and releases are part of what users trust, so every workflow follows these rules, and a pull request that changes a workflow is reviewed against them:

- **Actions are pinned to full commit SHAs**, with the version in a comment beside each, such as `actions/checkout@<sha> # v7.0.1`. A tag can be moved to different code after it's been reviewed; a commit SHA can't.
- **Least privilege.** Each workflow sets `permissions: contents: read` at the top, and a job gets more only when it needs it, such as `id-token: write` for publishing or `security-events: write` for CodeQL. Checkouts use `persist-credentials: false`. No job has secrets, and contributed code is never run in a privileged `pull_request_target` workflow.
- **Code scanning.** The template doesn't turn on CodeQL; the repository tools are linted and tested instead. When a language's first project is added, the maintainer turns on CodeQL if it supports the language (it doesn't support PowerShell, whose analyzer and tests cover it), on every pull request and on a weekly schedule, and lists it under [CI jobs](#ci-jobs).
- **Dependabot** proposes updates for the pinned actions and the dependencies as ordinary pull requests, which go through the same review and checks. It never merges anything itself. Once a week, each ecosystem's minor and patch updates arrive together in one grouped pull request; a major update opens on its own, and a security update, once they're turned on in the repository's settings, opens as soon as it's found. It can't see three kinds of pin, which the maintainer raises by hand: the commit of a tool that a workflow checks out, such as unwrap-markdown; PowerShell modules; and the Copier version in commands. It writes its own commit subjects, which may not follow this guide's capitalization; the maintainer squash-merges its pull requests and corrects the subject then.
- **Locked dependencies.** CI installs exactly what the lockfiles record, so a check can't pass with a different set of packages than the one that was reviewed.
- **Trusted publishing with provenance.** When a repository publishes a package, it publishes without stored tokens, and the package carries a signed record of the workflow run and commit it was built from, so anyone can check that a published version came from this repository's tagged commit.

## Setting up a new repository

Every new repository starts from the maintainer's repository template, generated with [Copier](https://copier.readthedocs.io/), which answers a few questions, such as the repository's name and whether it holds code or documentation, and writes the documents, settings, and CI workflow every repository shares. The template's README has the exact commands.

A new repository can't be protected until it has a commit, so its first commit is the one exception to "nobody commits directly to `main`": a setup commit holding exactly what Copier generated, including `.copier-answers.yml`, which records the template version and the answers so later updates can be applied. The maintainer approves the setup commit's files and message, it's pushed straight to `main`, and the rulesets are turned on and checked before any other work. This never permits a later direct push.

Everything after the setup commit, including filling in the "This repository" sections, the development configuration, and the first code, arrives through pull requests, so CI checks it before it lands. The setup commit's own push runs the CI workflow once, which shows the `all checks` job reporting before the ruleset requires it. The setup phase ends when the first content, with its locked environment where it has one, has passed all of its checks in CI. Until then, each change is approved explicitly, and any check that can't run yet is reported as unavailable, with the reason. Never create a meaningless test just to make an empty repository look healthy.

**Test the protection before relying on it.** In a throwaway repository with the same rulesets, open a feature pull request with two commits and rebase-merge it, squash-merge a second one, then push a release tag. Check that the commits arrive on `main` with their messages unchanged and the history stays linear, that the checks report, and that a direct push to `main`, a merge-commit merge, a force push, and deleting or moving the tag are all refused. Then check that the real repository has the same rulesets before its first normal change. Never create test commits or tags in the real repository just to prove the settings work. The throwaway test can be reused for any repository with the same settings.

## Updating from the template

When the template improves, the maintainer brings the change into each repository that wants it with `copier update`. It compares the template version recorded in `.copier-answers.yml` with the new one and merges the difference into this repository's files, trying to keep the local changes made since, such as the filled-in "This repository" sections; where it can't, it leaves a conflict to resolve by hand. It's an ordinary change, made from a clean checkout with nothing uncommitted, on a feature branch, and merged through a pull request after review:

```bash
git status --porcelain              # must print nothing
git switch -c chore/template-update origin/main
uvx copier@9.19.1 update --defaults --vcs-ref <template-tag>
git status --short                  # what was added, changed, deleted, or left unmerged
git diff
```

Always name the template release with `--vcs-ref`, and use the Copier version the template's README names, so updates use the release of Copier the template was tested with. Review the whole result, deletions included, not just the files you expected to change. If an update goes wrong, throw the branch away and start again from `main`; never use `copier recopy`, which regenerates the files and discards this repository's changes.

`--defaults` keeps the recorded answers; leave it out to answer the questions again, for example after a new question is added. Where the template and this repository both changed the same lines, Copier leaves Git-style conflict markers in the file, between `<<<<<<< before updating` and `>>>>>>> after updating`, and Git lists the file as unmerged; resolve each one by hand, and never commit a file that still has them. The usual case is a "This repository" section filled in here whose fill-in note the template has reworded: keep this repository's text. Then run every check, and describe the update in the commit message: the template versions it moves between, what changed, and how each conflict was resolved. Never edit `.copier-answers.yml` by hand; Copier rewrites it.

**What an update does to a file, as tested:**

- A **shared file** that both sides changed is merged, with conflict markers where they changed the same lines.
- A **shared file deleted from this repository** stays deleted, even when the template later changes it, so copy such a change by hand if it's wanted.
- A **file the repository owns outright**, such as the README, the changelog, or the license, is written once and then never changed by an update; the template's README lists which. But Copier only skips such a file while it exists: **deleted, it's written again** on the next update. Don't delete one to opt out of it.

**Three answers can't be taken back.** Languages can only be added, as CONTRIBUTING.md's [Adding a language](CONTRIBUTING.md#adding-a-language) describes. The kind, code or documentation, is fixed, and so is the license. CI enforces all three on every pull request and push: it compares `.copier-answers.yml` with the copy in the base commit and with the workflow it was rendered beside, and fails if a language is gone, the kind or the license differs, a language's whole project was deleted, or a code repository holds `content/`. Dropping a language, changing the kind, or changing the license is a migration to plan with the maintainer, not an update, and a license change never takes back rights already granted. An update also never rewrites `LICENSE` or `README.md`, which the repository owns: if a migration does change the license, those are edited by hand in the same change.

## Examples

These run from worst to best. The first three are common, and all fall short in different ways. The last two are both good: one substantial and one small, because good doesn't mean long. All of them are about the same hypothetical project: a chart library with a Python and a TypeScript package that must label numbers exactly alike. Its names, files, commands, test counts, and results illustrate the structure of a message, not any real repository's API or history.

---

### Bad example 1: the one-liner

This tells a future reader almost nothing:

```text
Fix rounding
```

---

### Bad example 2: restating the diff

This is longer, but it only repeats what the diff already shows, with no why and no how:

```text
fix(python): fix toFixed

Changed to_fixed in number_format.py. Added tests.
```

---

### Bad example 3: all the sections, but too thin

This is the easiest trap, because it looks like a proper message: it has every section, it's accurate, and it even mentions an alternative. But each section gets only a sentence or two, so a reader still can't tell what was actually wrong, which charts it affected, how the fix works, or what could still differ:

```text
fix(python): round halfway values in toFixed as V8 does

Summary
-------

Makes the Python package's toFixed round the same way as the
TypeScript package for values exactly halfway between two results.

Files Changed
-------------

M  python/src/example_charts/number_format.py
M  cases/to-fixed-cases.json
A  python/tests/test_number_format_to_fixed.py
M  CHANGELOG.md

Why
---

Python rounded some halfway values differently from JavaScript, so a
few labels came out different.

What Changed
------------

- number_format.py has a new to_fixed function.
- to-fixed-cases.json has new cases.
- test_number_format_to_fixed.py tests it.

How It Works
------------

It uses the decimal module instead of string formatting. Using
round() was considered but gives the same wrong answer.

Testing
-------

All tests and checks pass.

Follow-Up
---------

None.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

---

### Good example: a substantial change

This is the standard to aim for when a change can affect what people's charts look like. Each section is developed enough that a reader understands the problem, the design, the risks, and exactly what was and wasn't tested, without any other context:

```text
fix(python): round halfway values in toFixed as V8 does

Summary
-------

Number.prototype.toFixed in the Python package now rounds a value that
lies exactly halfway between two results upward, as JavaScript does,
instead of to the nearest even digit, as Python's string formatting
does. Labels such as (2.5).toFixed(0) and (0.125).toFixed(2) now read
"3" and "0.13", matching the TypeScript package and every browser,
where they used to read "2" and "0.12".

Files Changed
-------------

M  python/src/example_charts/number_format.py
M  cases/to-fixed-cases.json
A  python/tests/test_number_format_to_fixed.py
M  CHANGELOG.md

Why
---

Charts format almost every number they show with toFixed: axis
ticks, percentages, values printed above bars. The Python package
implemented it with Python's own formatting, f"{value:.{digits}f}",
which rounds an exact tie to the even neighbor ("banker's rounding").
The ECMAScript specification says something different: of the two
candidates, pick the larger one. The two rules agree on every value
except exact ties, which is why the existing cases never caught it.
Values like 0.1 are never exact ties, because they can't be stored
exactly, but values with few binary digits, such as 2.5, 0.125, or
any whole number of quarters, are, and they are exactly the round
numbers charts tend to use.

A user found it with a pie chart whose slices were 12.5% each: the
TypeScript package labeled them "13%" and the Python package "12%",
for the same template.

What Changed
------------

python/src/example_charts/number_format.py

- to_fixed no longer calls Python's formatting. It converts the double
  to its exact decimal value with decimal.Decimal, which is exact for
  every double, and rounds that with ROUND_HALF_UP on the magnitude,
  then puts the sign back. That is the specification's rule: the
  magnitude is rounded, so (-2.5).toFixed(0) is "-3", not "-2".
- The docstring states the rule, the trap (Python's formatting looks
  right and is wrong only on exact ties), and why ties are common in
  charts.

cases/to-fixed-cases.json

- Adds 24 cases: positive and negative exact ties at 0 to 4 digits,
  near-ties on both sides (0.125 plus and minus one unit in the last
  place), and the 12.5% label from the report. Their expected results
  were produced by running the same calls in Node.js, whose toFixed
  follows the specification, not worked out by hand.

python/tests/test_number_format_to_fixed.py

- Unit tests for the tie rule and the sign rule, each naming the wrong
  result it catches ("2" for 2.5, "-2" for -2.5).

CHANGELOG.md

- An Unreleased entry under Fixed, saying that toFixed labels on exact
  halfway values now round the way browsers do in the Python package.

How It Works
------------

decimal.Decimal(value) gives the exact value of the double, with no
rounding of its own, so the only rounding left is the one the
specification describes. Two alternatives were turned down. Python's
round() has the same tie-to-even rule, so it fails the same cases.
Adding a tiny amount before formatting, a common trick, fixes the ties
but moves values that are just below a tie past it, which the new
near-tie cases catch.

The TypeScript package needs no change: it calls the engine's own
toFixed, which already follows the specification.

Testing
-------

- uv run --locked pytest in python/: all tests pass, including the 24
  new cases and 6 new unit tests. Before the fix, 11 of the new cases
  and 4 of the unit tests failed, each with the even-rounded result.
- npm run check in typescript/: passes; the TypeScript package is
  unchanged, and its tests already cover exact ties.
- Ruff and mypy pass in python/.
- The pie chart from the report is labeled identically by both
  packages.
- Not checked: toFixed with more than 20 digits, which the
  specification refuses and both packages already reject.

Follow-Up
---------

- This changes the output of the Python package, so the next release
  is a minor release, 0.2.0, and the changelog entry must say which
  labels change.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

---

### Good example: a small change

A small change still explains why, just briefly. Sections that would only say "nothing" are left out:

```text
docs(python): say which Python versions the package supports

Summary
-------

Adds the supported Python versions to the Python package's README, so
a user can tell before installing whether it will run for them.

Files Changed
-------------

M  python/README.md

Why
---

The minimum version was stated only in pyproject.toml, so the first a
user on Python 3.11 heard of it was pip refusing to install. Stating it
where people look first saves them the attempt, and says which versions
CI tests, which pyproject.toml can't.

Testing
-------

Checked the wording against requires-python in python/pyproject.toml
and the Python versions in the CI matrix. No code changed. The required
checks must still pass before the pull request is merged.

Co-Authored-By: ChatGPT <noreply@openai.com>
```

---

## Checklist before showing a draft

1. Does it explain why and how, not just what?
2. Does the subject use one of the allowed forms, with `!` for a breaking change and `(#number)` for a squash? Is it lowercase and imperative after the type, 72 characters or fewer, and followed by a blank line?
3. If it breaks documented behavior, does it have both the `!` and a `BREAKING-CHANGE:` line, spelled with a hyphen, in the footer block?
4. Does Files Changed list every file?
5. Could someone understand the change from the message alone?
6. Did every check listed under Testing actually happen?
7. Is the body wrapped at about 80 columns, with no paths or commands broken?
8. Does the footer block hold the AI trailer if an AI was involved, every human co-author, no session links or private data, and no blank lines inside it?
9. For a squash, does it keep everything that still matters from the pull request and its commits, and everyone's credit?
10. Is it going to the right place: a feature branch, reaching `main` only through a pull request?
11. Have the author, committer, and every trailer been checked for private email addresses?
12. Has the maintainer approved this exact text and the action it's for?

# Part 2: This repository

Everything above applies to any of the maintainer's repositories. This part is specific to smoke-docs.

> **Fill this part in for the repository**, starting from the defaults below, and delete this note. Keep each section's heading, because other documents link to them.

## Commit types and scopes

Besides the types in [The subject line](#the-subject-line), this repository uses these for its own kinds of content:

| Type      | Use it for |
|-----------|------------|
| `notes:`  | Session notes, imported material, and research notes, added as a record. |

Changes to the summaries and reference documents use `docs:`, and changes to the index alone use `chore:`. Add a type here for each kind of content that a later reader will want to find in the log, such as story decisions or outlines, with a line saying what it's for.

Scopes name the folder under `docs/` a commit is about, such as `notes(session-notes): add the December 17 notes`, and are optional.

## CI jobs

Every check runs from one workflow, `.github/workflows/ci.yml`, on every pull request into `main`, every push to `main`, and on demand. Its first job, **decide which checks run**, checks the repository's layout against its template answers and fails on any contradiction, then decides which language jobs the change affects: a language's job runs when its project is in place and the change touches its folder, or any file outside the language folders that isn't Markdown. Run by hand from the Actions tab, every project's job runs.

- **markdown**, on every change: unwrap-markdown's `--check` and the trailing-whitespace check on every tracked Markdown file except those listed in `.unwrapignore`, and the link check on every tracked Markdown file.
- **repository tools**, on every change: the tools' own Ruff, mypy, and pytest checks.

The final `all checks` job is the one required check (see [One required check](#one-required-check)).

In this repository the markdown job is the one that matters most: it has no language jobs.

## Releasing

This repository isn't published as a package, so it has no releases in the package sense. When the maintainer wants to mark a milestone, such as a finished draft, it's an annotated tag on `main`, `vMAJOR.MINOR.PATCH`, made as [Tagging a release](#tagging-a-release) describes. Nothing is published when a tag is pushed.

### Choosing the version number

The maintainer chooses it when approving the tag: a new minor version for a milestone, and a patch for a correction to one already tagged.

### Preparing a release

Before tagging, the changelog's Unreleased section becomes the new version's section, with today's date, in an ordinary pull request.

### Tagging a release

Once the preparing pull request has merged, the tag goes on its commit on `main`. In the maintainer's clone, where `origin` is this repository (check with `git remote -v`), confirm that the commit is on `main`, that it's the one the preparing pull request produced, and that the tag doesn't exist yet, locally or on GitHub:

```bash
git fetch origin main --tags
git merge-base --is-ancestor <release-commit-sha> origin/main
git show --no-patch --format=fuller <release-commit-sha>
git rev-parse --verify --quiet refs/tags/v0.1.0
git ls-remote --exit-code --tags origin refs/tags/v0.1.0
```

The last two commands check that the tag is absent, and their exit statuses matter more than their output: the first must exit with status 1, and the second with status 2. Check each on its own; don't chain them with `&&`. Any other failure, such as a network error, doesn't prove the tag is absent. If the tag already exists, stop and work out what happened rather than moving it.

Then present the commit SHA and its tree, the CI result for that commit, the version and tag name, the exact tag message, the release title and notes, and which of create, push, and publish you're asking to do. One approval can cover creating the tag, pushing it, and publishing the GitHub release as one named sequence; if it covers only some of them, stop after those. Once approved, create the tag on that exact commit, check it, push it, and confirm what GitHub now has:

```bash
git tag -a v0.1.0 <release-commit-sha> -m "v0.1.0"
git cat-file -p refs/tags/v0.1.0
git rev-parse "refs/tags/v0.1.0^{commit}"
git push origin refs/tags/v0.1.0
git ls-remote --tags origin refs/tags/v0.1.0 "refs/tags/v0.1.0^{}"
```

`git cat-file` shows the tagger identity to check before pushing. Record the tag's own SHA (`git rev-parse refs/tags/v0.1.0`) and the commit it points to; the remote listing must show both, with the commit matching the release commit. Never silently retry a step that may already have succeeded on GitHub. Never move, overwrite, or reuse a published tag; make a new release instead. If a step fails, report what has already happened.

### Publishing the packages

Nothing is published: a tag here only marks a commit.

Then, if approved, publish the GitHub release from the existing, verified tag, with the approved notes, normally the version's changelog section. Check first that no GitHub release already exists for this version:

```bash
gh release create v0.1.0 --repo JJoeFowler/smoke-docs --verify-tag --title "v0.1.0" --notes-file .local/approved-release-notes.md
gh release view v0.1.0 --repo JJoeFowler/smoke-docs --json tagName,name,body,isDraft,isPrerelease,url
```

The release notes are Markdown, not a commit message, so they aren't wrapped at 80 columns.
