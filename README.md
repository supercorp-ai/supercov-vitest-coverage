# Supercov Vitest Coverage Report

Vitest coverage on pull requests, in one step.

It runs `npx vitest run` under [Supercov](https://supercov.com) and comments on the pull request with each changed line a test still needs: a line no test ran, a branch never taken, a condition that never decided the result. Each is a checklist item linked to the line, and the same lines are marked in the diff. Under them: line, branch and MC/DC coverage of the whole run.

Nothing to configure: no coverage provider, no reporter, no `coverage` block in your config, no upload token, no account. The report never leaves the runner.

```yaml
on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - uses: supercorp-ai/supercov-vitest-coverage@v1
```

![The comment on a pull request](comment.webp)

| Input | Default | |
| --- | --- | --- |
| `command` | `npx vitest run` | The test command, with any options. |
| `min-changed-lines` | none | Fail below this percentage of changed lines covered. |
| `min-lines`, `min-branches`, `min-mcdc` | none | Fail below this percentage for the whole run. |
| `part` | none | One shard of the suite: report all shards together with [`supercorp-ai/supercov/merge@v4`](https://supercov.com/docs/github-action). |
| `working-directory`, `base`, `title`, `comment`, `annotate`, `metric` | | As in the [full list](https://supercov.com/docs/github-action). |

Outputs: `lines`, `branches`, `changed-lines`, `run-id`.

This action is [`supercorp-ai/supercov@v4`](https://github.com/supercorp-ai/supercov) with `command` set to `npx vitest run`: the same comment works for every language Supercov measures (JavaScript, TypeScript, Python, Rust, Go, Java, Kotlin, Ruby). Guide: [supercov.com/docs/github-action](https://supercov.com/docs/github-action).

MIT licensed. Supported by [Supercorp](https://supercorp.ai).
