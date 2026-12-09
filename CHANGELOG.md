# Changelog

Every push to `main` is a release. Before pushing, add a `## [X.Y.Z] - YYYY-MM-DD`
section at the top with `- ` entries (minor for features, patch for fixes); if an
`## [Unreleased]` section is waiting, turn it into that section. GitHub tags it
and publishes the section as the release notes; a push or pull request
without one is refused (`[no release]` in the tip commit is the only exception).
Versions follow [Semantic Versioning](https://semver.org/). The full rule:
[StatusItemKit — Releases](https://github.com/nicholaspsmith/StatusItemKit#releases-every-push-is-one).

## [0.40.1] - 2026-12-09

- VPN & DNS is now called Iguanamous, after its mascot. Its new bundle ID, `com.nicholaspsmith.Iguanamous`, keeps its turn in the twice-a-minute mascot animations, right after Carol

## [0.40.0] - 2026-11-10

- `IconTilePicker` can space its tiles evenly: given a `columnWidth` (`IconTilePicker.columnWidth(for:)` spreads them across the form) each tile sits in a column of that width whatever its name, and a long name shrinks slightly to fit instead of being cut off.

## [0.39.0] - 2026-11-10

- New `MeterColor.healthAdaptive` (and `healthOnDark`): the usage ramp for a menu's bars and text. It is bright on a dark menu and deep on a light one, so it reads on both.
- The owl's pupils stand out from his eyes at every usage. The green-to-red ramp is now a brighter green (`#00860B`) deepening through orange to a strong red (`#A50000`), in place of a light orange-red that washed out against a tired, pink eye.

## [0.38.4] - 2026-11-03

- A folding menu section with read-only rows (Battery Stats) no longer widens the menu when it opens. The menu starts just wide enough for the section's longest line, so its width stays the same whether the section is open or folded.

## [0.38.3] - 2026-11-03

- A folding menu heading now opens in every app. A menu that auto-enables its items (the default) disabled the heading, so clicks did nothing.

## [0.38.2] - 2026-11-03

- A keep-open menu row's image (a status dot) now sits in the checkmark column, so the row's title lines up with every other item instead of being pushed right. A row showing a tick still draws its image in front of the title.

## [0.38.1] - 2026-11-03

- A keep-open menu row with an image (a status dot) is now wide enough for the image as well as its title, so a long row is no longer clipped at the end.

## [0.38.0] - 2026-11-03

- New shared Preferences window, the Menumon convention after Mac Daddy's: `PreferencesPane` (the "<App> Preferences" window, Esc / ⌘W close it), `PreferencesForm` (grouped form with the version at the foot), `StartAtLoginToggle`, `PreferencesNote`, `IconTilePicker`, and `PreferencesMenu.addFooter` for the Preferences… (⌘,) and Quit foot. It replaces the Settings submenu (#56).
- New shared menu rows: `KeepOpenMenu` leaves the menu open when an option is picked (all but Quit and "…" items), with `pickOne` for radio sets; `FoldingSection` adds a heading that folds its rows away (chevron down folded, up open); `InfoMenuItem` makes read-only rows that always draw grey, even when inserted while the menu is open (#57).

## [0.37.1] - 2026-11-02

- Apollo Monitor's icon keeps showing the level while it is grey (Accessibility not granted, or the engine or the Apollo not reachable): the arc lights the level's ticks in grey instead of going dark, so it still tracks the level while the grey says it can't be changed right now. `CharacterIcon.apollo(level:online:false)` now lights the same ticks as online, in grey rather than `tickColor`

## [0.37.0] - 2026-11-02

- The minute cue no longer waits for Menu Crane: it is retired into Mac Daddy 1.17.0, so Panes moves up a second
- Mendoza's drawing and grab stay in `CharacterIcon` (no app shows him now); the README's app table and mascot list drop Menu Crane, and Mac Daddy's row mentions its launcher; the release adoption script no longer lists Menu Crane, and now lists Mac Daddy, which it had been missing

## [0.36.0] - 2026-11-01

- The minute cue no longer waits for Monitor Lizard: it is retired into Panes, so the apps after it each move up a second
- Armonitor's drawing and his lap stay, now used by Panes' Armonitor icon; the minute-cue comment says what Panes does on the cue
- The release adoption script no longer lists Monitor Lizard, and the README's app table and prose describe Panes as the app that does window shortcuts, brightness and Night Shift
- Fixed a compiler warning in the house glyph (a `return` followed by a newline)

## [0.35.0] - 2026-10-20

### Changed

- Icon moves out of Settings: `SettingsMenu.addFooter` now puts the `appearance:` picker in the main menu, directly below `Settings ▸` and above Quit, instead of inside the Settings submenu. Settings keeps the app's own items, Start at Login and the version. Apps passing `appearance:` get the new layout with no change
- `addFooter` takes `belowSettings: (NSMenu) -> Void`, for an app's own top-level items in that same slot (a hand-built Icon picker, a Color submenu), after the shared Icon and before Quit
- `SettingsMenu.item(appearance:)` is unchanged and still puts Icon inside the submenu (the old placement), for callers that build their own foot

## [0.34.0] - 2026-10-16

- `setIcon(_:)` draws the icon on a layer of its own, so an animation frame costs a layer swap instead of a redraw of the status button: SoundChain's main thread while Carol walks went from 16.2% of a core to 0.35% (measured 2026-10-16). Same API; every app gets it. The button keeps a transparent placeholder of the icon's size, so widths, menus and highlights are unchanged; the icon follows the display's scale and the bar's light or dark appearance, for templates and for colours resolved at draw time alike

## [0.33.0] - 2026-10-15

- `CharacterIcon.owl(leftEye:rightEye:closure:)`: the owl with each eye its own meter. An eye's lid drops with its fraction and its white and pupil redden with that same fraction, as both do with `weekly` in `owl(session:weekly:)`; `closure` lowers both lids (a blink, eyes kept shut) without changing the colours. `owl(session:weekly:)` draws as before
- Both owl calls take `pupils:`, a colour for each eye's pupil in place of the green-to-red ramp, for an app that lets the user pick them; the whites still go bloodshot with the data

## [0.32.0] - 2026-10-15

- Carol can sleep: `CharacterIcon.caterpillar` takes `sleeping:` (seconds into her sleep, looping every `caterpillarSleepLoop`, 3 s). Her eye shuts, her body swells and settles with each breath while her head lifts a little and nods back, and two Zs take turns rising over her back, growing and fading. In Polly's dozing manner and at her 6 frames a second (`caterpillarSleepFrames`, 18 a loop), each drawn once and cached. Asleep wins over a run or a walk, and she never leaves the icon, headphones on or off

## [0.31.1] - 2026-10-15

- Fix: Carol's once-a-minute run no longer cuts the top of her headband off flat. Her head now nods as little as it does when she walks, which keeps it inside the icon

## [0.31.0] - 2026-10-15

- Carol walks as hard as she is told: `CaterpillarWalk.advance(by:drive:)` takes a drive of 0 … 1 that sets both how high she steps and how fast (0.6 to 1.8 strides a second). She rises to it within 0.1 s and settles over 0.4 s. `advance(by:walking:)` stays, as drive 1 or 0
- Her height is drawn in six steps, so every pose of the walk is cached, not just full stride; she is advanced 24 times a second (`frameInterval`)

## [0.30.0] - 2026-10-15

- Carol can walk: `CharacterIcon.caterpillar` takes `walking:`, a `CaterpillarWalk` the app advances for as long as it likes. A hump rolls from her tail to her head, each segment stepping its feet forward as it lifts, and she eases in and out over 0.3 s. Slower than her once-a-minute run and a different motion. The 18 frames of a stride are each drawn once and cached, so a long walk costs next to nothing

## [0.29.0] - 2026-10-09

- `CharacterIcon.caterpillar` takes `headphones:` (default on): off, Carol wears them round her neck, the band a collar under her chin with the earpad hanging from it, for SoundChain to show when it is not keeping her headphones to this Mac

## [0.28.0] - 2026-10-08

- Mendoza grabs once a minute: `CharacterIcon.menuCrane(state:grab:)` drops the bucket open, snaps it shut and lifts it home over `menuCraneGrabDuration`, with `craneGrab(at:)` giving the phases
- Menu Crane and Panes take their turns in `MinuteCue.order`, after Homestead

## [0.27.0] - 2026-10-07

- `CharacterIcon.apollo` takes a `tickColor` for the lit ticks (default green), so an app can show muted or dimmed in the arc itself

## [0.26.1] - 2026-10-06

- Ticking or unticking a checkbox in a menu no longer shifts the other items sideways: the checkmark column now stays put whatever is ticked

## [0.26.0] - 2026-10-06

- feat: `ToggleMenuItem`: a checkbox menu item that keeps the menu open. Click it, or highlight it with the arrow keys and press Return or Space, and the tick flips and `onToggle` runs while the menu stays up. It looks exactly like a native checkbox row, light and dark
- Settings ▸ Start at Login uses it, so turning it on or off no longer closes the menu

## [0.25.0] - 2026-10-05

- feat: `SettingsMenu`: one Settings submenu for every app (the app's own settings, Icon, Start at Login, and the version in grey at the bottom), and `addFooter` for Settings + Quit

## [0.24.0] - 2026-10-05

- Gertie's weather moves: `house(…, weatherPhase:intensity:)` loops gently over `houseWeatherLoopDuration` (24 s). The sun gleams and slowly turns, the moon glows and a star twinkles, clouds drift or pass behind the roof, rain and snow fall beside the walls (from under the eaves, never across the windows), fog banks slide, gusts blow out and fade, and a storm's bolt flickers about every eleven seconds. Phase 0 is the still glyph, unchanged
- `intensity` (0 … 1) sets how hard it rains or snows: from a few drops to a downpour, and how fast the rain falls. Nil keeps each weather's usual look
- `houseWeatherFrameRate(_:)` says how many frames a second each weather is worth drawing (8–12), so an app can skip the frames in between

## [0.23.0] - 2026-10-05

- Manny (MacRecorder's camcorder) has one lens, the one in his face: the second lens hood out his side is gone, and the glyph is 20 pt wide instead of 24
- Iguanamous sits a little further right on his branch, so the tongue's wrap round it is never cut off, and the backs of the tongue's and tail's curls now pass fully behind the wood

## [0.22.0] - 2026-10-05

- The mascots animate twice a minute, on the minute and the half minute, instead of once. `MinuteCue.interval` and `MinuteCue.nextCue(after:)` give the cadence; `nextMinute(after:)` is unchanged

## [0.21.0] - 2026-10-05

- Lumen shimmers: `lumen(keycap:level:active:shimmer:)` sweeps a gleam once round his rays, each lit ray flaring and the unlit ones glowing faintly as it passes (`lumenShimmerDuration`, 1.2 s)
- Manny focuses: `camcorder(recording:focus:)` closes his lens's iris and opens it again while a glint crosses the glass (`camcorderFocusDuration`, 0.9 s). He is the Unblinking Eye, so his eyes stay put, and nothing moves while he records
- Gertie welcomes you: `house(…, door:)` swings the front door open a crack and shuts it, lamplight in the gap when a light is on (`houseDoorDuration`, 1.2 s)
- KeyLight, MacRecorder and Homestead take their turns in `MinuteCue.order`, after Apollo Monitor

## [0.20.0] - 2026-10-05

- Apollo blinks: `apollo(level:online:blink:)` squashes his eye buttons shut, and `apolloBlinkDuration` / `apolloBlinkClosure(at:)` give the 550 ms blink. Apollo Monitor takes its turn in `MinuteCue.order`, last

## [0.19.0] - 2026-10-05

- Battery Time takes its turn in the once-a-minute animations, after Monitor Lizard (`MinuteCue.order`)

## [0.18.0] - 2026-10-05

- VPN & DNS's mascot is now Iguanamous, an iguana: dewlap, a crest of spines, a ringed tail and clawed feet. The tail and tongue still wrap the branch for Tailscale and Mullvad, the eye still turns cyan for accept-dns, and the colours are unchanged
- `CharacterIcon.iguana(…)` and `iguanaLickDuration` replace `chameleon(…)` and `chameleonLickDuration`, which still work and are marked deprecated

## [0.17.0] - 2026-10-05

- feat: Homestead's house has weather. `house(…, weather:night:)` draws a `HouseWeather` around the cottage — sun or moon behind the roof, clouds over it, rain, snow, sleet or lightning beside the walls, fog, wind — and never across the windows. Without a weather the glyph is unchanged

## [0.16.3] - 2026-10-02

- Builds again with Swift 6.2: the Bernstein sum in a mascot's tongue curve is split so the compiler can type-check it (every app depending on StatusItemKit failed to build). The drawing is unchanged

## [0.16.2] - 2026-10-02

- Armonitor's full-screen lap (`MonitorLizardLap`) is about 15% faster: 3.4 s instead of 4

## [0.16.1] - 2026-10-02

- Armonitor's full-screen lap (`MonitorLizardLap`) takes 4 s instead of 8

## [0.16.0] - 2026-10-02

- feat: Armonitor's minute animation is now a lap of the monitor in the icon: `monitorLizard(…, lap:)` takes him counterclockwise round the glass on the bezel and back into his pose (3 s). `MonitorLizardLap`, the full-screen run, is unchanged and is now for apps to play on their own events

## [0.15.0] - 2026-10-02

- feat: `MinuteCue`: each animated mascot animates once a minute, a second after the one ahead of it (Archimedes, Menu Pimp, Carol, Caveepyan, Armonitor, counting only the apps that are running); skipped under Reduce Motion
- feat: `IconAnimation` drives an icon animation at 60 fps, including while a menu is open
- feat: Menu Pimp's grin: `macDaddy(…, grin:)` widens his smile to show white teeth while a gold gleam crosses them (550 ms, linear)
- feat: Carol's run: `caterpillar(…, running:)` scissors her feet, each one opposite its neighbour, while a bob ripples from tail to head (1 s)
- feat: Caveepyan's lick: `chameleon(…, lick:)` flicks her tongue at the air, or unwinds it from the branch, reels it in and wraps it again (1 s)
- feat: Armonitor's lap: `MonitorLizardLap` sends him out of the monitor and counterclockwise round the screen in an 8 s overlay; `monitorLizard(…, lizard: false)` draws the monitor without him while he is away
- Mascots renamed: Armando is Armonitor, Mac Daddy is Menu Pimp

## [0.14.0] - 2026-10-02

- The reusable release workflow is now `menumon-release.yml`. Repos calling the old `menubarn-release.yml` keep releasing unchanged, with a warning on each run asking them to switch

## [0.13.0] - 2026-10-01

- Illustrated icons: `IllustratedIcon` composes menu-bar images from mascot art plus live overlays; Mac Daddy (`macDaddy(art:…)`) and Lumen (`lumen(keycap:…)`) use it

## [0.12.3] - 2026-10-01

- Monitor Lizard's glyph is redrawn in the storybook style and faces left like its mascot

## [0.12.2] - 2026-10-01

- Mac Daddy's glyph now matches his mascot: dark brown skin and a grey beard

## [0.12.1] - 2026-10-01

- Mac Daddy's hat tip no longer clips the feather, and a sweat drop no longer hides under the brim

## [0.12.0] - 2026-10-01

- New `CharacterIcon.macDaddy(level:asleep:flourish:)`: Mac Daddy, a tiny pimp whose suit and sweat follow process load, who sleeps when his duties are paused, and who tips his hat or flashes his chain after a sweep; one 24x22pt canvas for every state

## [0.11.0] - 2026-09-28

- `StatusItemController.isSuppressed` takes the item off the bar when the app has nothing to show, independent of a manager's yield; uses `isVisible`, since on macOS 27 a zero-width item leaves a ~16pt gap
- New `CharacterIcon.bin`, `raccoon` and `camcorder`, redrawn in the caterpillar's storybook style (ink outlines, shading, faces); each state shares one canvas so the bar never shifts

## [0.10.0] - 2026-09-27
### Added
- `CharacterIcon.caterpillar(effects:state:)`: SoundChain's caterpillar in black headphones. One segment lights per running effect (up to five); green processing, grey bypassed, red on an error. Drawn at 8x and downsampled to crisp 2x and 1x bitmaps, and cached.

## [0.9.0] - 2026-09-26
### Added
- `CharacterIcon.menuCrane(state:)`: Mendoza, Menu Crane's crane, in four states (idle, searching, grabbed, miss).
- Menu Crane joins the release kit's app list.

## [0.8.0] - 2026-09-26
### Added
- `adopt.sh` sets branch protection on `main`: a PR cannot merge until
  `release / check` passes, i.e. until it carries a new version or its tip
  says `[no release]`. Applied to every Menubarn repo.

## [0.7.0] - 2026-09-26
### Added
- Pull requests to a Menubarn repo fail unless `CHANGELOG.md` carries a new,
  correctly formatted version (or the tip commit says `[no release]`).
- A GitHub Release made by hand is retitled to its tag, `vX.Y.Z`, and the run
  fails so it is noticed: one naming convention for every release.
### Changed
- `adopt.sh` writes the app workflow with `pull_request` and `release`
  triggers; re-run it to update an adopted repo.

## [0.6.1] - 2026-09-26
### Fixed
- The release check no longer exits silently in a repo with no tags yet (its
  first release); `adopt.sh` backfills such a repo's whole history under
  `[Unreleased]`.

## [0.6.0] - 2026-09-26
### Added
- `scripts/release/adopt.sh --hooks-only` re-arms the pre-push hook in every
  Menubarn repo cloned here, without touching files; the apps' `install.sh`
  and the macOS setup suite run it.
- HotkeyKit joins the release rule.
### Changed
- README: "Things to know" for releases — `[no release]`, `[Unreleased]`
  sections, never tagging by hand, the per-repo hook, pushing over SSH.

## [0.5.0] - 2026-09-26
### Added
- Every push is a release: `scripts/release/` holds the rule (`check-release.sh`),
  a `pre-push` hook, and `adopt.sh`, which puts an app under it; the reusable
  `menubarn-release.yml` workflow tags each push to `main` and publishes its
  changelog section as a GitHub Release.
- This changelog, backfilled from the existing tags.

## [0.4.0] - 2026-09-26

- feat: owl pupils and usage bars run #005401 → #FF5401; small veins; veins only in the last quarter

## [0.3.0] - 2026-09-26

- feat: owl pupils run green→yellow→orange→red; veins fade in with the week
- feat: owl lids follow the session, the week reddens its eyes

## [0.2.0] - 2026-09-23

- feat: stamp the version from the nearest vX.Y.Z tag, and AppVersion.menuItem() to show it
- LICENSE: name the copyright holder above the MPL text
- License: Mozilla Public License 2.0
- feat: accept-dns is cyan, not green
- feat: a longer, flatter chameleon
- feat: give the chameleon a chameleon's body
- feat: the dorsal crest becomes a real fin
- feat: the chameleon rests in olive rather than branch brown
- feat: redraw the chameleon, and give each connection its own limb
- feat: the chameleon gains the owl's level of detail
- feat: the house glyph gains cottage detail
- feat: draw the house glyph as a solid silhouette
- CharacterIcon: redraw the monitor lizard as the leopard-gecko mascot
- docs: LoginRequest and LoginCLI in the API table
- feat: house character icon for Homestead
- feat: shared --login CLI for every menu-bar app
- tweak: owl whites go properly pink as the lid drops
- CharacterIcon: monitor lizard — bigger screen, dark-green lizard
- CharacterIcon: colour the monitor lizard — tan spotted lizard, yellow screen fill
- test: pixel-sample the monitor lizard's screen fill and amber tint
- feat: monitor lizard glyph — screen fills with brightness, amber for Night Shift
- feat: owl pupils take a colour each; AppearanceMenu colorItems lets an app supply its own colour block
- fix: setIcon and length only touch the status item when something changes (redundant sets relayout the bar and cancel an open menu)
- feat: menu open/close hooks and isSecondaryClick so an app can attach one native menu and build it per click; chameleon resting tail curls up open
- fix: popped menus run via NSMenu.popUp under the button, tracking the press natively; chameleon hard hat for Mullvad
- feat: chameleon — spots and a curled tail for Tailscale, yellow and a tongue for Mullvad, brown on its stick otherwise
- fix: popUp keeps the menu attached until tracking ends (menus flashed shut when another app was frontmost); chameleon on a stick with connection colours
- fix: status-item click handlers fire on mouse down so popped menus track the press like native menus
- tweak: owl veins run radially from pupil to rim
- feat: owl gets tired — pink whites and red veins as the lids drop; bigger beak under the eyes
- docs: Curtain is now Barn
- docs: Apollo Monitor described without the vendor name
- feat: camcorder gets a face — lens-eye, smile, viewfinder hat, record light on top
- docs: Apollo face in the CharacterIcon row
- feat: Apollo Twin face replaces the rocket — knob and tick ring as the mouth, squircle eyes
- docs: CharacterIcon in the API table; chameleon in the suite table
- feat: idle octopus is the four-armed one in green; no two-arm stage
- tweak: smiling octopus's face sits higher
- feat: idle octopus is a smiling green one with two arms, not a squid
- feat: octopus escalates by shape and colour — green squid, yellow four arms, orange eight, red eight — on one 28x22 canvas
- feat: owl is eyelid-brown all over; pupils lose their glint
- feat: chameleon larger and climbing at 35°, tongue level and tail trailing behind
- feat: key icon grows to the bar's full 22pt
- fix: key icon lights its first ray at any nonzero backlight, not from 7%
- feat: owl eyes are eyes — white, black pupil, brown eyelid that closes with usage
- feat: owl eye whites take the RGB complement of the fill for maximum contrast
- feat: chameleon climbs at an incline with a long hanging tail (Tailscale) and a tongue (Mullvad)
- feat: key 10% larger; chameleon 10% wider and taller
- feat: owl on a 32×22 canvas with eyes twice the size on white; chameleon 10% larger
- feat: octopus idles pale blue below 15% and always lights one tentacle; raccoon eyes red; a guy peeks out of the bin
- feat: the full character set — key, battery, camcorder, rocket, raccoon, bin; owl and octopus reworked; chameleon grows a tail per connection
- feat: CharacterIcon — owl, chameleon, octopus glyphs that carry data
- feat: MeterIcon.symbol — a flat-colour SF Symbol on the 18pt meter canvas
- docs: mention the Menubarn widget library
- docs: why a standalone app beats a SwiftBar plugin
- docs: add the Menubarn mascot to the README
- Shell.run: optional env overlay merged over the inherited environment
- Add capture-menu.sh, and advertise the suite
- Add a shared Icon menu: meter shape and colour
- feat: alert-free LoginItem.setEnabled for headless callers
- feat: popUp so a left click can present an arbitrary menu
- feat: yield by width, and optional left-click actions
- feat: expose status item length and autosave name
- feat: menu-bar yield protocol with self-healing restore
- Document the MeterIcon styles with a rendered sheet
- Add hard timeout to Shell.run so a hung child can't wedge callers
- feat: stable code-signing identity so TCC grants survive rebuilds

## [0.1.0] - 2026-06-22

- docs: README + MIT LICENSE
- feat: demo app dogfooding the framework
- feat: parameterized build/sign script + Info.plist template
- feat: StatusItemController + render funnel
- feat: LoginItem + Notifier system wrappers
- feat: MeterIcon drawing (dot + gauge/arc/pie/wedge)
- feat: MenuBuilder label-width math + view-based item
- feat: Shell command runner
- feat: package skeleton + Severity ramp
- docs: add StatusItemKit framework implementation plan
- docs: add StatusItemKit + menu-bar apps design spec
