# 優化狀態總覽

> 最後更新：2026-03-27

## 當前設定快照

### ~/.claude/ 結構
```
~/.claude/
├── CLAUDE.md              222 行  全域規則（永遠載入）
├── settings.json          設定檔
├── settings.local.json    專案 override
├── rules/                 全部自動載入（問題所在）
│   ├── mcp-tools.md       165 行  工具索引
│   ├── web-design.md       43 行  網頁設計流程
│   ├── loop.md             36 行  loop 使用手冊
│   ├── audit.md            26 行  審計流程
│   ├── agent-pipeline.md   25 行  agent 管線
│   ├── verify.md           22 行  驗證規則
│   ├── testing.md          18 行  測試方法論
│   ├── thesis.md           17 行  論文規則 (globs: 無效)
│   ├── nextjs.md           10 行  Next.js 規則 (globs: 無效)
│   └── latex.md            10 行  LaTeX 規則 (globs: 無效)
├── commands/              按需載入（目前 5 個）
│   ├── check-build.md
│   ├── commit-pr.md
│   ├── deploy-verify.md
│   ├── fix-issue.md
│   └── init-project.md
├── hooks/                 6 個 hooks
├── templates/             模板（手動 Read 才載入）
├── scripts/               工具腳本
└── plugins/               11+ plugins
```

### 每次 session 載入量
- CLAUDE.md: 222 行
- rules/: 10 文件 × 共 372 行
- CLAUDE.md chain (ductor): ~300 行
- Skills 列表: ~100 行
- **合計 system prompt: ~1000 行以上**

## 進行中的改動

### OPT-001: Rules 精簡 + 機制改進
- 狀態：**draft** — 等待使用者確認後執行
- Plan: `.claude/changes/2026-03-27_settings-optimization.md`
- 預期效果：rules 載入從 372 行 → ~25 行（省 93%）

## 已完成的改動
（暫無）

## 已知問題
1. `globs:` frontmatter 無效 — 3 個文件的條件載入從未生效
2. CLAUDE.md 和 rules/ 之間有內容重複
3. mcp-tools.md 165 行大部分是工具清單，核心只有 Decision Matrix
4. ductor CLAUDE.md 在兩個層級完全重複（已確認 diff identical）
