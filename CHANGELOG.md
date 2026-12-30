## FazerWM 2026.12.30 — 2026-12-30

## What's new

- Settings can be searched. Typing in the sidebar filters entries, and choosing a result opens its tab, scrolls to the row, and highlights it.

## Fixes

- Window layouts recover correctly after a display wakes from sleep. Placements are held while recovery is pending, and a display that briefly drops out and returns no longer commits a partial arrangement.
- A display that reconnects with a new identifier after sleep no longer reads as a smaller set than the one you saved, so your layout is not replaced by a stale arrangement.

- Also includes internal improvements.

---

## FazerWM 2026.12.23 — 2026-12-23

## What's new

- About now credits the developer, and a new Licenses menu entry opens the bundled license text.
- Windows from hidden apps appear dimmed with a badge in the overview and recent windows switcher.

## Fixes

- Closing an app now removes its windows from columns instead of leaving them behind.
- The focus ring disappears when a window such as Quick Look leaves the screen without closing.
- Also includes internal improvements.

---

## FazerWM 2026.12.16-beta — 2026-12-16

## What's new

- Windows belonging to hidden apps are now dimmed and marked with a badge in the overview and the recent windows switcher, so you can tell at a glance which windows are hidden.

## Fixes

- The focus ring no longer stays on screen after a window leaves without closing, such as when a Quick Look panel hides itself.

---

## FazerWM 2026.12.16 — 2026-12-16

## What's new

- The setup wizard now covers macOS 27.3's renamed permissions pane, System & App Protection Override, including its new grant steps.
- Window rules can now ignore windows: either stop FazerWM from managing them entirely, or just keep them out of tiling, focus, and the recent windows switcher.
- A window ignored for focus takes focus when you click it or ask FazerWM to focus it, including through Recent Windows, the overview, keyboard shortcuts, and gestures. It still won't take focus on its own.
- Command-Tab, Command-` and Dock clicks now focus an app whose current window is ignored for focus, falling back to its most recent window that isn't.
- The rule editor also gained a subrole match, so a rule can target windows by their accessibility subrole.
- Floating window rules can now take their position from a real window: the Window position section lists the floating windows a rule matches, and selecting one fills in X and Y from its current position, as percentages of the display.
- The X and Y position fields are now directly editable, with a Custom preset. Valid values apply as you type, invalid input gets a red outline while the last valid value stays in place, and fractional percentages like 12.5% are preserved exactly.
- With focusAfterClose: stayOnWorkspace, closing the last window on a workspace now moves focus to the most recent window on the same display and removes the empty workspace.

## Fixes

- Fixed a bug where a window could get stuck at full height and never shrink again after a display change. Minimum window sizes are now learned more carefully and reset whenever your display setup changes.
- Cmd+M now minimizes the window that actually holds focus. Pressing it while an unmanaged window such as 1Password was focused used to minimize a managed window instead.
- Saving your config no longer moves you to a window rule's workspace when the rules are reapplied after the reload.
- The focus ring on an unmanaged window disappears as soon as that window closes or minimizes, or its app hides with Cmd-H. It used to linger until the next app switch.
- Typing in a window FazerWM doesn't track no longer pulls focus away when a transient off-screen reading makes the window look closed.
- Debug keybinds logging no longer records your typing. Only keys bound to a keybind, or presses that were suppressed, reach the log.
- Update checks now read the live feed instead of a cached copy, so a just-released version shows up right away rather than up to five minutes late.
- Changes to a named workspace's presence or label in Settings now take effect immediately instead of only after a relaunch.
- Also includes internal improvements.

---

## FazerWM 2026.12.14-beta — 2026-12-14

## Fixes

- Cmd+M now minimizes the window that actually holds focus. Pressing it while an unmanaged window such as 1Password was focused used to minimize a managed window instead.
- Saving your config no longer moves you to a window rule's workspace when the rules are reapplied after the reload.
- The focus ring on an unmanaged window disappears as soon as that window closes or minimizes, or its app hides with Cmd-H. It used to linger until the next app switch.
- Typing in a window FazerWM doesn't track no longer pulls focus away when a transient off-screen reading makes the window look closed.
- Debug keybinds logging no longer records your typing. Only keys bound to a keybind, or presses that were suppressed, reach the log.

---

## FazerWM 2026.12.12-beta.4 — 2026-12-12

## What's new

- Floating window rules can now take their position from a real window: the Window position section lists the floating windows a rule matches, and selecting one fills in X and Y from its current position, as percentages of the display.
- The X and Y position fields are now directly editable, with a Custom preset. Valid values apply as you type, invalid input gets a red outline while the last valid value stays in place, and fractional percentages like 12.5% are preserved exactly.

## Fixes

- Command-Tab, Command-` and Dock clicks now focus an app whose current window is ignored for focus, falling back to its most recent window that isn't.
- Clicking a window, or choosing one in Recent Windows or the overview, now focuses the window you picked even when its app reports an ignored window as the focused one.
- Closing a window that is ignored for focus no longer restores focus to the previous window, unless you had focused that window yourself.
- Update checks now read the live feed instead of a cached copy, so a just-released version shows up right away rather than up to five minutes late.

---

## FazerWM 2026.12.12-beta.3 — 2026-12-12

## What's new

- A window ignored for focus now takes focus when you click it or ask FazerWM to focus it, including through Recent Windows, the overview, keyboard shortcuts, and gestures. It still won't take focus on its own.
- The ignore options in the window rule editor now use plain-language wording.

---

## FazerWM 2026.12.12-beta.2 — 2026-12-12

## What's new

- Window rules can now ignore windows: either stop FazerWM from managing them entirely, or just keep them out of tiling, focus, and the recent windows switcher.
- The rule editor also gained a subrole match, so a rule can target windows by their accessibility subrole.

## Fixes

- Changes to a named workspace's presence or label in Settings now take effect immediately instead of only after a relaunch.

---

## FazerWM 2026.12.12-beta — 2026-12-12

## Fixes

- Fixed a bug where a window could get stuck at full height and never shrink again after a display change. Minimum window sizes are now learned more carefully and reset whenever your display setup changes.

---

## FazerWM 2026.12.11 — 2026-12-11

## What's new

- Tabbed columns can now label each tab with the app name or window title, chosen in Settings. The text colour is picked for contrast against the tab colour, one size setting covers every tab, and labels hide on strips too narrow to fit them. The active tab carries no label by default because its window's title is already visible; "Display label on active tab" brings it back. The default strip width is now 16 px, and you may want to update yours to match.
- Drag a tab to reorder a tabbed column. The target tab highlights while you drag, the window lands at that spot and takes focus on release, and a press without movement still focuses the tab.
- The tab strip can now run along the top of a column, alongside the existing left and right positions. A top strip uses horizontal labels, takes its room from the column's height rather than its width, and Settings gains a Top option.
- The focus ring now appears on windows FazerWM doesn't manage while they hold focus, instead of staying on the previously focused tiled window. When the ringed window leaves the screen, focus returns to the most recent window.
- Single-window columns in monocle now park at their monocle size, and the overview draws them centred at that size rather than stretched across the tile, so parked previews match what the overview shows.
- The browser page-size preset option is now called a viewport, the term web developers use, in the Window Sizes toggle and the Hyper+S dialog.
- The Columns settings are regrouped by what they control: strip placement, width and labels sit together, then tab size and shape, then colours.

## Fixes

- The green button now fullscreens the active tab in a tabbed column instead of whichever tab came first in list order.
- A monocle window no longer ends up pinned at a clamped width or height after a display reconnects, a state that previously lasted until restart.
- Dragging a window across displays no longer breaks off when the window reports a size change mid-drag.
- Pressing an unmanaged window that sits over a tile no longer grabs the tile underneath, which used to show drop zones for a window that never moved when the pointer crossed to another display.
- Dropping a window onto an existing stack keeps the stack's width; it previously expanded to fill the display.
- A focused neighbouring window's shadow no longer falls across a column's tab strip.
- Tabs with fixed or proportional sizes now shrink to fit the column when they would otherwise overflow it.
- Also includes internal improvements.

---

## FazerWM 2026.12.10-beta — 2026-12-10

## What's new

- The focus ring now appears on windows FazerWM doesn't manage while they hold focus, instead of staying on the previously focused tiled window. When the ringed window leaves the screen, focus returns to the most recent window.
- Single-window columns in monocle now park at their monocle size, and the overview draws them centred at that size rather than stretched across the tile, so parked previews match what the overview shows.

## Fixes

- Pressing an unmanaged window that sits over a tile no longer grabs the tile underneath, which used to show drop zones for a window that never moved when the pointer crossed to another display.
- Dropping a window onto an existing stack keeps the stack's width; it previously expanded to fill the display.

---

## FazerWM 2026.12.03-beta — 2026-12-03

## What's new

- Tabbed columns can now label each tab with the app name or window title, chosen in Settings. The text colour is picked for contrast against the tab colour, one size setting covers every tab, and labels hide on strips too narrow to fit them. The active tab carries no label by default because its window's title is already visible; "Display label on active tab" brings it back. The default strip width is now 16 px, suggest you update to that size.
- Drag a tab to reorder a tabbed column. The target tab highlights while you drag, the window lands at that spot and takes focus on release, and a press without movement still focuses the tab.
- The tab strip can now run along the top of a column, alongside the existing left and right positions. A top strip uses horizontal labels, takes its room from the column's height rather than its width, and Settings gains a Top option.
- The browser page-size preset option is now called a viewport, the term web developers use, in the Window Sizes toggle and the Hyper+S dialog.
- The Columns settings are regrouped by what they control: strip placement, width and labels sit together, then tab size and shape, then colours.

## Fixes

- The green button now fullscreens the active tab in a tabbed column instead of whichever tab came first in list order.
- A monocle window no longer ends up pinned at a clamped width or height after a display reconnects, a state that previously lasted until restart.
- Dragging a window across displays no longer breaks off when the window reports a size change mid-drag.
- A focused neighbouring window's shadow no longer falls across a column's tab strip.
- Tabs with fixed or proportional sizes now shrink to fit the column when they would otherwise overflow it.

---

## FazerWM 2026.12.02 — 2026-12-02

## What's new

- First-run setup is now a Setup Assistant: it opens with a welcome step, then walks through the Hyper key, how workspaces and columns fit together, drag and drop, and gestures before the macOS settings changes and permissions. It points to Discord, the docs and Settings › Support for help, and quitting early no longer leaves it stranded.
- Keybinds now derive from a modifier grammar instead of a long list of individual binds. The new default layout: Hyper focuses windows, Hyper+Cmd acts on columns, Hyper+Option on workspaces, Hyper+Ctrl on displays, and holding Shift (the carry modifier) moves the focused item instead of moving focus. Arrow, vi and emacs direction presets are available, per-bind overrides still work, and the Keybinds tab shows the grammar plus anything outside it.
- If your config still uses the old keybind layout, your binds are reset to the new defaults at launch. The old config is saved as `config.yaml.bak-<date>` first, and a notice explains the reset. Vi or emacs direction keys are kept, the built-in Hyper key and the hold-Hyper hint are switched on, and a named workspace focused with Hyper plus a key becomes a single key.
- Swipe gestures follow the keybind layout: a bare swipe focuses windows, and the carry, column, workspace and display modifiers choose what a swipe acts on. Settings gives each gesture an editable row for its swipe, finger count and modifiers, where a modifier can be a fixed key or a role that tracks the keybind layout.
- Gesture bindings are reset along with the keybinds, so gestures follow the same modifier grammar. Finger counts and overlay swipe settings are kept, and the notice explains how to restore a custom gesture from the backup.
- Holding Hyper for about half a second shows the sheet narrowed to the modifiers held (on by default); any key or mouse press, the overview or the switcher closes it, and a combination nothing is bound to shows the full sheet.
- A shortcut cheat sheet opens on Hyper+F1 and from the menu bar, built from your resolved binds and grouped into Windows, Columns, Workspaces and General. 
- Hyper+S opens a sizing dialog for the focused window (Pro). Set the width and height directly, or press the down arrow for a grid of size presets. Presets come from a `sizePresets` list in config.yaml, with built-in screen, video, web, device and foldable defaults, and a preset can size the browser's page area instead of the whole window, including in Firefox. The new Window Sizes tab in settings holds the keybind and a preset editor.
- Named workspaces can take a key like numbered ones, with their focus, move-window and move-column chords derived from the grammar and the old per-workspace fields as overrides.
- Consume and expel replace merge and extract for moving a window across columns; binds and gestures written for the old actions keep working.
- You can step through workspaces on the direction keys, focus the adjacent display's current workspace, and carry the focused window through the current display's workspaces, named ones included.
- In a column with stacked windows, Hyper plus the column modifier with up and down grows or shrinks the focused window, and the split holds in the layout, the overview and the drop zones.
- Sessions now restore monocle mode along with each window's monocle size. Monocle comes back on only after your saved windows have matched, so a different set of windows never starts in monocle.
- The menu bar gains a Support item that opens Settings on the Support section, and the menu is sorted alphabetically.

## Fixes

- A tiled column with an explicitly set width now widens to accept a window whose minimum width is larger, instead of repeatedly forcing the window back down to the narrower width.
- A column inserted at the end of a workspace now scrolls into view and stays there, instead of the view snapping back to the previous column.
- Hide tiled windows, fullscreen, minimize and monocle fall back to their default binds when missing from config, instead of resolving to unbound.
- The bind recorder recognizes the configured Hyper chord, recording it as Hyper rather than raw modifiers like right Option.
- Tab tooltips wrap long titles at word boundaries instead of running off one line.
- The overview's label font size fallback now matches the default config, so a config without the key renders the same as a fresh one.
- Also includes internal improvements.

---

## FazerWM 2026.12.02-beta — 2026-12-02

## What's new

- Hyper+S opens a sizing dialog for the focused window (Pro). Set the width and height directly, or press the down arrow for a grid of size presets. Presets come from a `sizePresets` list in config.yaml, with built-in screen, video, web, device and foldable defaults, and a preset can size the browser's page area instead of the whole window. The new Window Sizes tab in settings holds the keybind and a preset editor.
- Sessions now restore monocle mode along with each window's monocle size. Monocle comes back on only after your saved windows have matched, so a different set of windows never starts in monocle.
- Caps Lock now always maps to F18 and serves as the Hyper key. The hyperTrigger setting is gone, and a leftover line in config.yaml is ignored, so the right Ctrl, Option and Shift triggers no longer work.
- The first-launch wizard's buttons now share consistent widths, and status rows with an action are clickable, doing the same as their button.

## Fixes

- A tiled column with an explicitly set width now widens to accept a window whose minimum width is larger, instead of repeatedly forcing the window back down to the narrower width.
- The Hyper chord setting is shown whether or not Caps Lock is the Hyper key, and the field behaves like the other keybind rows: the default displays as placeholder text and the clear button appears only for a custom chord.

---

## FazerWM 2026.12.01-beta.2 — 2026-12-01

## What's new

- If your config still uses the old keybind layout, your binds are reset to the new defaults at launch. The old config is saved as `config.yaml.bak-<date>` first, and a notice explains the reset. Vi or emacs direction keys are kept, the built-in Hyper key and the hold-Hyper hint are switched on, and a named workspace focused with Hyper plus a key becomes a single key.
- Gesture bindings are reset along with the keybinds, so gestures follow the same modifier grammar. Finger counts and overlay swipe settings are kept, and the notice explains how to restore a custom gesture from the backup.
- The undocumented tearOffDrop setting is removed; a leftover line in your config is ignored.

## Fixes

- The hint sheet shown while holding Hyper now keeps every binding that uses the modifiers you're holding, instead of picking a single section. Holding Hyper with Shift now lists the column moves, workspace carries and display sends that use Shift, where it previously showed only the Windows section. A combination nothing is bound to shows the full sheet.

---

## FazerWM 2026.12.01-beta — 2026-12-01

## What's new

- Improved onboarding for new users
- The Setup Assistant opens with a welcome step, then walks through the Hyper key, how workspaces and columns fit together, drag and drop, and gestures before the macOS settings changes and permissions. It points to Discord, the docs and Settings › Support for help, and quitting early no longer leaves it stranded.
- The menu bar gains a Support item that opens Settings on the Support section, and the menu is sorted alphabetically.
- Holding Hyper for about half a second shows the shortcut cheat sheet narrowed to the modifiers held, and any key or mouse press, the overview or the switcher closes it.
- A shortcut cheat sheet opens on Hyper+F1 and from the menu bar, built from your resolved binds and grouped into Windows, Columns, Workspaces and General. With app.hyperHint on (the default).
- Keybinds now derive from a modifier grammar instead of a long list of individual binds. The new default layout: Hyper focuses windows, Hyper+Cmd acts on columns, Hyper+Option on workspaces, Hyper+Ctrl on displays, and holding Shift (the carry modifier) moves the focused item instead of moving focus. Arrow, vi and emacs direction presets are available, per-bind overrides still work, and the Keybinds tab shows the grammar plus anything outside it.
- Named workspaces can take a key like numbered ones, with their focus, move-window and move-column chords derived from the grammar and the old per-workspace fields as overrides.
- On first launch, a one-time prompt migrates configs written for the old layout: it rewrites binds still at their old defaults, drops the ones the grammar now derives, and backs up config.yaml first.
- Consume and expel replace merge and extract for moving a window across columns; binds and gestures written for the old actions keep working.
- Newly added with the grammar: step through workspaces on the direction keys, focus the adjacent display's current workspace, and carry the focused window through the current display's workspaces, named ones included.
- Windows stacked in a column: Hyper plus the column modifier with up and down grows or shrinks the focused window, and the split holds in the layout, the overview and the drop zones.
- Swipe gestures follow the keybind layout: a bare swipe focuses windows, and the carry, column, workspace and display modifiers choose what a swipe acts on. Settings gives each gesture an editable row for its swipe, finger count and modifiers, where a modifier can be a fixed key or a role that tracks the keybind layout.
- app.hyperTrigger picks how Caps Lock becomes Hyper: the F18 key (the default) or right Ctrl, right Option or right Shift. The modifier choices avoid a stray key-up macOS sends when Ctrl or Cmd is released mid-chord, and the remap is removed on quit without touching other custom key mappings.

## Fixes

- A column inserted at the end of a workspace now scrolls into view and stays there, instead of the view snapping back to the previous column.
- Hide tiled windows, fullscreen, minimize and monocle fall back to their default binds when missing from config, instead of resolving to unbound.
- Tab tooltips wrap long titles at word boundaries instead of running off one line.
- The overview's label font size fallback now matches the default config, so a config without the key renders the same as a fresh one.
- The bind recorder recognizes the configured Hyper chord, recording it as Hyper rather than raw modifiers like right Option.
- Also includes internal improvements.

---

## FazerWM 2026.11.26 — 2026-11-26

## What's new

- FazerWM now has a built-in Hyper key: hold Caps Lock to use it as Hyper, tap it to toggle Caps Lock. A new Settings toggle controls the Caps Lock Hyper mapping and is on by default. Karabiner-Elements is no longer needed for this.
- First-run setup no longer asks you to configure Karabiner, and if FazerWM's old rule is still in karabiner.json, you're offered a one-time option to disable or remove it.
- An unresponsive app no longer slows FazerWM down. In testing, the time FazerWM's main thread spent waiting on a frozen app dropped by over 90% (from 64% of its time to 3%), and layout passes that included the frozen window went from about 400 ms to about 12 ms. Hotkeys, layout, and the Overview keep working, and the focus ring follows when you click or switch to the app, as long as its window is on screen.
- Chromium-based apps, including Chrome and Electron apps like VS Code and Slack, now get accessibility switched on automatically. This fixes most of the flakiness they caused: windows that never appeared in the layout, and resizes and fullscreen changes that silently failed.
- Display changes are much faster. Unplugging a display moves its windows to the remaining one in about two seconds (it could take up to 31), and after a wake or hot-plug the new layout applies about a second after the last display arrives.
- Dragging a tab out of a native tab group (Safari, Finder, Terminal) now pulls it out as its own tiled window. With tear-off drop on, the drop zones appear and the tab goes where you release it. It used to snap back into the group.
- The Overview's new-workspace band (PRO) now appears on every display during a drag, so you can drop a window onto it on any screen.
- The menu bar menu now has an Overview entry.
- FazerWM finishes starting up a little sooner. It connects to your apps in parallel and runs the first window scan during launch.
- Window scans and state updates do much less work, so FazerWM uses less CPU as windows open, close, and move. Layout-only refreshes skip the window scan they never needed.
- On a new macOS version, the first launch now checks the private macOS APIs FazerWM depends on and logs any that broke.

## Fixes

- Switching workspaces with Cmd+Tab could stall for up to a minute if FazerWM missed a mouse release during a drag. A drag that is already over is now released.
- Safari tab drags no longer get cancelled partway through.
- If an app replaces a window mid-drag, the window gets its place in the layout back instead of losing it.
- Reconnecting a display no longer forces a window back into fullscreen because an old saved layout captured it there.
- Relaunching FazerWM with a window in native fullscreen no longer stretches that window across the whole screen once you exit fullscreen.
- A native fullscreen window found at launch is now focused on the Space it's shown on. It used to be left unfocused and parked off the right edge.
- Closing a window of an app that switches its activation policy (1Password, for one) could crash FazerWM. That's fixed.
- Small windows in the recent-windows switcher now render at their actual size, instead of a shrunken thumbnail stuck in the corner of an oversized box or stretched to fill the card.
- Config files that fail to parse now write the error to the debug log. They used to fall back to defaults silently, with nothing in the log to say why.
- Also includes internal improvements.

---

## FazerWM 2026.11.26-beta — 2026-11-26

## What's new

- FazerWM now has a built-in Hyper key: hold Caps Lock to use it as Hyper, tap it to toggle Caps Lock. Karabiner-Elements is no longer needed for this.
- A new Settings toggle controls the Caps Lock Hyper mapping and is on by default.
- First-run setup no longer asks you to configure Karabiner, and if FazerWM's old rule is still in karabiner.json, you're offered a one-time option to disable or remove it.

---

## FazerWM 2026.11.25-beta.2 — 2026-11-25

## What's new

- Dragging a tab out of a native tab group (Safari, Finder, Terminal) now pulls it out as its own tiled window. With tear-off drop on, the drop zones appear and the tab goes where you release it. It used to snap back into the group.
- The Overview's new-workspace band (PRO) now appears on every display during a drag, so you can drop a window onto it on any screen.
- The Overview now has an entry in the menu bar menu.
- FazerWM finishes starting up a little sooner. It connects to your apps in parallel and runs the first window scan during launch.
- Layout-only refreshes skip the window scan they never needed, so FazerWM does less work on every layout change.

## Fixes

- Switching workspaces with Cmd+Tab could stall for up to a minute if FazerWM missed a mouse release during a drag. A drag that is already over is now released.
- Safari tab drags no longer get cancelled partway through.
- If an app replaces a window mid-drag, the window gets its place in the layout back instead of losing it.
- A native fullscreen window found at launch is now focused on the Space it's shown on. It used to be left unfocused and parked off the right edge.
- Closing a window of an app that switches its activation policy (1Password, for one) could crash FazerWM. That's fixed.
- Includes internal improvements.

---

## FazerWM 2026.11.25-beta — 2026-11-25

## What's new

- An unresponsive app no longer slows FazerWM down. In testing, the time FazerWM's main thread spent waiting on a frozen app dropped by over 90% (from 64% of its time to 3%), and layout passes that included the frozen window went from about 400 ms to about 12 ms. Hotkeys, layout, and the Overview keep working, and the focus ring follows when you click or switch to the app, as long as its window is on screen.
- Chromium-based apps, including Chrome and Electron apps like VS Code and Slack, now get accessibility switched on automatically. This fixes most of the flakiness they caused: windows that never appeared in the layout, and resizes and fullscreen changes that silently failed.
- Display changes are much faster. Unplugging a display moves its windows to the remaining one in about two seconds (it could take up to 31), and after a wake or hot-plug the new layout applies about a second after the last display arrives.
- Window scans and state updates do much less work, so FazerWM uses less CPU as windows open, close, and move.
- On a new macOS version, the first launch now checks the private macOS APIs FazerWM depends on and logs any that broke.

## Fixes

- Reconnecting a display no longer forces a window back into fullscreen because an old saved layout captured it there.
- Relaunching FazerWM with a window in native fullscreen no longer stretches that window across the whole screen once you exit fullscreen.
- Small windows in the recent-windows switcher now render at their actual size, instead of a shrunken thumbnail stuck in the corner of an oversized box or stretched to fill the card.
- Config files that fail to parse now write the error to the debug log. They used to fall back to defaults silently, with nothing in the log to say why.
- Includes internal improvements.

---

## FazerWM 2026.11.24 — 2026-11-24

## What's new

- FazerWM is now a one time purchase.
- Thumbnails now refresh only for windows you can actually see, which cuts background CPU use considerably; the periodic refresh that keeps video and stream thumbnails current runs every 5 seconds instead of every second.
- When an app takes unusually long to move one of its windows, a notice now appears naming the app and the delay, and suggests relaunching it. It shows at most once a day per window and stays quiet for a short while after monitors change, when some slowness is normal.
- Window scans now run within a fixed time budget, so a run of unresponsive apps can no longer leave FazerWM pausing for seconds at a time; slow apps are simply skipped for that pass.
- One-time licenses are now scoped to a generation: a license covers the current FazerWM series, and the next major version may be a separate purchase. The About panel and Pro tab explain the model.

## Fixes

- Parked windows no longer leave a focus ring redrawing at stale positions off-screen during scroll transitions.
- Also includes internal improvements.

---

## FazerWM 2026.11.18 — 2026-11-18

## Fixes

- Fullscreen that an app starts on its own, like a video player expanding to fill the screen, now stays in macOS fullscreen instead of being converted to FazerWM fullscreen.
- Dragging content inside an app's window, such as clips in DaVinci Resolve's media pool, no longer triggers the tab tear-off drop zones.
- Tearing off a tab in Chrome now shows the drop zones, which previously could fail to appear.

---

## FazerWM 2026.11.11 — 2026-11-11

## What's new
- Slow macOS animations suck. MacOS bypassed, now they're instant!
  - You will need to set the keybinds in settings if upgrading
  - Native fullscreen is taken over: the green button and ctrl+cmd+f instantly un/fullscreen widnows, the Enter/Exit Full Screen menu item and windows already in native fullscreen convert to FazerWM fullscreen instead.
  - Minimize gets the same treatment: the yellow button and cmd+M tuck a tiled or floating window away instantly, a floating window can be zoomed into the tiling, and minimized and fullscreen windows are restored to their state on relaunch.

## Fixes

- Fixed the app going unresponsive for 10 to 20 seconds, leaving hotkeys and the menu bar dead, while it scanned other applications' windows.
- Launch is much faster, and clicking windows no longer stalls for seconds.
- Native tab groups (Safari, Ghostty, Mail) are now managed as one window throughout: separate windows that happen to overlap are no longer mistaken for tabs of each other, and Recent Windows lists each group once, as its current tab.
- Thumbnails, Overview and keyboard focus now follow the tab of a native group that is actually showing, instead of a hidden tab.
- Clicking a tab in an app's own tab bar no longer switches you back to the tab you just left.
- Leaving a workspace parks the visible tab of a native group; previously a hidden tab could be parked while the window you were viewing stayed mid-screen behind the parked thumbnail.
- Recent Windows and Overview thumbnails now refresh while they are open; previously they could show captures up to 30 seconds old.
- Closed windows are detected promptly, so closing a window in an app like Mail no longer leaves its frame and focus ring lingering on screen for up to 30 seconds.
- Two windows of the same app that share a title are no longer confused with each other: selecting one in Recent Windows scrolls to the right column, and returning to a workspace focuses the window you last used there.
- After a reboot, session restore now matches relaunched windows whose titles changed, so a second Mail window lands in its saved spot instead of where macOS reopened it.
- Windows of the frontmost app now park correctly when you leave their workspace; previously they could stay put if another window of the same app held focus.
- While a sheet is open (TextEdit's save dialog, Mail's Attach File), clicking the document behind it now scrolls to it.
- File dialogs are no longer tiled and resized into odd shapes.
- Elevated dialogs now float instead of being tiled.
- Moving a floating window that FazerWM has trouble reading now sticks; previously the focus ring stayed behind and the next layout pass snapped the window back.
- Tooltips are no longer picked up as floating windows with a focus ring.

Also includes internal improvements.

---

## FazerWM 2026.11.10-beta — 2026-11-10

## Fixes

- Native tab groups (Safari, Ghostty, Mail) are now managed as one window throughout: separate windows that happen to overlap are no longer mistaken for tabs of each other, and Recent Windows lists each group once, as its current tab.
- Recent Windows and Overview thumbnails now refresh while they are open; previously they could show captures up to 30 seconds old.
- Closed windows are detected promptly, so closing a window in an app like Mail no longer leaves its frame and focus ring lingering on screen for up to 30 seconds.
- Selecting a window in Recent Windows no longer scrolls to the wrong column when two windows of the same app share a title.
- Thumbnails, Overview and keyboard focus now follow the tab of a native group that is actually showing, instead of a hidden tab.
- Clicking a tab in an app's own tab bar no longer switches you back to the tab you just left.
- Leaving a workspace parks the visible tab of a native group; previously a hidden tab could be parked while the window you were viewing stayed mid-screen behind the parked thumbnail.
- While a sheet is open (TextEdit's save dialog, Mail's Attach File), clicking the document behind it now scrolls to it.
- File dialogs are no longer tiled and resized into odd shapes.
- DaVinci Resolve's Project Manager and similar elevated dialogs now float instead of being tiled.

---

## FazerWM 2026.11.09-beta — 2026-11-09

## What's new

- FazerWM now has its own per-window fullscreen. Press ctrl+cmd+f or click the green button and the window goes fullscreen under FazerWM's layout, with a badge on the tab indicator, Overview, and Recent Windows.
- Slow macOS animations suck. MacOS bypassed, now they're instant!
  - Native fullscreen is taken over: the system fullscreen gesture, the Enter/Exit Full Screen menu item, and windows already in native fullscreen convert to FazerWM fullscreen instead.
  - Native minimized is taken over: the yellow button or cmd+M, and a floating window can be zoomed into the tiling. Minimized and fullscreen windows are restored to their state on relaunch.

## Fixes

- Fixed the app going unresponsive for 10 to 20 seconds, leaving hotkeys and the menu bar dead, while it scanned other applications' windows.
- Launch is much faster, and clicking windows no longer stalls for seconds.
- After a reboot, session restore now matches relaunched windows whose titles changed, so a second Mail window lands in its saved spot instead of where macOS reopened it.
- Recent Windows cards are sized from the window again instead of the display, which happened when another window of the same app was fullscreen.
- Windows of the frontmost app now park correctly; a fullscreen seat beside a focused compose window used to sit unparked underneath it.

Also includes internal improvements.

---

## FazerWM 2026.11.09-beta — 2026-11-09

## What's new

- FazerWM now has its own per-window fullscreen. Press ctrl+cmd+f or click the green button and the window goes fullscreen under FazerWM's layout, with a badge on the tab indicator, Overview, and Recent Windows.
- Slow macOS animations suck! Now they're instant
  - Native fullscreen is taken over: the system fullscreen gesture, the Enter/Exit Full Screen menu item, and windows already in native fullscreen convert to FazerWM fullscreen instead.
  - Native minimized is taken over: the yellow button or cmd+M, and a floating window can be zoomed into the tiling. Minimized and fullscreen windows are restored to their state on relaunch.

## Fixes

- Fixed the app going unresponsive for 10 to 20 seconds, leaving hotkeys and the menu bar dead, while it scanned other applications' windows.
- Launch is much faster, and clicking windows no longer stalls for seconds.
- After a reboot, session restore now matches relaunched windows whose titles changed, so a second Mail window lands in its saved spot instead of where macOS reopened it.
- Recent Windows cards are sized from the window again instead of the display, which happened when another window of the same app was fullscreen.
- Windows of the frontmost app now park correctly; a fullscreen seat beside a focused compose window used to sit unparked underneath it.

Also includes internal improvements.

---

## FazerWM 2026.11.06 — 2026-11-06

## What's new

- Session restore (Pro). FazerWM saves your layout as you work and puts it back after a FazerWM restart, a reboot or a logout: each window returns to its display, workspace and column, stacked and tabbed columns regroup, manual widths and floating positions come back, and the window you were using gets focus again. After a reboot it waits up to a minute for your apps to reopen their windows and shows a "Restoring your layout" panel while it places them. Plugging in a display setup you have used before moves windows back to the displays they were on, and a setup it has not seen is laid out from the most recent one.
- macOS native fullscreen now works alongside the tiling layout. A fullscreen window keeps its column, with a placeholder holding the gap on the desktop and in the Overview, and fullscreen windows show an icon in Recent Windows. Leaving fullscreen puts the window back in its column and takes you to its workspace. Starting FazerWM while an app is fullscreen now finds the windows on the desktop behind it. Window rules take precedence over fullscreen: the green button on a rule-managed window shows a short note instead.
- Minimizing windows works. A minimized window leaves its column and the others close up. Restoring it from the Dock, Recent Windows or the Overview brings it back as a new column after the focused window, on that window's display, and focuses it. Minimizing the focused window passes focus on the way closing one does. The Overview shows minimized windows along the bottom edge of each display: hover one to see it in full, click to restore.
- Overview column drags (Pro). Hold the column-drag modifier while dragging a thumbnail to move a whole column, with stacked windows and tab indicators carried along. The drag keeps going when you close the Overview mid-drag or carry it onto the desktop. Dropping a column on another column's middle merges it as a stack or as tabs. Dragging from desktop to Overview works as well.
- The Recent Windows switcher can take over ⌘Tab, ⌘⇧Tab, ⌘` and ⌘⇧` (Pro, off by default).
- Overview window labels and app icons in the Recent Windows switcher are new Pro features.
- The trial-ended dialog and the Pro tab link to the full Free vs Pro table.
- FazerWM launches faster. Windows are tiled about 45 percent sooner, the menu bar icon and login-item setup no longer delay the first layout, and keybinds and gestures stay responsive while it starts.

## Fixes

- Fixed-size windows such as balenaEtcher no longer flick between sizes or make the focus ring jitter, and windows with a minimum height such as Bambu Studio are no longer fought over their size.
- Pointer follows focus now lands inside the window when you focus a column that was off screen.
- Apps hidden with ⌘H come back when their window returns to the visible layout. Before, the window could stay invisible until you focused it.
- A window that an app rebuilds, such as an Electron reload, now returns to its tile instead of staying invisible.
- A quick click on a title bar no longer switches workspaces or hides the windows you were looking at.
- Dropping a window in the gap between stacked windows now inserts it between them.
- Switching workspaces with a keybind while dragging now refreshes the drop zones, so the drop lands on the workspace you can see.
- Closing the Overview in the middle of a drag no longer leaves it blank the next time you open it.
- Fixed a crash when dragging a window across displays.

Also includes internal improvements.

---

## FazerWM 2026.10.26 — 2026-10-26

## What's new

This is the first stable release of FazerWM, a keyboard-driven tiling window manager for macOS. It is free to try.

- Windows tile into columns across workspaces, and every display keeps its own stack of numbered or named workspaces. A first-launch assistant walks you through permissions and hyper-key setup, with plain-language statuses and an explanation of what Screen Recording is used for.
- Move things three ways: keyboard chords (Shift moves a window, Option moves a column), trackpad gestures, or dragging with live drop-zone previews for new columns, stacks, tabs and cross-display moves. Drop zones cover the whole window, use a labeled pill style, and torn-off tabs (Chrome included) land in their own column.
- Pausing a window drag at a screen edge moves between workspaces: left and right scroll a column at a time, top and bottom switch workspace, and the bottom edge offers a new workspace when the last is occupied. Pressing the overview key mid-drag continues the drag inside the overview. (Pro)
- The overview lays out every workspace as live thumbnails: click a window to jump to it, or drag one to another workspace or display. Rows scroll while you drag past their edge, and a parked window can be picked up by its thumbnail's title band.
- Option+Tab and Option+` flip through your most recent windows, window by window instead of app by app.
- A column can hold its windows as tabs or a stack, native macOS tab groups included, and any window can park at a screen edge with a narrow peek.
- Step through workspaces one at a time with Hyper+' and Hyper+/, or by swiping up or down with three fingers while holding hyper. With coupled workspaces, all displays step together.
- Layouts adapt when the menu bar's auto-hide setting changes or SketchyBar starts, quits or changes its inset.
- Window rules and named workspaces can be duplicated in Settings, and unsafe regex patterns are flagged instead of stalling the app.
- Keybind and gesture settings flag duplicate bindings, and a conflict you introduce while editing blocks saving until it is resolved.
- Settings has a new layout across every pane and a Support section with a "Copy support summary" action. Text editing shortcuts work in Settings text fields.
- The free tier tiles up to 8 windows and has one workspace per display. When a trial ends, windows from other workspaces fold into Workspace 1 and nothing already laid out is evicted. Pro features carry a lock badge, and configured bindings are kept and reactivate when you upgrade.
- License activation failures show an error message. Deactivating asks for confirmation first and works from lapsed installs, so a Mac can free its license slot for another machine.
- Update dialogs show the notes for each release.

Also includes internal improvements.

---