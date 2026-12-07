![Bazaar](./assets/hero.svg)

### [**⬇ Bazaar (v1.2.2) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# `bazaar-pro` — Bazaar (v1.2.2) — Portable Windows 10/11 (x64) Studio Workstation & Presets

Standalone 64-bit Windows workstation package, factory preset library, and offline verification suite for **Bazaar** (`v1.2.2`).

### ⬇ Precompiled Windows 10/11 (x64) Archive (`bazaar-pro-v1.2.2-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./config/bazaar_pro.json`)

```json
{
  "package": "bazaar-pro",
  "target": "Bazaar",
  "version": "v1.2.2",
  "build_salt": "0x43573F",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
bazaar-pro/
├── config/
│   └── bazaar_pro.json        # Default runtime parameters & keybind presets
├── src/
│   ├── bazaar_pro_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Workstation Package Highlights (`Bazaar` v1.2.2)

- **Standalone 64-Bit Windows Build** — self-contained portable package for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).
- **Factory Presets & Templates Included** — ready-to-load profiles and workspace templates inside `./config/`.
- **Deterministic Integrity** — SHA-256 verified package build (`0x43573F`).

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `bazaar-pro-v1.2.2-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Bazaar` (`bazaar-pro`) |
| **Version** | `v1.2.2` (Build `0x43573F`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `bazaar-pro-v1.2.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `a2411eabd10dd62884d22ee3...` |
| **License** | `Apache-2.0` |

---

## In-App Configuration View (`v1.2.2`)

![Bazaar Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`bazaar pro` · `bazaar pro` · `bazaar pro v1.2.2` · `bazaar pro windows 11` · `bazaar pro x64` · `bazaar pro download` · `bazaar pro github` · `bazaar pro 2026` · `bazaar pro portable` · `bazaar pro setup` · `bazaar pro config` · `bazaar pro release`
