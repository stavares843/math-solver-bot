# math-solver-bot

GitHub Actions workflow that replies to issue and pull request comments that are a math expression. Not an action, there is no `action.yml`.

## Layout

- `.github/workflows/math-solver.yml`: the whole bot. Runs on `issue_comment` (created), checks the comment in bash, computes it with `bc` and replies with `gh api`.
- `README.md`: what it accepts, examples and usage. Keep the examples table in step with the workflow.

## Test

There are no tests or CI lint in this repo. The workflow runs on comments in this repo itself.

## Release

There are no tags or releases. Users copy the workflow file.

## Rules

- The comment body reaches the script through `env:` (`COMMENT_BODY`) only. Never put `${{ }}` inside the `run:` script.
- Only pass the comment to `bc` after the regex checks: digits, `. + - * / ^ ( )` only, at most 200 characters.
- Keep `timeout 5` on `bc` and the 1000-character cap on results.
- Call the GitHub API with `gh api`.
- Never reply to bots. Never check out code.
- Permissions stay at `issues: write` and `pull-requests: write`.
