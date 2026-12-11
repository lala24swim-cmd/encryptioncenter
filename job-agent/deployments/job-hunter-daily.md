---
name: Job Hunter daily
agent: ../agents/job-hunter.md
environment_id: ../environments/job-hunter.yaml
async_tools: {type: enabled}
schedule:
  type: cron
  expression: "47 6 * * *"
  timezone: America/New_York
budget:
  type: limit
  max_list_cost: {amount: "1000", currency: USD}
resources:
  - {type: file, file_id: FILE_ID_PM_RESUME, mount_path: /master-pm.docx}
  - {type: file, file_id: FILE_ID_CONTENT_RESUME, mount_path: /master-content.pdf}
  - type: memory_store
    memory_store_id: MEMSTORE_ID
    access: read_write
    instructions: Postings already reported. Read seen.json before searching and update it at the end of the run.
---

Run today's job search for Lauren per your instructions. Write the shortlist and any packets to /mnt/session/outputs/.
