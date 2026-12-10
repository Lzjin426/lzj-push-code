# 版本、更新与项目同步门禁

## Skill 自身版本与推送校验（修改本 skill 时适用）

- 当前版本记录在 `VERSION`。推送前在同一提交里提升版本号，再运行 `python3 scripts/check_push_version.py`。
- 脚本做两层校验：工作区 `VERSION` 必须高于远端，且 `HEAD` 提交里的 `VERSION` 必须与工作区一致；只改文件不提交会返回 `BUMP_NOT_COMMITTED`。`VERSION_OK` 才可推送；`COULD_NOT_VERIFY` 恢复网络后重试。不允许改动已推送而版本号未变。
- 开工前可跑一次 `python3 scripts/check_update.py`（只读，几秒）：`UPDATE_AVAILABLE` 时一句话告诉用户并询问是否更新；同意后 `git pull --ff-only`，失败报告并保持现状。`UP_TO_DATE` / `CHECK_SKIPPED` 直接继续；近期已查过可复用结果。

## Fullfold 项目专属 CLI 与 Skill 同步门禁（每次推送前）

仅当目标仓库为包含 `fullfold-cli` 的项目时适用：
- 先用当次构建运行 `fullfold-cli capabilities --json`，对照 `crates/cli`、`docs/research/cli-contract-2026-11-15.md` 和全局 `fullfold-cli` skill（master + Qoder 副本 + `VERSION`）。
- 本批若改过 CLI 命令面、块格式或默认样式，三处必须一致且 skill 版本已升并同步；没有 CLI 面变化也要在推送报告里写明“本次无 CLI 面变化”。发现漂移先停下补齐，不得带漂移推送。
