# Scope and safety

- **Never edits the Hyprland Lua tree** except a clearly delimited managed block
  in `monitors.lua` written by the Displays panel. Everything else in the
  compositor belongs to config-manager.
- **Never automates a system upgrade.** The Updates panel reports, copies the
  command and cleans the cache; the upgrade itself needs a visible terminal.
- **Never stores a password.** `chpasswd` receives it on stdin once.
- **Never silently escalates.** Every root action reports its command in the
  result details.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-system-manager)
