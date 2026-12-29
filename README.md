# ESP Script — Mobile Optimized

A Roblox ESP script that actually runs on phones. Boxes, HP bars, tracers, back alerts, aimbot — all of it, but with the heavy stuff cut out so your FPS doesn't tank. Six languages, per-place and global config saving, rebindable hotkeys, and an anti-AFK that doesn't scream "bot" to the server.

I built this because most ESP scripts I tried either looked great on a PC and died on mobile, or worked on mobile but looked like a PowerPoint presentation. This one tries to be both.

## What it does

### ESP
- **Boxes** around players — thickness, transparency, width ratio all adjustable
- **HP bar** above the box, color-coded (green → yellow → red)
- **Name + HP** text (`Name / HP / MaxHP`)
- **Distance** readout — either from the camera or from your own character, your choice
- **Visibility colors** — visible vs. hidden players get different colors
- **Team Color ESP** — tint everything by team color
- **Highlight** (PC only) — the `Instance.new("Highlight")` kind
- **Visibility check** via raycast, head-only by default (toggle for full-body)
- Filters for dead players and teammates

### Tracers
- Lines from the bottom of the screen (or center) to each target
- Adjustable thickness, transparency, color follows visibility
- Auto-hides when the target is off-screen or beyond max distance

### Back Alert
- Circular markers around the screen edge for players behind you
- Size, stroke thickness, and ellipse radius (X/Y) are all tweakable
- Color follows visibility or team color

### Aimbot
- Smooth camera lerp — `Smoothness` and `Prediction` sliders
- **Head or body** target (R15 `UpperTorso`, R6 `Torso`, fallback to `HumanoidRootPart`)
- FOV circle drawn on screen when active
- **Visible Only** — only lock onto players you can actually see
- **Team Check** — ignore teammates
- Scan throttling: 12.5Hz on mobile, 25Hz on PC

### UI
- Dark theme, configurable accent and background colors
- Eight tabs: Visual, Player Info, Tracers, Alert, Aim, Colors, Settings, Language
- Circular HSV color picker plus RGB/HEX input fields
- Toggles, sliders, rebindable hotkeys
- Draggable and resizable window (content clips properly when resized)
- Mobile buttons: `≡` for the menu, `AIM` to toggle aimbot
- FPS counter in the corner

### Performance
- Auto-detects mobile (`IS_MOBILE`)
- **Force Mobile Optimization** toggle (PC only) — applies all the mobile limits on PC too, without touching your saved config
- Adaptive ESP render rate: 5–10Hz on mobile, 15–30Hz on PC (scales with player count)
- 18-target cap on mobile (nearest players only)
- Staggered raycast: 1 visibility check per frame on mobile, 4 on PC
- Single `Drawing.Text` per player on mobile (name + HP + distance combined)
- Dirty-check and pixel rounding for all Drawing properties
- Cached screen center, throttled aimbot scanning
- Highlight and tracers are disabled in mobile mode

### Extras
- **Six languages**: English, Русский, Español, Français, Deutsch, Português
- **Config saving** to `.∆/.setting_esp<PlaceId>.json` (per-place) and `.∆/.setting_esp_global.json` (global preset)
- **Save debounce** (5 seconds) — dragging sliders doesn't hammer the disk
- **Hotkeys**: Aim (V), ESP (Q), Hide Menu (X), DistCam (unbound by default), RightShift as a duplicate hide key
- **Anti-AFK** — emulates activity after 60 seconds of idling (camera wiggle, slight FOV change)
- **Cleanup on re-run** — removes leftover `Highlight`, `Drawing`, ScreenGui, and connections from previous executions

## Installation

1. Make sure your executor supports the `Drawing` API and `writefile`/`readfile`.
2. Paste the contents of `Esp.lua` into your executor, or save it as a file and run it.
3. On first run, default settings are created. Use **Save** in the menu to persist them between sessions.

## Controls

| Action | Default | Where to change |
|---|---|---|
| Open/close menu | `X` or `RightShift` | Settings → Keybinds |
| Toggle ESP | `Q` | Settings → Keybinds |
| Toggle aimbot | `V` | Settings → Keybinds |
| Toggle Distance From Camera | unbound | Settings → Keybinds |
| Minimize menu | `—` button (mobile) | — |
| Unload script | `X` in the title bar | — |

## Config files

**Save Global** writes the current `CONFIG` to the global file.
**Load Global** reads it back, refreshes the UI, and reapplies styles to everything already on screen.

## Things worth knowing

### Mobile mode
On mobile, the script automatically:
- disables `Highlight`, tracers, and Back Alert
- caps `MaxESPDistance` at 300 if it was `0` or above `500`
- raises `VisibilityCheckRate` to at least `0.20`
- drops ESP render to 5–10Hz
- limits active targets to 18 (nearest ones)

### Force Mobile Optimization (PC)
The toggle in Settings → Force Mobile Optimization applies all the mobile limits on PC without changing the values you've saved in `CONFIG`. Turn it off and everything goes back. Handy for weak PCs or for testing how the mobile behavior actually feels.

### The X button
Pressing `X` in the title bar **fully unloads the script**: disables `ESPEnabled`, `TracerEnabled`, `BackAlertEnabled`, `AimEnabled`, destroys all objects, and disconnects all listeners. If the save debounce fires in time, ESP will be off on the next launch. If you'd rather keep your settings, remove those four assignments in the close handler.

## Known limitations

- **Aimbot** uses `Camera.CFrame:Lerp`, not `mousemoverel` — noticeable at high `Smoothness`. Drop it to 0.15–0.25 for a more natural feel.
- **Prediction** uses the target's `AssemblyLinearVelocity`. For fast-moving targets, bump `Prediction` to 0.2–0.3.
- **Visibility check** raycasts to the head only (or head + root if `CheckHeadOnly = false`). Complex maps with lots of cover can produce occasional false positives.
- **Team Check** reads `player.Team` and `Team`/`TeamName` attributes. In teamless games, everyone counts as "not on your team", so ESP shows everyone.
- **Load Global** overwrites the per-place config when it runs (it calls `queueSave`). If that's not what you want, remove the `queueSave()` at the end of the Load handler.

## Compatibility

- **Platforms**: Windows, macOS, Android, iOS (via supported executors)
- **Requirements**: `Drawing` API, `writefile`/`readfile` (for saving), `isfile`/`makefolder` (optional)
- **Roblox**: current version (tested on 2025)

## How the script is organized

| Section | What it does |
|---|---|
| Cleanup | Removes leftover artifacts from previous runs (`_G.__espKill`) |
| CONFIG | All settings and defaults |
| Save/Load | JSON serialization, debounce, per-place + global |
| Localization | Six languages, `getLoc(key)` |
| Utils | Part cache, teams, raycast, `checkVisibility` |
| Highlight | Model highlighting (PC only) |
| Tracers | Lines to targets |
| ESP Drawings | Box, HP, text, distance |
| Back Alerts | Circular markers behind you |
| Aim | FOV circle, target scan, camera lerp |
| ESP Render | Draw loop with adaptive frequency |
| UI | Menu, tabs, helpers, color picker |
| Keybinds | Input handling, rebinding |
| Anti-AFK | Activity emulation |

## License

Provided as-is, no warranty. Use at your own risk. The author isn't responsible for account bans resulting from using this.

## Credits

- The Roblox community for the open APIs
- Executor developers for `Drawing` and file APIs
