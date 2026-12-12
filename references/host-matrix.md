# 宿主能力对照、本机资源与整合收尾细则

## 常见宿主能力对照

| 能力 | Codex | Qoder Desktop | Claude Code | Orca |
|---|---|---|---|---|
| 发现项目/工作区 | `list_projects` | `list_workspaces` | 当前工作目录 | `orca repo list` / `orca worktree ps` |
| 创建独立执行单元 | `create_thread`（project + worktree） | `create_chat_session`（workspaceId） | `Agent`（后台运行） | `orca orchestration worker-start` |
| 隔离工作树 | 创建时自动生成 | 执行者自建 `git worktree add` | `isolation: "worktree"` 或自建 | `--worktree new-child` / 已有选择器 |
| 读取会话 | `read_thread` | `read_chat_session` | 完成通知；`SendMessage` 续问 | `orca orchestration worker-read` |
| 发送纠偏 | `send_message_to_thread` | `send_message_to_chat_session` | `SendMessage` | `orca orchestration send` |
| 完成回调 | 宿主提供则用 | `callbackMode: "supervise"` | 任务完成自动通知 | 自动唤醒（不要循环轮询） |

代码任务优先创建可见会话。不可用时先说明用户无法实时旁观，再用独立后台助手。缺少必要能力时说明具体影响，保留未完成状态。主控不得取消独立复核或接手代测。

Qoder 先核对工作区和工具参数，再用 `create_chat_session` 配 `callbackMode: "supervise"`。以实际回调为准，回合结束后核实任务结果和后台状态。优先使用完成通知，无回调时用宿主等待工具。不要重复启动同一任务。

## 创建与跟进要点

1. 派发 prompt 需自包含范围、冻结方案、基线、边界、检查和停止条件（模板见 `references/prompts.md`）；复用现有单元时写清路径、分支、基线与已有改动。
2. worktree 只建一份；分支遵循仓库约定，没有约定时用 `push/` 前缀。
3. 确认真实会话标识与 worktree 后再记录；排队如实报排队。
4. 按主文件判断是否隔离。需要隔离且宿主未创建时，开发者从明确基线自建一份工作树。共享文件记录依赖与整合顺序，不混入无关改动。

## 本机资源与端口

- 记录自己启动的实例、端口与归属；批次收尾关闭或明确交接。截图、日志和测试结果是证据，常驻服务不是证据。
- 并发上限按活跃批次控制；GUI 真窗口重负载验收尽量串行；同一设备同一时刻只有一个 GUI 控制者，用户接管即停。
- 派发前与合并后核对进程与端口：关闭属于已合并批次的实例前，核对 PID 命令行确实指向该 worktree，**只按 PID 关，绝不按端口批量杀**，不动其他任务的进程。
- 发现温度或 CPU 异常时，先列 PID/端口/归属清单交用户确认。

## 整合、清理与风险兜底

- 基线前进时按项目约定更新分支并处理冲突；对改变的部分复核，不重审无变化的功能。优先线性历史，不经明确授权绝不强推。
- 应用运行中不强关，先备份并请用户正常退出，再校验替换。
- 只清理归属明确、本批创建、已整合且干净的 worktree 与分支；清理前核对路径、归属、合并状态和未提交修改。
- 每次确认合并并推送到远端时，必须逐项报告：
  - **worktree**：本批创建了哪些、删了哪些、保留哪些及原因；
  - **中间文件**：隔离库、临时构建目录、导出产物、日志、缓存，已删或迁往何处；
  - **备份文件**：`.prev`/`.bak`、备份二进制、检查点分支、快照目录，保留位置和清理条件；
  - **证据归档**：截图是否移出仓库、存在哪里；推送前保证 `git status` 干净。
- 发现漏验核心或安全项，状态保持「未验收」，不宣布完成；验收证据须注明对象、环境、场景、观察结果与未覆盖边界（截图只证明它显示的状态）。
