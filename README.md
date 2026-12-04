# EverFlow

EverFlow is a small session flow helper for keeping a local desktop session awake during long-running work.

It runs quietly from a terminal, waits for a period of inactivity, then keeps the session from settling into idle. When you return and use the machine again, it pauses automatically and waits for the next idle window.

## Run

With Node/npm installed:

```bash
npx everactive
```

With scrolling and clicking as well as mouse movement:

```bash
npx everactive --activity=all
```

Only during working hours, with a lunch break from 13:00 to 14:00:

```bash
npx everactive --activeHours=9-13,14-17
```

Minimal terminal output:

```bash
npx everactive --activeHours=9-13,14-17 --silent
```

Keep activity scoped to VS Code:

```bash
npx everactive --activeHours=9-13,14-17 --targetApp=vscode
```

Or run the Python file directly:

```bash
python3 everflow_headless.py
```

```bash
python3 everflow_headless.py --autoPause=18:00 --autoResume
```

## Stop

Press `Ctrl+C` in the terminal, close the terminal, or terminate the process.

## Platform Notes

### macOS

macOS requires Accessibility permission for the terminal app that runs the script:

System Settings -> Privacy & Security -> Accessibility

Enable Terminal, iTerm, or whichever terminal you use.

### Windows

Run from Command Prompt, PowerShell, or Windows Terminal:

```powershell
python everflow_headless.py
```

No Python packages are required. If the script is not able to affect the current desktop session, run the terminal normally in the same user session as the display you want to keep active.

## Notes

- Supports macOS and Windows.
- No Python packages are required.
- Defaults to the centered third of the main display.
- Auto-starts after 3 minutes of inactivity.
- Optional `--activeHours=9-13,14-17` only runs inside those local time ranges and resumes automatically at each start time, every day. Gaps between ranges are breaks. Times accept `9`, `9am`, `9:30`, `13:00`, `1pm`, or `1330`.
- Each active-hours start and end time shifts randomly by up to +/-5 minutes per day; adjust with `--jitterMinutes=N`, or `--jitterMinutes=0` for exact times. (The older `--autoPause` keeps its +/-10 minute default.)
- The older `--autoPause=18:00`, `--autoResume`, and `--lunchPause=13:00-14:00` flags still work, but can't be combined with `--activeHours`.
- Optional `--targetApp=vscode` checks/focuses VS Code at startup, returns to the terminal, maximizes VS Code on Windows before activity, and pauses later if VS Code cannot be focused.
- Optional `--activity` sets what the activity does: `move` (mouse movement only; default), `move+scroll` (no clicks), or `all` (move, scroll, click).
- Optional `--silent` hides operational logs after a short startup animation.

## Releasing

Bump `version` in `package.json` and push to `main`. The `Publish to npm` GitHub Actions workflow checks the script on macOS and publishes the new version to npm via trusted publishing (OIDC); pushes that don't change the version publish nothing.
