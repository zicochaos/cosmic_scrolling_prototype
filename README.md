# COSMIC Scrolling prototype

> [!WARNING]
> **Unmaintained proof of concept.** Not a System76 project, the COSMIC
> developers will not support it, and neither will I. No issues, no fixes, no
> guarantees. Feel free to **Fork it, refactor it, update it.**
>
> **Written with GPT 5.6 Sol.** This code was AI-generated step by step and tested by myself.

## Demo

https://github.com/user-attachments/assets/8e0f6924-a481-40ec-9e68-0179c21bd718

This project installs a separate **COSMIC Scrolling Test** login session using:

- the scrolling compositor from `cosmic-comp-scrolling-prototype`; and
- the modified Window Layout applet with **Floating**, **Tiling**, and
  **Scrolling** modes.

It does not replace the normal COSMIC compositor, applet, login session, or
panel configuration.

## Fixes in this fork

This fork carries the following fixes over upstream
`miguel-das/cosmic_scrolling_prototype`, and keeps the compositor current
with `pop-os/cosmic-comp` (currently `epoch-1.12.0` / `0681eaf`, 144 commits
past the original `8304b18` base — smithay bump, tablet emulation, session
lock layers, cursor hiding and size, modal dialogs, virtual keyboard,
`cosmic-comp-ipc`, `zbus` 6, touchpad natural-scroll default; base recorded in `cosmic-comp-scrolling-prototype/UPSTREAM_BASE`). Each fix landed as a
separately tested commit; the review order is preserved on the
`fix/review-findings` branch.

### Compositor (Scrolling engine)

- **Fixed a crash when grabbing a freshly mapped window.** Map, remap,
  orientation and window-transfer pushes in Scrolling mode now go through
  retargetable animation trees, so an in-flight animation can no longer queue
  a newer tree behind the visual source whose nodes an interrupt would
  silently drop. The grab path also falls back to a floating grab when a node
  is missing instead of panicking.
- **No-op pans no longer interrupt animations.** A three-finger pan that is
  fully clamped at the strip edge (or hits a single centered tile) used to
  collapse an unrelated pending animation mid-transition; the pan is now
  previewed against the model before the animation queue is touched.
- **The viewport stays inside the strip when it shrinks.** Closing edge
  columns during a drag previously left the viewport past the new strip
  bounds until the next focus change; preserving updates now re-clamp
  user-positioned viewports. Centered viewports are exempt, so a zero-motion
  grab-release keeps a lone column centered.
- New tests cover the queue-interrupt semantics, the viewport sync
  round-trip (non-zero gaps, focused tile, fractional pans, half-pixel
  bound), no-op pan behavior, and the left-neighbor tile merge.

### Window Layout applet

- **Deferred layout changes target the clicked workspace.** The per-workspace
  tiling request is now sent to the workspace captured at click time instead
  of whichever workspace is active when the asynchronous `scrolling_tiling_engine`
  write completes. The segmented control also waits for the first workspace
  update before accepting clicks.
- Polish translations for the new layout strings and a grammar fix for
  `per-workspace`.
- The `parallel-test-install` feature ships its icon set in `data/icons`.

### Installer and session scripts

- The compositor's embedded test suite runs during installation (both normal
  and `--build-only` modes).
- `SCROLLING_PROFILE=fastdebug ./install.sh` builds an optimized compositor
  (release with debug symbols). The profile is recorded in the ownership
  manifest and honored by the session launcher, session installer, PATH, and
  build hints.
- The whole test session, compositor and applet included, shares the
  user's real configuration. Shortcuts, window rules, theme, keyboard
  layout and changes made in COSMIC Settings apply as in a normal login.
  The engine choice lives in the fork-specific `scrolling_tiling_engine`
  key, which the distribution compositor and applet do not read.
- `uninstall.sh --purge-config` removes that key and the isolated
  settings directories left by older installs.
- The workspace-manifest rewrite tolerates whitespace variants, multi-line
  `default-members`, and inline-closing member lists, and fails loudly on an
  unterminated member list.

### Verification

Every commit passes `cargo test` and both Python script suites individually,
and `./install.sh --build-only` exercises the full assembled applet
workspace. Each fix was also reviewed by an independent verification pass
before landing.

## Build dependencies

Install the native libraries this compositor links against (from
`debian/control`):

```bash
sudo apt install \
    cmake \
    libegl1-mesa-dev \
    libfontconfig-dev \
    libgbm-dev \
    libinput-dev \
    libpixman-1-dev \
    libseat-dev \
    libsystemd-dev \
    libudev-dev \
    libwayland-dev \
    libxcb1-dev \
    libxkbcommon-dev \
    libdisplay-info-dev
```

You also need a Rust toolchain new enough for `rust-version = "1.95"`
(`Cargo.toml`) and the 2024 edition. Debian/Ubuntu's packaged `rustc`/`cargo`
are normally far too old for this; install a current toolchain with
[rustup](https://rustup.rs) instead:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Install

Requirements: Pop!_OS/COSMIC, Git, Cargo/Rust, COSMIC build dependencies,
network access, and `sudo` authentication for the greeter entry.

Run as your normal user, not with `sudo`:

```bash
cd /path/to/project
chmod +x install.sh uninstall.sh
./install.sh
```

The installer detects the compatible `cosmic-applets` Git revision from the
installed package. If detection fails, provide it explicitly:

```bash
COSMIC_APPLETS_REV='matching-commit' ./install.sh
```

The applet needs a `cosmic-applets` revision that contains `582281f`
(2026-10-27), which moved process spawning into the `cosmic-launch` crate.
Update older COSMIC packages before building.

The applet is assembled against that upstream workspace in `.cosmic-scrolling/`.
Its config source is copied from **`cosmic-comp-scrolling-prototype`**, not the
unmodified `cosmic-comp` reference folder. The installer tests the compositor
and the applet, then builds both programs with locked dependencies. Translations are embedded
in the applet binary so it works after the temporary workspace is moved. The applet's assembled
lockfile is reconciled for this local config dependency first.

To build both programs and refresh the private applet without changing the greeter:

```bash
./install.sh --build-only
```

The compositor is built with Cargo's `debug` profile by default. To install an
optimized build that keeps debug symbols:

```bash
SCROLLING_PROFILE=fastdebug ./install.sh
```

The selected profile is recorded in `.cosmic-scrolling/manifest`, and the
session launcher runs the matching `target/<profile>/cosmic-comp` binary.

After installation, log out, select **COSMIC Scrolling Test** in the session
chooser, and log in. Run `./install.sh` again after source changes or after
moving the project directory.

For a staged installation test without administrator access:

```bash
./install.sh --destdir /tmp/cosmic-scrolling-stage
./uninstall.sh --destdir /tmp/cosmic-scrolling-stage
```

Only greeter files are redirected by `--destdir` (or `DESTDIR`). Builds and the
private applet remain in this project; staged uninstall removes that private
applet too. Staging does not add a live login option.

The session launcher prepends `.cosmic-scrolling/prefix/bin` and the
compositor build directory to the test session's `PATH`. Every process in
the session, compositor and applet included, uses your real configuration.
Settings in `com.system76.CosmicComp`, such as `autotile`, are shared with
normal COSMIC. The engine choice is the one exception: it lives in the
`scrolling_tiling_engine` key, which the distribution compositor and applet
do not read. The launcher writes `Scrolling` to that key on first launch and
keeps any later choice. Search paths are restored in the user systemd
manager on logout. Keep this checkout in place while it is installed.

## Layout controls

The Window Layout applet provides:

- **Floating** — disables tiling on the current workspace.
- **Tiling** — enables COSMIC's Classic tiling engine.
- **Scrolling** — enables the horizontal scrolling tiling engine.

**The engine choice is global:** Tiling/Scrolling changes every tiled
workspace. Floating changes only the active workspace and preserves the
selected engine. The separate **New workspace behavior** control chooses
Tiled/Floating defaults; it does not select an engine. Its Tiled button reads
**Tiled (Scrolling)** while the Scrolling engine is selected.

A per-workspace engine was evaluated and rejected on 2026-11-24. Each
`TilingLayout` already holds its own mode, but the workspace protocol carries
no engine, so the applet would need a side channel. The change would also
spread the fork across more of `src/shell/mod.rs` and make every upstream sync
harder, which outweighs mixing Classic and Scrolling workspaces.

Scrolling keyboard and touchpad controls:

- `Super+Left/Right` — focus the neighboring column.
- `Super+Up/Down` — focus a tile vertically or move between workspaces at a
  column edge.
- `Super+Shift+Left/Right` — extract or move a column.
- `Super+Shift+Up/Down` — reorder, merge, or move a tile between workspaces.
- `Super+C` — center the focused column.
- `Super+R` / `Super+Shift+R` — cycle column widths through 33%, 50%, 66%, and
  100%.
- Three-finger horizontal touchpad movement — pan the scrolling strip.

A new window opens in its own 66% column after the focused column. The
narrower 33% start (2026-10-11) was reverted on 2026-12-01: `Super+R` reached
the preferred 66% only after two presses.

Pointer window placement and horizontal or vertical mouse resizing are also
supported.

To switch engines from a terminal inside the test session:

```bash
MODE_FILE="${XDG_CONFIG_HOME:-$HOME/.config}/cosmic/com.system76.CosmicComp/v1/scrolling_tiling_engine"
printf '%s\n' Scrolling >"$MODE_FILE"
printf '%s\n' Classic >"$MODE_FILE"
```

## Verify

Inside the test session, these paths should resolve inside this project rather
than `/usr/bin`:

```bash
readlink -f "$(command -v cosmic-comp)"
readlink -f "$(command -v cosmic-applet-tiling)"
```

## Uninstall

Log into normal **COSMIC**, then run:

```bash
cd /path/to/project
./uninstall.sh
```

Preserve build files but also remove the engine choice with:

```bash
./uninstall.sh --purge-config
```

`--purge-config` removes only the `scrolling_tiling_engine` key from your
configuration. It also removes the isolated settings that older installs left
in `.cosmic-scrolling/session-config` and
`cosmic-comp-scrolling-prototype/target/scrolling-test-config`. Those
directories hold copies and symlinks only; the symlink targets are kept.

If the test session fails, return to the normal **COSMIC** session from the
greeter or press `Ctrl+Alt+F3`, log in, and run the uninstaller.

## Review and validation

The compositor's Classic width-animation correction remains restricted to
Scrolling; Classic preserves upstream rendering behavior. The applet uses the
same `scrolling_tiling_engine` setting and workspace protocol as this prototype.

Automated compositor and applet tests run during installation. Script checks can be
run without a live session:

```bash
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s cosmic-comp-scrolling-prototype/tests -v
```

Before relying on a new build, check Floating/Tiling/Scrolling, workspace
switches, the three icons, and logout back into normal COSMIC. See the
[applet checks](cosmic-ext-applet-scrolling-tiling/README.md#manual-checks).
Also check compositor focus, window placement, resizing, and engine transitions.
Building and staged installation do not validate a physical greeter login,
multi-monitor hotplug, or touchpad behavior.
