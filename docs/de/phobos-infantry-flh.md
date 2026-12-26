---
layout: default
title: "Phobos Schuss-FLH für kauernde/eingesetzte Infanterie"
lang: de
---

# Phobos Schuss-FLH für kauernde/eingesetzte Infanterie

Diese Phobos-Erweiterung ist in jedem Build enthalten und wird aus den Spieldaten über den Phobos-Schalter aktiviert. Sie erlaubt dem ART-Abschnitt eines InfantryType, einer kauernden oder eingesetzten Infanterie einen eigenen Schuss-Offset (FLH) und Offsets pro Burst zu geben. Mit Retail-Daten, in denen diese Schlüssel ungesetzt sind, behält stehende Infanterie den originalen Waffen-FLH und die Burst-Tabellen. Kauernde oder eingesetzte Infanterie umgeht bei aktivem Phobos jedoch weiterhin die stehende `Burst.FLH`-Tabelle: Phobos wählt stets zuerst die (möglicherweise leere) Haltungs-Burst-Tabelle und fällt dann auf den einfachen Haltungs-FLH oder den originalen Waffen-FLH zurück.

```ini
[INFANTRYART]                         ; Image-Abschnitt des InfantryType (ART)
PronePrimaryFireFLH=                   ; drei Ganzzahlen
ProneSecondaryFireFLH=                 ; drei Ganzzahlen
DeployedPrimaryFireFLH=                ; drei Ganzzahlen
DeployedSecondaryFireFLH=              ; drei Ganzzahlen

; Burst-Zeilen, entweder Primary/SecondaryFireFLH oder nummeriert WeaponNFLH.
; Burst0, Burst1, ... sind die Burst-Indizes; ein Elite-Präfix ist optional.
PronePrimaryFireFLH.Burst0=
ElitePronePrimaryFireFLH.Burst0=
DeployedPrimaryFireFLH.Burst0=
EliteDeployedPrimaryFireFLH.Burst0=
```

Jeder dieser Schlüssel schaltet Phobos für das Spiel ein; die Schlüssel wirken nur, solange Phobos an ist.

## Schlüssel

Phobos liest sie aus dem ART-Abschnitt, den `Image=` des InfantryType benennt (`Ext/InfantryType/Body.cpp:34-37`, `LoadFromINIFile`):

| Schlüssel | Bedeutung |
| --- | --- |
| `PronePrimaryFireFLH` | Einfacher FLH beim Kauern für Waffenslot 0. |
| `ProneSecondaryFireFLH` | Einfacher FLH beim Kauern für Waffenslot 1. |
| `DeployedPrimaryFireFLH` | Einfacher FLH beim Einsatz für Waffenslot 0. |
| `DeployedSecondaryFireFLH` | Einfacher FLH beim Einsatz für Waffenslot 1. |

Es gibt **keine einfachen Elite-Schlüssel**. `InfantryExt::GetSimpleFLH`
(`Ext/Infantry/Body.cpp:14-31`) prüft keinen Rang; Elite und Rekruten teilen sich diese vier Einträge.

Burst-Zeilen verwenden das gemeinsame Phobos `ParseBurstFLHs`
(`Ext/TechnoType/Body.cpp:382-417`) mit Präfix `Prone` oder `Deployed`:

- `(Elite)Prone(Primary|Secondary)FireFLH.BurstN`
- `(Elite)Deployed(Primary|Secondary)FireFLH.BurstN`

Bei nummeriertem Layout (Phobos `MultiWeapon` ist an oder
`TurretCount > 0 && WeaponCount > 0`) lautet der Slot-Teil stattdessen
`Weapon1FLH`, `Weapon2FLH`, ... bis `WeaponCount`. Sonst ist Slot 0
`PrimaryFireFLH` und Slot 1 `SecondaryFireFLH`. Das Präfix `Elite` wählt die
Elite-Burst-Zeile; fehlt sie, füllt sie die Basiszeile, wie bei der
gewöhnlichen `Burst.FLH`-Tabelle. `Burst0`, `Burst1`, ... sind Burst-Indizes
ohne führende Nullen.

## Suchreihenfolge

Phobos hakt `TechnoClass::GetFLH` bei `0x6F3AEB`
(`Ext/Techno/Hooks.Firing.cpp:1106-1121`):

1. `TechnoExt::GetBurstFLH` (`Ext/Techno/Body.Internal.cpp:107-127`).
2. Für Infanterie ohne gefundene Burst-Zeile `InfantryExt::GetSimpleFLH`.
3. Der FLH der Waffe selbst.

Liefern Schritt 2 oder 3 den Offset, negiert ein ungerader `CurrentBurstIndex`
die Querachse (`Y`). Eine ausdrückliche Burst-Zeile wird nicht gespiegelt.

`GetBurstFLH` wählt seine Tabelle so:

- **Stehend:** die gewöhnliche Basis-/Elite-`Burst.FLH`-Tabelle.
- **Eingesetzt:** eingesetzte Infanterie nutzt immer ihre `(Elite)Deployed`-Haltungstabelle. `ParseBurstFLHs` vergrößert die Haltungstabellen für jeden InfantryType auf die Waffenzahl, also gilt das auch ohne eingesetzte Burst-Schlüssel. Ein fehlender Slot oder Burst wird **nicht** aus stehender `WeaponBurstFLHs` gefüllt; die Suche meldet nicht gefunden und die Schritte 2 und 3 entscheiden.
- **Kauernd (und nicht eingesetzt):** ebenso mit der `(Elite)Prone`-Haltungstabelle.
- **Elite:** die Elite-Haltungstabelle wird benutzt; sie enthält die aufgefüllte Basiszeile für jeden Burst, dessen Elite-Zeile fehlt.

## Laser-Verfolgung

Der lokale `LaserRT`-FLH von Phobos (`SetLaserTrackingData` bei
`Misc/Hooks.LaserDraw.cpp:158-166` und der Haken `0x6FD210` bei `:283-292`)
ruft nur `GetBurstFLH` auf und fällt dann auf den Waffen-FLH zurück; `GetSimpleFLH` wird nie aufgerufen. Ein verfolgter Laser kauernder oder eingesetzter Infanterie nutzt daher ihre Haltungs-Burst-Zeile oder den Waffen-FLH, nicht den einfachen `Prone*`/`Deployed*FireFLH`-Wert.

## Wo VERA20K es besitzt

- `rules/weapon_offsets.rs` — `InfantryPhobosFlh`, das ART-Lesen der vier einfachen Schlüssel und der Haltungs-Burst-Tabellen sowie `infantry_burst_flh` / `infantry_simple_flh`.
- `rules/object_type/queries.rs` — die ObjectType-Wrapper.
- `sim/combat/fire_coord.rs` — `GetBurstFLH`, dann `GetSimpleFLH`, dann Waffen-FLH, mit der Querspiegelung bei ungeradem Burst.
- `sim/combat/laser.rs` — lokaler `LaserRT`-FLH nur über `GetBurstFLH` und dann Waffenrecord-FLH.
- `rules/ruleset/config_hash/later_parts.rs` — der Digest-Teil `phobos-infantry-flh-v1`.
- `sim/snapshot/migration/history.rs` — das Speicherfeld-Layout `infantry_phobos_flh`.

## Reste

- Der gemeinsame `Burst.FLH`-Parser von VERA20K akzeptiert lückenhafte `BurstN`-Zeilen nach einem fehlenden Index; Phobos' `ParseBurstFLHs` bricht für einen Waffenslot beim ersten fehlenden `BurstN` ab. Ein geschriebenes `Burst1` ohne `Burst0` wirkt deshalb in VERA20K, während Phobos es ignoriert.
- Ist nur `Elite...BurstN` ohne Basiszeile geschrieben, legt Phobos einen leeren Eintrag in der Basistabelle an (ein Nicht-Elite-Burst findet also FLH null); VERA20K behält nur die Elite-Zeile, sodass ein Nicht-Elite-Burst auf den einfachen FLH oder Waffen-FLH zurückfällt. Mit beiden Zeilen oder nur der Basiszeile verhält es sich wie in Phobos.