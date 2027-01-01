# Changelog

English | [简体中文](CHANGELOG.zh-CN.md)

Every release is also on the [GitHub releases page](https://github.com/shiqkuangsan/claude-mod-usage-statusbar/releases). Update an installed copy with `claude plugin update usage-rings@claude-mod-usage-statusbar`, then `/reload-plugins` or a new session.

## 0.10.3 (2027-01-01)

- fixed: in the `line` layout spend starts right under the context ring instead of a few pixels further in, and the band keeps the same space at the left and the right.

## 0.10.2 (2027-01-01)

the `line` layout in narrow windows and new sessions:

- fixed: with both side panels open the 7d ring wrapped alone to the left. context now keeps the left and the limits stack at the right, in line with each other; spend and speed stay on the bottom row.
- changed: a new session shows the saved 5h and 7d readings all in grey with their reset time, instead of `last reading`, so it fits on one row in a half-width window. if it is still too wide, the reset times go before a second row is used. hovering a ring still says it is the last reading.

## 0.10.1 (2026-12-29)

the fixes from upstream's 0.9.1:

- fixed: after `/clear`, or `/resume` in a running process, today's and this month's spend left out the first turn, and the theme, language, layout and other settings went back to the defaults until a new process. The band now sets itself up again for the new session.
- fixed: the cost of a turn started over whenever a subagent began.
- fixed: the forecast of an idle session drifted later by the minute. It now keeps to the rate at the last reading, and goes after 10 minutes without a response.
- fixed: time to first token stopped at the stream's opening envelope, before the model had written anything.
- fixed: spend per hour of a resumed session was spread over the time it was away. It now covers the time since the session was opened.

## 0.10.0 (2026-12-28)

- new layout `line`, the lowest one that still names everything: small rings with the percentage and the reset time beside them, and spend and speed on the same row (`ctx 35% 162k left`, `5h 14% 26m`). switch with `/rings mode line` or in `/rings settings`; beside a side panel, spend and speed move to a second row.

## 0.9.2 (2026-12-27)

- fixed: with a side panel open the tiles no longer wrap into a second, misaligned row. when they do not fit on one row in the desktop app, the rings spread over the full width and spend and speed share one small line under them (`$28.73 session · today $100.86 · mo $469.13`, speed at the right). it follows the width live; the wide layout, `minimal` and the terminal are unchanged.

## 0.9.1 (2026-12-23)

- fixed: the 5h, 7d and per-model rings of an idle session stayed at that session's own last reading. every open session now picks up the newest reading within a minute, and a session never overwrites it with an older one of its own.

## 0.9.0 (2026-11-30)

- **`/rings` lists its subcommands as you type** (terminal only: the desktop app's prompt box does not offer a mod's suggestions): as `/rings` is typed (from `/rin`), and again as a subcommand's first letters are typed after it, the typeahead shows each subcommand with what it does; once one is chosen, it lists the values it takes (`tiles`/`minimal`, the parts, the themes, the color slots), in the band's language.
- `/rings help` now lists every command by group (basics, layout and look, what the band shows, new sessions), each with what it takes and what it does in two columns, then the parts, themes and color slots. Any word `/rings` does not know answers the same list, and the hint after the command name starts with `help`.

## 0.8.0 (2026-11-25)

- **Rings answer the pointer** in the desktop app: point at a ring's colored arc and the arc lifts, thickens and glows in its color, then settles back when the pointer leaves. Only the arc reacts: the grey track, the pace tick and a grey ring (a saved reading) stay as they are. The area that picks up the pointer is wider than the arc and covers at least 8% of the ring, so a short arc is easy to hit.
- While the arc is lifted, the 5h and 7d rings show where usage stands against the pace tick: a bright line along the stretch used ahead of time, or a faint trace of the room left before the tick. The figure inside switches to what is left (`40% left`).
- Each ring's frame is a few pixels wider, to leave room for the hover; the ring itself keeps its size. VS Code draws the rings as images, so hovering does nothing there; the terminal is unchanged.

## 0.7.1 (2026-11-06)

- Fixed: ctx compacted at about 90%, as it measured against the auto-compact window, which compaction never fills. It now measures to the point where auto-compact starts, so 100% is the moment it compacts (`163k / 367k` reads 44%, not 41%). It now reads higher than the session rail and `/context`. The ring's description names the auto-compact window and the model's window.

## 0.7.0 (2026-10-29)

- The `/rings settings` pane names the installed version at its foot (`usage-rings 0.7.0`), or `usage-rings dev` for a working copy.

## 0.6.2 (2026-10-29)

- A fresh session's rings from the last saved rate-limit reading are now grey and marked `last reading`, with no pace tick or forecast, until the session's first response brings its own. That reading may come from another session signed in to another account.
- The README notes that the mod cannot tell accounts apart: sessions sharing one config folder share their totals; a separate `CLAUDE_CONFIG_DIR` per account keeps them apart.

## 0.6.1 (2026-10-27)

- The forecast (`full ~…` and its amber ring) is now off by default: the pace tick already shows a window running ahead of its time, and early in a window the forecast swung on and off. `/rings show forecast` turns it back on.
- Saved settings keep the choice they hold: a band whose settings were saved before this release still shows the forecast until `/rings hide forecast`.

## 0.6.0 (2026-10-27)

- **ctx measures to auto-compact**: the ring now reads against the auto-compact window, as the session rail and `/context` do, and its second line says how many tokens are left before compaction (`204k to compact`). The ring's description keeps the used tokens, the compaction point and the model's window.
- `/rings ctx compact|model` or the settings pane's Context select switches back to the model's whole window (`163k / 1M`). With auto-compact off, ctx measures against the model's window either way.
- The settings pane groups the parts as rings, ring details, spend and speed.

## 0.5.0 (2026-10-26)

- **Totals scope**: today and month total every session (`all`, the default) or this session alone (`session`). Switch with `/rings scope all|session` or the settings pane. The figures now say whose they are: `all: today $… · mo $…` or `session: today $… · mo $…`.
- Month totals now count a session begun this month in full, from its first message, as today already did for a session begun today; one begun earlier counts from when the mod first saw it that month. Both scopes add up the same per-session figures, so `all` is never below `session`.
- Removed the `session-today` part added in 0.4.0; the session scope shows the same figure.

## 0.4.0 (2026-10-26)

- The session's figure is marked `session`, so it reads apart from today's and this month's totals, which cover every session. A session left open for days shows its whole cost there, while today counts only this day.
- New part `session-today`, off by default: this session's own spend today. `/rings show session-today` or the settings pane turns it on.

## 0.3.2 (2026-10-26)

- Fixed: today's and this month's spend left out what a session had spent before the mod loaded in it, so after an install, an update or a reload they could read far below the sessions' own figures. A session begun today now counts from its first message, whenever the mod loaded; one begun on an earlier day counts from when the mod first saw it that day.
- Each session's figure for a day is now recorded as one total rather than added to, so a reload or a resumed session cannot count the same spend twice.
- On the day of this update, today's figure starts from the sessions' own totals; the older ledgers still count for earlier days of the month.

## 0.3.1 (2026-10-26)

- Fixed: with several sessions open, a band's today and month figures stayed where they were until that session spent again; every band now picks up the other sessions' spend within a minute.
- Fixed: two sessions spending at the same moment could overwrite each other's addition to today's and this month's totals. Each session now keeps its own figure and the band sums them. Totals recorded by 0.3.0 carry over.

## 0.3.0 (2026-10-26)

- **Per-surface default visibility**: new sessions show the band in the desktop app and hide it in the terminal; VS Code and mobile follow the desktop choice.
- `/rings default desktop|terminal on|off` changes those defaults, `/rings default` alone shows them, and the settings pane has a toggle for each.
- `/rings` still hides or shows the band in the current session, and a plugin reload keeps that choice.
- A hidden band keeps counting spend, so today's and this month's totals include every session.

## 0.2.0 (2026-10-26)

- **Layouts**: `tiles` (default), each ring with a two-line label sized to fit beside the desktop prompt box, and `minimal`, the rings and leading figures only.
- **Pace tick** on each limit ring marking how much of the window's time has gone by; in the terminal an arrow (`▲` ahead of pace, `▽` behind).
- **Forecast**: when a window's average rate would use it up before it resets, the tile says `full ~1h57m` and the ring turns amber.
- **Output speed**: live tokens per second while a response streams, exact once it ends; optional cache hits and time to first token.
- Optional per-turn and per-hour spend.
- **Settings**: `/rings settings` pane and `/rings mode | lang | show | hide | theme | color | reset` commands; every part can be switched on or off.
- **Themes** `default`, `ocean`, `grape`, `mono`, and per-slot color overrides.
- **English and Chinese** (English by default); a Chinese README.
- Fixed: the rings no longer flash when the band redraws during a response, and the speed figure redraws at most once a second.

## 0.1.0 (2026-10-26)

- First release: a band above the prompt with ring gauges for context, the 5h and 7d limits, any per-model weekly limit, and spend for the session, today and this month.
- SVG rings in the desktop app, `○ ◔ ◑ ◕ ●` glyphs in the terminal.
- `/rings` hides or shows the band.
