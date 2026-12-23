# AGENTS.md

## What this repository holds

`mkny/mkny` is the owner's GitHub profile repository. GitHub shows its
`README.md` on the owner's profile page. The page shows weekly WakaTime coding
statistics.

## Layout

- `README.md`: the profile page. It embeds the two charts in `images/`.
  A scheduled workflow may also write WakaTime stats into it.
- `images/wakatime_weekly_language_stats.svg` and
  `images/wakatime_weekly_project_stats.svg`: charts that a workflow generates.
  Do not edit them by hand.
- `.github/workflows/`: scheduled GitHub Actions that fetch WakaTime data and
  commit it to `main` or write it to a gist:
  - `wakatime-generate-charts.yml`: regenerates the SVG charts every week.
  - `wakatime-update-readme.yml`: updates the README stats every two hours.
  - `wakatime-update-gist.yml`: updates a WakaTime gist every two hours.
- `.github/ISSUE_TEMPLATE/agent-task.md`: the card template for the roadmap
  board.

Most commits on `main` come from these workflows ("🤖 updating wakatime stats").

## Checks

None found. The repository has no tests, linters or build. The only check is
`git diff --check`.

## Documents to keep current

- `README.md`, when a change affects what the profile page shows.
- `AGENTS.md`, when a change affects the layout, checks or workflows.

## Live operations agents must not run

- Do not trigger, re-run or change the workflows in `.github/workflows/`. They
  use the `WAKATIME_API_KEY` and `GH_TOKEN` secrets and push to `main` or to a
  gist.
- Do not push to `main` and do not edit the gist.
- Do not call the WakaTime API.

## Board cards and agents

Work on this repository comes from cards on the roadmap board. The board process
and the hand-off and blocker rules are in the dispatcher's documents:

- [Running agents from a kanban board](https://github.com/mkny/alfredo/blob/main/docs/agent-kanban.md)
- [Agent constitution](https://github.com/mkny/alfredo/blob/main/docs/agent-constitution.md)
- [Board dispatcher](https://github.com/mkny/alfredo/blob/main/docs/board-dispatcher.md)

When you work on a card:

- Implement only the approved plan in the issue body. If it cannot work, say so
  instead of changing it.
- Work on the card's `agent/<issue>-<slug>` branch, never on the default branch.
- Run these checks before you finish, and fix what fails:
  - None found: the repository has no tests, linters or build.
  - `git diff --check`
- Do not deploy or run live operations: no commands that change running
  services, data, or cloud resources. List them as owner-only steps instead.
- Never write secret values in files, commits, comments, or pull requests.
- Keep these documents current when a change affects them: `README.md`, `AGENTS.md`.
