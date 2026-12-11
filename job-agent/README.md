# Job Hunter (Claude Managed Agent)

Runs every day at 6:47am ET. Finds NYC manager-level media and entertainment roles (product management and content marketing), writes `shortlist.md`, and prepares an application packet for each strong fit. It never submits anything.

## Setup (run in your own terminal, from this folder)

```sh
ant auth login   # or set ANTHROPIC_API_KEY

# 1. Upload the resumes, note the file_... ids
ant beta:files upload --file resumes/master-pm.docx
ant beta:files upload --file resumes/master-content.pdf

# 2. Create agent, environment and memory store
ant apply --dry-run -v agents/job-hunter.md environments/job-hunter.yaml memory_stores/job-seen.yaml
ant apply agents/job-hunter.md environments/job-hunter.yaml memory_stores/job-seen.yaml

# 3. Put the ids into deployments/job-hunter-daily.md:
#    FILE_ID_PM_RESUME, FILE_ID_CONTENT_RESUME from step 1,
#    MEMSTORE_ID from claude-lock.json (.resources["./memory_stores/job-seen.yaml"].id)

# 4. Create the daily deployment
ant apply --dry-run -v deployments/job-hunter-daily.md
ant apply deployments/job-hunter-daily.md
```

Test now without waiting for 6:47: run the deployment manually (`POST /v1/deployments/{id}/run`, id in `claude-lock.json`), then open the session in the Console and read `/mnt/session/outputs/`.

Commit `claude-lock.json` after the applies.

## Notes

- Spend cap: $10 per run while measuring (lower it to ~1.5x your heaviest run once you have a few) (`budget` in the deployment). A run that hits it pauses; raise it if shortlists come back thin.
- `allowed_hosts` in `environments/job-hunter.yaml` limits which sites the agent can read. If a run reports blocked hosts, add them and re-apply.
- Edit `agents/job-hunter.md` to change targets, then `ant apply` again.
