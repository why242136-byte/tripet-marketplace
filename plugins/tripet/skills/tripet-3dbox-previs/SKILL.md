---
name: tripet-3dbox-previs
description: 浏览器零安装 3D-BOX 空间运镜与 SlashFX 3D 刀光预演工作流：直接通过自然语言分镜生成可编辑的三维机位与刀光节点写入 Tripet 无限画布，无需本地安装 Blender。
---

# Tripet 零安装 3D-BOX 运镜与刀光预演 (`tripet-3dbox-previs`)

无需本地安装 Blender，直接驱动 Tripet 内置 WebGL 3D-BOX 空间导演台完成三维走位、精准多镜运镜与 SlashFX 3D 刀光预演：

1. **解析分镜时间轴与招式**：将用户的多镜需求整理为带清晰时间码与运镜指令的描述（支持 `0-3s / 3-6s / 6-9s`、景别/推拉摇移/精确角度环绕/希区柯克变焦/过肩正反打，以及赤焰/惊雷/寒冰/青冥/圣光/暗影/淬毒刀光招式）。
2. **生成 3D-BOX 空间方案**：调用 `tripet_3dbox_plan`（传入 `prompt`、`duration`、`aspect_ratio`、`idempotency_key` 及可选 `canvas_id`），服务端将自动完成角色站位、防穿模机位曲线与 SlashFX 3D 刀光编排。
3. **落盘至可编辑导演台节点**：如果尚未绑定画布，调用 `tripet_canvas_create` 或 `tripet_canvas_apply` 创建包含 `threeDBoxInitPlan` 的 `director-studio` 节点。
4. **交付网页精调入口**：向用户返回 `canvas_url`、镜头质检摘要与已编排的刀光时间点；用户打开画布即可在浏览器中直接播放 3D 动画、鼠标手绘补充 3D 刀光并一键导出 H.264 预演 MP4。
