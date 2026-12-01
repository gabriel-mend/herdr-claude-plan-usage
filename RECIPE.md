# Claude Plan Usage

A small sidebar section titled "Plan usage" showing your Claude plan's rate limits: one line each for the 5-hour and 7-day windows, with a bar, the percentage used and the time left until reset. Claude Pro/Max only. (`preview.png` is an illustration with sample data.)

![Claude Plan Usage](preview.png)

## What you see

- Background `chrome`, a 1px top border (`border`), base text 13px.
- Header, 41px (16px left, 10px right, 14px top, 5px bottom padding): "Plan usage" at 11.5px medium in `dim`; at the right a 26px button, radius 6, with a 14px chevron.
- 16px side padding. Each line is 20px with 9px gaps: label `5h` or `7d` (18px wide, 11px `muted`), a flexible 3px bar on a `border` track, then 11px `dim` text such as `38%  ·  2h 14m`.
- Bar color: `done` under 60%, `blocked` from 60%, `working` from 85%.
- Time left reads as `3d 6h`, `2h 14m` or `14m`.
- A window with no current data is left out. With neither: "Waiting for a Claude response…". Errors appear below in `working`.

## How it behaves

- Agent status (working, blocked, done, idle) does not change this section. Values update when a Claude session gets a response and its status line runs; the mod re-reads them every 4s.
- It shows the active profile from `~/.claude/state/herdr-accounts.json`, or the main one if that file is absent.
- The chevron shrinks the mod's own layout block to 42px (header only). Clicking again restores the saved size. It is hidden when the mod is not a layout block. Nothing else is clickable.

## Built from

- A personal layout block: `{ "id": "claude-plan-usage", "type": "block", "size": { "px": 96 }, "min": 42, "content": { "mod": "claude-plan-usage" } }`. No props, no keys.
- `mods/claude-plan-usage/`: `main.js`, `mod.json` (`"place": "none"`), `usage.py`, `common.py`, `herdr-usage-statusline.py`. Uses the shipped chevron icons in `mods/workspace-chrome/`.
- **Setup, ask the person first:** copy `herdr-usage-statusline.py` to `~/.claude/hooks/`, and add to `~/.claude/settings.json`: `"statusLine": { "type": "command", "command": "python3 ~/.claude/hooks/herdr-usage-statusline.py" }`. If they already have a `statusLine`, don't replace it without asking.
- `herdr`: `exec`, `theme`, `appHome`, `checking`, `layout`, `shared`, `setShared`, `run`. Command: `layout.resize`. Shared key: `claude-plan-usage.size`.
- **Runs programs:** `python3 usage.py` every 4s. Claude Code runs the status line script.
- **Files outside its folder:** reads `~/.claude/state/herdr-accounts.json` and `<profile>/state/herdr-usage.json`. The status line script writes the latter from the `rate_limits` Claude Code gives it, using `CLAUDE_CONFIG_DIR` when set. No network requests.

## Watch out

- Without the status line setup the section stays on "Waiting for a Claude response…".
- The script prints nothing, so as a status line it shows no text.
- Windows whose reset time has passed are dropped until new data arrives.
- Needs `python3`. The layout block needs `"min": 42`. Shipped layouts are read-only: clone one first.
- If the folder is renamed, update `MOD` and the `mods/claude-plan-usage/` path in `main.js`.

## Done when

- `herdr-app check` passes on `mods/claude-plan-usage`.
- After the setup and one Claude response, `~/.claude/state/herdr-usage.json` exists and the bars match it.
- The chevron leaves only the header, and a second click restores the height.
