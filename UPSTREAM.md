# UPSTREAM provenance

本仓是上游开源项目的 fork，仅用于在 Jin 的 GitHub 下建立可持续开发基线。

| 项 | 值 |
|--|--|
| Fork of (上游) | `CSlawyer1985/claude-for-legal-ZH` |
| 上游 URL | https://github.com/CSlawyer1985/claude-for-legal-ZH |
| Fork 落点 | `info2511/claude-for-legal-ZH` (https://github.com/info2511/claude-for-legal-ZH) |
| 上游精确 commit（fork 当时 `upstream/main`） | `3c0a7c6e1a7fb7539607281fedf084a815c78c75` |
| Fork 日期 | 2026-06-08 |
| License | Apache-2.0（LICENSE 原样保留；将来若改内容，按 Apache §4 标注 changes） |
| 基线分支 | `jin/baseline` |
| 内容改动 | **无** — 本基线仅做 git 设置 + 溯源，未改动任何 plugin / skill / 法律内容 |

## 追踪上游后续更新
```bash
git fetch upstream
git merge upstream/main      # 或 git rebase upstream/main
```

> 说明：本仓由 `info2511` 在 2026-06-08 fork。`origin` = 本人 fork，`upstream` = 陈石原仓。
> 内容改造（注入 JV / 迭代）属后续任务，需单独设计决策，不在本基线范围。
