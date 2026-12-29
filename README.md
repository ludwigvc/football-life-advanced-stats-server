# Advanced Stats Server

**Live advanced statistics, a native pause-menu page and competition-themed overlays for SP Football Life.**

Release **v1.2.1** · [download](https://github.com/ludwigvc/football-life-advanced-stats-server/releases/latest)

Advanced Stats Server captures match events through Sider, calculates team and player metrics, and displays them in a dedicated **Advanced Stats** page. Automatic ReShade graphics bring xGoals and full-match Momentum into the broadcast presentation.

## Features

- A separate native **Advanced Stats** page, accessible with **L1/R1** from the pause-menu statistics pages.
- Live team metrics and a comparison of each team's top recorded On-Ball Value player.
- Player names and minifaces loaded from the game's resources, with the native formation-screen placeholder when a portrait is unavailable.
- Full-match Momentum, including dangerous attacking actions as well as shots.
- Competition-inspired overlays, active game fonts and locally generated team crests.
- JSON/JSONL match archives and a versioned Lua interface for other mods.
- **96 native layout templates**, including stock FL27/FL26 menus and the indexed custom menu skins.

The standard Team Stats and half-time/full-time shot rows remain unchanged. Advanced metrics have their own page.

## Statistics

| Metric | What it represents |
| --- | --- |
| **xGoals** | Position-based scoring probability, using distance and angle. Penalties are included. |
| **xGoals on Target** | An experimental FL estimate using xGoals and available lateral shot placement. |
| **xT** | Spatial threat changes from successful passes and completed carries. |
| **Passes Per Defensive Action** | Opponent passes divided by eligible defensive actions in the pressing zone. |
| **Field Tilt** | Each team's share of eligible successful final-third passing. |
| **Progressive Passes** | Passes meeting the model's distance-to-goal progression thresholds. |
| **Progressive Carries** | Completed progressive carries inferred between captured player events. |
| **Match Momentum** | A custom attacking-pressure index covering the match from kickoff to the current minute. |
| **On-Ball Value** | An experimental estimate of how captured actions change a team's scoring/conceding prospects. |

**These are independent FL models, not reproductions of proprietary provider statistics.** In particular, xGoals on Target uses lateral placement without measured shot height or goalkeeper positioning. Model reports and acknowledgements are included in the package.

### Why does a statistic show N/A?

`N/A` means that a value cannot currently be calculated reliably. It is different from zero.

- **PPDA:** no eligible defensive actions means a zero denominator.
- **Field Tilt:** neither team has recorded eligible final-third passing yet.
- **xGoals on Target:** a recorded on-target attempt has no valid placement information. A team with no on-target attempts has a known total of `0.00`.
- **On-Ball Value:** no eligible player contribution is available, or capture is incomplete.

Late attachment, missing capture channels or event-buffer overflow can also make totals unavailable. Check the module status and exported quality flags.

## Compatibility and requirements

| Component | Status |
| --- | --- |
| **Football Life 2027** | Primary development and in-game testing platform. |
| **Football Life 2026** | **Experimental.** Static executable checks and offline native tests passed on the inspected build. Installation has been verified; live match validation is pending. |
| **Sider** | Required. |
| **ReShade with add-on support** | Required for the broadcast graphics and the no-MenuServer Momentum fallback. Tested with ReShade 6.8 and 6.9. |
| **MenuServer / Font Server** | Supported integrations; not bundled. |
| **CommonLib** | Used when available for same-league exhibition theme detection. Not bundled. |

Other executable builds and future custom menu layouts have not been verified. See [compatibility notes](SiderAddons/content/fl_xg/COMPATIBILITY.txt) for the inspected FL26 build.

## Installation

1. **Close the game and Sider.**
2. Download and extract the complete release package.
3. Run **`INSTALL.cmd`** and select the game folder containing `FL_2027.exe` or `FL_2026.exe`.
4. Launch the game through Sider.
5. Allow the initial crest preparation to finish. Open the Sider overlay and select **Advanced Stats Server** to check its status.

You can also pass the game folder directly:

```bat
INSTALL.cmd "D:\Games\Football Life"
```

The installer registers the Lua modules in the correct order, copies the required assets and enables `FLXGOverlay@FLXG.fx` in the configured ReShade preset. Existing configuration values, edited overlay backgrounds and theme palettes are preserved.

Backups of overwritten files are stored in:

```text
SiderAddons/content/fl_xg/backup/release-<timestamp>/
```

**Restart the game and Sider after every update. Do not hot-reload the native hooks.** Updates replace the earlier `fl_xg` beta; keep the technical filenames and avoid duplicate module entries.

### Manual installation

| Package path | Game destination |
| --- | --- |
| `SiderAddons/modules/` | `SiderAddons/modules/` |
| `SiderAddons/content/` | `SiderAddons/content/` |
| `Reshade/shaders/` | `reshade-shaders/Shaders/` |
| `Reshade/textures/` | `reshade-textures/` |
| `Reshade/fl_xg.addon64` | Game root |

Register the helper **before** the main module in `SiderAddons/sider.ini`:

```ini
lua.module = "fl_xg_assets.lua"
lua.module = "fl_xg.lua"
```

Enable `FLXGOverlay@FLXG.fx` in the active ReShade preset. No separate `livecpk` folder is required by this mod.

## Match graphics

| Match minute | Automatic graphic |
| --- | --- |
| **25'** | xGoals |
| **40'** | Match Momentum |
| **60'** | xGoals |
| **75'** | Match Momentum |

Each graphic lasts **10 real seconds**. Pause and replay time do not consume that window. The default position is the lower-left corner; coordinates use a 2560×1440 reference and scale proportionally.

Momentum retains the full match history. Dangerous passes, carries, entries and high recoveries can contribute even when neither team has taken a shot. These contributions do not increase xGoals.

### Pause-menu presentation

- **With MenuServer:** Advanced Stats uses the native Momentum graph with small team crests. The ReShade pause-menu fallback stays hidden.
- **Without MenuServer:** ReShade Momentum appears only in **Advanced Stats**, with the native graph hidden to avoid duplicates.

## Configuration and artwork

Settings are stored in `SiderAddons/content/fl_xg/config.ini`.

| Setting | Purpose |
| --- | --- |
| `enabled` | Enable or hide match graphics. |
| `panel_x`, `panel_y`, `panel_scale` | Broadcast position and scale. A negative Y anchors the panel to the bottom. |
| `display_seconds` | Duration of each scheduled graphic. |
| `font_scale` | Broadcast text size. |
| `momentum_width` | Broadcast Momentum panel width. |
| `advanced_statistics` | Enable the separate native page on the next game start. |
| `pause_momentum` | Enable the no-MenuServer Advanced Stats fallback. |
| `data_export`, `data_event_log` | Enable match snapshots and the accepted-event journal. |
| `data_interval_seconds` | Snapshot interval; default: 2 seconds. |

Default Sider controls: **Space** opens the overlay and **1** cycles modules. In the module's Sider page, **F8** toggles graphics, **F9** cycles theme previews and **0** closes the preview. Preview graphics are labelled **SAMPLE**.

Editable broadcast artwork lives in:

```text
reshade-textures/FLXG/
├── themes.ini
└── themes/<competition>/
    ├── xg.png        # RGBA, 768 × 160
    └── momentum.png  # RGBA, 520 × 150
```

Keep PNG dimensions and transparency when editing. Values, fonts, crests and graphs are dynamic. These images control ReShade backgrounds, not native menu geometry.

Generated crest packs, player portraits and commercial fonts are not bundled. Assets are resolved locally from the installed game and supported Sider overrides.

## Master League and data access

The official-match collection pipeline also covers Master League matches. **Original ML saves are not modified.**

```text
SiderAddons/content/fl_xg/data/
├── latest.json
└── matches/
    ├── <match_id>.json
    └── <match_id>.events.jsonl
```

Other Sider modules can read detached snapshots through API **v1.0.0**:

```lua
local api = ctx.advanced_stats
if api and api.api_version == "1.0.0" then
    local snapshot = api.get_snapshot()
    if snapshot then
        -- Read snapshot.teams, snapshot.players and snapshot.quality.
    end
end
```

Automatic career-slot, season and fixture-round detection is not implemented. Consumers can supply career metadata, or users can configure `data_mode` and `career_id` manually. A closed context is not proof of a completed fixture; check quality flags and reconcile with the actual fixture before aggregating career statistics.

See the [data API documentation](SiderAddons/content/fl_xg/DATA_API.md), [snapshot schema](SiderAddons/content/fl_xg/schemas/snapshot.schema.json) and [integration examples](SiderAddons/content/fl_xg/examples/).

## What's new in v1.2.1

A stability update. Statistics, models, themes and menus work as in 1.2.

- **Crash fix.** A crash during the 75' broadcast was traced to a bug in the LuaJIT compiler used by Sider. The mod now runs its code in the LuaJIT interpreter, and drawing was rewritten so the graphics stay fast without it.
- **Protected overlay memory.** The broadcast image lives in its own guarded memory block; every write is checked before it happens.
- **Fewer stutters.** Match files are written in the pause menu, at the end, or when the clock has stopped for 8 seconds, not while the ball is in play. Graphics are redrawn only while they are on screen.
- **Crest and result restoration after Advanced Stats.** The mod follows the page the game actually selects, applies On-Ball Value portraits only on Advanced Stats and asks the game to reload the team crests and result when you leave it.

**Updating from 1.2 or older:** run the new package's `INSTALL.cmd` over the same game folder. It replaces the mod files, backs up what it overwrites, keeps your settings and edited artwork, and adds the two new anti-stutter options to your `config.ini`. Restart the game and Sider completely. Full list in `CHANGELOG.md` inside the package.

### Known limits — reports wanted

- **Team crests, names and result after leaving Advanced Stats.** On some menus the On-Ball Value portraits could stay in place of the crests, or the result could disappear. 1.2.1 rewrites this restoration, but it has not been confirmed visually on every menu skin.
- **Optimized Realism 3.5 menus.** In a test on 29 December 2026 with this menu pack, the half-time Advanced Stats page showed only the On-Ball Value header (player names), without the statistics. Being investigated; reports with other menu packs are welcome.
- FL26 support is experimental. Sider 7.3.3 is the tested version on FL27.
- Running in the interpreter costs about 0.14 ms per frame on average in game, with short one-off peaks (about 10–20 ms) when a broadcast starts and in menus.

## What's new in v1.1

- Stable collection between transient native registry publications.
- Kickoff capture before Sider's score-clock becomes available.
- Saved-shot xGoals on Target handling using a guarded pre-save trajectory segment.
- Native OBV comparison with normal text proportions and skin-derived positioning.
- Stock FL27/FL26 menu templates and an installer accepting both executable names.
- Persistent match archives, stable player identities and a documented Lua API.

## Reporting an issue

Please include the game/update version, mod build, competition, active menu pack, match minute and a screenshot. Attach:

```text
SiderAddons/content/fl_xg/fl_xg.log
```

For capture issues, include the relevant match JSON and describe the actual shots/events you observed. If graphics are missing, also check that Sider loaded both modules and that the ReShade effect and add-on are enabled.

## Credits

Thanks to the Football Life modding community and the authors of Sider, ReShade, Font Server, CommonLib and MenuServer. Model data and native file-format research are acknowledged in [Sources and credits](SiderAddons/content/fl_xg/SOURCES.md).

Competition graphics are original interpretations inspired by their identities; they are not official broadcast graphics.
