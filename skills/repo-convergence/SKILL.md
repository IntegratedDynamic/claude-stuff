---
name: repo-convergence
description: "Take stock of the IntegratedDynamic repos (open issues and PRs) and move them toward zero open items that need work. Use when the user asks for a backlog review, a status of their repos, 'où on en est', or to push open issues and PRs forward. Read-only by default; acts only on safe steps."
---

# Repo convergence

Goal: every repo ends with no open issue or PR that needs work. What is left is only what waits for the user (a decision, a merge of their own, an infra apply).

## 1. Inventory (read only)

- Repos: `gh repo list IntegratedDynamic --limit 100 --json name,isArchived,visibility` (skip archived).
- For each repo: `gh issue list -R <repo> --state open --json number,title,labels,assignees,updatedAt` and `gh pr list -R <repo> --state open --json number,title,isDraft,headRefName,reviewDecision,mergeStateStatus,statusCheckRollup,updatedAt`.
- For each PR, its linked issue (`Closes #n` in the body) and whether the issue still has the `klaude` label.

## 2. Triage each item

| Situation | Next step | Who acts |
|---|---|---|
| Issue, no PR, needs code | Add label `klaude` (the worker proposes a PR) | Skill (safe) |
| Issue, no PR, needs a human decision | Say what decision is needed | User |
| PR draft, worker-made, no progress for a while | Report it; mark ready only if the user asked | User or skill on request |
| PR ready (not draft), checks green, mergeable | Report as ready to merge | User merges |
| PR ready, checks red or conflicts | Comment with the failing check or conflict | Skill (comment only) |
| PR of infrastructure or gitops | Report only; those merges are the user's | User |
| Stale issue (no activity for a long time, no PR) | Ask the user: close or keep | User |

## 3. Guardrails

- Never merge a PR, never close an issue or a PR, never delete a branch, unless the user confirmed it in this run.
- Acceptance is the user's: merging a worker PR on `main` closes its issue, so the skill proposes it and waits.
- No code change in a PR from the skill; code work goes through the worker (`klaude` label) or the user.
- Infra and gitops PRs are reported, never merged.
- Comments are fine when they unblock something; say what was posted.

## 4. Report

One short block per repo: open issues, open PRs, what the skill did, and the list "waiting on you" (merges, decisions, applies). End with the count of items still open and the next concrete step. Do not pad.

## 5. Converged

A repo is converged when its only open items are in "waiting on you". Say so explicitly.
