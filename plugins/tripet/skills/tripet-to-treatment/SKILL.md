---
name: tripet-to-treatment
description: 将 Tripet 无限画布中的剧本节点、分镜图片、参考视频与配乐自动整理为结构化导演提案文档，便于向甲方或团队汇报审片。
---

# Tripet 画布一键整理导演提案 (`tripet-to-treatment`)

当用户希望把某张 Tripet 无限画布里的全部素材整理成一份结构清晰的中文导演提案（Director's Treatment）时执行：

1. **拉取画布全量结构**：调用 `tripet_list_canvases` 定位目标画布，调用 `tripet_canvas_get` 获取 `title`、`layout.nodes`、`layout.connections` 及所有关联素材。
2. **梳理叙事与镜头拓扑**：按连线顺序整理出：项目定位与核心创意 → 视觉风格与角色设定（定妆图节点） → 逐镜分镜与运镜表（视频/3D-BOX 节点） → 声音与配乐设计（音频节点） → 预计成本与交付清单。
3. **输出可交付提案**：生成排版工整的 Markdown / HTML 演示级提案摘要，并保留对应画布直达链接 `canvas_url`，方便团队随时回到 Tripet 画布修改并重新渲染。
