# StatusItemKit

<p align="center"><img src="docs/mascot.png" width="160" alt="StatusItemKit mascot, from Menumon"></p>

<p align="center">Part of <strong><a href="https://menumon.nicksmith.software">Menumon</a></strong>.</p>

A small framework for building **standalone macOS menu-bar apps** in Swift.
It provides what every such app needs: the
status-item lifecycle, a polling loop, a lazily rebuilt menu, a text/icon
render funnel, Start at Login, notifications, data-driven meter icons, the
Menumon mascot glyphs, and a build-and-sign script that produces a proper
`.app` bundle. Every Menumon app is built on it.

## Requirements

- macOS **13+** (`SMAppService` for Start at Login)
- Swift 5.9 / Xcode 15+

## What's in it

| Type | Purpose |
|------|---------|
| `Shell.run(_:_:)` | Run a CLI tool and get stdout as `String?` (nil on launch failure or non-zero exit). The one I/O primitive. |
| `StatusItemController` | Owns the `NSStatusItem`, a polling `Timer`, `.accessory` activation and lazy menu rebuild. Constructed with `onPoll` and `onBuildMenu` closures. |
| `setTitle(_:warn:)` / `setIcon(_:)` | The render funnel: mutually exclusive text and image paths, so there is never stray title spacing. `setIcon` draws on a layer of its own (`IconLayer`), so animation frames are cheap; the button keeps a same-size transparent placeholder. |
| `MenuBuilder` | `labelWidth(...)` and a view-based `textView(...)` that avoids NSMenu's keyboard-shortcut column (explicit frames, not Auto Layout). |
| `MeterIcon` | Full-colour status glyphs drawn in code: `dot`, `symbol` (an SF Symbol, falling back to a dot), and the proportional `gauge` / `arc` / `pie` / `wedge` meters, which take a `0...1` fraction and a colour. |
| `CharacterIcon` | The Menumon mascots as status glyphs that carry the app's data. See [Character icons](#character-icons). |
| `MinuteCue` / `IconAnimation` | The mascot animations, twice a minute, taken in turn. See [Mascot animations](#mascot-animations). |
| `MonitorLizardLap` | Armonitor's full-screen lap (Major Pane): a 3.4 s click-through overlay in which Armonitor leaves his menu-bar slot, runs counterclockwise round the screen and returns. |
| `IllustratedIcon` | Menu-bar images from mascot art rather than code: `compose` builds a 1× + 2× non-template image from a base PNG, desaturates it, recolours a masked region keeping its shading, and draws live overlays on top; `load(named:in:)` reads a `name.png` + `name@2x.png` pair from a bundle. |
| `Severity` | `level(pct:warnPct:)` → `.normal` / `.elevated` / `.high`, each with a `.color`. |
| `MeterStyle` | The icon shapes as a value: `.arc` / `.gauge` / `.pie` / `.wedge` / `.dot`, and `.character` for the app's own mascot. `MeterIcon.image(style:fraction:color:)` draws any of them (`.character` falls back to an arc for callers that do not draw a mascot). |
| `MeterColor` | Named presets, the `#RRGGBB` round-trip used to persist a colour, and `swatch(_:)` for menu-item images. |
| `MeterAppearance` | The user's chosen shape and colour, persisted in the app's own defaults (`MeterStyle`, `MeterColorHex`). |
| `AppearanceMenu` | The shared **Icon** submenu: shapes, colour presets and the system colour picker, or an app's own colour block in their place. See [The Icon menu](#the-icon-menu). |
| `AppVersion` | The version `make-app.sh` stamped into the bundle; `menuItem()` is a disabled "Version …" row. |
| `ToggleMenuItem` | A checkbox menu item that keeps the menu open: `ToggleMenuItem.make(title:isOn:enabled:toolTip:onToggle:)`. A click, or Return / Space on the row the arrow keys highlighted, flips the tick and calls `onToggle(newValue)` while the menu stays up. View based, drawn to match a native checkbox row exactly (menu font, native checkmark and column, same title inset, the native vibrant `.selection` highlight), an accessibility checkbox, and `ToggleMenuItem.view(of:)` gives back the view so `isOn` / `title` can change in place. Use it for every checkbox; actions (Open…, Quit) and radio choices stay ordinary items. |
| `SettingsMenu` | The foot every app's menu ends with: `Settings ▸` (the app's own settings, then Start at Login as a keep-open `ToggleMenuItem`, then the version in grey), then `Icon ▸` directly below it in the main menu, then Quit. `addFooter(to:appName:items:appearance:startAtLogin:belowSettings:)` adds them together; `appearance:` supplies the shared Icon picker, and `belowSettings:` lets an app put its own pickers (a hand-built Icon, a Color submenu) in that same slot, above Quit. |
| `PreferencesPane`, `PreferencesForm`, `PreferencesMenu` | **The Menumon Preferences convention (replaces `SettingsMenu`).** The menu ends **Preferences…** (⌘,) then **Quit <App>** (`PreferencesMenu.addFooter(to:appName:open:)`); the window is "<App> Preferences", not resizable, Esc / ⌘W close it (`PreferencesPane(appName:content:)`, `show()`). Inside, `PreferencesForm { … }` is Mac Daddy's grouped form at 460 pt with the version centred in grey at the bottom; put `StartAtLoginToggle()` in the General section, explanations in `PreferencesNote`, icon choices in `IconTilePicker`. A tabbed window ends its General tab with `PreferencesVersionSection()`. |
| `KeepOpenMenu`, `FoldingSection`, `InfoMenuItem` | **Menu rows every app shares.** `KeepOpenMenu.apply(to: menu.items)` redraws every action item except Quit and the "…" ones as a `KeepOpenMenuRow`, so picking an option leaves the menu open; `KeepOpenMenu.pickOne(items)` marks a radio set whose tick moves to the one clicked. `FoldingSection.add(title:key:items:to:)` adds a `FoldHeadingRow` (chevron down folded, up open) that folds its rows away and remembers its state under `menuSection.<key>.expanded`. `InfoMenuItem.make(_:)` is a read-only row, disabled so it draws grey even when inserted while the menu is open; a folding section disables any inert row it holds. `MenuItemRow` is the base for an app's own view rows. |
| `MenuBarYield` / `YieldClient` | Lets a menu-bar manager (Barn) ask apps to hide their item briefly while it reveals hidden icons. One line opts an app in: `YieldClient(item: controller).start()`. The hide expires on its own after the TTL in the message, so a crashed manager cannot leave an icon hidden. |
| `LoginItem` | `SMAppService.mainApp` register/unregister, plus the "must live in /Applications" alert. |
| `LoginRequest` | Parses `--login [on\|off\|status]` from a command line. A bare flag or `status` only reports, so a mistyped command never changes Start at Login. Unit-tested. |
| `LoginCLI` | `runIfRequested()` acts on that flag and exits, or returns when it is absent. One line at the top of `main` gives an app a scriptable Start at Login, which is the only way an installer can turn it on: `SMAppService` registers only the calling process's own bundle. |
| `Notifier` | `UNUserNotificationCenter` authorization and `post(title:body:)`. |

## Using it

Add the package. Every Menumon app uses a sibling checkout:

```swift
// Package.swift
.package(path: "../StatusItemKit")
```

To pin a tagged version instead:

```swift
.package(url: "https://github.com/nicholaspsmith/StatusItemKit.git", from: "0.18.0")
```

Then depend on the `StatusItemKit` product from your executable target.

## Minimal example

A complete, runnable example lives in
[`Sources/StatusItemKitDemo/main.swift`](Sources/StatusItemKitDemo/main.swift):
a status item whose `MeterIcon.arc` sweeps green → orange → red, with a menu
that sends a test notification and toggles Start at Login. The essence:

```swift
import AppKit
import StatusItemKit

final class App: NSObject, NSApplicationDelegate {
    var controller: StatusItemController!
    lazy var preferences = PreferencesPane(appName: "Demo") {
        PreferencesForm { Section("General") { StartAtLoginToggle() } }
    }

    func applicationDidFinishLaunching(_ n: Notification) {
        controller = StatusItemController(
            pollInterval: 5,
            onPoll: { [weak self] in self?.poll() },
            onBuildMenu: { [weak self] menu in self?.build(menu) }
        )
        controller.start()
    }

    func poll() {
        let pct = currentPercentage()  // your data
        controller.setIcon(MeterIcon.arc(fraction: CGFloat(pct) / 100,
                                         color: Severity.level(pct: pct, warnPct: 85).color))
    }

    func build(_ menu: NSMenu) {
        // …the app's own rows, then Preferences… and Quit.
        PreferencesMenu.addFooter(to: menu, appName: "Demo") { [weak self] in self?.preferences.show() }
        KeepOpenMenu.apply(to: menu.items)   // options leave the menu open
    }
}
```

## Status-item icons

`MeterIcon` draws the glyph itself, so a status item can show a live value
without any image files. Every style is drawn at 18pt, the menu-bar glyph
size.

![MeterIcon styles](docs/meter-icons.png)

| Style | Call | Reads as |
|---|---|---|
| `gauge` | `MeterIcon.gauge(fraction: 0.4, color: .black)` | Speedometer needle over a faint track. The needle is thin, so small changes are hard to see at 18pt. |
| `arc` | `MeterIcon.arc(fraction: 0.4, color: .black)` | Ring filling clockwise. The most legible at menu-bar size. |
| `pie` | `MeterIcon.pie(fraction: 0.4, color: .black)` | Outlined circle with a wedge filling in. 100% is a solid disc. |
| `wedge` | `MeterIcon.wedge(fraction: 0.4, color: .black)` | Solid disc with a wedge. Highest contrast, but 0% is still a filled circle, so empty and full are easy to confuse. |
| `dot` | `MeterIcon.dot(color: .systemGreen)` | No level: a plain filled circle for discrete states. Optional `diameter` (default 10). |

`fraction` is clamped to `0...1`, so callers need not range-check.

### Colour vs. template

The images are **full-colour, non-template** by default, which is what you
want when the colour carries meaning:

```swift
let pct = currentPercentage()
controller.setIcon(MeterIcon.arc(fraction: CGFloat(pct) / 100,
                                 color: Severity.level(pct: pct, warnPct: 85).color))
```

To match the standard menu-bar glyph instead (black in light mode, white in
dark, inverted while the menu is open), draw in black and mark it a template:

```swift
let icon = MeterIcon.arc(fraction: 0.4, color: .black)
icon.isTemplate = true
controller.setIcon(icon)
```

Template tinting uses only the drawn alpha, so the colour you pass is
discarded, and the meters' faint 28%-alpha track still reads as a track. A
useful pattern is to template while the app can act and fall back to a muted
`.systemGray` full-colour icon when it cannot, which reads as unavailable in
both appearances.

Regenerate the image above after changing `MeterIcon`:

```sh
scripts/render-meter-icons.sh    # writes docs/meter-icons.png
```

### Character icons

`CharacterIcon` draws each app's mascot so that the glyph itself shows the
app's state. Each app offers it as `MeterStyle.character` in the Icon picker.

| Call | App | Shows |
|---|---|---|
| `owl(session:weekly:)` | Claude Usage | Archimedes: eyelids close with the session fraction; the whites go bloodshot and the pupils run green → red with the weekly fraction. `owl(leftEye:rightEye:closure:)` makes each eye its own meter instead (lid, whites and pupil all follow that eye's fraction); `closure` lowers both lids for a blink. Both take `pupils:` to colour each pupil in place of the ramp. |
| `iguana(tailscale:mullvad:acceptDNS:alert:lick:)` | VPN & DNS | Iguanamous on a branch: tail wrapped round it = Tailscale, tongue wrapped round it = Mullvad, cyan eye = accept-dns. Olive when nothing is connected, green when anything is, `alert` colour for Mullvad connecting or blocked. `iguana(color:tail:tongue:eyeLit:lick:)` takes the parts directly. |
| `macDaddy(art:level:asleep:flourish:grin:)` | Mac Daddy | Menu Pimp from his illustrated art (`MacDaddyArt.load(from:)`): the hat is purple when cool, amber with a sweat drop when sweating, red with two drops when red-hot; greyed with a "z" when asleep. `macDaddy(level:asleep:flourish:grin:)` is the code-drawn fallback. |
| `lumen(keycap:level:active:shimmer:)` | KeyLight | Lumen, a keycap in sunglasses from illustrated art, with eight rays drawn in code that light clockwise with the backlight level; `shimmer` sweeps a gleam round them. `key(level:active:)` is the code-drawn fallback. |
| `monitorLizard(brightness:nightShift:tongue:…)` | Major Pane | Armonitor on a monitor whose screen fills blue with brightness, amber under Night Shift. |
| `caterpillar(effects:state:running:walking:sleeping:headphones:)` | SoundChain | Carol in headphones: one lit segment per running effect (up to five); colour is the state; `headphones: false` hangs them round her neck. `sleeping` (seconds, looping every `caterpillarSleepLoop`) shuts her eyes: she breathes, her head lifts and settles, and Zs rise over her back; it wins over a run or a walk, and each of its `caterpillarSleepFrames` frames is cached. `walking` (a `CaterpillarWalk`, advanced by the app each `frameInterval` with a drive of 0 … 1) walks her on the spot, a hump rolling from tail to head; the drive sets how high and how fast she steps, rising over `attack` and falling over `release`. Every pose is drawn once and cached. |
| `house(lightsOn:fanOn:reachable:configured:weather:night:door:weatherPhase:intensity:)` | Homestead | Gertie, a cottage whose windows light with the lights on, a fan in one window while a fan runs, hollow when Home Assistant is unreachable, and an optional `HouseWeather` drawn around it; `door` swings the front door open a crack. `weatherPhase` (0 ..< 1 through `houseWeatherLoopDuration`) sets the weather moving — gleaming sun, drifting clouds, falling rain and snow, sliding fog, gusts, a flickering bolt — and `intensity` (0 … 1) how hard it rains or snows. |
| `menuCrane(state:grab:)` | none (Menu Crane, retired into Mac Daddy 1.17.0) | Mendoza's head with a grab bucket: open while searching, shut on a copy, open and empty on no results. `grab` (seconds into `menuCraneGrabDuration`, see `craneGrab(at:)`) drops the bucket open, snaps it shut and lifts it home. |
| `apollo(level:online:)` | Apollo Monitor | An Apollo Twin face whose knob's tick ring lights with the monitor level; dimmed when the level cannot be changed. |
| `camcorder(recording:focus:)` | MacRecorder | Manny, a camcorder whose tally light and lens turn red while recording; `focus` closes and reopens his lens's iris. |
| `octopus(fraction:)`, `raccoon(active:)`, `bin(active:)`, `battery(charge:color:)` | — | Not used by a current app: an octopus that gains arms and reddens with load, a raccoon and a wheelie bin that sleep when paused, and a battery with a face that fills with the charge (Battery Time draws its own glyph). |

Since StatusItemKit 0.18.0, `chameleon(…)` and `chameleonLickDuration` are
deprecated forwarders to `iguana(…)` and `iguanaLickDuration`.

### Mascot animations

Ten glyphs animate twice a minute, on the minute and the half minute: Archimedes blinks (Claude Usage), Menu
Pimp grins with a gold gleam (Mac Daddy), Carol runs (SoundChain), Iguanamous
licks (VPN & DNS), Volta blinks
while his charge sloshes (Battery Time), Apollo blinks (Apollo Monitor), a
gleam sweeps round Lumen's rays (KeyLight), Manny focuses his lens (MacRecorder),
Gertie opens her front door a crack (Homestead) and Major Pane salutes (Major Pane, formerly Panes; with its grid icon chosen,
the windows slide into their tiles instead, and with Armonitor chosen he laps his monitor).

`MinuteCue` keeps them from moving at once. Every app wakes on each cue (the
wall clock's :00 and :30, `MinuteCue.interval` apart) and waits one second for
each app ahead of it in `MinuteCue.order` that is running, in the order above.
No coordination is needed beyond that list: every app reads the same running
set at the same moment. The timer is re-aimed each cue and after wake or a
clock change, so it never drifts.
Everything is skipped under Reduce Motion. `IconAnimation` drives the frames
at 60 fps whether or not a menu is open.

Carol also walks outside the cue, to the loudness of the sound SoundChain is
playing (`CaterpillarWalk`); she skips her run while she walks.

Major Pane, with the Armonitor icon chosen, also plays `MonitorLizardLap` at launch, when a new display
appears and when Night Shift turns on or off; his regular lap stays in
the icon (`monitorLizard(…, lap:)`).

## The Icon menu

Any app with a meter icon can offer the same picker (shape, seven colour
presets and the macOS colour panel) in three lines:

```swift
let appearance = MeterAppearance(defaultStyle: .arc)
lazy var appearanceMenu = AppearanceMenu(appearance: appearance) { [weak self] in
    self?.redraw()          // called whenever a choice changes
}

// ...while building the menu:
menu.addItem(appearanceMenu.menuItem())     // an "Icon" item with the picker under it

// ...or, in the shared foot, where it lands right below Settings ▸:
SettingsMenu.addFooter(to: menu, appName: "Demo", appearance: appearanceMenu)
```

Then draw with what the user chose:

```swift
controller.setIcon(appearance.image(fraction: fraction))
// or, when the app has its own severity ramp:
controller.setIcon(MeterIcon.image(style: appearance.style, fraction: fraction, color: myColor))
```

Notes:

- **`styles:` defaults to `MeterStyle.proportional`**, which omits `.dot`: a
  dot ignores the fraction, so it cannot do a percentage icon's job. Pass
  `MeterStyle.allCases` for an app whose icon shows state rather than a level.
- **Treat `appearance.color` as the resting colour.** If your app escalates
  (`Severity`), keep your warning colours for the upper bands; a meter that
  looks the same at 5% and 95% no longer says anything.
- **An app whose colour is not one number can supply its own colour block.**
  Pass `colorItems: { submenu in ... }`; it is called after the shapes and
  their separator, in place of the presets and the panel, and the app owns
  those items' persistence and redraw.
- **An app whose colours are all data can offer none.** Pass
  `offersColour: false` and the submenu is shapes only. Claude Usage does
  this: its owl's pupils and its bars are `MeterColor.usage(fraction)`, so a
  colour preference would only contradict them.
- **The default colour is the Green preset, not `NSColor.systemGreen`.** The
  system colour is dynamic and resolves to a different hex in dark mode, so it
  would never match a preset and a fresh install would show "Custom Colour…"
  ticked.
- **Colours persist as hex**, not archived `NSColor`: readable in
  `defaults read`, stable across OS versions, and fixable by hand.
- **Retain the `AppearanceMenu`.** It is the menu items' target, and
  `NSMenuItem` does not retain its target. It releases the shared colour panel
  when the panel closes, so one app's picker cannot write into another's
  preference.

## Building a `.app` bundle

`scripts/make-app.sh` wraps a SwiftPM executable product into a signed `.app`.
Run it from your package root; it reads `./Resources/Info.plist` and writes
`./build/<DisplayName>.app`:

```sh
scripts/make-app.sh <ProductName> [<BundleDisplayName>]
# e.g.
scripts/make-app.sh StatusItemKitDemo
scripts/make-app.sh BatteryTime "Battery Time"
```

Your app provides its own `Resources/Info.plist` with `LSUIElement=true` (no
Dock icon) and a real bundle identifier; use this repo's
[`Resources/Info.plist`](Resources/Info.plist) as the template.

> **The `codesign` step is mandatory.** `UNUserNotificationCenter` silently
> drops notification requests from unsigned bundles, so notifications appear
> not to fire if the signature is missing.

### Versioning

The version comes from git, not `Info.plist`: `make-app.sh` stamps the
consuming repo's nearest `vMAJOR.MINOR.PATCH[-prerelease]` tag into the bundle
and **refuses to build without one**. In a Menumon app you don't tag by hand;
see [Releases](#releases-every-push-is-one).

| Key | Tagged, clean build | 3 commits past the tag, uncommitted edits |
|---|---|---|
| `CFBundleShortVersionString` | `1.2.0` | `1.2.0` |
| `CFBundleVersion` | `abc1234` | `abc1234.dirty` |
| `StatusItemKitVersion` | `1.2.0` | `1.2.0+3.gabc1234.dirty` |

The Settings submenu (`SettingsMenu`) ends with a disabled "Version …" row
showing `StatusItemKitVersion`, so any two builds can be told apart from the
menu.
Bump MAJOR for a breaking change in behaviour or settings, MINOR for a
feature, PATCH for a fix.

### Stable signing (so TCC grants survive rebuilds)

An ad-hoc signature has no stable identity, so every rebuild produces a new
code hash (CDHash). macOS keys TCC permissions such as Accessibility and
Screen Recording to that hash, so an ad-hoc app **loses its grant on every
rebuild**.

Run once to install a self-signed code-signing identity in your login
keychain:

```sh
scripts/setup-signing.sh   # idempotent; creates "StatusItemKit Local Signing"
```

`make-app.sh` signs with the first of: `$STATUSITEMKIT_SIGN_ID`, the
`StatusItemKit Local Signing` identity, or ad-hoc. A real identity gives the
bundle a stable Designated Requirement (the certificate's leaf hash, not the
CDHash), so a TCC grant survives rebuilds.

## Releases: every push is one

Every Menumon app (and StatusItemKit and HotkeyKit) follows one rule: **every
push is a release, and every release has a changelog entry.** Before pushing,
add a section to the top of the repo's `CHANGELOG.md`:

```markdown
## [1.3.0] - 2026-09-26
### Changed
- What changed, for someone who uses the app.
```

When it reaches `main`, GitHub tags `v1.3.0` on that commit and publishes a
GitHub Release with the section as its notes. Every guard runs
[`scripts/release/check-release.sh`](scripts/release/check-release.sh): the
section must be new, dated, non-empty and above every existing tag.

- **`.github/workflows/release.yml`** in each app calls the reusable
  [`menumon-release.yml`](.github/workflows/menumon-release.yml). (The
  deprecated `menubarn-release.yml` is a copy that still works and warns on
  every run; keep its jobs identical to `menumon-release.yml`.) It runs on every push to `main` (merged PR or direct
  push, from any machine) and does the tagging. A push without a new version
  fails the run.
- **A `pre-push` hook** refuses the push locally, before GitHub sees it.
- **Pull requests** run the same check, and branch protection on `main` makes
  it required: a PR whose `CHANGELOG.md` has no new, correctly formatted
  version **cannot be merged**, unless its tip commit says `[no release]`,
  which passes the check without a version bump (and so without a tag).
- **The app must launch.** On a PR that carries a release, the check (on a
  GitHub macOS runner) also builds the app with `scripts/build-app.sh`,
  against StatusItemKit and HotkeyKit `main`, and runs
  [`scripts/release/smoke-launch.sh`](scripts/release/smoke-launch.sh) on each
  `build/*.app`: it must still be running 5 s after it appears. An app that
  dies at launch (Menu Crane 1.3.0) **cannot be merged**; the log shows why
  (the crash report's exception and top frames on a Mac; the runner writes
  none, so there the crashing thread's backtrace under `lldb`). Repos without `build-app.sh`
  (StatusItemKit, HotkeyKit) skip it. On a Mac, parity runs the same check on
  every build before installing it.

**One naming convention.** Versions are `vX.Y.Z` tags, changelog sections are
`## [X.Y.Z] - YYYY-MM-DD`, and a GitHub Release is titled with its tag,
`vX.Y.Z`, never "AppName X.Y.Z". Only the workflow makes releases; if one is
created by hand, the workflow retitles it to its tag and fails the run so it
is noticed.

Set a repo up with `scripts/release/adopt.sh` (no arguments: every Menumon app
in `~/Code`, StatusItemKit and HotkeyKit; or pass repo paths). It backfills
`CHANGELOG.md` from the existing tags, writes the workflow, points the repo's
`core.hooksPath` at `scripts/release/hooks`, and sets the branch protection
that requires `release / check` to merge (needs `gh`). It commits nothing;
commit its files with `[no release]`.

### Things to know

- **Not a release?** Put `[no release]` in the tip commit's message, for
  setup, CI, tooling or developer docs that change nothing a user runs. Every
  guard skips it, and a PR marked that way can merge without a version.
- **Never `gh pr merge --admin`.** Branch protection doesn't bind admins (so
  a direct push to `main` still works, guarded by the hook and the push job),
  which means `--admin` would force a blocked PR through. Fix the PR.
  `git push --no-verify` skips only the local hook; GitHub still checks.
- **Merge with plain `gh pr merge --merge`** once the check passes. The repos
  don't allow auto-merge, so `--auto` does nothing.
- **`## [Unreleased]`**: some changelogs were backfilled with commits made
  since the last tag. The next push turns that section into its version
  (rename the heading, add the date, reword the entries for a user).
- **Don't tag by hand.** The workflow tags; a hand-made tag for the same
  version makes the run fail. After a merge, `git pull` to fetch the tag, then
  rebuild so the menu shows a clean version instead of `+N.gSHA`.
- **The workflow uses StatusItemKit `main`.** Every app's run checks out
  StatusItemKit's `main` for `check-release.sh` and `smoke-launch.sh` (and
  builds against it), so merge a fix to the release scripts here before
  relying on it in another repo. To try a branch of them from an app's PR,
  point its `release.yml` at `menumon-release.yml@<branch>` with
  `with: {kit-ref: <branch>}`, and don't merge that.
- **The hook is per repo, per machine.** It lives in each repo's local git
  config, not a global `core.hooksPath`, which would disable every other
  repo's own hooks. A fresh clone has no hook until it is re-armed: every
  app's `install.sh` and the macOS setup suite run
  `scripts/release/adopt.sh --hooks-only`, which you can also run by hand. The
  GitHub check applies regardless.
- **Run the launch check by hand** with
  `../StatusItemKit/scripts/release/smoke-launch.sh "build/<App>.app"`. It is
  safe beside the installed copy: a new hidden instance with a scratch `HOME`
  and `CFFIXED_USER_HOME`, its defaults domain put back if the launch changed
  it, stopped after 5 s. Apps without `LSUIElement` are not launched.
  `scripts/release/test-smoke-launch.sh` tests it with tiny compiled fixtures.
  It runs on PRs, not in the pre-push hook: a release build takes minutes.
- **Push over SSH.** Pushing a change to `.github/workflows/` over HTTPS needs
  a token with the `workflow` scope; the SSH remotes (`git@github.com:…`) need
  nothing extra.

## Parity: install.sh hands off

On a Mac parity syncs, `~/Applications/<App>.app` links to parity's staged
build, so each app's `install.sh` asks parity instead of building:
`scripts/parity/handoff.sh <repo-dir>` installs the app on this Mac if it
lacks it, runs a cycle for the repo, waits for it (`PARITY_WAIT`, default
900 s) and opens the app if it isn't running. Parity builds committed work
only, so it warns about uncommitted changes and unpushed commits on `main`.

A local build would be a second copy with the same bundle id: LaunchServices
can launch it in place of parity's (Menu Crane ran a three-week-old
`build/` copy that way, 2026-10-20), and once `~/Applications` links to it
parity treats the app as installed by hand and stops syncing it.

- `PARITY=off ./install.sh` builds and links locally anyway.
- A repo parity doesn't sync (or leaves out) builds locally as before.
- If parity syncs the app but the coordinator is unreachable, `install.sh`
  fails and builds nothing.

## Development

```sh
swift test                          # unit tests
./scripts/make-app.sh StatusItemKitDemo && open build/StatusItemKitDemo.app
```

The tests cover the pure logic: severity, shell, menu layout, meter and
character icons, illustrated icons, the Icon menu and appearance, login
parsing, the yield protocol and the minute cue. AppKit and system glue
(`StatusItemController`, `LoginItem`, `Notifier`) is verified by running the
demo.

`scripts/capture-menu.sh <ProcessName> <output.png>` captures a running app's
open menu for README screenshots (needs Accessibility and Screen Recording for
the terminal). The mascot images in each app's README and on the Menumon site
are rendered from this code by `art/glyphs/render-glyphs.sh` in the
widgets.nicksmith.software repo; run it after changing a glyph.

## The menu-bar suite

One of the two frameworks behind Menumon, a suite of macOS menu-bar apps that
share one build-and-sign script and one installer and sit in the same bar
together.

| App | What it does |
|---|---|
| [Claude Usage](https://github.com/nicholaspsmith/claude-usage-menubar) | Claude Code plan limits, resets, and live agent sessions |
| [Apollo Monitor](https://github.com/nicholaspsmith/apollo-monitor-menubar) | Apollo audio-interface monitor level |
| [Battery Time](https://github.com/nicholaspsmith/battery-time-menubar) | Time remaining, power mode, and 24h usage |
| [VPN & DNS](https://github.com/nicholaspsmith/vpn-dns-menubar) | An iguana for Mullvad + Tailscale state, with a DNS watcher |
| [Mac Daddy](https://github.com/nicholaspsmith/mac-daddy-menubar) | Kills media trackers, trashes stale downloads, reaps hung processes, watches the UA mixer engine, sweats as your process count climbs, and (optionally) a ⌘Space launcher for apps, arithmetic, unit conversions and emoji |
| [KeyLight](https://github.com/nicholaspsmith/keylight-menubar) | Ctrl+brightness keys remapped to keyboard backlight |
| [Homestead](https://github.com/nicholaspsmith/home-assistant-menubar) | Home Assistant dashboards and device controls in the menu |
| [Major Pane](https://github.com/nicholaspsmith/major-pane-menubar) | Window shortcuts, a layout grid and edge snapping, plus external-monitor brightness and contrast, the built-in screen from dimmer than macOS allows to XDR, and Night Shift |
| [SoundChain](https://github.com/nicholaspsmith/soundchain-menubar) | One chain of Audio Unit effects over all system audio |
| [MacRecorder](https://github.com/nicholaspsmith/MacRecorder) | Screen recording with system audio |
| [Barn](https://github.com/nicholaspsmith/menubar-barn) | macOS 26 and earlier only: hides a block of status icons by width (on macOS 27, use System Settings ▸ Menu Bar) |

| Framework | |
|---|---|
| **StatusItemKit** | Status-item lifecycle, polling, menus, meter and mascot icons, the shared Icon picker |
| [HotkeyKit](https://github.com/nicholaspsmith/HotkeyKit) | CGEventTap engine for intercepting and remapping global keys |

Install the whole suite on a fresh Mac with
[macOS Dev Environment Setup](https://github.com/nicholaspsmith/MacOS-Dev-Environment-Setup):

```bash
git clone https://github.com/nicholaspsmith/MacOS-Dev-Environment-Setup.git
cd MacOS-Dev-Environment-Setup && ./bootstrap.sh --all
```

## License

Copyright (c) 2026 Nicholas Smith. Licensed under the
[Mozilla Public License 2.0](LICENSE). You may use, modify, sell and
redistribute this software, including inside proprietary products, provided
the copyright notice and license stay on these files and any modified
versions of them are made available under the same license.
