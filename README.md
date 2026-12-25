# StartSmart: Morning OS

Morning OS is a local Windows app that gets the computer ready for work each morning and reads out a short briefing in Lithuanian.

**Status:** planning. There is no app code yet. The next step is the Task Scheduler test described in [the plan](docs/plan.md#next-step).

## What it will do

After you log in to Windows, Morning OS checks whether today is a working day. If it is, it will:

1. Connect the VPN.
2. Wait for the remote PC to answer, then open it in fullscreen Remote Desktop.
3. Prepare the day's music.
4. Read a briefing aloud: date, calendar, weather and news.

On days off it does not start the work environment.

## Principles

- It runs locally on Windows, with no paid services.
- It uses no AI models or AI APIs while running. AI may help with development only.
- One failing part, such as the weather service, does not stop the others. The exception is an enabled calendar used for the working-day check: if it cannot be read, the work environment does not start.
- Personal settings and secrets stay out of this repository, which is public.

## Documentation

- [Plan](docs/plan.md): behaviour, structure, phases and open questions.
- [Git workflow](docs/git-workflow.md): how changes are made, released and undone.

## Requirements

Windows 11 and Python 3.11 or newer (64-bit). Setup instructions will be added with Phase 1.
