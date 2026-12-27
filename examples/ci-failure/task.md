Find out why a CI job failed. The input names the repository, the run and the job.

1. If there is a `notes` tool, search it first: many failures are known flakes.
2. Read the run and the job: `/repos/<repo>/actions/runs/<run_id>/attempts/<attempt>/jobs` gives the job ids, `job_log` the log.
3. Tell apart: the change under test is broken; a flaky test; a fault of the workflow or the base branch; the runner (disk, memory, network); a run that was cancelled or overtaken. Look at the base branch and at other recent runs of the same job before you blame a pull request.
4. When it helps, put the code into the sandbox with `get_source` and read or run it there. It has no network, so builds that download things do not work.

Blame a pull request only when the failure's reason is in its diff and the base branch passes. When you cannot tell, the cause is `unclear`.
