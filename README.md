# GPT · Frost Blossom & NEON · Afterglow — Minecraft Figura Models

免费公开发布的 **Minecraft Figura 3D 角色模型包**，提供两位角色与 **有嘴版（Mouth）/ 无嘴版（Silent）** 双套装，开箱即用，支持 **Minecraft 1.21.4（官方 Figura 0.1.6）** 与 **26.1.2（NoFigura 0.1.6.9）**。

> **非商业使用声明**：本模型遵循 **CC BY-NC-SA 4.0** 协议，**免费分享，严禁任何形式商用或倒卖**。详见 [CREDITS_AND_LICENSE.md](CREDITS_AND_LICENSE.md)。

---

## 最新版：`v1.1-AD4 · 灯下`（推荐 / Recommended）

### 实机预览（原版直出透光与自发光）

![AD4 In-Game Pair Preview](preview_ad4.png)

### LabPBR 光影预览（Photon 1.4 + 可选配套 Mod）

![AD4 LabPBR Shader Preview](preview_ad4_pbr.png)

### `v1.1-AD4` 模型规格总览

| 角色 | 文件夹名称 | 风格亮点 | 面数 | 骨骼数 | 烘焙动作 | 贴图图集（5× 512²） |
| --- | --- | --- | ---: | ---: | ---: | --- |
| **GPT · Frost Blossom**（银白龙娘） | `GPT_Dragon` / `GPT_Dragon_Silent` | 多层流动波浪长发、半透明**透光龙翼膜**、立体镂空银紫花形发饰、分层立体龙鳞尾、白紫高开叉礼服 | **6539** | 119 | 28 条 | `silk` / `expression` / `silk_e` / `silk_n` / `silk_s` |
| **NEON · Afterglow**（星尘猫娘） | `NEON_Gemini` / `NEON_Gemini_Silent` | 多层波浪长发、**透光晶面与发光星芯**饰品、红金异色瞳、星空短裙、蓝紫渐变猫尾与腹部小色块 | **6371** | 101 | 28 条 | `silk` / `expression` / `silk_e` / `silk_n` / `silk_s` |

> **复杂度说明**：26.1.2 实测默认采样分别约 `6492 / 8192`、`6324 / 8192`（tick `11424`、`10362`，render `7498`、`6258`，随姿势变化）；在 **`4096` 低额度** 下会自动隐藏部分细节以保证正常加载。

### `v1.1-AD4` 核心升级亮点
- **原版无需额外模组即可使用透光与自发光**：龙翼膜、晶面发饰、星芯发光开箱即用；眼睛已取消过亮自发光并缩小反光，夜景更自然。
- **独立开关**：在轮盘 `选项与调试 → 内芯发光与透光层` 中可随时单独关闭任一效果。
- **背面发束重塑**：背面长发由原先偏直块状升级为多层流动波浪发束，立体层次感大幅提升。
- **4 页 24 种表情 + 28 条关键帧动画 + 实时说话口型（A / I / U / E / O）**：另有 5 套手势（招手/庆祝/指路/行礼/比心）、龙翼/猫耳/尾巴情绪联动及完整实机动作覆盖。
- **可选 LabPBR 光影材质支持**：`v1.1-AD4` 额外附带纯客户端轻量 Fabric Mod（详见下文），不装也可正常游玩。
- **Lua 外部控制接口**：
  ```lua
  NEON.apply{emotion="happy", intensity=.8, duration=2, gesture="wave", speaking=true, mouth_open=.5}
  NEON.reset()
  ```
  外部文件桥默认关闭（需在 `config.lua` 设置 `bridge=true` 后由外部写入 Figura 沙箱 `data/neon`）。

### `v1.1-AD4` 下载包说明（GitHub Releases）
- `GPT_NEON_Figura_AD4_AllInOne.zip` — 全套合集（有嘴版 + 无嘴版 共 4 个角色文件夹 + 说明与许可文档）
- `GPT_NEON_Figura_AD4_Mouth.zip` — 仅 **有嘴版**（`GPT_Dragon` + `NEON_Gemini`）
- `GPT_NEON_Figura_AD4_Silent.zip` — 仅 **无嘴版**（`GPT_Dragon_Silent` + `NEON_Gemini_Silent`）
- `neon-materials-1.21.4.jar` — **可选** LabPBR 伴随 Mod（`2.9 KiB`，MC `1.21.4`）
- `neon-materials-26.1.2.jar` — **可选** LabPBR 伴随 Mod（`6.2 KiB`，MC `26.1.2`）

> 本仓库及 Release 仅包含可直接拖入游戏使用的成品模型资产、Lua 运行脚本与可选编译版材质小模组，**不包含建模源码**。

---

## 历史轻量版：`v1.0-AA3`（原生 `< 4096` 面数）

为低额度服务器 / 轻量环境保留在 Releases 页面：

| 角色 | 面数（上限 4096） | 骨骼数 | 烘焙动作 |
| --- | ---: | ---: | ---: |
| **GPT · Frost Blossom** | **3052 / 4096** | 119 | 28 条 |
| **NEON · Afterglow** | **2844 / 4096** | 101 | 28 条 |

---

## 三步快速安装

1. 解压下载的 `.zip` 压缩包，将角色文件夹（如 `GPT_Dragon`、`NEON_Gemini`）直接复制到 Minecraft 实例目录下的：
   ```text
   .minecraft/figura/avatars/
   ```
   有嘴版与无嘴版（`*_Silent`）文件夹名称独立，可同时放入并存。
2. 进入游戏打开 **Figura 菜单**，选择对应模型并启用；使用 `v1.1-AD4` 完整细节建议将权限额度设为 **`HIGH` / ≥ `8192`**（`4096` 额度下会自动触发细节精简回退）。
3. 游戏中长按 **`B` 键**（或你在按键设置中绑定的 Figura Action Wheel 键）即可呼出轮盘。

### 可选：安装 LabPBR 光影材质小模组

> **完全可选**：不安装任何附加模组即可使用原版透光与自发光效果。

仅在已有 **Fabric API**、对应版本 **Figura / NoFigura** 与 **Iris** 的客户端实例中，按 MC 版本选择 **其中一个** jar 放入 `.minecraft/mods/`：

| 文件 | 已实测组合 |
| --- | --- |
| `neon-materials-1.21.4.jar` | MC `1.21.4` + Fabric API + Iris `1.8.8` + Sodium `0.6.13` + Figura `0.1.6` + Photon `1.4`（开启法线与高光） |
| `neon-materials-26.1.2.jar` | MC `26.1.2` + Fabric API + Iris `1.11.4` + Sodium `0.9.2` + NoFigura `0.1.6.9` + Photon `1.4`（开启法线与高光） |

其他光影或版本组合暂未保证兼容性。LabPBR 标准参考：<https://shaderlabs.org/wiki/LabPBR_Material_Standard>。

---

## 已知小瑕疵与测试边界

- 实测范围：独立 `26.1.2 + NoFigura 0.1.6.9` 及 `1.21.4 + Figura 0.1.6` 本地双角色场景（待机、表情、动作、进食饮水、切换材质及 4096 低额度回退）。
- 尚未进行公网多人、全装备全光影组合或长期稳定性验收。
- 部分角度下头发可能会轻微遮挡头盔；饮用饮品时道具与嘴唇间偶有小空隙。

---

## English Quick Summary

Free non-commercial **Minecraft Figura** avatar release — latest **`v1.1-AD4` ("Under the Lamp")** alongside the legacy lightweight **`v1.0-AA3`** (`< 4096` faces):
- **GPT · Frost Blossom** (`GPT_Dragon` / `GPT_Dragon_Silent`): `6539` faces, `119` bones, `28` animations, wavy layered back hair, vanilla-compatible translucent dragon wing membranes, 3D hollow silver-purple floral hairpin, and layered dragon-scale tail.
- **NEON · Afterglow** (`NEON_Gemini` / `NEON_Gemini_Silent`): `6371` faces, `101` bones, `28` animations, wavy layered back hair, translucent crystal facets with emissive star cores, non-emissive softer eyes, and gradient cat tail.
- Both include 5× `512×512` atlases (`silk`, `expression`, `silk_e`, `silk_n`, `silk_s`), 24 expressions across 4 wheel pages, A/I/U/E/O speaking visemes, 5 gestures, wing/ear/tail physics, toggleable glow/translucency, and automatic `4096` low-quota detail fallback.
- **Optional LabPBR Companion Mods**: `neon-materials-1.21.4.jar` (`2.9 KiB`) and `neon-materials-26.1.2.jar` (`6.2 KiB`) bind normal/specular maps with Iris + Photon 1.4. Not required for vanilla translucency or glow.
- **Known limits**: Hair may clip helmets from some angles; occasional minor gap between drink items and lips; untested in public multiplayer or arbitrary shader packs.

Install: Extract the character folders into `.minecraft/figura/avatars/`, select them in Figura, and press **`B`** for the Action Wheel. Licensed under **CC BY-NC-SA 4.0** (non-commercial only). See [CREDITS_AND_LICENSE.md](CREDITS_AND_LICENSE.md).
