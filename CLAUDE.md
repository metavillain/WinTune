# WinTune: working notes for Claude

Debloats and tunes Windows 11 from templates, with per-tweak restore. Windows
PowerShell 5.1 scripts with a WPF GUI (`WinTune.ps1`, `lib/Engine.ps1`,
`lib/Gui.ps1`), a tweak catalog (`data/tweaks.psd1`), JSON templates, and a
portable `dist\WinTune.exe`. Public repo, MIT. No CI.

## This tool changes the live system

Applying or restoring writes the registry, services, scheduled tasks and
installed apps of the PC it runs on, and some tweaks turn off Defender. **Never
apply or restore on the owner's machine unless they ask for that run.** Safe
without asking: `.\WinTune.ps1 -List` and `-Apply <ids> -DryRun`, which are
read-only and need no admin.

## Do not invent design

What WinTune does is decided in `README.md`. Which tweaks exist, their risk
level, what each built-in template includes, and the wording users see are the
owner's calls: if a change needs one that the README does not settle, **stop
and ask** (`/design-question`). Record the answer as a dated **SETTLED** entry in
`docs/rules.md` (create it with the first one), then build. In particular,
Defender and SmartScreen tweaks are high risk and stay out of Base and
Aggressive.

Safe without asking: refactors, logging, build, and fixes that keep each tweak's
effect the same.

## Build only what was asked

Note ideas, including yours, in the report with what they would cost. Never
build part of an unapproved idea.

## Before you say you are done

Run what matches what you touched, and quote the result. If it failed, say so.

| If you touched | Run |
| --- | --- |
| anything | `.\WinTune.ps1 -List`: loads the engine, catalog and templates; a syntax error in any of them fails here |
| a tweak | also `.\WinTune.ps1 -Apply <id> -DryRun` and read what it would change |
| `data/tweaks.psd1` or `templates/` | also the catalog check below |
| `lib/`, `data/`, `templates/` or `assets/wintune.ico` | rebuild the committed exe: `.\Build-Exe.ps1` |
| `lib/Gui.ps1` | open the GUI and look at it, in light and dark mode |

The catalog check prints nothing when every tweak id is unique and every
template names only ids that exist:

```powershell
$c = (Import-PowerShellDataFile .\data\tweaks.psd1).Tweaks.Id
$c | Group-Object | Where-Object Count -gt 1
Get-ChildItem .\templates\*.json | ForEach-Object { (Get-Content $_ -Raw | ConvertFrom-Json).tweaks | Where-Object { $_ -notin $c } }
```

There are no automated tests, and a real apply needs a disposable Windows 11
machine or VM. Say what was only dry-run.

## Report, then stop

Say what works now, the decisions worth surfacing, what you left out and why,
and what is next. Then let the owner steer. Commit only when asked.

## Invariants: breaking these loses users' ability to undo, silently

1. **A tweak id is permanent.** It is stored in users' `state.json` restore
   records, their own templates and exported deploy scripts. Add freely; never
   rename or reuse one.
2. **Original values are recorded only the first time a tweak is applied**
   (`Invoke-Tweak` in `lib/Engine.ps1`). Re-applying must never overwrite them,
   or Restore puts back WinTune's own values.
3. **A tweak with `Apply` but no `Revert` is one-way.** `Test-Reversible` flags
   it and Restore skips it. Give every new tweak a `Revert`, or say plainly that
   it is one-way.
4. **The exe carries its own copy of everything.** `Build-Exe.ps1` embeds
   `data\tweaks.psd1`, the four built-in templates by name, the engine, the GUI
   and the icon. Rebuild after changing any of them, and add a new built-in
   template to `Build-Exe.ps1` too, or the exe silently lacks it.
5. **No `Write-Host` in code the GUI runs.** In the GUI and the exe each line
   becomes a message box; log through `Write-Log`.
6. **A protected setting is logged, never failed silently.** When Windows
   blocks a change (UCPD, Tamper Protection), `Set-RegValue` logs that it "is
   protected by Windows on this build and was not changed" and moves on.

## Conventions

- Windows PowerShell 5.1: the Appx cmdlets need it, and `WinTune.ps1`
  relaunches itself under `powershell.exe` from PowerShell 7.
- Tweak fields are documented at the top of `data/tweaks.psd1`.
- User data lives in `%ProgramData%\WinTune` (state, logs, custom tweaks and
  templates), never in the repo.
