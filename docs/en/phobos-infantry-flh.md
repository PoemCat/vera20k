---
layout: default
title: "Phobos infantry prone/deployed firing FLH"
lang: en
---

# Phobos infantry prone/deployed firing FLH

This Phobos extension is in every build and switches on from the game's data
through the Phobos switch. It lets an InfantryType's ART section give a prone
or deployed infantryman its own firing offset (FLH) and per-burst offsets.
With retail data, where these keys are unset, standing infantry keeps the
stock weapon FLH and burst tables. A deployed or prone infantryman still
bypasses the standing `Burst.FLH` table while Phobos is on: Phobos always
selects the (possibly empty) posture burst table first, then falls through
to the posture simple FLH or the stock weapon FLH.

```ini
[INFANTRYART]                         ; InfantryType Image section (ART)
PronePrimaryFireFLH=                   ; three integers
ProneSecondaryFireFLH=                 ; three integers
DeployedPrimaryFireFLH=                ; three integers
DeployedSecondaryFireFLH=              ; three integers

; Per-burst rows, either Primary/SecondaryFireFLH or numbered WeaponNFLH.
; Burst0, Burst1, ... are the burst indices; an Elite prefix is optional.
PronePrimaryFireFLH.Burst0=
ElitePronePrimaryFireFLH.Burst0=
DeployedPrimaryFireFLH.Burst0=
EliteDeployedPrimaryFireFLH.Burst0=
```

Any of these keys turns Phobos on for the game; the keys take effect only
while Phobos is on.

## Keys

Phobos reads these from the ART section named by the InfantryType's `Image=`
(`Ext/InfantryType/Body.cpp:34-37`, `LoadFromINIFile`):

| Key | Meaning |
| --- | --- |
| `PronePrimaryFireFLH` | Simple prone FLH for weapon slot 0. |
| `ProneSecondaryFireFLH` | Simple prone FLH for weapon slot 1. |
| `DeployedPrimaryFireFLH` | Simple deployed FLH for weapon slot 0. |
| `DeployedSecondaryFireFLH` | Simple deployed FLH for weapon slot 1. |

There are **no elite simple keys**. `InfantryExt::GetSimpleFLH`
(`Ext/Infantry/Body.cpp:14-31`) has no veterancy check, so elite and rookie
infantry share these four entries.

Per-burst rows use the shared Phobos `ParseBurstFLHs`
(`Ext/TechnoType/Body.cpp:382-417`) with the `Prone` or `Deployed` prefix:

- `(Elite)Prone(Primary|Secondary)FireFLH.BurstN`
- `(Elite)Deployed(Primary|Secondary)FireFLH.BurstN`

When the layout is numbered (Phobos `MultiWeapon` is on, or
`TurretCount > 0 && WeaponCount > 0`), the slot part is instead
`Weapon1FLH`, `Weapon2FLH`, ... up to `WeaponCount`. Otherwise slot 0 is
`PrimaryFireFLH` and slot 1 is `SecondaryFireFLH`. The `Elite` prefix
chooses the elite burst row; when the elite row is omitted, the base row
fills it, as for the ordinary `Burst.FLH` table. `Burst0`, `Burst1`, ... are
burst indices, with no leading zeroes.

## Lookup order

Phobos hooks `TechnoClass::GetFLH` at `0x6F3AEB`
(`Ext/Techno/Hooks.Firing.cpp:1106-1121`):

1. `TechnoExt::GetBurstFLH` (`Ext/Techno/Body.Internal.cpp:107-127`).
2. For infantry when no burst row was found, `InfantryExt::GetSimpleFLH`.
3. The weapon's own FLH.

When steps 2 or 3 supply the offset, an odd `CurrentBurstIndex` negates the
lateral (`Y`) component. An explicit burst row is not mirrored.

`GetBurstFLH` chooses its table as follows:

- **Standing:** the ordinary base/elite `Burst.FLH` table.
- **Deployed:** deployed infantry always uses its `(Elite)Deployed` posture
  table. `ParseBurstFLHs` resizes posture tables to the weapon count for every
  infantry type, so this is true even when no deployed burst key is authored.
  A missing slot or burst is **not** filled from the standing
  `WeaponBurstFLHs`; the lookup returns not-found and steps 2 and 3 decide.
- **Prone (and not deployed):** the same with the `(Elite)Prone` posture
  table.
- **Elite:** the elite posture table is used; it carries the filled-in base
  row for any burst whose elite row was omitted.

## Laser tracking

Phobos' `LaserRT` local FLH (`SetLaserTrackingData` at
`Misc/Hooks.LaserDraw.cpp:158-166` and the `0x6FD210` hook at `:283-292`)
calls only `GetBurstFLH`, then falls back to the weapon FLH. It never calls
`GetSimpleFLH`. A prone or deployed infantryman's tracked laser therefore
uses its posture burst row or the weapon FLH, not the simple
`Prone*`/`Deployed*FireFLH` value.

## Where VERA20K owns it

- `rules/weapon_offsets.rs` — `InfantryPhobosFlh`, ART reading of the four
  simple keys and the posture burst tables, and `infantry_burst_flh` /
  `infantry_simple_flh`.
- `rules/object_type/queries.rs` — the ObjectType wrappers.
- `sim/combat/fire_coord.rs` — `GetBurstFLH` then `GetSimpleFLH` then the
  weapon FLH, with the odd-burst lateral mirror.
- `sim/combat/laser.rs` — `LaserRT` local FLH through `GetBurstFLH` then the
  weapon record FLH only.
- `rules/ruleset/config_hash/later_parts.rs` — the `phobos-infantry-flh-v1`
  digest part.
- `sim/snapshot/migration/history.rs` — the `infantry_phobos_flh` save field
  layout.

## Residuals

- VERA20K's shared `Burst.FLH` parser accepts sparse `BurstN` rows after a
  missing index; Phobos' `ParseBurstFLHs` stops at the first missing `BurstN`
  for a weapon slot. An authored `Burst1` without `Burst0` therefore takes
  effect in VERA20K and is ignored by Phobos.
- When an `Elite...BurstN` row is authored without its base row, Phobos stores
  an empty entry in the base table (so a non-elite burst finds a zero FLH);
  VERA20K keeps only the elite row, so a non-elite burst falls through to the
  simple or weapon FLH. Both rows authored, or only the base row authored,
  behave as in Phobos.