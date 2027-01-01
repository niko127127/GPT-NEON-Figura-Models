# 白龙与星猫 · PROJECT NEON

![双人封面，Blender 渲染](preview/cover.jpg)

GPT 白龙娘和 Gemini NEON 星猫是两套独立的 Minecraft Java 版 Figura 角色。角色模型、动作、脚本和宣传片由 **6.3astra** 制作。非官方同人项目。

> **最新版本**：[`v2.0-AH4`](https://github.com/niko127127/GPT-NEON-Figura-Models/releases/tag/v2.0-AH4)（Latest · 34 段动画 / 24 种表情 / 5×512² 贴图 + 可选 LabPBR / 独立 WebGL2 预览台 `Studio.html`）  
> **历史版本**：[`v1.1-AD4`](https://github.com/niko127127/GPT-NEON-Figura-Models/releases/tag/v1.1-AD4) ｜ [`v1.0-AA3`](https://github.com/niko127127/GPT-NEON-Figura-Models/releases/tag/v1.0-AA3)

## 下载（Releases）

前往 [Releases 页面](https://github.com/niko127127/GPT-NEON-Figura-Models/releases/tag/v2.0-AH4) 下载以下任意资产：

- **`NEON-AH4-GitHub.zip`**：完整发布包（含默认有嘴版 `avatars/`、无嘴版 `silent/`、独立预览台 `Studio.html`、预览图、清单与署名文档）
- **`GPT_NEON_Figura_AH4_Mouth.zip`**：仅默认**有嘴版**（`GPT_Dragon/` + `NEON_Gemini/`，解压即放进 `figura/avatars/`）
- **`GPT_NEON_Figura_AH4_Silent.zip`**：仅默认**无嘴版**（`GPT_Dragon_Silent/` + `NEON_Gemini_Silent/`，解压即放进 `figura/avatars/`）
- **`Studio.html`**：单文件本地 WebGL 2 预览台（包含 19 段动作预览与 24 个表情）

## 安装

1. 已验证的本地组合为 Minecraft Java `26.1.2`、Fabric Loader `0.20.1`、NoFigura `0.1.6.9`。请选与自己游戏匹配的客户端模组。
2. 下载并解压压缩包。从默认有嘴版或 Silent 无嘴版中，把需要的完整角色文件夹复制到游戏实例的 `figura/avatars/` 下。`avatar.json` 和 `rig.bbmodel` 应直接位于该角色文件夹内。
3. 在 Figura 菜单选中角色。使用游戏按键设置中的 Action Wheel 打开轮盘。表情分成四页，可调整口型、耳翼、尾巴、材质、物理和性能，重置可回到默认状态。
4. 本地预览可用桌面浏览器打开下载后的 `Studio.html`。基于 WebGL 2，包含 19 段动作预览和 24 个表情。要编辑全部 34 段动画请在 Blockbench 中打开 `rig.bbmodel`。建议先备份并保持 Figura 可读取的格式。

![Minecraft 双人实机](preview/AH4_duo.png)
![Minecraft 角色背面](preview/AH4_back.png)
![原画动作实机](preview/AH4_pose.png)
![合影](preview/AH4Z_wink.png)

## 运行说明

完整几何面数为 GPT `8190`、NEON `8175`，按 `8192` 复杂度配置测试。低配几何分别为 `4072`、`3933`。不同客户端的权限可能不同。角色不会改动玩家的碰撞箱或能力。第一人称保留原版手部。模型是否能被其他人看见取决于客户端、信任权限和头像分发条件。

每个角色内有五张 `512²` 贴图。丝绸与饰品使用基础色、发光以及可选 LabPBR 法线和高光。实际游戏光照与电影渲染不同。模型和脚本可独立使用，未开启外部 AI 接口。

具体署名、来源和授权范围见 [CREDITS.md](CREDITS.md)。
