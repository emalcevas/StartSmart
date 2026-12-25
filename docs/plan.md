# Morning OS plan

This is the public version of the project plan. It leaves out the VPN profile, server names, network addresses and local user paths, because this repository is public. Those values belong in `config.toml` on the PC, which Git ignores.

## Next step

Before any Phase 1 work, confirm that Windows Task Scheduler can run a script at logon:

1. Create `C:\MorningOS` and check that it can be read and written.
2. Create a temporary `MorningOS_Test` task that runs a small Python script.
3. Log on, then check the log the script wrote.
4. Remove the temporary task, script and log.

The test must not enable auto-login or change unrelated Windows settings.

## Morning sequence

1. The BIOS alarm wakes the PC and Windows starts.
2. The user logs in by hand. Auto-login stays disabled.
3. Task Scheduler starts Morning OS 45 seconds after logon.
4. Morning OS checks whether today is a working day, before anything else.
5. On a working day it connects the VPN, checks the remote PC, opens Remote Desktop, prepares music, then collects and reads the briefing.

## Working days

The first matching rule wins:

1. Dates in `working_days`: work.
2. Dates in `days_off`: no work.
3. Personal vacation: no work.
4. Lithuanian public holidays: no work.
5. Weekends: no work.
6. Any other day: work.

All dates use the `Europe/Vilnius` timezone. If an external calendar is enabled but cannot be read, the work environment does not start.

## Modules

| Module | Behaviour |
|---|---|
| VPN | Connects an existing OpenVPN GUI profile. Never changes its certificates, keys or encryption settings. |
| Remote PC | Checks the Remote Desktop port every 2 seconds for up to 90 seconds, then opens a fullscreen session. If the PC does not answer, logs the error and follows the configured failure policy. |
| Calendar | Reads today and tomorrow from Google Calendar or Microsoft Graph through one shared interface. Never invents events. |
| Weather | Uses Open-Meteo, for Kaunas by default. Never presents old data as current. |
| News | Reads RSS feeds, removes duplicates and picks up to 8 stories: 60% world, 20% technology and business, 20% Lithuania. No AI summaries. |
| Music | Opens a random approved YouTube link in the default browser and avoids the previous day's choice. |
| Speech | Speaks Lithuanian and English with a free local voice. Never reads Lithuanian text with an English voice. Speech and music never play together. |

Every network request has a timeout, and every module handles its own errors.

## Structure

Folders are added when the phase that needs them starts.

```text
main.py
config.example.toml     template, committed
config.toml             real settings, ignored by Git
requirements.txt
core/                   orchestrator, config, logger, working-day check
modules/                vpn, remote, audio, news, weather, personal_calendar, tts
scripts/                install_task.ps1, uninstall_task.ps1
tests/
docs/
data/  logs/            created while running, ignored by Git
```

Use the Python standard library where practical, and justify each added dependency.

## Phases

| Phase | Content |
|---|---|
| 0 | Repository audit and cleanup |
| 1 | Config, logging, orchestrator, working-day check, Task Scheduler scripts, single-instance protection |
| 2 | VPN and remote PC checks |
| 3 | Fullscreen Remote Desktop |
| 4 | Briefing: greeting, calendar, weather |
| 5 | Music |
| 6 | News |
| 7 | Speech |
| 8 | Speech and music coordination |
| 9 | End-to-end testing |

A phase is done when its tests pass, its behaviour has been checked on the real PC, and the documentation is up to date.

## Security

- Never commit passwords, tokens, private keys, certificates or VPN files.
- Keep OAuth tokens in secure Windows storage.
- Keep sensitive values out of the logs.
- Run without administrator rights unless a step truly needs them.

## Open questions

- Is an offline neural voice such as Piper acceptable under the "no AI while running" rule?
- Should the app run only once a day, even after a second logon?
- Should there be a briefing on days off?
- Should the 45-second delay be set in Task Scheduler or in the config file? Setting both would delay the start twice.
