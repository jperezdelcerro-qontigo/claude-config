---
name: create-prs
description: Weekly code-promotion PRs. Use after the Thursday promotions call, or when the user says "promote tickets", "create promotion PRs", "PRs for signed off tickets". Reads the promotions Jira dashboard, finds the user's Signed-Off tickets, works out which repo (Phoenix-MarketDatabases, Phoenix-Python) and target environment each belongs to, and creates the PRs (ticket branch -> env/release branch) after asking for confirmation. The user can add an extra environment. Ends with the PR links.
---

# create-prs

Dashboard: https://qontigo-cloud.atlassian.net/jira/dashboards/11071 (cloud `qontigo-cloud.atlassian.net`).
Ticket branches (`feature/AN-xxxxx`, sometimes bare `AN-xxxxx`) are created off `prod`. To promote, open a PR **from the ticket branch into the target branch**. Verified on the repos' remotes and merged PRs; the branch model differs per repo:

| Repo | Target branches (env -> base) | PR title prefix |
|---|---|---|
| Phoenix-MarketDatabases | DEVTEST -> `devtest`, UAT -> `uat`, PROD -> `prod` (per the Confluence page "Git Management for Phoenix-MarketDatabases"; UAT/PROD need no approval) | `(DEVTEST)`, `(UAT)`, `(PROD)` |
| Phoenix-Python | DEVELOP -> `develop`, UAT -> `uat`, PROD -> `prod` (no `devtest`; `master` is legacy) | `(DEVELOP)`, `(UAT)`, `(PROD)` |

ContentDev-MAC is out of scope: it only needs a single PR, which the user creates by hand. If a ticket's branch is only found there, report it as "not handled by this skill".
If the dashboard env has no equivalent in a repo (e.g. DEVTEST in Phoenix-Python), do not invent one: ask the user which branch to target.
Default branches differ (`prod`, `develop`, `devtest`), so always pass `--base` explicitly. All PRs must have no conflicts (ask Simon Williamson or the manager if they do).

Nothing is created without the user's explicit confirmation (step 5).

## 1. Read the dashboard
The Atlassian MCP cannot read dashboards directly, so resolve it through its filters:
- Saved config: `~/.claude/skills/create-prs/config.json` (`{"jql": "...", "repos": {...}}`). If it has `jql`, use it.
- Otherwise ask the user once (`AskUserQuestion`, free text via "Other") for the filter ID or JQL behind the dashboard gadget(s) (open the dashboard, gadget menu -> Configure -> filter), and for what each section/column means (which target env). Save to `config.json`. Never guess a filter.

Run it with `searchJiraIssuesUsingJql` (`cloudId` = `qontigo-cloud.atlassian.net`).

## 2. Keep only the user's signed-off tickets
Keep tickets where **status = Signed-Off** (status id 10034, category Done; verified on AN-34646) and **assignee = current user**. Add this to the JQL: `AND status = "Signed-Off" AND assignee = currentUser()`. Note the hyphen and capital O; if the query returns a status error, list the statuses seen on the dashboard and ask.

For each ticket, take the **target environment** from the dashboard (section/column/field the user described). If it is not determinable, mark it "unknown" and ask in step 4. Map to base branch with the table above, per repo.

## 3. Locate the repo and branch of each ticket
Repos (verify the folder exists; ask if not found): `C:\Users\JOSP\Phoenix-MarketDatabases` and `C:\Users\JOSP\Phoenix-Python`.
For each repo run `git fetch origin --prune`, then for each ticket `git branch -r --list "origin/*<KEY>*"`. A ticket may live in more than one repo: list every match. A ticket with no branch anywhere is reported, not skipped silently.

For each (ticket, repo, base) also check, without changing anything:
- Existing open PR: `gh pr list --repo <owner/repo> --head <branch> --base <base> --state open` (skip if one exists, show its link).
- Conflicts / nothing to merge: `git merge-tree --write-tree origin/<base> origin/<branch>` (exit code != 0 means conflicts) and `git rev-list --count origin/<base>..origin/<branch>` (0 means already merged).

Get `owner/repo` from `git remote get-url origin`.

## 4. Present the plan and ask first
Show one table: ticket | summary | repo | branch | base env | status (ready / conflicts / already merged / PR exists / no branch). Then use `AskUserQuestion`:
1. Which tickets to include (multi-select; default all "ready").
2. **Extra environment**: ask whether to also open PRs to another environment for these tickets (options: none, devtest, uat, prod, with "Other"). Each extra env adds one PR per ticket/repo, with the same checks as step 3. Resolve unknown target envs here too.

Never include tickets with conflicts; tell the user to resolve them first (or talk to Simon Williamson / their manager, per the Confluence page).

## 5. Final confirmation
Print the exact list of PRs that will be created (`repo: <branch> -> <base>`, title) and ask for a go-ahead. Only then proceed. Creating PRs is outward-facing, so the earlier selection is not enough on its own if the user changed anything.

## 6. Create the PRs
From the repo folder, for each approved item:
```powershell
gh pr create --repo <owner/repo> --base <base> --head <branch> --title "(<ENV>) [<KEY>] <jira summary>" --body-file <body>
```
- `<ENV>` is the prefix from the table above (uppercase: DEVTEST/DEVELOP/UAT/PROD).
- Keep every PR URL that `gh pr create` prints; they go in the final report.
- Body: if `.github/pull_request_template.md` exists, fill it (replace `PUT_JIRA_TICKET_ID` with the key); add the Jira link `https://qontigo-cloud.atlassian.net/browse/<KEY>`. Write the body to the scratchpad, not the repo.
- Do not change branches, commit or push. If the branch is not on origin, report it and skip.
- Do not merge PRs and do not enable auto-merge.

## 7. Report
The **PR links come last**, as the very end of the final message. Order: first anything skipped and why (conflicts, existing PR, missing branch, errors; report `gh` failures faithfully) and the short reminder below, then the list of every PR created, one per line, as `- [<repo> <KEY> -> <base>](<full PR URL>)`. Include existing PRs found in step 3 too, marked "(already existed)".
Reminder (one line, before the links): after PROD promotion, `prod` is merged back into the lower env branches ("Friday Clean up"), and tickets are updated with the `update-tickets` skill after each deploy.
