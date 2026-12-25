# ProofGate 完整闭环示例：LumenDesk 定时调度收敛（SPEC-014 / TASK-014）

本目录展示 **ProofGate v2.0** 在一次真实风格的多 Agent 工程迭代中如何跑通 **治理与生产分离 + 三角制衡 + 7 步闭环**。

> 所有项目名、路径、端口、日期、数据与哈希均为脱敏虚构示例，不包含任何私人或真实生产信息。

## 场景背景
虚构项目 **LumenDesk** 包含桌面端（`DesktopHost`）、安全执行网关（`SafetyGateway`）和监控台（`ConsoleUI`）。本批任务（`TASK-014`）解决三个真实工程隐患：
1. 新旧定时调度开关状态分裂（旧插件配置与控制台唯一真源不一致）；
2. 定时调度未绑定受控执行器时存在回退旧脚本的风险；
3. 模拟上游故障测试中出现跨环境用例卡死与时钟注入不完整。

## 四件套与 7 步闭环对照

| 步骤 | 对应产物 | 展示的 ProofGate 核心机制 |
|---|---|---|
| 0–1. 规格冻结与派单 | [SPEC-014](01-plans/SPEC-014_scheduled-worker-convergence.md) / [TASK-014 派工卡](02-task-cards/TASK-014_dispatch.md) | 规格主键、文件白名单、禁止事项、固定 `test_cmd`、回滚预案 |
| 2–4. 隔离施工与回执 | [施工回执](04-review/TASK-014_01_builder-receipt.md) | `03-code/` 隔离副本、生产 SHA-256 零变动、三轮连续复跑退出码 |
| 5. 两阶段独立复核 | [独立复核记录](04-review/TASK-014_02_independent-review.md) | **首轮 `CHANGES_REQUESTED` 打回**（抓出时钟漏网 + 沙箱差异）→ 补齐后二轮 `APPROVED` |
| 6–7. 受控上线与零费用复验 | [受控上线回执](04-review/TASK-014_03_rollout-receipt.md) | 人类拍板「上线」→ `05-backups/` 备份与 SHA-256 逐字节校验 → 关态只读真机复验 |
| 全程记忆中枢 | [00_时间链索引.md](04-review/00_时间链索引.md) | 按真实 `mtime` 正序登记，跨会话 30 秒对齐全貌 |
