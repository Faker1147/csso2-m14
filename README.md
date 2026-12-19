# CSSO 2.1 M14

把 **M14** 作为可购买、可改装皮肤的原生主武器加入 **Counter-Strike: Source Offensive (CSSO) 2.1**。
无需 SourceMod / 插件，直接作为 `csso/custom` 扩展加载。

- 数据来源：Valve 在 2026-09-23 CS2 更新中泄露/写入 `scripts/weapons.vdata` 的实验性 `weapon_m14`。
- 主武器槽：`WeaponType "Rifle"`、`bucket "0"`，T / CT 双方可用，$4100。
- 项目类型：纯 CSSO KeyValues 武器脚本 + HUD SVG + 本地化，无编译依赖。

![M14 in a WIN32 CSSO 2.1 match](docs/M14-live-preview.png)

> 截图为集成阶段的 WIN32 实机对局：当时测试脚本仍有 `MagazinesMax=1`，所以 HUD 备弹显示为 `/1`。
> 最终版脚本已按“备弹按发数”的写法移除该字段（与游戏内霰弹枪脚本一致）。

## 特性

| 项目 | 实现 |
| --- | --- |
| 武器类 | `weapon_m14`（`weapon_cs_base` 派生） |
| 槽位 | 主武器 `bucket 0` / `slot1`，`AddonLocation primary_rifle` |
| 购买 | `playerloadout.txt` 的 `Rifles` 分类，无阵营限制，$4100 |
| 开火模式 | 半自动，1 发/次，射击间隔 1.85 秒 |
| 弹匣 / 备弹 | 5 / 5，逐发装填（`ReloadsSingly 1`） |
| 伤害 | 115；爆头倍率 4.0；护甲穿透 1.95；穿透 2.5 |
| 射程 / 衰减 | 8192 / 0.945 |
| 弹药 | `BULLET_PLAYER_338MAG` |
| 机械瞄具 | FOV 75，开镜/收镜速度 7.0，前移 8.0，晃动 0.03；开火后退出 |
| HUD / 本地化 | 自制 `m14.svg` 轮廓；英文、简体中文、俄文名称与购买描述 |

完整字段及逐项来源见 [数据来源与字段对照](docs/DATA_MAPPING.zh-CN.md)，
Valve 原始数据摘录见 [VALVE_weapon_m14_snapshot.txt](docs/VALVE_weapon_m14_snapshot.txt)。

## 安装

1. 关闭游戏。
2. 把仓库里的 `csso` 文件夹合并到 CSSO 2.1 根目录（与游戏原有 `csso` 文件夹同级合并）。
   安装后路径：`csso\custom\csso_m14\`。
3. 启动游戏（本机环境建议用 **WIN32 客户端**；WIN64 曾在本地报 insecure mode）。
4. 主菜单 **LOADOUT → Rifles**（Terrorist / Counter-Terrorist 各设一次）：
   - 在 **Available Items** 中会出现 `M14`；
   - 先把一把默认步枪移到 Available（如 G3SG1 / SCAR-20），再选中 `M14` 移到右侧；
   - 保持 **Selected Items = 6**，点击 **Apply**。
5. 进入对局按 `B` → `Rifles`，购买轮盘中会出现 **M14（$4100）**。

> CSSO 2.1 的主武器轮盘读取游戏内 LOADOUT 保存的选择；散装 `cfg/loadout_default.txt`
> 会被 VPK 里的默认配置遮蔽，直接改它不会更新轮盘。`scripts/playerloadout.txt`
> 和扩展内 `scripts/weapon_manifest.txt` 均由自定义目录优先加载，用来注册新武器和购买条目。

## 数据来源

Valve 在 2026-09-23 的 CS2 更新中把实验性的 `weapon_m14_prefab` / `weapon_m14` 写入
`game/csgo/pak01_dir/scripts/weapons.vdata`。本扩展使用 SteamTracking 镜像的该次快照：

- 仓库：`SteamTracking/GameTracking-CS2`
- Commit：`10f3693c381475016b128c549928d14eb3adfcf2`
- 原文：<https://raw.githubusercontent.com/SteamTracking/GameTracking-CS2/10f3693c381475016b128c549928d14eb3adfcf2/game/csgo/pak01_dir/scripts/weapons.vdata>

Valve 的数据仅包含配置：`m_szWorldModel=""`、`m_szAnimSkeleton=""`、`m_szAnimClass="weapon_temp"`。
因此当前版本采用以下**明确标注的占位资源**：

- 第一人称/世界模型、换弹动画：CSSO 自带 **SG 553**（`PlayerAnimationExtension "sg552"`）；
- 枪口焰、抛壳、热痕、可涂装材质：SG 553 配套配置；
- 枪声：泄露配置指定的 `Weapon_AWP.Single`；
- HUD 图标：为本项目绘制的 M14 白色轮廓 SVG。

## 验证

- 静态校验：102 个 WeaponData 字段、括号/键名、与泄露数值逐项对照、清单、购买条目、
  三语 UTF-16 本地化、SVG XML、ZIP 完整性。
- WIN32 v2.1 实机：LOADOUT → Rifles 中 T/CT 双方均能看到可选 `M14`；应用后
  `csso/cfg/loadout.txt` 实际保存了双方包含 `"m14" "1"` 的 6 把主武器配置。
- WIN32 本地 `de_dust2_go`：`give weapon_m14` 成功装备；HUD 显示自制图标与 `M14`；
  实机日志出现 3 次 `+$50 for neutralizing an enemy with the M14`，确认可开火、命中、击杀和结算奖励。
- 最终版修正 `MagazinesMax` 后的 HUD 显示与整局正常购买流程尚待一次不受干扰的完整重启复核。

## 文件结构

```text
csso/custom/csso_m14/
├─ scripts/
│  ├─ weapon_m14.txt          # 新武器本体
│  ├─ weapon_manifest.txt     # 注册 weapon_m14
│  └─ playerloadout.txt       # 购买菜单 Rifles 条目
├─ materials/vgui/hud/svg/m14.svg
├─ resource/csso_{english,schinese,russian}.txt  # 加入 M14 本地化
├─ README.txt
└─ 数据来源与字段对照.md / VALVE_weapon_m14_snapshot.txt
docs/                        # 安装说明、字段对照、原始数据摘录、实机截图
```

## 卸载

删除 `csso\custom\csso_m14\`，再在 LOADOUT 中把主武器改回原选择并 Apply。

## 许可与声明

- 原创脚本、图标与文档采用 MIT；被修改的 CSSO 本地化文件和 Valve 数据摘录版权归原权利人，
  详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 仅用于离线/本地单人及社区服务器自定义内容；请勿用于官方匹配或商业用途。
- Counter-Strike、Counter-Strike 2、Source Offensive 及其资源归 Valve / 原模组作者所有；
  本项目与 Valve、PiMoNFeeD 无关联。
