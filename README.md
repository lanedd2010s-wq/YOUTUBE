# Jarvis Cloud (private)

Shared state store that lets Jarvis OS keep working when the owner's Windows PC is off, then sync back to the local Obsidian vault. PRIVATE repository only.

## Who writes what (conflicts avoided by design)
| Folder | Written by | Contents |
|---|---|---|
| `context/` | local PC only | exported operating context (standing orders, ledgers, HQ, agent directory, creative notes, JIOS summary, published videos) |
| `queue/` | local PC only | `cloud_ok` task JSON files exported from the local JIOS queue |
| `inbox/` | cloud agents only | `research/`, `reports/`, `improvement/`, `monitor/`; files `YYYY-MM-DD-<slug>.md` with frontmatter `source: cloud`, `agent`, `created` |
| `routines/` | local PC | the prompt text for each cloud scheduled task |

Cloud results return only through `inbox/`. The local sync imports each inbox file once into the vault folder `Jarvis\Cloud Inbox\<subfolder>\` (never overwrites; name clashes get -2, -3).

## What NEVER goes in this repo
Passwords, API keys, tokens, OAuth secrets, cookies, `config.json`, `.env*`, the owner's email address, videos, audio, images, `.blend` files, anything not meant for a private ops log. The sync script scans every commit for secret patterns and aborts if one matches. `.gitignore` blocks media and key files.

## Local sync
`C:\Users\Owner\.claude\scripts\jarvis-cloud-sync.ps1` (add `-DryRun` to preview). Order: pull (only if remote `origin` exists), import, export, secret scan, commit, push (only if `origin`). Network steps retry 3 times with backoff. On a pull conflict it aborts the rebase, backs the repo up to `C:\Users\Owner\.claude\backups\2026-12-18-jios-os\cloud\conflict-<time>`, logs a Failure Registry incident, and stops.

## Scheduling (NOT registered yet; enable only after `origin` exists)
Run in an elevated-not-required PowerShell as the owner:
```powershell
$a  = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File "C:\Users\Owner\.claude\scripts\jarvis-cloud-sync.ps1"'
$t1 = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$t2 = New-ScheduledTaskTrigger -Once -At (Get-Date).Date -RepetitionInterval (New-TimeSpan -Hours 1)
$s  = New-ScheduledTaskSettingsSet -StartWhenAvailable -MultipleInstances IgnoreNew -ExecutionTimeLimit (New-TimeSpan -Minutes 10)
Register-ScheduledTask -TaskName 'Jarvis Cloud Sync' -Action $a -Trigger @($t1,$t2) -Settings $s -Description 'Hourly + at-logon sync of the Jarvis Cloud repo'
```
Remove with `Unregister-ScheduledTask -TaskName 'Jarvis Cloud Sync' -Confirm:$false`.

## Cloud routines
Prompts live in `routines/*.md`. Schedule times are the owner's LOCAL time; convert to UTC if the scheduler asks: daily-research-sweep 07:00, daily-public-channel-check 08:00, daily-monitor-digest 08:30, weekly-improver-report Monday 09:00.

Full operations guide: vault note `Jarvis\Cloud Operations.md`.