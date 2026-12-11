# Contributing to ODAK

This guide explains how we work together on ODAK: how a Jira issue becomes a branch, how the branch becomes a reviewed pull request, and how the pull request reaches `main`. It applies to every repository of the [`odak-analysis`](https://github.com/odak-analysis) organization.

Read it once from top to bottom. After that, the [quick reference](#quick-reference) is usually enough.

## Contents

- [Quick reference](#quick-reference)
- [1. Why these rules matter](#1-why-these-rules-matter)
- [2. The workflow at a glance](#2-the-workflow-at-a-glance)
- [3. Start from a Jira issue](#3-start-from-a-jira-issue)
- [4. Branches](#4-branches)
- [5. Commits](#5-commits)
- [6. Pull requests](#6-pull-requests)
- [7. Code review](#7-code-review)
- [8. Merging](#8-merging)
- [9. Keeping Jira and GitHub in sync](#9-keeping-jira-and-github-in-sync)
- [10. Development setup and tests](#10-development-setup-and-tests)
- [11. Privacy: what must never be committed](#11-privacy-what-must-never-be-committed)
- [12. Documents](#12-documents)
- [13. Troubleshooting](#13-troubleshooting)
- [14. Open questions](#14-open-questions)
- [References](#references)

## Quick reference

| Item | Rule | Example |
|---|---|---|
| Jira issue | Every change belongs to one issue in project `ODK` | `ODK-42` |
| Branch | `<issue type>/ODK-<n>`, created from the latest `main` | `task/ODK-42` |
| Commit | `<type>(ODK-<n>): <description>` | `feat(ODK-42): read frames from a video file` |
| Pull request title | `ODK-<n>: <short summary>` | `ODK-42: Read video and detect people` |
| Reviewer | The author adds one teammate in the **Reviewers** field | — |
| Merge | **Create a merge commit**, by the Team Leader, after approval | — |
| After merge | Keep the branch; move the issue to **Done** | — |
| Never commit | Camera video, images of people, model weights, secrets | — |

## 1. Why these rules matter

ODAK is the SE 4910 / SE 4920 senior project at Yaşar University. The course grades each student through the Git history:

- **A branch that is not linked to a Jira issue is graded 0.** Branch naming, commit history and the Jira issue association are used to validate each student's work (Handbook > Branch Naming).
- **A commit without proper naming counts as no commit.** It is treated as unplanned work or a contribution of unknown origin and is not graded (Guidelines > Version Control).
- **Code review must be visible in pull request discussions.** The advisor checks this every sprint (Guidelines > Grading of SE 4910).
- **The GitHub workflow and branch per story/task are checked by a tool** (Guidelines > Grading of SE 4910).

Every rule below exists so that your work is visible, linked to you and gradable.

## 2. The workflow at a glance

Each issue goes through the same cycle (Handbook > GitHub Flow; SE 4910 Week 7):

| Step | You do | Jira status |
|---|---|---|
| 1 | Pick an issue assigned to you | To Do → **In Progress** |
| 2 | Create a branch from the latest `main` | In Progress |
| 3 | Commit your changes in small, named commits | In Progress |
| 4 | Push and open a pull request, add yourself as assignee and a reviewer | **Review** |
| 5 | Discuss in the pull request and push fixes | Review (back to In Progress if changes are requested) |
| 6 | The Team Leader merges after approval | **Done** |
| 7 | Update your local `main` and pick the next issue | — |

## 3. Start from a Jira issue

- Every change starts from a Jira issue in project `ODK`. If no issue exists for your work, ask the Team Leader to create one before you start.
- Work only on issues assigned to you. Do not change the **Assignee** to ask for a review: story points are counted per assignee.
- Read the issue's **What to do** and **Definition of Done** before you write anything. If the description is unclear, ask in the issue before you start.
- Move the issue to **In Progress** when you start (Handbook > Working Stories).

Use the issue type that fits the work:

| Issue type | Use for |
|---|---|
| Epic | A large body of work that lasts for several sprints and is broken down into Stories, Tasks and Bugs (Handbook > Epic; Atlassian). Usually a subsystem, for example Edge Analysis Module, Central Server, Web Dashboard or Infrastructure (Handbook > Segmenting Work into Epic, Story/Task/Bug), or a course document such as the Proposal (Week 2 lecture) |
| Story | The smallest unit of planned work: any work that takes one working day or longer, usually adding or improving a feature of ODAK, including research, setup or documents of that size (Advisor, 11.12.2026). Every Story has an Epic as parent (Handbook > Story) and a story point estimate. From Sprint 5, the id(s) of the Technical Tree item(s) it implements go in the Labels field, for example `SCRT-4-1` (Logging Technical Tree Progress on Jira) |
| Task | A small piece of work that comes up during the sprint and takes less than one working day, for example a configuration change or a backup. A Task gets no story points and no Technical Tree label; it only records who did the work (Advisor, 11.12.2026) |
| Bug | A problem that impairs or prevents a function of the product (Atlassian). Bugs are found by manual, unit or integration tests; technical meeting action points become Stories or Tasks, never Bugs (Handbook > Technical Meetings) |

From Sprint 5, every Story gets the Technical Tree id(s) of the item(s) it implements in the **Labels** field (Logging Technical Tree Progress on Jira). The rules, the full list of ids and the TID → Jira issue table are on the Confluence page [Technical Tree and Jira Labels](https://hasat.atlassian.net/wiki/spaces/O/pages/32243713/Technical+Tree+and+Jira+Labels).

## 4. Branches

### Naming

One branch per Jira issue. The prefix is the Jira issue type (Handbook > Branch Naming):

| Jira issue type | Branch name |
|---|---|
| Story | `story/ODK-<n>` |
| Task | `task/ODK-<n>` |
| Bug | `bug/ODK-<n>` |

Write the key exactly as Jira shows it: uppercase `ODK`, a hyphen, the number. Nothing else goes in the name: `task/ODK-42` is right, `task/ODK-42-pose-detection` and `task/odk-42` are wrong.

### Creating a branch

Either use **Create branch** in the Jira issue (shorten the suggested name to `task/ODK-<n>`), or create it locally:

```bash
git checkout main
git pull
git checkout -b task/ODK-42
git push -u origin task/ODK-42
```

### Keeping a branch up to date

If `main` has moved on while you work, bring the changes into your branch with a merge:

```bash
git checkout main
git pull
git checkout task/ODK-42
git merge main
git push
```

Do not rebase or force-push a branch that is already on GitHub: it rewrites the commit history that is used for grading.

## 5. Commits

### Format

We use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) with the Jira key as the scope. The key links every commit to its issue in Jira.

```
<type>(ODK-<n>): <description>

[optional body: what and why]

[optional footer]
```

1. `ODK-<n>` is the key of the issue your branch belongs to, in uppercase.
2. `<description>` is in English, in the imperative mood ("add", not "added" or "adds"), starts with a lowercase letter and has no full stop.
3. The first line is at most 72 characters. Use the body to explain *why* when it is not obvious.
4. One commit is one logical change. Do not mix unrelated changes, and do not collect a whole day's work in one commit.

### Types

| Type | Use for |
|---|---|
| `feat` | New behaviour |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `test` | Adding or correcting tests |
| `refactor` | A code change that neither fixes a bug nor adds behaviour |
| `perf` | A performance improvement |
| `style` | Formatting only, no change in behaviour |
| `build` | Dependencies, packaging, build settings |
| `ci` | Continuous integration settings |
| `chore` | Other maintenance (repository setup, configuration) |
| `revert` | Reverting an earlier commit |

### Examples

Good:

```
feat(ODK-42): read frames from a video file
fix(ODK-44): keep track ids when a person is hidden for a few frames
test(ODK-45): cover median fps with an empty frame list
build(ODK-38): pin numpy to 2.5.5
docs(ODK-39): rewrite the contribution guide
```

Wrong:

| Message | Problem |
|---|---|
| `update` | No type, no key, says nothing |
| `feat: add tracker` | No Jira key, so Jira does not link it |
| `feat(odk-44): add tracker` | Lowercase key, so Jira does not link it |
| `feat(ODK-44): Added the tracker.` | Past tense, capital letter, full stop |

A change that breaks existing behaviour adds `!` after the scope and a `BREAKING CHANGE:` footer:

```
feat(ODK-60)!: send timestamps as ISO 8601 strings

BREAKING CHANGE: the server must parse ISO 8601 instead of Unix seconds.
```

## 6. Pull requests

All changes reach `main` through a pull request; merging locally is not allowed (Handbook > GitHub Flow).

### Before you open it

- Your branch contains only the work of its issue.
- The tests pass on your machine (see [section 10](#10-development-setup-and-tests)).
- Nothing from [section 11](#11-privacy-what-must-never-be-committed) is in the diff.

### Opening it

1. Push your branch and open a pull request into `main`.
2. Title: `ODK-<n>: <short summary>`, for example `ODK-42: Read video and detect people`.
3. Fill in the pull request template: what changed and why, and the Definition of Done from Jira with what is done ticked.
4. Add yourself, the developer of the issue, in the **Assignees** field (JIRA + GitHub Integration).
5. Add one teammate in the **Reviewers** field. The Team Leader watches how reviews are distributed and may change the reviewer.
6. Move the Jira issue to **Review**.

If you want early feedback on unfinished work, open the pull request as a **Draft**. Mark it **Ready for review** and add the reviewer when it is finished; until then, keep the issue in **In Progress**.

### Size

Smaller pull requests get faster and better reviews. If an issue turns out to be much larger than planned, tell the Team Leader so it can be split in the next refinement.

## 7. Code review

The review happens in the pull request discussion, where the advisor can see it (Handbook > GitHub Flow). Do not move the discussion to chat; if you agree on something in person, write the outcome in the pull request.

### For the reviewer

1. Read the Jira issue, especially the **Definition of Done**.
2. Check out the branch and run it, and run the tests.
3. Go to **Files changed** and comment on the lines you want to discuss. Start each comment with a label:

   | Label | Meaning |
   |---|---|
   | `[blocking]` | Must be fixed before the merge |
   | `[suggestion]` | Optional improvement; the author decides |
   | `[question]` | You need an explanation |

4. Finish with **Review changes**:
   - **Approve** when every Definition of Done item is met and no `[blocking]` comment is open.
   - **Request changes** when at least one `[blocking]` comment is open.
   - **Comment** when you only have questions or suggestions.

What to look at: does it do what the issue asks; is it correct; is it tested; is it readable; does it touch privacy (section 11).

Comment on the code, not the person, and explain why: "this fails when the list is empty, because …" helps more than "wrong".

### For the author

- Answer every comment, even if only with "done" or a short reason why you did not change it.
- Push fixes as new commits on the same branch. Do not force-push.
- If changes were requested, move the issue back to **In Progress**, push the fixes, then move it to **Review** again and ask the reviewer to look again.
- The reviewer resolves their own comment threads when they are satisfied.

## 8. Merging

- After approval, the **Team Leader** merges the pull request and moves the Jira issue to **Done**.
- Use **Create a merge commit**. Do not squash or rebase: both rewrite the commit history that is used for grading.
- **Do not delete the branch** after the merge. The branch and its history are the evidence of the work (JIRA + GitHub Integration tutorial).
- Never push directly to `main`. `main` is protected on every repository: a pull request with at least one approval is required, force-push and deletion are blocked, and only merge commits are allowed.

After the merge, update your local copy:

```bash
git checkout main
git pull
```

## 9. Keeping Jira and GitHub in sync

Jira shows branches, commits and pull requests automatically when they contain the issue key. Everything else is updated by hand.

### Statuses: immediately

| When | Move the Jira issue to |
|---|---|
| You start working on the issue | **In Progress** |
| You open the pull request and add a reviewer | **Review** |
| The reviewer requests changes | **In Progress** |
| You have pushed the fixes | **Review** |
| The Team Leader merges the pull request | **Done** |

An issue is **Done** only when its Definition of Done is fully met.

### Descriptions: together, once

If the scope changes while you work (extra files, settings or steps), update the Jira description (**What to do** and **Definition of Done**) and the pull request description together, at the latest before you ask for a review.

### Where Jira finds the key

| Where | Example |
|---|---|
| Branch name | `task/ODK-42` |
| Commit message | `feat(ODK-42): read frames from a video file` |
| Pull request title | `ODK-42: Read video and detect people` |

If the key is missing or misspelled (`odk-42`, `ODK42`, `ODK 42`), the work does not appear on the issue.

## 10. Development setup and tests

Each repository's `README.md` explains how to set it up and run it. For `odak-edge`:

- Python **3.13** only, in a virtual environment `.venv` in the repository root.
- Install with `python -m pip install -r requirements.lock`, so every laptop has exactly the same package versions.
- Run the tests from the repository root with `python -m pytest` before you open a pull request.
- To add or update a dependency, follow the README: exact version (`==`) in `pyproject.toml`, then regenerate `requirements.lock` in the same pull request.

## 11. Privacy: what must never be committed

ODAK analyses people in stores and must comply with KVKK (Law No. 6698). Video never leaves the store, and the same applies to our repositories. All repositories are **public**: anything pushed can be copied by anyone, and it stays in the history even after it is removed.

Never commit:

- camera recordings or any video (`.mp4`, `.avi`, `.mkv`, `.mov`);
- images or frames that show people, including screenshots of detections;
- model weights (`.pt`, `.pth`, `.onnx`); download them as the README says;
- secrets: passwords, tokens, keys, `.env` files;
- personal data: names, faces, consent forms, contact details.

`.gitignore` blocks most of these, but it does not catch everything. Check `git status` and the **Files changed** tab before every push. Use links to the original source instead (for example the dataset page of a test clip).

If something from this list was pushed by mistake, **tell the Team Leader at once**. Do not try to fix the history yourself.

## 12. Documents

Project documents (proposal, statement of work, reports) are written and reviewed on Confluence. The versions submitted to the course are kept in [`odak-docs`](https://github.com/odak-analysis/odak-docs). Document work follows the same branch, commit and pull request rules as code.

## 13. Troubleshooting

| Problem | Fix |
|---|---|
| My branch or commits do not appear in Jira | Check the key spelling (`ODK-<n>`, uppercase). Jira can take a few minutes to update. |
| I committed with a wrong message and have not pushed | `git commit --amend -m "<correct message>"` |
| I committed with a wrong message and already pushed | Leave it. Do not force-push. Write the next messages correctly. |
| I started work on `main` by mistake | `git checkout -b task/ODK-<n>` takes your changes to a new branch. |
| GitHub says the branch is out of date with `main` | Merge `main` into your branch ([section 4](#keeping-a-branch-up-to-date)). |
| Merge conflict | Resolve it in your branch, run the tests, commit the merge. Ask the author of the other change if unsure. |

## 14. Open questions

These points are not decided yet. Until they are, follow the rule written above.

1. **Who merges.** This guide says the Team Leader merges. The course's Jira + GitHub tutorial says the reviewer "decides to merge". To be confirmed with the advisor.

## References

- Handbook (SE 4910): Git Workflows; GitHub Flow; Working Stories; Branch Naming; Writing Proper Descriptions for Issues.
- SE 4910 Guidelines: Grading of SE 4910; version control note on commit naming.
- SE 4910 Week 7: Jira + GitHub Integration cycle.
- JIRA + GitHub Integration tutorial (course material).
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [GitHub Docs: GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
