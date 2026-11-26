# Architecture

```
Quickshell (QML)                        Python backend
────────────────                        ──────────────
shell.qml                               system_manager.cli serve
  └ MainWindow / Overlay                  ├ rpc.py     JSON-lines
      └ App.qml                           ├ catalog.py panel registry
          ├ Sidebar.qml                   ├ form.py    form model
          ├ pages/FormPage.qml            ├ panels/*   probe/apply/action
          ├ pages/DisplaysPage.qml        ├ priv.py    sudo/pkexec
          └ pages/UsersPage.qml           └ state.py   snapshots
```

The UI and the backend talk one JSON object per line over stdio, the same
pattern as the file manager and config-manager.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-system-manager)
