# CSSO 2.1 M14

Adds **M14** as a native, purchasable primary rifle to **Counter-Strike: Source Offensive (CSSO) 2.1**.
It is a pure KeyValues add-on under `csso/custom`; no SourceMod plugin is required.

The gameplay values are translated from Valve's data-only `weapon_m14` / `weapon_m14_prefab`
entries in the CS2 `scripts/weapons.vdata` snapshot from the 2026-09-23 update
(SteamTracking/GameTracking-CS2 commit `10f3693c381475016b128c549928d14eb3adfcf2`).

## Highlights

- Primary slot: `WeaponType "Rifle"`, `bucket "0"`, available to both teams for **$4100**.
- Semi-automatic, **115** damage, **4.0×** headshot multiplier, **1.95** armor ratio, **2.5** penetration.
- 5-round magazine, 5 rounds in reserve, single-shell reload, 1.85 s cycle time.
- Range 8192, range modifier 0.945, `BULLET_PLAYER_338MAG`, movement speed 200 / 130.
- Ironsight: FOV 75, pull-up/put-down speed 7.0, pivot forward 8.0, looseness 0.03.
- Custom `m14.svg` HUD silhouette and English / Simplified Chinese / Russian localization.

## Install

1. Close the game.
2. Merge the repository's `csso` folder into your CSSO 2.1 root directory.
   The add-on ends up in `csso/custom/csso_m14/`.
3. Launch CSSO 2.1 (the WIN32 client is recommended in the environment where this was tested).
4. Open **LOADOUT → Rifles** for each team, move one stock rifle to *Available*,
   move **M14** to *Selected* (keep exactly 6 selected), then click **Apply**.
5. In a match press `B` → `Rifles`; M14 appears in the primary wheel for $4100.

CSSO 2.1 takes the purchase wheel from the in-game LOADOUT selection. Editing a loose
`cfg/loadout_default.txt` does not override the VPK copy; select M14 once in LOADOUT instead.

## Placeholder assets

Valve's leaked M14 entry is **data-only** (`m_szWorldModel=""`, no skeleton/animation class).
This add-on therefore uses CSSO's stock SG 553 model/animation as a clearly labelled placeholder,
`Weapon_AWP.Single` for gunfire, and a purpose-drawn M14 silhouette for the HUD.

## Docs

- [Installation (Chinese)](docs/INSTALL.zh-CN.txt)
- [Field mapping and verification notes (Chinese)](docs/DATA_MAPPING.zh-CN.md)
- [Verbatim Valve M14 data excerpt](docs/VALVE_weapon_m14_snapshot.txt)

## License

Original scripts, icon and documentation are MIT licensed. The modified CSSO localization
tables and Valve data excerpt remain the property of their respective authors; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Not affiliated with Valve or PiMoNFeeD.
