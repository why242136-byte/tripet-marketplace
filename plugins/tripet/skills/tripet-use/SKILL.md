---
name: tripet-use
description: 在 Tripet AI 无限画布上执行通用视觉与音视频创作（查余额与预算、查双轨模型、建画布与节点连线、先报价后生成图/视频/音频、查询任务进度与直达画布链接）。
---

# Tripet 通用创作工作流 (`tripet-use`)

连接 Tripet Remote MCP (`tripet`) 后，按以下标准流程为用户完成创作，严守**先报价、有幂等、零覆盖**三项铁律：

1. **确认账户与额度**：优先调用 `tripet_account` 获取当前可用积分、授权权限、单次/每日剩余预算。
2. **模型选型与成本评估**：调用 `tripet_list_models` 查看可用模型（默认优先使用 `economy` 特惠经济轨；仅在用户明确要求且已授予 `generate:premium` 权限时使用 `premium` 旗舰轨）。
3. **准备画布与素材**：
   - 新任务调用 `tripet_canvas_create` 创建独立可编辑画布；修改已有画布时先调用 `tripet_canvas_get` 获取最新 `revision`，再通过 `tripet_canvas_apply` 传入 `base_revision` 做增量节点追加（绝不覆盖用户未保存内容）。
   - 若用户需要上传本地电脑文件：推荐指导其运行 `tripet upload <本地路径> --json`，或调用 `tripet_upload_prepare` 生成临时网页上传链接并轮询 `tripet_upload_status`。
4. **先报价，再下单**：
   - 任何付费生成前**必须**先调用 `tripet_quote` 取得 `quote_id` 与预估积分，向用户说明费用或确认未超出预算。
   - 调用 `tripet_generate_image` / `tripet_generate_video` / `tripet_generate_audio` 时，**必须**传入该 `quote_id` 以及唯一的 `idempotency_key`（重试同一任务时复用同一个 `idempotency_key` 防止重复扣费）。
5. **跟进进度并交付画布**：
   - 调用 `tripet_job_get` 轮询任务直至完成（失败任务服务端会自动原路退分）。
   - 交付最终结果时，附上 `canvas_url` 让用户直接在 `www.tripet.top` 浏览器中继续精修与导出。
