# GitHub Actions behavior tests

## Queue limit test

Question: does the time a run spends pending in a concurrency group with
`queue: max` count toward the 24 hour limit for queued self-hosted jobs?

`.github/workflows/queue-limit.yml` has one job that asks for a self-hosted
runner label no runner has, so it only waits and costs nothing.

1. Start run A, then right after it run B:

   ```sh
   gh workflow run queue-limit.yml -f role=A
   gh workflow run queue-limit.yml -f role=B
   ```

   Check that A's job is queued (waiting for a runner) and B is pending
   (waiting for the concurrency group):

   ```sh
   gh run list --workflow queue-limit.yml --json databaseId,displayTitle,status,createdAt
   ```

2. About 2 hours later, cancel A. B then gets the group and its job starts
   waiting for the missing runner:

   ```sh
   gh run cancel <A's run id>
   ```

3. Read B's times 24 hours after B was started, and again about 2 hours later:

   ```sh
   gh run view <B's run id> --json status,conclusion,createdAt,updatedAt
   gh api repos/{owner}/{repo}/actions/runs/<B's run id>/jobs --jq '.jobs[] | {status, conclusion, created_at, started_at, completed_at}'
   ```

Result:

- B cancelled about 24 hours after it was started: time pending in the
  concurrency group counts toward the limit.
- B cancelled about 24 hours after A was cancelled: it doesn't count.
