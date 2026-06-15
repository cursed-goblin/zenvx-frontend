# macprlandd

User daemon scaffold (systemd --user).

Responsibilities:
- Load `config.yml` and `rules.yml` (YAML)
- Watch for changes and live reload
- Subscribe to `io.zenvx.Macprland` DBus signals
- Apply rules (move to space, float/tiling, size/center, etc.)
- Provide Lua automation API
- Track recent apps by **last launched**
