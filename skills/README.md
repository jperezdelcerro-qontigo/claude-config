# Skills

- `start-ticket/`: Phoenix-MarketDatabases ticket workflow. Paste an AN- ticket to get a branch from prod, three parallel design agents, a manifest, a dev deploy, tests and a PR.
  Install by copying the folder to `<Phoenix-MarketDatabases>/.claude/skills/start-ticket/`. `make_manifest.py` resolves the repo root from its own location, so it must live there.

- `update-tickets/`: Updates Jira tickets after a deployment (sets Environment, moves to "Needs testing", adds a comment). Installs its own dependencies and remembers your user name.
  Install by copying the folder to `<Phoenix-MarketDatabases>/.claude/skills/update-tickets/`. See its README.

- `create-prs/`: After the Thursday promotions call, reads the promotions Jira dashboard, finds your Signed-Off tickets and opens the promotion PRs (ticket branch to devtest/develop/uat/prod) in Phoenix-MarketDatabases and Phoenix-Python. Always asks before creating; lets you add an extra environment.
  Install by copying the folder to `~/.claude/skills/create-prs/` (it works across repos).
