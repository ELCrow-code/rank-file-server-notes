# Rank & File: server notes

Changelog of the configuration and tuning work done on top of third-party resources for the Rank & File ("The Nest") FiveM server (Qbox framework). This repo contains **notes only**. No third-party code, no Rockstar/GTA files, no `server.cfg`, no secrets.

The third-party resources themselves (qbx_*, ox_*, illenium/murderface appearance, vexxd_hud, Peak Sprays, sd-policetape, uz_AutoShot and others) belong to their authors. Get them from their own repositories.

Own code lives in the other `rf-*` repos:
[police and justice](https://github.com/ELCrow-code/rf-police-and-justice), [crime and gangs](https://github.com/ELCrow-code/rf-crime-and-gangs), [economy and progression](https://github.com/ELCrow-code/rf-economy-and-progression), [phone apps](https://github.com/ELCrow-code/rf-phone-apps), [world and venues](https://github.com/ELCrow-code/rf-world-and-venues), [server utilities](https://github.com/ELCrow-code/rf-server-utilities), [most wanted board](https://github.com/ELCrow-code/rf-most-wanted-board), [property keys and sales](https://github.com/ELCrow-code/rf-property-keys-sales).

## Changelog (2026-12-05 patch)

| Area | What changed |
|---|---|
| Vehicle prices (qbx_core vehicle list) | 700 of 939 vehicles repriced so new characters ($500 cash, $5,000 bank) can afford a first car. Starter cars $2,500-4,100, mid-range about 50% off, "goal" cars about 30% off. Basic police cars $3,500-5,000, the rest about half off. |
| Police integrity (`fp_dirtycop`, own resource) | Duty check made truthy instead of `== true`. Players are told when they lose integrity or when an off-duty kill opens the firing window. Ignored on-duty NPC kills are now logged. |
| Update checks (sd-policetape) | The GitHub release check now runs at most every 30 days, tracked with a resource KVP, instead of on every start (it was hitting rate limits with HTTP 403). |
| Item descriptions (ox_inventory items list) | All 281 items have descriptions. Hacking and crime items get hints; food and drink show their stats. |
| Medical tiers (ox_inventory items, shops, qbx_medical hooks) | Bandage heals 20 and stops light bleeding ($15). Gauze heals 50 and cuts bleeding two levels ($50, new icon). IFAK heals 80, stops all bleeding and eases pain and stress ($150). First aid kit revives a downed player (8 s, not on yourself) and is sold only at the EMS Store (the hospital armory, renamed) and free for EMS. Bandage, gauze and IFAK are sold at 24/7 and YouTool stores. Phones were added to the 24/7 stores. |
| Stress system | Tuned so stress no longer makes players stumble so often. |
| Character creator | Swapped to a picture-capable creator (clothing, barber and tattoo previews), restyled in the Rank & File dark blue, with our changes carried over: back-out to character list (`fp_charback`), job uniforms, AFK pause. Thumbnails are generated in-game with uz_AutoShot (admin only). |
| Clothing | Six free clothing packs added as new items at the end of each category (nothing replaced). The packs are third-party and are not in this repo. |
| Home decorating | Restaurants (Rockford Plaza unit, Burger Shot) can be decorated by their owners like homes. |
| Graffiti | Peak Sprays installed with a staff-picked image gallery only (no URL, paste or drag-and-drop images) and its GitHub update check turned off. |
| Admin access | txAdmin admins only get the txAdmin menu. In-game admin needs ACE `group.admin` through `add_principal` in `server.cfg`, or the `optin` command run from the live console. |

## Conventions used on the server

- Back up before editing: `file.bak-YYYYMMDD-tag`.
- Lua edits are marked `-- FiveM Project`.
- Secrets (Discord webhook, DB password) live only in `server.cfg` convars. Resources read them at runtime.
- Never restart `qbx_properties` or `qbx_core` while players are inside houses. Never restart `ox_inventory` alone.

Built by ElCrow (Dominic Gil) with AI assistance.
