# 派工卡：TASK-014-定时调度状态收敛与故障防回退

- **派单日期**：2026-06-10
- **追踪主键**：`spec_id=SPEC-014` ｜ `task_id=TASK-014` ｜ `parent_task_id=无`
- **规模分级**：`standard`
- **执行模式**：仅隔离施工（独立复核通过且 Owner 批准前，严禁触碰生产）
- **隔离工作区**：`~/workspace/lumendesk-gov/03-code/Batch-014-convergence/gateway/`

---

## 一、目标与允许修改范围

- **核心目标**：在隔离副本中实现 `SPEC-014` 要求的开关真源收敛、调度器 fail-closed、全入口时钟注入与上游故障零切付费验证，并排查定时调度集成测试的生命周期问题。
- **允许修改 / 新增的文件白名单（仅限隔离副本内）**：
  - `gateway/worker_api.py`
  - `gateway/host_context.py`
  - `gateway/worker_status.py`
  - `gateway/tests/test_scheduled_worker.py`
  - `gateway/tests/test_convergence_and_faults.py`（新增）

## 二、禁止事项（硬红线）

- 不修改 `~/workspace/lumendesk-prod/` 下任何生产文件。
- 不重启 `SafetyGateway` 或 `DesktopHost`，不修改生产开关。
- 不发起任何真实模型请求，不调用付费 API 或余额查询。
- 不通过跳过测试、放宽断言、增加无限超时或吞异常来让测试通过。
- 同一错误自修超过 3 轮仍未定位，必须停下汇报 Owner。

## 三、可验证的验收标准与测试命令

1. **正常与边界路径**：开关关闭/缺失/损坏/重复键一律 fail-closed；未绑定调度器硬返 `503` 不回退旧脚本；3 个外发箱入口均遵守注入时钟。
2. **故障对抗路径**：模拟上游 401 / 超时 / 503 / 非 JSON / 缺字段，验证记录真实异常、零付费调用、零开关修改。
3. **固定验收命令（`test_cmd`）**：
   ```bash
   python -m pytest tests/test_scheduled_worker.py tests/test_convergence_and_faults.py tests/test_billing_gate.py -vv --tb=short
   ```
   要求连续独立运行 3 轮，退出码均为 `0`。
4. **生产零变动核验**：施工前后对 11 个核心生产文件做 SHA-256 比对，要求 `TOTAL_MISMATCHES=0`。

## 四、回滚方案

- 隔离阶段：直接删除 `03-code/Batch-014-convergence/`，生产零影响。
- 未来上线阶段：先备份目标生产文件至 `05-backups/batch-014-20260610/` 并留存 `sha256_manifest.json`，异常时按清单逐字节还原并重启 `SafetyGateway`。
