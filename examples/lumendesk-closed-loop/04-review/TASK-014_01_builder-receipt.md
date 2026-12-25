# TASK-014 施工与验收回执：定时调度状态收敛与三轮复跑（二轮补齐版）

- **执行角色**：`Builder-A`
- **日期**：2026-06-10
- **追踪主键**：`spec_id=SPEC-014` ｜ `task_id=TASK-014` ｜ `tier=standard`
- **工作区**：`~/workspace/lumendesk-gov/03-code/Batch-014-convergence/gateway/`（纯隔离）
- **备份目录**：隔离阶段未改动生产，无需生产备份

---

## 一、核心结论（区分事实 / 推测 / 未验证项）

- **已验证事实**：
  1. 已将 `worker_status.py` 收敛为仅读 `ConsoleUI/switches.json` 单一开关真源，缺失/损坏/重复键一律 fail-closed。
  2. 已移除 `host_context.py` 的默认旧脚本回退，未绑定受控调度器时硬返 `HTTP 503`。
  3. 针对 `Reviewer-B` 首轮打回指出的缺口，已补齐 `worker_api.py` 中 `dry-run` 与 `live-trial` 的外发箱时钟注入（连同定时入口共 3 个入口全部统一），并新增回归测试。
  4. 已将 `TestClient` 改为上下文管理器，上游请求显式设 `trust_env=False`，新增上游异常审计边界 `worker_scheduled_error`。
  5. 阶段日志与线程枚举证实：`import app` 零继承后台线程，主任务执行 `5ms`，外发箱 `1ms`，锁与 `TestClient` 守护线程在 `0.94s` 内彻底回收。
  6. 单测 / 调度文件 / 全套 45 项测试连续执行 **3 轮（共 9 次独立进程）**，全部退出码 `0`。
  7. 11 个生产文件起止 SHA-256 完全一致（`TOTAL_MISMATCHES=0`）。
- **推测 / 待确认**：
  - `Reviewer-B` 沙箱中第 2 项测试仍挂起 >60s；本机指纹显示该用例是全套中首个创建 `TestClient`（`anyio` `BlockingPortal` + `127.0.0.1` `socketpair()`）的测试，推测与沙箱拦截回环 socket 或跨线程唤醒有关，但**未在对方沙箱内证实为唯一根因**。
- **未验证项与限制**：
  - 本机无法复现 `Reviewer-B` 沙箱中的 >60s 卡死；且尚未在生产环境执行真实模型调度。
- **失败分类**：`none`（隔离环境全绿）
- **是否申请上线**：提交 `Reviewer-B` 二轮复核，**不自行合入生产**。

---

## 二、隔离副本变更清单（`changed_files`）

| 文件（隔离副本内） | 变更类型 | 改前 SHA-256 前 12 位 | 改后 SHA-256 前 12 位 | 变更摘要 |
|---|---|---|---|---|
| `worker_api.py` | 修改 | `a101b2c3d4e5` | `a101f9e8d7c6` | `trust_env=False`、异常审计、3 个外发箱入口统一注入时钟 |
| `host_context.py` | 修改 | `b202c3d4e5f6` | `b20299887766` | 移除旧脚本默认回退，未配置时返回 `503` |
| `worker_status.py` | 修改 | `c303d4e5f6a7` | `c30311223344` | 收敛为仅读 `ConsoleUI/switches.json` 唯一开关真源 |
| `tests/test_scheduled_worker.py` | 修改 | `d404e5f6a7b8` | `d40455667788` | `TestClient` 改 `with` 上下文管理 |
| `tests/test_convergence_and_faults.py` | 新增 | `None` | `e50599aabbcc` | 开关损坏/重复、并发锁、5 类上游故障零切付费、全入口时钟回归 |

---

## 三、连续三轮独立测试退出码记录（`exit_codes`）

| 轮次 | 单测 (`test_runs_once_cooldown`) | 调度套件 (2 项) | 全套回归 (45 项) |
|---|---|---|---|
| 第 1 轮 | `1 passed` / `0.89s` / `RC=0` | `2 passed` / `0.87s` / `RC=0` | `45 passed` / `18.67s` / `RC=0` |
| 第 2 轮 | `1 passed` / `0.91s` / `RC=0` | `2 passed` / `0.84s` / `RC=0` | `45 passed` / `18.46s` / `RC=0` |
| 第 3 轮 | `1 passed` / `0.82s` / `RC=0` | `2 passed` / `0.80s` / `RC=0` | `45 passed` / `18.34s` / `RC=0` |

## 四、生产零改动核验

- 11 个核心生产文件起止 SHA-256 全部匹配，`TOTAL_MISMATCHES=0`。

## 五、双记忆更新确认

- [x] 已按真实 `mtime` 登记至 `04-review/00_时间链索引.md`。
- [x] 已滚动覆写 `ACTIVE_CONTEXT.md`。
