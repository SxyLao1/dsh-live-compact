# dsh-live-compact fork notes

- 上游：`Tranquillitatis-Lab/dsh-live-compact`（原 `MerkyorLynn/dsh-live-compact`），当前基线 `v1.1.21`（`85ead11`）。
- 本仓库：上方 clone 自 `SxyLao1/dsh-live-compact` fork，`main = 上游 85ead11 + 本地提交 2bed6f5`；`upstream` remote 指向上游，`origin` 指向我们的 fork。
- 本地增量（仅 1 个提交；其余与上游一致）：
  - `2bed6f5 fix(gate): recognize custom agent preset shapes without a static allowlist`
  - `gate.js` 的 `isPreset()` 在保留原 `PRESET_IDS` 的同时识别 `preset-*` insert 行与 `{id, plugins}` 解析后的预设本体；`test/gate-config.test.mjs` 增加用例（15/15）。
  - 对应上游 PR：https://github.com/Tranquillitatis-Lab/dsh-live-compact/pull/97（OPEN）。
- 运行时：
  - desktop profile `package.json` 的 `dependencies["dsh-live-compact"] = "link:F:/Home/Github/dsh-live-compact"`，`node_modules/dsh-live-compact` junction 指向本仓库。
  - 仓库内 `node_modules/@deepseek-ai/*` 是 `.gitignore` 的本地 peer 解析垫片，由 `F:\Home\Github\dsh-patches\scripts\link-plugin-peers.ps1` 重建，指向 E 盘物理路径。
  - 其中 `@deepseek-ai/dsh-compaction-basic` 必须指向 `F:\Home\Github\dsh-compaction-basic`（我们的 fork）；不能指向宿主共享的官方副本，否则 `loadBase()` 会拿到英文官方压缩引擎。
- 升级流程：
  1. `git fetch upstream`；把本地提交 rebase 到 `upstream/main`（上游合并 PR #97 后直接 reset 到 upstream main，丢弃重复提交）。
  2. 跑 `node --test test/gate-config.test.mjs`（及上游既有测试）。
  3. 跑 `dsh-patches/scripts/link-plugin-peers.ps1` 重建 peer 垫片。
  4. 按标准脚本重启 DSH，验证日志无插件加载错误、真实会话压缩仍走我们的 compaction-basic fork。
- 历史：2026-12-15 曾从 desktop 安装目录快照 1.1.1 建仓（含 12-12 gate 修改）；2026-12-16 已用上游 git 基线替换，旧快照归档在 `F:\Home\Backup\dsh-runtime-backups\2026-12-16-cleanup\dsh-live-compact-snapshot-1.1.1`。
