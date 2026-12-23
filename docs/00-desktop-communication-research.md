# Desktop execution research

Playwright isn't the real thing. It drives a browser through the browser's own
debugging protocol, so it can't see or control native apps, other windows or the
desktop. As far as I know, Sky works at the OS level on the Mac (screen reading
plus the accessibility system), which is a different job. On Linux, the work is
in these layers.

## 1. The display server decides everything

**X11** is easy and insecure. Any app can capture the screen (XShm/XComposite),
inject input (XTest), grab global hotkeys and list or move windows.

**Wayland** forbids all of that by design. An app can't see other windows,
capture the screen, inject input or grab global shortcuts on its own. Everything
goes through compositor-approved channels with user consent. Debian's default
desktops (GNOME, KDE Plasma) run Wayland, so this is the main path to design
for.

## 2. Components on Wayland

- **xdg-desktop-portal** (over D-Bus), the portable route:
  - _ScreenCast/Screenshot_: the user consents, then frames arrive through
    **PipeWire**.
  - _RemoteDesktop_: consented input injection (keyboard and pointer), backed by
    libei on newer stacks.
  - _GlobalShortcuts_: push-to-talk hotkeys. Support is recent and uneven across
    compositors.
- **AT-SPI2** (the accessibility bus, over D-Bus): the Linux equivalent of the
  Mac accessibility tree. It gives buttons, text fields and labels, not just
  pixels. GTK and Qt work reasonably, and Electron/Chromium apps need
  accessibility switched on. Window coordinates are limited under Wayland.
- **Window and app control** has no generic Wayland API. It's
  compositor-specific (GNOME Shell and KWin each have D-Bus or scripting
  interfaces; wlroots compositors like Sway have their own protocols). Launching
  apps goes through `.desktop` files and D-Bus activation.
- **Fallbacks:** `/dev/uinput` (kernel-level fake input, needs privileges and
  bypasses consent) and X11 through XWayland. Wlroots protocols work on Sway and
  Hyprland but not on GNOME.

## 3. Everything else a real desktop agent needs

- **Voice:** microphone capture via PipeWire, voice activity detection, local
  speech-to-text (whisper.cpp) and text-to-speech (Piper). A push-to-talk
  hotkey, or evdev as a fallback.
- **Overlay UI:** always-on-top, transparent and positioned windows are
  restricted on Wayland. GNOME doesn't support layer-shell, while KDE and
  wlroots do. Tauri uses WebKitGTK, so check its Wayland limits early.
- **Secrets and notifications:** Secret Service (libsecret) and the
  notifications D-Bus service.
- **Safety:** a confirmation step before actions, an audit log, redaction of
  sensitive content in screenshots, and treating on-screen text as untrusted
  input, because it can carry prompt injection. Strong sandboxing matters
  because the agent can act as the logged-in user.
- **Packaging and testing:** .deb, Flatpak or AppImage behave differently with
  portals and AT-SPI. Test at least GNOME Wayland, KDE Wayland and an X11
  session.

## 4. A pragmatic alternative

Run the agent against its own virtual X11 display (Xvfb with VNC) in a
container, with xdotool for input. It's simple and safe, and it's how some
computer-use reference setups work. It doesn't control your real desktop,
though, so it's a sandboxed agent, not a Sky-style assistant.

## 5. How to prepare

Build four small experiments on a Debian VM:

1. Capture one frame through the ScreenCast portal.
2. Click once through the RemoteDesktop portal.
3. Read the AT-SPI tree of a simple app such as gnome-text-editor (the
   `accerciser` tool helps).
4. Register one global shortcut.

If each works under GNOME and KDE, you understand the hard parts. In Rust, look
at the `ashpd` (portals), `zbus` (D-Bus), `atspi` and `pipewire` crates, which
suit a Tauri backend. Support details change between desktop versions, so check
them on the Debian release you target.

## Building a Sky-Style Desktop Agent on Debian: Research Notes

_Compiled December 23, 2026. Target platform: Debian 13 (trixie). Wayland first,
X11 as fallback._

This document explains what a real desktop agent (an AI that sees your screen
and acts across native applications) needs from a Linux system, how it differs
from a browser-automation demo, and how to learn the pieces step by step.
Findings come from public documentation and project pages listed in section 12.
Where something is my inference or could not be verified, it says so.

---

## 1. Summary

- A desktop agent needs five abilities: **see** the screen, **understand** the
  interface, **act** with input, **listen and speak**, and **ask for
  permission**. macOS provides one set of OS-wide APIs for these. On Linux each
  ability is a separate subsystem, and whether it works depends on the display
  server and the desktop environment.
- **Wayland is the central design fact.** By design, a Wayland application
  cannot capture other windows, inject input or register global hotkeys on its
  own. Everything goes through compositor-approved, user-consented channels.
  Debian 13 ships GNOME 48 and KDE Plasma 6.3.6, so this is the main path to
  design for.
- There is **no single API**. The practical order is: desktop portals
  (`xdg-desktop-portal`) first, the accessibility bus (AT-SPI2) second,
  compositor-specific interfaces third, and `/dev/uinput` last.
- **Playwright is browser-only.** It cannot see or control native applications,
  so a Playwright demo shows a browser agent, not a desktop agent.
- A realistic first target is **GNOME Wayland and KDE Plasma Wayland through
  portals**, with an X11 session as fallback. Support on wlroots compositors
  (Sway, Hyprland) is optional and different again.
- Several pieces are young or uneven between desktops. Plan your own test matrix
  and expect desktop-specific workarounds.

---

## 2. What Sky is, and what a Playwright demo is not

**Sky.** OpenAI announced on October 23, 2025 that it acquired Software
Applications Incorporated, the maker of Sky, described as a natural-language
interface for the Mac that understands what is on your screen and can take
action using your apps. Coverage at the time said it had not yet been released
publicly. I did not check what happened to the product after the acquisition.
Sources describe a natural-language interface; voice is one possible input and
not something the sources specify.

**How it works internally is not public in the sources I found.** The standard
macOS mechanisms for this kind of product are screen capture plus the
accessibility system, but that is my inference and not a confirmed description
of Sky.

**What Playwright does.** It drives a browser through the browser's own
debugging protocol. It can read and click web pages. It cannot:

| Need                                                  | Playwright | Real desktop agent |
| ----------------------------------------------------- | ---------- | ------------------ |
| Control a native app (editor, file manager, terminal) | No         | Yes                |
| See other windows or the desktop                      | No         | Yes                |
| Work across several apps in one task                  | No         | Yes                |
| Handle OS dialogs, permission prompts, notifications  | No         | Yes                |
| Hotkey activation from any app                        | No         | Yes                |
| Needs consent from the compositor                     | No         | Yes                |

A browser agent is still useful, and some desktop agents use browser automation
for web tasks. It is a subset of the problem.

---

## 3. Target platform: Debian 13 (trixie)

From the Debian 13 release notes:

- Desktops: **GNOME 48**, **KDE Plasma 6.3.6** (Qt 6.8.2), Xfce 4.20, LXQt 2.1.0
- Linux kernel 6.12, systemd 257, Python 3.13, Rust 1.85

Practical consequences:

- GNOME 48 is the version where, per one portal library's documentation, the
  GlobalShortcuts portal works on GNOME. KDE has supported it since Plasma 5.27.
- GNOME's portal backend (`xdg-desktop-portal-gnome`, GNOME 46 and later) and
  KDE's (`xdg-desktop-portal-kde`, Plasma 6) both ship the RemoteDesktop portal
  used for input.
- **Check the packaged version of `xdg-desktop-portal` itself on trixie.** Some
  features (for example, GlobalShortcuts for apps that are not Flatpak or Snap
  packages) are documented as needing xdg-desktop-portal 1.20 or later. I did
  not verify which version trixie ships.

---

## 4. Capability map

What each ability needs, by session type. "Portal" means an `xdg-desktop-portal`
D-Bus interface with a user consent step.

| Ability                                    | X11                       | GNOME Wayland                           | KDE Plasma Wayland           | wlroots (Sway, Hyprland)                                                                |
| ------------------------------------------ | ------------------------- | --------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------- |
| **Screen capture**                         | Direct (XShm, XComposite) | ScreenCast portal, frames over PipeWire | Same                         | ScreenCast through `xdg-desktop-portal-wlr`, or wlroots capture protocols               |
| **Input injection**                        | XTest                     | RemoteDesktop portal (libei)            | RemoteDesktop portal (libei) | virtual-keyboard and virtual-pointer protocols; some portal backends lack RemoteDesktop |
| **Global hotkeys**                         | Key grabs                 | GlobalShortcuts portal (GNOME 48+)      | GlobalShortcuts portal       | Unsupported on Sway and some others; varies                                             |
| **UI structure (buttons, fields, labels)** | AT-SPI2                   | AT-SPI2                                 | AT-SPI2                      | AT-SPI2                                                                                 |
| **List, focus, move windows**              | EWMH hints                | No generic API; needs a Shell extension | KWin scripting over D-Bus    | foreign-toplevel protocol                                                               |
| **Always-on-top overlay**                  | Window hints              | Not available to apps                   | layer-shell works            | layer-shell works                                                                       |
| **Microphone and speakers**                | PipeWire                  | PipeWire                                | PipeWire                     | PipeWire                                                                                |

Notes behind the table:

- One project documenting input backends says libei is the preferred route on
  GNOME and KDE, wlroots compositors use virtual-keyboard and virtual-pointer
  protocols, and `/dev/uinput` is the universal but consent-bypassing fallback.
  The libei tracking issue lists wlroots support as "not planned".
- The same project reports that `xdg-desktop-portal-hyprland` (version 1.3.11 at
  the time) did not expose RemoteDesktop. Check current status if you target
  Hyprland.
- AT-SPI works on both X11 and Wayland, but on Wayland it reports
  **window-relative coordinates**, not global screen coordinates (documented by
  the Appium Linux driver).
- Applications cannot set themselves "always on top" or position their own
  windows on Wayland. The GNOME compositor (Mutter) does not implement
  `wlr-layer-shell`, while KDE and wlroots compositors do. The Tauri project
  closed its "always on top not working on Wayland" issue as something it could
  not fix.

---

## 5. Reference architecture

```text
 User ── voice / hotkey / chat ──┐
                                 ▼
┌────────────────────────────────────────────────────────────┐
│ Shell app (Tauri or similar): UI, tray, settings           │
└───────────────┬────────────────────────────────────────────┘
                ▼
┌────────────────────────────────────────────────────────────┐
│ Agent core: model client, planner, tool router, policy     │
│ (confirmation rules, scopes, rate limits, audit log)       │
└───┬───────────────┬───────────────┬────────────────┬───────┘
    ▼               ▼               ▼                ▼
 Perception      Action          App control     Voice
 · ScreenCast    · RemoteDesktop · D-Bus APIs    · PipeWire mic
   portal          portal        · CLI tools     · VAD
 · PipeWire      · AT-SPI        · files         · speech-to-text
   frames          actions       · browser       · text-to-speech
 · AT-SPI tree   · uinput          (CDP)
                   (fallback)
    │               │               │                │
    └───────────────┴──── session D-Bus, PipeWire, compositor
```

**Order of preference for acting** (most to least reliable):

1. **Direct APIs**: D-Bus services, command-line tools, files, browser
   automation for web pages.
2. **Accessibility actions** (AT-SPI `DoAction`, text and value interfaces): act
   on a named element, not a pixel.
3. **Synthetic input** (portal or libei): keyboard and pointer events at
   coordinates.
4. **Vision-only clicking**: model guesses coordinates from a screenshot. Most
   brittle; use as a last resort.

A good agent uses the highest level available and falls back only when needed.

---

## 6. Component details

### 6.1 Seeing: screen capture

- **X11:** any client can read the screen. Simple, and also a security weakness.
- **Wayland:** use the **ScreenCast portal**
  (`org.freedesktop.portal.ScreenCast`). The user approves a dialog; the agent
  receives a PipeWire stream node and pulls frames.
- Portals can issue a restore token so consent is not requested every time (the
  Rust portal crate `ashpd` exposes a persistence mode; one input tool documents
  caching the token with restrictive file permissions). Treat the token as a
  secret.
- Engineering issues: frame rate and resolution (downscale before sending to a
  model), fractional scaling, multi-monitor layout, cursor mode (embedded,
  hidden, or metadata), and DMA-BUF versus shared-memory frames.

### 6.2 Acting: input

- **X11:** XTest (the base of `xdotool`).
- **Wayland, GNOME and KDE:** **RemoteDesktop portal**, using libei under the
  hood. First use shows a consent dialog ("allow this app to control your
  computer").
- **Wayland, wlroots:** `zwp_virtual_keyboard_v1`, `zwlr_virtual_pointer_v1`
  protocols.
- **Fallback, any session:** `/dev/uinput` creates a virtual device at kernel
  level. It works everywhere but needs elevated permissions, has no notion of
  focus or consent, and bypasses the safety model, so make it opt-in and clearly
  labelled.
- Typing text is harder than it looks: portal input sends **keycodes**, so
  characters outside the active keyboard layout may be skipped or need
  workarounds. One tool notes that libei's text-input extension is only used
  when the compositor advertises it, and that Mutter did not at the time of
  writing.

### 6.3 Understanding: AT-SPI2

- AT-SPI2 is the Linux accessibility bus, reached over D-Bus. The address of the
  dedicated bus comes from `org.a11y.Bus.GetAddress` on the session bus.
- It exposes roles, names, states, available actions and text content for many
  applications. This is what lets an agent say "press the button named Save"
  instead of "click at (412, 603)".
- **Coverage depends on the toolkit:**

| Toolkit                             | Notes                                                                     |
| ----------------------------------- | ------------------------------------------------------------------------- |
| GTK 3 and 4                         | Works with toolkit accessibility enabled                                  |
| Qt 5 and 6                          | Needs `QT_ACCESSIBILITY=1` (set for processes you launch)                 |
| Electron and Chromium               | Needs `--force-renderer-accessibility`, or the session accessibility flag |
| Terminals, custom-drawn or game UIs | Often a shell with little or nothing inside                               |

- **Limitations to expect:** window-relative coordinates on Wayland (section 4),
  partial or inconsistent trees in some apps, and a screen-reader flag side
  effect (one project notes enabling the flag for Chromium also makes the Orca
  screen reader start speaking).
- Strong pattern used by existing projects: **combine a screenshot with the
  accessibility tree** on every step and let the model use both.

### 6.4 Windows and applications

- **No generic Wayland API** for listing, focusing or closing other windows.
  Each compositor does it differently:
  - GNOME: needs a **GNOME Shell extension** exposing D-Bus methods (one project
    ships its own for this purpose).
  - KDE: **KWin scripting** over D-Bus.
  - wlroots: **foreign-toplevel-management** protocol.
- Launching apps: `.desktop` files, `gio launch`, `xdg-open`, D-Bus activation.
  These work on every desktop.

### 6.5 Hotkeys and voice

- **Push-to-talk and activation hotkey:** GlobalShortcuts portal on KDE and
  GNOME 48+. The desktop, not the app, decides the final key combination; the
  app only suggests one, and the user confirms in a dialog. For apps not
  packaged as Flatpak or Snap, an installed `.desktop` file is needed and, per
  documentation, xdg-desktop-portal 1.20 or later. Sway and other wlroots
  compositors may not support it.
- **Fallbacks:** a tray icon or a system-wide custom shortcut configured by the
  user to run a command that signals the agent, which is more portable than any
  portal.
- **Audio:** capture through PipeWire. Add voice activity detection, local
  speech-to-text (for example whisper.cpp) and text-to-speech (for example
  Piper). Handle echo, headset switching and privacy (clear indicator when the
  microphone is live).
- **Kill switch:** a global hotkey to stop the agent is exactly the feature that
  is limited on Wayland, so also provide an always-reachable tray action and a
  hardware-independent stop (for example, the agent stops when the consent
  session is closed).

### 6.6 The overlay and user interface

- Tauri uses GTK on Linux. On Wayland an application cannot position itself,
  force itself on top, or be fully click-through transparent in a portable way.
- **Layer-shell** (for panels and overlays) works on KDE and wlroots compositors
  but not on GNOME's Mutter. On GNOME the options are a normal window, a GNOME
  Shell extension, or a tray and notification-based interface.
- Design the UI so it still works as an **ordinary window plus tray icon**, and
  treat a floating overlay as a bonus on desktops that allow it. One open-source
  overlay project documents exactly this trade-off: a reduced fixed control bar
  on Wayland instead of its floating ball.

### 6.7 Supporting services

- **Secrets:** Secret Service API (libsecret) for tokens and API keys, not plain
  files.
- **Notifications:** `org.freedesktop.Notifications`.
- **Session lifecycle:** run as a **systemd user service**, tied to the
  graphical session; it needs the session D-Bus (`DBUS_SESSION_BUS_ADDRESS`) and
  a running accessibility bus (`at-spi2-core`).
- **Privilege:** run as the logged-in user. Avoid system-wide daemons with root,
  except an explicit uinput helper if you offer that fallback.

---

## 7. Safety design (a desktop agent acts as the user)

- **Treat everything on screen as untrusted input.** Web pages, documents,
  emails and chat messages can contain text written to steer the model (prompt
  injection). Never let on-screen text change the agent's permissions or goals.
- **Confirmation for consequential actions:** sending messages, deleting files,
  payments, installing software, entering credentials, changing settings.
- **Scopes:** per-application allow lists, and separate permissions for "see",
  "type" and "click".
- **Redaction:** do not send password fields, password managers, banking pages
  or private chats to a model by default. Use the accessibility role (for
  example password entry) and an app block list.
- **Audit log:** every observation and action with timestamp, target, and the
  model's stated reason. Keep it local and tamper-evident if the use case needs
  evidence.
- **Local-first option:** with a local model, screenshots never leave the
  machine. State this clearly in the UI.
- **Resource and rate limits:** maximum actions per minute, maximum steps per
  task, and a timeout.
- **Isolated mode:** see section 8.

---

## 8. Alternative: an isolated session instead of the real desktop

Instead of controlling the user's live desktop, run the agent in a **separate,
disposable display**. This is simpler, safer and testable.

- **Virtual X11:** Xvfb or similar, in a container, with `xdotool` for input and
  screenshots from that display. A common pattern for computer-use reference
  setups.
- **Nested KWin virtual session:** one open-source project runs a
  `kwin_wayland --virtual` session so the agent drives an isolated Wayland
  desktop using libei and the accessibility tree, without touching the host.
- **Virtual machine:** strongest isolation, heaviest.

Trade-off: an isolated agent is a sandboxed worker, not an assistant that helps
with what is on the user's own screen. Many products will want both modes.

---

## 9. Existing projects worth studying

I read project descriptions, not the code, and several explicitly state that
some backends are unverified or work in progress. Check maturity and licence
before reusing anything.

| Project                                                              | Why it is useful                                                                                                                                                                       |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **wdotool**                                                          | An xdotool-style CLI for Wayland using libei through the RemoteDesktop portal, wlroots protocols, KWin scripting and a GNOME Shell extension. Good map of the per-desktop differences. |
| **`ashpd`** (Rust)                                                   | Wrapper for xdg-desktop-portal interfaces (ScreenCast, RemoteDesktop, GlobalShortcuts and more), with examples for PipeWire and GStreamer. Natural fit for a Tauri backend.            |
| **`computer-use` crate**                                             | Rust desktop automation that combines `ashpd`, `pipewire` and `reis` (libei) for portal capture and input on Wayland.                                                                  |
| **trycua/cua**                                                       | Open-source computer-use driver; a pull request describes making GNOME and KDE Wayland input land through libei, with a one-time consent dialog.                                       |
| **linux-desktop-mcp**, **claude-workman**                            | Agent tool servers built on AT-SPI2 plus screenshots and input; useful for snapshot formats and element references. Several paths are X11-centred.                                     |
| **kwin-mcp**                                                         | Isolated KWin virtual session with libei input and AT-SPI. Shows the sandbox pattern from section 8.                                                                                   |
| **Appium Linux driver**                                              | Documents AT-SPI toolkit coverage and Wayland coordinate limits.                                                                                                                       |
| **boltz-computer**                                                   | Notes honestly that native Wayland input and capture through libei and portals are not ported yet, a useful reality check.                                                             |
| **global-shortcut-portal** (Python), **system_hotkeys_linux** (Dart) | Document how the GlobalShortcuts portal behaves on GNOME, KDE and wlroots.                                                                                                             |

---

## 10. Learning plan: build small experiments first

Use a Debian 13 virtual machine with snapshots. Create three sessions: GNOME
Wayland, KDE Plasma Wayland, and an X11 session. Do each experiment on all three
and record what differs. Package names below are the usual ones; verify them on
trixie.

1. **Inspect the environment.** `echo $XDG_SESSION_TYPE`,
   `echo $XDG_CURRENT_DESKTOP`, list portals with
   `busctl --user tree org.freedesktop.portal.Desktop`, and read the files in
   `/usr/share/xdg-desktop-portal/portals/`.
2. **Capture one frame** through the ScreenCast portal and save it as an image.
   Verify the consent dialog, the restore token, and behaviour with two
   monitors.
3. **Send one click and one typed sentence** through the RemoteDesktop portal.
   Test non-ASCII characters and a non-US keyboard layout.
4. **Read an accessibility tree.** Get the bus address with
   `busctl --user call org.a11y.Bus /org/a11y/bus org.a11y.Bus GetAddress`,
   install `accerciser`, and inspect a GTK editor, a Qt app and an Electron app.
   Note what is missing and what enabling the Electron flag changes.
5. **Register one global shortcut** through the portal and log activation and
   deactivation.
6. **Make an accessibility action** (press a button by name) without any
   coordinates.
7. **Try the overlay question:** create a Tauri window, test always-on-top and
   transparency on each desktop, and record the behaviour.
8. **Wire a toy agent loop:** screenshot plus accessibility tree to a model, one
   action back, with a confirmation prompt and an audit log.
9. **Add voice** last: push-to-talk, local speech-to-text, spoken confirmation.

Useful diagnostic tools: `wev` (Wayland input events), `evtest` (kernel input),
`pw-dump` (PipeWire graph), `gdbus introspect` (D-Bus interfaces).

**Exit criteria for the learning phase:** you can explain, for each of the three
sessions, which route works for capture, input, UI structure, hotkeys and
overlay, and which falls back to what.

---

## 11. Open questions and things I could not verify

- How Sky works internally and what happened to the product after the
  acquisition.
- Which version of `xdg-desktop-portal` trixie ships and which portal features
  it therefore enables for non-sandboxed apps.
- Current status of RemoteDesktop on Hyprland and other wlroots portals; the
  notes I found are version-specific and may be outdated.
- Behaviour of consent persistence (restore tokens) across logouts and reboots
  on GNOME 48 and Plasma 6.3.
- Whether Flatpak, .deb or AppImage packaging is best for an agent that needs
  portals, AT-SPI and possibly uinput. Flatpak sandboxing restricts some of
  these.
- Performance and accuracy of vision-only versus accessibility-assisted control
  with your chosen local model.
- Legal and privacy review needed if screens may contain personal data of others
  (customers, colleagues).

---

## 12. Sources consulted

- OpenAI, "OpenAI acquires Software Applications Incorporated, maker of Sky"
  (Oct 23, 2025):
  <https://openai.com/index/openai-acquires-software-applications-incorporated>
- TechCrunch, Engadget, Unite.AI coverage of the Sky acquisition (same date
  range)
- Debian 13 release notes, "What's new in Debian 13":
  <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>
- libei tracking issue for portal support:
  <https://gitlab.freedesktop.org/libinput/libei/-/issues/1>
- wdotool documentation (docs.rs): <https://docs.rs/crate/wdotool/0.3.0>
- trycua/cua pull request on Wayland libei input:
  <https://github.com/trycua/cua/pull/2112>
- `computer-use` crate manifest (docs.rs):
  <https://docs.rs/crate/computer-use/latest/source/Cargo.toml.orig>
- `ashpd` documentation:
  <https://docs.rs/crate/ashpd/latest/source/src/desktop/screencast.rs>
- system_hotkeys_linux (GlobalShortcuts portal behaviour):
  <https://pub.dev/documentation/system_hotkeys_linux/latest/>
- global-shortcut-portal (PyPI):
  <https://pypi.org/project/global-shortcut-portal/0.1.1/>
- Appium Linux driver overview (AT-SPI limits):
  <https://appium.github.io/appium-linux-driver/latest/overview/>
- linux-desktop-mcp (PyPI): <https://pypi.org/project/linux-desktop-mcp/>
- claude-workman: <https://github.com/advisoragi/claude-workman>
- kwin-mcp (PyPI): <https://pypi.org/project/kwin-mcp/0.1.0/>
- boltz-computer (docs.rs): <https://docs.rs/crate/boltz-computer/0.4.0>
- Tauri issue on always-on-top under Wayland:
  <https://github.com/tauri-apps/tauri/issues/3117>
- GNOME Discourse thread on always-on-top and window placement:
  <https://discourse.gnome.org/t/any-way-to-set-window-always-on-top-programmatically/31579>
- OpenPen Wayland limitations:
  <https://raw.githubusercontent.com/openpen-platform/openpen/main/docs/troubleshooting/linux-wayland.md>
- Conky Studio compatibility notes (layer-shell on GNOME):
  <https://github.com/bobbycomet/Conky-Studio/wiki/Compatibility>
