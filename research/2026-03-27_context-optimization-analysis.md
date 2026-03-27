# Context 優化分析

日期：2026-03-27
狀態：進行中

## 問題背景

使用者的 `~/.claude/` 設定包含：
- 222 行 CLAUDE.md（全域規則）
- 10 個 rules 文件（394 行合計）
- 每次 session 全部載入，不論任務類型

## 當前 rules 狀態

| 文件 | 行數 | frontmatter | 實際載入 | 建議 |
|------|------|-------------|---------|------|
| mcp-tools.md | 165 | 無 | 每次 | 精簡到 ~25 行 |
| web-design.md | 43 | 無 | 每次 | → command |
| loop.md | 36 | 無 | 每次 | → command |
| audit.md | 26 | 無 | 每次 | → command |
| agent-pipeline.md | 25 | 無 | 每次 | → command |
| verify.md | 22 | 無 | 每次 | 合併入 CLAUDE.md |
| testing.md | 18 | 無 | 每次 | 合併入 CLAUDE.md |
| thesis.md | 17 | `globs:` (無效) | 每次 | → command |
| nextjs.md | 10 | `globs:` (無效) | 每次 | → command |
| latex.md | 10 | `globs:` (無效) | 每次 | → command |

## 使用者提出的三項改進

### 1. 脈絡錨定 (Context Anchor)
- 痛點：長對話/compaction 後忘記全局計畫
- 對應 CLAUDE.md 位置：第 3-9 行 "Compaction Recovery"
- 改進方向：擴展為 "Context Maintenance"，加入定期 re-read 機制

### 2. 三階段排錯 (Attempt 1-2-3)
- 痛點：同一思路微調三次，沒有切換思路
- 對應 CLAUDE.md 位置：第 17 行 "Self-correct first, ask second"
- 改進方向：展開為明確的三階段升級協議

### 3. 錯誤日誌進化 (Error Log Evolution)
- 痛點：重複踩坑，沒有從錯誤中學習
- 對應 CLAUDE.md 位置：第 46-54 行 "Error Logging"
- 改進方向：加 Working Solution 欄位 + 重複錯誤提煉為永久規則

## 關鍵討論記錄

### `paths:` vs Skills vs Commands
- `paths:` 是被動的（要先操作匹配文件），不適合「從零產生」場景
- 使用者舉例：「幫我做一份 PDF」→ 沒有 .tex 文件 → paths 不觸發
- 決定：轉為 commands，如 auto-trigger 不佳再升級為 skills

### verify.md / testing.md 處理
- 大部分重複或 Claude 已知知識
- 獨特內容只有：test naming (F1→test_f1_*)、[visual] tag、no false positives
- 決定：合併入 CLAUDE.md，刪除原文件

## Change Plan
見 `.claude/changes/2026-03-27_settings-optimization.md`
