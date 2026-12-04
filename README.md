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

## Mock batch

`.github/workflows/mock-*.yml` mirror the structure of a multi-track release
batch with jobs that only wait: the same nesting of reusable workflows,
matrices, `max-parallel`, `needs`/`if` conditions and concurrency groups.

- `mock-batch.yml` plans the tracks and calls `mock-track.yml` once per track
  (a matrix), then a summary.
- `mock-track.yml` runs a check, then the draft (`mock-draft.yml`) and, after
  it, the builds and their checks.
- "slow" builds (`mock-slow-build.yml`) share one machine: every track's slow
  builds and slow checks line up in the concurrency group
  `mock-runner-slow-runner`, and each track runs its slow arches one after the
  other (`max-parallel: 1`).
- "parallel" builds (`mock-parallel-build.yml`) each get their own machine and
  run at once. Linux builds (`mock-linux-build.yml`) too.

Everything runs on GitHub-hosted runners, which are free for public repos.

The `fail` input makes one job fail on the first attempt only, given as
`track:job` (`check`, `draft`, `linux-x64`, `slow-arm64`, `parallel-x64`,
`check-slow-x64` and so on), so a rerun of the failed jobs succeeds.

### Rerun test

1. Start a batch with a failing slow build:

   ```sh
   gh workflow run mock-batch.yml -f fail=2:slow-x64
   ```

2. When the run has finished, open it in the browser and click "Re-run failed
   jobs". The dialog lists every job it will rerun.
3. Compare the jobs of attempt 2 with those of attempt 1:

   ```sh
   gh api repos/{owner}/{repo}/actions/runs/<run id>/attempts/2/jobs --paginate --jq '.jobs[] | "\(.status) \(.conclusion) \(.name)"'
   ```

Expected if reruns only repeat the failed job and what depends on it: track 2's
slow x64 build and its slow checks. Anything from other tracks means the rerun
reaches across the track matrix.

`rerun_wait` makes a slow build wait that many seconds longer when it runs again
in a rerun. A rerun keeps the run's inputs, so set it when starting the batch:

```sh
gh workflow run mock-batch.yml -f fail=2:slow-x64 -f rerun_wait=1800
```

## Chain test

Question: does a job with `if: always()` still run when its run is cancelled,
so a chain of runs keeps going after a failed, timed-out or cancelled build?

`.github/workflows/mock-chain.yml` builds the first track in `order`, then its
`next` job (`if: always()`) starts the run for the rest of `order`. `mode` sets
how the first run builds: `ok`, `fail`, `hang` (a 2 minute step timeout stops
it) or `stuck` (waits 30 minutes, to cancel by hand). Later runs always use ok.

```sh
gh workflow run mock-chain.yml -f order=1,2 -f mode=ok
gh workflow run mock-chain.yml -f order=1,2 -f mode=fail
gh workflow run mock-chain.yml -f order=1,2 -f mode=hang
gh workflow run mock-chain.yml -f order=1,2 -f mode=stuck   # then: gh run cancel <run id>
gh workflow run mock-chain.yml -f order=1,2 -f mode=stuck   # then: gh run cancel --force <run id>
```

Expected from GitHub's docs: the run for track 2 starts in every case except
the forced cancel.
