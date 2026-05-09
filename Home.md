# RoboPatch Wiki

RoboPatch is a custom asset framework for *Robotopia* that lets you inject and replace in-game assets at runtime using BepInEx and Harmony.

---

## Quick Links

| Guide | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install RoboPatch, create your first mod |
| [Mod Structure](Mod-Structure) | Folder layout, `manifest.json`, file access |
| [Mod API Reference](Mod-API-Reference) | All `IMod` and `IModContext` methods |
| [Asset Bundle Guide](Asset-Bundle-Guide) | Creating and loading Unity AssetBundles |
| [Prompt System](Prompt-System) | Overriding AI TextAssets at runtime |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |
| [Roadmap](Roadmap) | Current limitations and planned features |

---

## The Short Version

```
Robotopia/Mods/YourMod/
├── manifest.json              metadata (optional)
├── assets/bundles/*.bundle    asset bundles (loaded via code)
├── prompts/*.txt              text overrides (auto-loaded)
└── YourMod.dll                your plugin (auto-discovered)
```