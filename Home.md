<p align="center"><img src="banner.png" alt="hyprtk-system-manager — part of the hyprtk suite" width="100%" /></p>

# hyprtk-system-manager

**Part of the hyprtk suite** · version **0.7.2** · [repository ↗](https://github.com/hyprtk/hyprtk-system-manager) · [changelog ↗](https://github.com/hyprtk/hyprtk-system-manager/blob/main/CHANGELOG.md)


One searchable settings application for the whole hyprtk desktop and the Linux
system under it: displays, appearance, fonts, users, date and time, input,
network, power, storage, services, updates, privacy and every suite app.

[PLAN.md](https://github.com/hyprtk/hyprtk-system-manager/blob/main/PLAN.md) and the survey in [RESEARCH.md](RESEARCH.md).

![System Settings](main.png)

![Users & Groups](users.png)

## Why a suite settings app

GNOME Settings, KDE System Settings and XFCE Settings Manager each solve part of
this problem well: GNOME has the best single-window language, KDE the best
module metadata and privilege model, XFCE the fastest navigation. None of them
knows about a Hyprland Lua tree, a pywal palette, a Quickshell bar or the eight
hyprtk applications sitting next to them.

hyprtk-system-manager borrows the good parts and drops the rest:

- **One window, one page stack, one apply model.** Grouped sidebar, global
  row-level search, pending-change footer, explicit Apply/Revert.
- **Declared panels, one renderer.** A panel is a Python module that returns a
  JSON form model; `FormPage.qml` renders the twelve row types. Bespoke QML is
  reserved for genuinely spatial pages (monitors, accounts).
- **Honest capability reporting.** Every panel declares `functional`, `live`,
  `partial`, `read only`, `external` or `planned`, derived from real probes, and
  the UI shows it as a pill.
- **Privilege is visible.** Root work goes through `sudo -n` or `pkexec`; the
  app shows the exact command and never runs a hidden root daemon.
- **Transactional writes.** Any file change is snapshotted under
  `~/.config/hyprtk-system-manager/backups/` and can be restored.
- **The suite is first-class.** The Apps group lists every hyprtk application
  with its installed version, live state and a link to its own settings, and
  writes the same bar config keys the bar's own Settings window writes.

## Panels

| System | Hardware | Network | Personalisation |
|---|---|---|---|
| About · Date & Time · Region & Language · Users & Groups · Services · Snapshots · Profiles · Updates | Displays · Graphics · Sound · Input Devices · Power · Bluetooth · Printers · Storage | Network | Appearance · Fonts · Notifications |

| Desktop | Applications | Security | Accessibility |
|---|---|---|---|
| Bar · Hyprland · Keyboard Shortcuts · Autostart | Default Applications · hyprtk Suite | Privacy & Security | Accessibility |

Fully implemented: **About, Date & Time, Users & Groups, Displays, Sound,
Printers, Appearance, Fonts, Autostart, hyprtk Suite, Power, Storage, Privacy,
Bar, Hyprland, Snapshots, Profiles**. Accessibility and Input stay
`partial` by design: the keyboard aids need a settings daemon this desktop does
not ship, and per-device overrides belong to config-manager. See
[PLAN.md](https://github.com/hyprtk/hyprtk-system-manager/blob/main/PLAN.md).

Apply is previewable: **Preview** shows a unified diff of every file an Apply
would change and writes nothing. Panels that act on the system instead of a file
say so. Other apps can deep-link to a row with
`hyprtk-settings open --page power --row "Charge limit"`.

## Install

```sh
./install.sh              # user install: ~/.local/share/hyprtk-system-manager
./install.sh --dry-run    # report dependencies, change nothing
./install.sh --system     # /usr/local, used by the ISO
./install.sh --uninstall  # remove the app, keep backups
```

Requirements: `python3` and Quickshell (`qs`). Everything else is detected at
runtime; missing tools degrade a panel, never the app.

## In this wiki

- **[Architecture](Architecture)**
- **[CLI](CLI)**
- **[Scope and safety](Scope-and-safety)**

---

Install instructions are in the [repository README ↗](https://github.com/hyprtk/hyprtk-system-manager#install); the wiki keeps the longer-form notes.
