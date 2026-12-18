# Use the shared workflows in a project

Use this guide when a project calls the shared workflows.

Start from [`examples/caller.yml`](../examples/caller.yml). Copy it to
`.github/workflows/ci.yml` in your project. Shared workflows track the latest reviewed main branch.
Keep external actions pinned to full commit SHAs. Review changes to main as changes to every caller.

## The `ci-required` job

Branch protection waits for one job named exactly `ci-required`. It waits for the other jobs and
fails when one failed or was cancelled:

```yaml
ci-required:
  if: always()
  needs: [verify, docker, release, conventions, dependency-review]
  runs-on: ubuntu-latest
  timeout-minutes: 1
  permissions: {}
  steps:
    - name: All jobs green
      env:
        RESULTS: ${{ join(needs.*.result, ' ') }}
      run: |
        for r in $RESULTS; do
          [[ "$r" == success || "$r" == skipped ]] || { echo "::error::job result: $r"; exit 1; }
        done
```

## Verify a pull request by hand

A caller can add a `workflow_dispatch` trigger with a `pr` input. A manual run checks out
`refs/pull/<n>/head` and runs the jobs without publishing:

```bash
gh workflow run ci.yml -f pr=<n>
```

Pull request runs never receive secrets, and every job keeps read-only permissions.
