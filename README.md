# Uniloop

An offline, single-player momentum racer for **macOS and Windows**. Ride a unicycle along twisting striped rails, tackle loops and vertical launches, choose alternate routes, and land tricks to earn points and speed boosts.

## Download and play

**[Play Uniloop in your browser](https://rwrife.github.io/uniloop/)** — the Web export is deployed to GitHub Pages after changes reach `main`.

**[Uniloop v0.2.0 — macOS and Windows](https://github.com/rwrife/uniloop/releases/tag/v0.2.0)**

| Platform | Download | Run |
| --- | --- | --- |
| macOS — Apple Silicon and Intel | [Universal Mac app](https://github.com/rwrife/uniloop/releases/download/v0.2.0/uniloop-macos-v0.2.0.zip) | Unzip and open `Uniloop.app`. |
| Windows — x86_64 | [Windows app](https://github.com/rwrife/uniloop/releases/download/v0.2.0/uniloop-windows-v0.2.0.zip) | Unzip and run `windows/uniloop.exe`. Keep its `.pck` file beside it. |

Both desktop apps support keyboard and gamepad controls. The Mac app is ad-hoc signed and has not been Developer ID signed or notarized; macOS may require approval in **System Settings → Privacy & Security** before opening it.

The v0.2.0 Windows release passed export, icon/metadata, and headless test checks in GitHub Actions. The universal Mac app passed architecture and signature checks and launched on macOS. All 52 local GUT tests passed. Physical gamepad operation has been validated by the project owner on desktop; browser gamepad validation is separate.

## Desktop screenshots

Captured from the actual game running on macOS with Godot 4.7.2 and the Forward+ renderer. Gameplay views use staged positions on the existing courses with the original HUD; these are game renders, not concept art. See the [capture instructions](docs/desktop-screenshots.md) to reproduce them.

![Uniloop desktop title screen with Quick Race, League, Options, and Quit](AppStore/screenshots/macos/07-title-screen.png)

| Canyon Ribbon | Neon Night |
| --- | --- |
| ![Unicycle riding a striped loop in Canyon Ribbon](AppStore/screenshots/macos/01-canyon-ribbon.png) | ![Unicycle inside a loop on the purple Neon Night course](AppStore/screenshots/macos/02-neon-night.png) |

| Sunny Sprint | Goo Gauntlet |
| --- | --- |
| ![Unicycle on a blue and green rail in Sunny Sprint](AppStore/screenshots/macos/03-sunny-sprint.png) | ![Unicycle above a dripping green goo section in Goo Gauntlet](AppStore/screenshots/macos/04-goo-gauntlet.png) |

| Choose your unicycle | Choose your track |
| --- | --- |
| ![Six unicycle colour options in the desktop selection menu](AppStore/screenshots/macos/05-choose-your-wheel.png) | ![Four tracks with length, speed, and difficulty ratings](AppStore/screenshots/macos/06-four-original-tracks.png) |

## What you can play

Choose **Quick Race**, pick one of six unicycle colours, select a track, and race after the countdown:

- **Sunny Sprint:** a short warm-up with gentle forks and a few goo pits. It is the updraft-fan course: a small spinning fan hung under the rail after every checkpoint.
- **Canyon Ribbon:** the classic zig-zag climb with loops, helix turns, launches, forks, and brown mud, and a golden spiral after every checkpoint. Brown wheel splatter and chunky mud retain their existing handling; extra clumps are disabled by Reduced Camera Shake.
- **Neon Night:** a faster course with boosts, loops, luminous LED rails and nightclub backdrop effects, and a pink bounce floor after every checkpoint. Reduced Camera Shake freezes background motion; High Contrast Mode dims it. The backdrop remains one opaque shader without extra lights or particles.
- **Goo Gauntlet:** a longer, harder course with extra forks, goo, rocket bumps, and a slime catapult after every checkpoint.
- **The Monopoly:** a dreary corporate climb with matte grayscale rails and a dark plaid backdrop and no stunt sections. Slime, flags, and your unicycle keep their colors. Deterministically scattered red apples are separate score pickups: each awards 100 points once per race, including after checkpoint resets, with reduced-motion applesauce confetti.
- **Rooftop Precision:** a skyline course built around repeated gaps, short landing rails and boosted upper stunt routes, with no loops or goo, every other stunt type (fans, spirals, bounce floors and slime catapults) between rooftops, and its own **springboards**: bendy planks ending at a gap. Jump on the yellow tip at the last second to pop way up, or simply hop the gap. Earn bronze or better on any two original courses to unlock it. All five previously shipped courses remain open, and an imported Rooftop record retains access.

Each course owns one stunt section, repeated after every checkpoint (Rooftop Precision mixes them all and adds springboards; The Monopoly has none): **bounce floors** (pink, striped rail stretches that visibly bend under your wheel; land on one or hop off it to be flung high, with bigger drops bouncing higher), **spirals** (golden coils that grab you automatically, whip you twice around the rail and pop you out on top with a boost; **Flip/Roll** pump for extra speed) and **updraft fans** (a small spinning fan hung under the rail blows rising wind streaks that lift you for long hang time) and **slime catapults** (green slime pools that swallow your wheel to a crawl, then erupt and fling you out far faster than top speed). Release left/right in the air as usual to avoid landing mid-twist. In-level instruction text is omitted to keep the course clear; checkpoint markers and the finish label remain. Features freeze on pause, reset cleanly at checkpoints, and are built from Godot primitives with no new assets or dependencies.

The track picker scrolls horizontally, with visible previous/next arrows and a scrollbar indicating more courses. Swipe, scroll, click the arrows, or use keyboard/gamepad left and right to browse; focused cards scroll into view.

Rails are one-way: land on them from above. Hold Up at a fork to choose the upper route. Jump over obstacles and goo, or use momentum to clear them. Flip, roll, side-flip, and tabletop in the air; clean landings earn points and a speed burst, while wipeouts cost points and stop the rider.

Finish a run to see your time, medal, points, stunt count, top speed, and wipeouts. The League screen shows local best times and medals. A translucent best-run ghost races beside you using the same fixed 60 Hz rider physics and saved controls, including checkpoint resets; countdown and pause freeze both racers. Only a strictly faster run replaces the best time and its matching ghost. Existing records remain intact without invented replay data. Replays are captured for runs up to 20 minutes; longer best runs retain their time but clear an older ghost. Damaged or incompatible replay data drops independently of records and settings, and unreadable save files are never overwritten by fallback progress. Options include keyboard remapping, text scaling, high contrast, reduced motion, camera shake, and audio settings.

Multiplayer is a disabled “coming soon” menu item. Desktop and Web are the current development targets; native Android and iOS work is deprioritized. The release above contains desktop apps only. Linux builds are not available.

## Controls

| Action | Keyboard | Gamepad position (Xbox label) |
| --- | --- | --- |
| Move left / right | A / D or Left / Right | D-pad or left stick left / right |
| Backflip / upper route | W or Up | D-pad or left stick up |
| Forward roll | S or Down | D-pad or left stick down |
| Jump | Space | Bottom face button (A) |
| Brake | Shift | Left face button (X) |
| Side-flip left / right | Q / E | Left / right shoulder (LB / RB), or triggers |
| Tabletop | X | Top face button (Y) |
| Pause | Escape | Start / Menu |
| Navigate menus | Arrows or Tab | D-pad or left stick |
| Select | Enter or Space | Bottom face button (A) |
| Back | Escape | Right face button (B) |

Prompts adapt to keyboard, Xbox, PlayStation, and Nintendo input. Keyboard gameplay bindings can be changed in Options.
Start / Menu (or Back / View) toggles pause from any controller, including controllers assigned a nonzero device ID after reconnecting.

Options has independent **Music Volume** and **Sound Effects Volume** sliders alongside Master Volume; changes apply immediately and are saved. New saves default music to 80% and effects to 50%. Gameplay effects are mixed 6 dB quieter, including for existing saves, without changing music loudness. Menu navigation plays a soft tick and selection plays a short beep, including while paused; both follow the Sound Effects and Master settings. D-pad/left-stick navigation and A confirm work in title, Options, pause, and results menus.

Race music starts as soon as the race scene opens, before the countdown, and continues without restarting at "RACE!". The orchestral intro, two carnival sections, and reprise play in shuffled order, with every section heard before the playlist reshuffles and no back-to-back repeats. Sections overlap with a three-second crossfade, keep playing until the finish, and pause together with the race. Title music still loops separately.

Each accepted checkpoint crossing plays a short boom under the race music and launches a large multicolor confetti plume high above the gate. The boom is mixed 3 dB below other gameplay effects and follows Sound Effects and Master volume. Its uncompressed PCM audio and the confetti emitters are prepared before racing, avoiding first-use file loading, decoding, or particle setup. The burst uses 96 larger pieces with a wide upward arc, clears after 1.5 seconds, and pauses with the game; Reduced Motion uses 24 gentler pieces lasting 0.8 seconds.

Finishing a valid race stops the race music and plays the finish cue with a crowd-cheering clip fading in over 0.6 seconds to -3 dB, 3 dB above other gameplay effects, then fading to silence over its final 0.5 seconds. The cheer plays once through the celebration/results, follows Sound Effects and Master volume, pauses with the game, and stops on restart or exit.

The rider's cosmetic lean follows travel through tricks and direction changes, easing up to 20 degrees at normal top speed and progressively increasing to 35 degrees at maximum boosted speed, with a smaller airborne lean. Losing desktop focus pauses the race. Space or controller A on Resume only resumes: release and press again to jump, without reopening Pause or triggering an unintended air pump.

## Privacy and saves

The game runs offline without accounts, ads, analytics, telemetry, or live leaderboards. Records and settings are stored locally in Godot's `user://` directory. No location, microphone, or camera permission is required.

## Build from source

Source builds on Windows and macOS start in a centered, resizable 16:9 window. Its
width or height (whichever limits the fit) uses 75% of the current monitor's usable
area, excluding the taskbar, menu bar, and Dock. Returning to the title menu leaves
your window size unchanged. Mobile, headless, fullscreen, and embedded editor runs
retain their existing sizing.

Install **Godot 4.7.2-stable** and its matching export templates from the [official release](https://github.com/godotengine/godot-builds/releases/tag/4.7.2-stable). Install [Git LFS](https://git-lfs.com/) before cloning, then fetch the art assets:

```sh
git clone https://github.com/rwrife/uniloop.git
cd uniloop
git lfs pull
godot --headless --path . --import --quit
godot --path .
```

Run the test suite:

```sh
godot --headless --path . -s res://addons/gut/gut_cmdln.gd -gdir=res://tests -ginclude_subdirs -gexit
```

### macOS

On a Mac with the matching macOS template installed:

```sh
GODOT_BIN=/path/to/Godot.app/Contents/MacOS/Godot tools/build_macos.sh
open build/macos/Uniloop.app
```

This produces a universal Apple Silicon/Intel app and `build/macos/uniloop-macos.zip`, with architecture and signature verification. The [macOS workflow](.github/workflows/macos.yml) runs tests and uploads the zip on pull requests, pushes to main, and manual dispatch.

### Windows

With the matching Windows export template installed:

```sh
mkdir -p build/windows
godot --headless --path . --export-release "Windows Desktop" build/windows/uniloop.exe
```

The [release workflow](.github/workflows/release.yml) builds and publishes the Windows zip on `v*` tags or manual dispatch. For manual dispatch, use `main` and supply a `release_tag`, such as `v0.2.0`. The macOS workflow uploads a build artifact; attaching the Mac zip to a release is a separate step.

### Web

Play the hosted game at **[rwrife.github.io/uniloop](https://rwrife.github.io/uniloop/)**.

With the matching Godot export templates installed:

```sh
mkdir -p build/web
godot --headless --path . --export-release "Web" build/web/index.html
python -m http.server 8000 --bind 127.0.0.1 --directory build/web
```

Open `http://localhost:8000` in a browser with WebGL 2 and WebAssembly. Opening
`index.html` directly as a file will not work. The Web preset uses single-threaded
Compatibility rendering and browser-native sample audio to reduce audio dropouts
when frames stall. Music transitions, volume controls and pause use the same
game logic as desktop; exact crossfade timing may vary in browsers. Audio bus
effects are not supported in this mode.
It does not require cross-origin isolation headers or a service worker. Desktop
Forward+ rendering is unchanged. The [CI workflow](.github/workflows/ci.yml)
exports an `uniloop-web` artifact after the tests pass.

Keyboard bindings and gamepad controls are the same as desktop. Connect the
controller, then press one of its buttons so the browser exposes it. Click/tap
the game or press a key to enable browser audio. Touch devices use the existing
multi-touch controls; the first touch also enables the overlay if the browser
did not report a touchscreen at startup. On-Screen Touch Buttons in Options can
disable it. Switching away pauses the race and releases held touch actions.

To host the build, upload **every file** in `build/web` together to an HTTPS
static host, keeping their names and relative paths. Serve `.wasm` as
`application/wasm`; HTTP compression is recommended. The initial download is
approximately 80 MB before server compression. Browser records and settings
use local browser storage for that website, not the desktop save directory.
Clearing site data removes them; private browsing may not retain them. The game
has no accounts or gameplay network service, but the browser must download the
files initially; offline reload/install caching is not enabled.

### Windows Store MSIX submission artifact

Use the [Windows Store MSIX workflow](.github/workflows/windows-store-msix.yml) for manual Store-submission builds. It exports `build/windows` and packages an unsigned `.msix` artifact using your explicit Partner Center identity metadata.

Required dispatch inputs:

- `package_version` in `major.minor.build.revision` format (numeric, each segment 0-65535)
- `store_identity_name` = Partner Center `Package/Identity/Name` (override; otherwise repository variable default)
- `store_publisher` = Partner Center `Package/Identity/Publisher` (override; otherwise repository variable default)
- `publisher_display_name` = Partner Center `Package/Properties/PublisherDisplayName` (override; otherwise repository variable default)

Recommended repository Actions variable defaults: `WINDOWS_STORE_IDENTITY_NAME`, `WINDOWS_STORE_PUBLISHER`, `WINDOWS_STORE_PUBLISHER_DISPLAY_NAME`, and optional `WINDOWS_STORE_PACKAGE_DISPLAY_NAME`. The workflow accepts the same names as repository secrets for compatibility, with precedence input → variable → secret. `PFN`, `SID`, and Store ID are not substitutes for these manifest identity fields.

Signing note: for Microsoft Store distribution, you do not need to buy or inject a signing certificate in this workflow. The Store signs submitted packages during certification/distribution. The generated MSIX is an unsigned submission artifact and is not intended as a directly installable local test package. See [docs/windows-store-msix.md](docs/windows-store-msix.md) for full setup/run/download steps.

### iOS development

With Xcode, the pinned Godot editor, and its matching iOS template installed:

```sh
GODOT_BIN=/path/to/Godot.app/Contents/MacOS/Godot tools/build_ios.sh
```

This exports `build/ios/uniloop.xcodeproj` and builds unsigned device and simulator apps. The script repairs the pinned template's missing arm64 simulator library using matching Godot source; its first run requires Python, network access, and an engine compilation. Open the project in Xcode to run on a simulator. Device installation and distribution require signing. Automatic signing uses `Apple Development`; Xcode handles distribution signing when archiving and distributing through App Store Connect.

The iOS simulator uses a simplified Compatibility rendering path; physical devices use the Mobile renderer. Touch controls clear on cancellation, pause, and backgrounding and respect the display safe area. No mobile installer is attached to v0.2.0.

## Development notes

Godot/GDScript with a custom adaptive Control UI. Desktop rendering uses Forward+; rail instances are grouped into spatial batches so offscreen sections can be culled independently.

For a repeatable local benchmark, launch with `UNILOOP_BENCHMARK=1`. It drives Canyon Ribbon for 15 seconds after warmup and writes `user://performance_probe.json` with FPS, frame-time percentiles, and render counts. It uses a separate save file and is disabled normally.

- [Toolchain and platform configuration](docs/toolchain.json)
- [Roadmap and original project plan](PLAN.md)
- [Asset origins](assets/README.md)
- [License](LICENSE)
