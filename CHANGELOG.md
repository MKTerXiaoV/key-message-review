# CHANGELOG · key-message-review

> 版本↔黄金基线绑定账本（2026-07-05 起）。此前版本演进未逐一追溯，只从当前版本起记。

## 0.4.1 — 现行版本（基线锚点 2026-07-05）
- **黄金基线冻结**：tests/expected/ 下按用例冻结（冻结模型 claude-fable-5，含评审团用例的协议降级档基线）。跑回归：Claude Code 里以 tijian-regression workflow 的 baseline 模式对照；漏检必中条目或评级漂移 = 回归失败
- 改 SKILL.md/references 判据或换模型后：先跑 baseline 看漂移，确认接受后重新 freeze 并在此记一行

