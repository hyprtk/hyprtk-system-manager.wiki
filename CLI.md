# CLI

```sh
hyprtk-settings panels                 # list panels and their status
hyprtk-settings panel displays         # print a panel's form model (JSON)
hyprtk-settings doctor                 # probe all 25 panels, report contract breaks
hyprtk-settings apply datetime timezone=Europe/Paris ntp=true
hyprtk-settings action users create --args '{"username":"kori","shell":"/usr/bin/zsh"}'
hyprtk-settings backups list
hyprtk-settings backups restore 20261123-163000-123
```

`doctor` is the CI check: it fails if any panel returns an invalid form model.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-system-manager)
