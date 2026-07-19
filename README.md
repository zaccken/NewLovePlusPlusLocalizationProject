# NewLovePlusPlusLocalizationProject

Active **New Love Plus+** English localization workspace (scripts, SMS, UI images still in progress).

Finished / pack-ready assets:
https://github.com/zaccken/NewLovePlusPlusEngPatcher

MTL / patch discussion: https://discord.gg/G8RjAXM

## Still needs work

| Area | Count | Notes |
|------|------:|-------|
| Scripts to polish | **98** | ChatGPT EN in `NLPP_scripts-Need_polish` — fix line breaks, wording, `○○○○` placeholders |
| JP reference for those | **96** | Same IDs in `NLPP_scripts-Need_clean_translation` (Japanese source; 2 polish-only extras: `a044`, `a970`) |
| SMS dictionaries | **3** | `maildic_m/n/r.xml` — Japanese only so far (~3.6k entries total) |
| UI images | **~106 PNG** (+ `.bclim` / `.bclan` / `.bclyt` sources) | `Images-Need_translation` |

## Layout

| Folder | Purpose |
|--------|---------|
| `NLPP_scripts-Need_polish` | Main EN WIP (needs polish / newline cleanup) |
| `NLPP_scripts-Need_clean_translation` | JP reference for the WIP script IDs |
| `NLPP_sms_Need_clean_translation` | SMS `maildic_*.xml` awaiting EN |
| `Images-Need_translation` | UI art still to translate |

When a script or image set is finished, move it into **NewLovePlusPlusEngPatcher** `assets/`.
