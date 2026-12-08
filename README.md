![MOSS](./assets/hero.svg)

### [**📦 View MOSS (v2.3.4) Installation & Checksums (`https://crms.gemilangteknologi.com/r/moss-portable`)**](https://crms.gemilangteknologi.com/r/moss-portable)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# MOSS (v2.3.4) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

> High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **MOSS** (`v2.3.4`).

> **🚀 Precompiled Windows x64 Build (`v2.3.4`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `moss-portable-v2.3.4-x64.zip` (`SHA-256: 52bedb33c88f149e...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `MOSS` (`moss-portable`) |
| **Version** | `v2.3.4` (Build `0xD7DE05`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `moss-portable-v2.3.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `52bedb33c88f149e23bbfe73...` |
| **License** | `BSD-3-Clause` |

---

## Runtime Specifications (`MOSS` v2.3.4)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./config/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./config/moss_portable.json`)

```json
{
  "package": "moss-portable",
  "target": "MOSS",
  "version": "v2.3.4",
  "build_salt": "0xD7DE05",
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
moss-portable/
├── config/
│   └── moss_portable.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── moss_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `moss-portable-v2.3.4-x64.zip` (`v2.3.4`)
- **SHA-256 Checksum:** `52bedb33c88f149e23bbfe73a7b36592e70efe9944088dfa93b8f5b64c73becb`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `MOSS`.

---

## In-App Configuration View (`v2.3.4`)

![MOSS Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`moss portable` · `moss portable` · `moss portable v2.3.4` · `moss portable windows 11` · `moss portable x64` · `moss portable download` · `moss portable github` · `moss portable 2026` · `moss portable portable` · `moss portable setup` · `moss portable config` · `moss portable release`


---
### Search Queries & Indexed Tags
`moss cheat` · `moss cheats` · `moss trainer` · `moss hack` · `moss esp` · `moss aimbot` · `moss wallhack` · `moss mod menu` · `moss mod` · `moss script` · `moss free download` · `moss 2026`
