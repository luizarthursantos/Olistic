# Olistic

## Branches and publishing

- `claude/chat-response-version-display-l7891r` is the live branch: it has the
  current code and is the only branch that deploys to GitHub Pages
  (`.github/workflows/deploy.yml`).
- Start work from this branch, and publish by merging into it. Before merging,
  make sure the work branch contains every commit of this branch
  (`git log <work-branch>..origin/claude/chat-response-version-display-l7891r`
  must be empty), so nothing on the live site is lost.
- Other branches (`claude/fix-chart-caloric-balance-l2vqT`,
  `claude/holistic-health-app-DATdU`, ...) hold older code. Never merge into them
  to publish, and never add them to the deploy workflow.
