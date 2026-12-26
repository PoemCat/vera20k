---
layout: default
title: "Phobos 步兵趴下/部署开火 FLH"
lang: zh-CN
---

# Phobos 步兵趴下/部署开火 FLH

这个 Phobos 扩展包含在每个构建中，并由游戏数据通过 Phobos 开关启用。它允许 InfantryType 的 ART 区段为趴下或部署状态的步兵单独指定开火偏移（FLH）以及每发连射的偏移。使用原版数据、这些键均未设置时，站立步兵保持原版武器 FLH 和连射表。启用 Phobos 时，部署或趴下的步兵仍会绕过站立 `Burst.FLH` 表：Phobos 总是先选择（可能为空的）姿态连射表，再回退到姿态简单 FLH 或原版武器 FLH。

```ini
[INFANTRYART]                         ; InfantryType 的 Image 区段（ART）
PronePrimaryFireFLH=                   ; 三个整数
ProneSecondaryFireFLH=                 ; 三个整数
DeployedPrimaryFireFLH=                ; 三个整数
DeployedSecondaryFireFLH=              ; 三个整数

; 每发连射行，可使用 Primary/SecondaryFireFLH 或编号形式 WeaponNFLH。
; Burst0、Burst1……是连射序号；Elite 前缀可选。
PronePrimaryFireFLH.Burst0=
ElitePronePrimaryFireFLH.Burst0=
DeployedPrimaryFireFLH.Burst0=
EliteDeployedPrimaryFireFLH.Burst0=
```

这些键中的任意一个都会为当前游戏开启 Phobos；仅当 Phobos 开启时这些键才生效。

## 键

Phobos 从 InfantryType 的 `Image=` 所指 ART 区段读取这些键（`Ext/InfantryType/Body.cpp:34-37`、`LoadFromINIFile`）：

| 键 | 含义 |
| --- | --- |
| `PronePrimaryFireFLH` | 武器槽 0 的趴下简单 FLH。 |
| `ProneSecondaryFireFLH` | 武器槽 1 的趴下简单 FLH。 |
| `DeployedPrimaryFireFLH` | 武器槽 0 的部署简单 FLH。 |
| `DeployedSecondaryFireFLH` | 武器槽 1 的部署简单 FLH。 |

**没有精英简单键**。`InfantryExt::GetSimpleFLH`（`Ext/Infantry/Body.cpp:14-31`）不检查等级，因此精英与普通步兵共用这四个条目。

每发连射行使用 Phobos 公共的 `ParseBurstFLHs`（`Ext/TechnoType/Body.cpp:382-417`），加上 `Prone` 或 `Deployed` 前缀：

- `(Elite)Prone(Primary|Secondary)FireFLH.BurstN`
- `(Elite)Deployed(Primary|Secondary)FireFLH.BurstN`

当布局为编号形式（Phobos `MultiWeapon` 开启，或 `TurretCount > 0 && WeaponCount > 0`）时，槽位部分改为 `Weapon1FLH`、`Weapon2FLH`……一直到 `WeaponCount`；否则槽 0 为 `PrimaryFireFLH`、槽 1 为 `SecondaryFireFLH`。`Elite` 前缀选择精英连射行；精英行缺省时由基础行填充，与普通 `Burst.FLH` 表相同。`Burst0`、`Burst1`……是连射序号，不能带前导零。

## 查找顺序

Phobos 在 `0x6F3AEB` 钩住 `TechnoClass::GetFLH`（`Ext/Techno/Hooks.Firing.cpp:1106-1121`）：

1. `TechnoExt::GetBurstFLH`（`Ext/Techno/Body.Internal.cpp:107-127`）。
2. 步兵没有找到连射行时，`InfantryExt::GetSimpleFLH`。
3. 武器自身的 FLH。

由第 2 或第 3 步提供偏移时，奇数 `CurrentBurstIndex` 会取反横向（`Y`）分量；显式连射行不做镜像。

`GetBurstFLH` 的表选择如下：

- **站立：** 普通的普通/精英 `Burst.FLH` 表。
- **部署：** 部署步兵始终使用 `(Elite)Deployed` 姿态表。`ParseBurstFLHs` 为每个步兵类型把姿态表的长度扩展到武器数量，因此即使没有编写任何部署连射键也为真。缺失的槽位或连射**不会**从站立的 `WeaponBurstFLHs` 补齐；查找返回未找到，由第 2、3 步决定。
- **趴下（且未部署）：** 同上，使用 `(Elite)Prone` 姿态表。
- **精英：** 使用精英姿态表；未编写精英行的连射由基础行填充。

## 激光跟踪

Phobos 的 `LaserRT` 本地 FLH（`Misc/Hooks.LaserDraw.cpp:158-166` 的 `SetLaserTrackingData` 以及 `:283-292` 的 `0x6FD210` 钩子）只调用 `GetBurstFLH`，然后回退武器 FLH，从不调用 `GetSimpleFLH`。因此趴下或部署步兵的跟踪激光使用其姿态连射行或武器 FLH，而不是简单的 `Prone*`/`Deployed*FireFLH` 值。

## VERA20K 归属

- `rules/weapon_offsets.rs` — `InfantryPhobosFlh`、四个简单键与姿态连射表的 ART 读取，以及 `infantry_burst_flh` / `infantry_simple_flh`。
- `rules/object_type/queries.rs` — ObjectType 包装。
- `sim/combat/fire_coord.rs` — 依次尝试 `GetBurstFLH`、`GetSimpleFLH`、武器 FLH，并处理奇数连射横向镜像。
- `sim/combat/laser.rs` — `LaserRT` 本地 FLH 只走 `GetBurstFLH` 再回退武器记录 FLH。
- `rules/ruleset/config_hash/later_parts.rs` — `phobos-infantry-flh-v1` 摘要段。
- `sim/snapshot/migration/history.rs` — `infantry_phobos_flh` 存档字段布局。

## 残留

- VERA20K 公共的 `Burst.FLH` 解析器接受缺失序号后的稀疏 `BurstN` 行；Phobos 的 `ParseBurstFLHs` 在某个武器槽遇到第一个缺失的 `BurstN` 就停止。因此只编写 `Burst1` 而没有 `Burst0` 时，VERA20K 会采用它，而 Phobos 会忽略。
- 当只编写 `Elite...BurstN` 而未编写基础行时，Phobos 会在基础表中存入一个空条目（普通连射命中零 FLH）；VERA20K 只保留精英行，普通连射会回退到简单 FLH 或武器 FLH。两行都写或只写基础行时与 Phobos 一致。