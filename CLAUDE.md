# Claude Self-Optimization

專門用於研究和改進 Claude Code 設定的專案。記錄所有分析過程、實驗結果和決策。

## 專案性質
這不是軟體專案，而是一個**知識管理專案**：
- `research/` — 針對特定主題的深入研究（源碼分析、機制驗證）
- `findings/` — 已驗證的發現和結論
- `.claude/changes/` — 改動計畫（修改 `~/.claude/` 設定）
- `.claude/decisions/` — 架構決策記錄

## 工作原則
- **先驗證再結論**：任何關於 Claude Code 行為的聲稱，必須有源碼證據或實測結果。不接受「應該是」
- **記錄完整推理過程**：不只記錄結論，也記錄推導路徑和排除的替代方案
- **改動必須可回滾**：修改 `~/.claude/` 設定前，記錄原始內容便於還原
- **一次改一個變數**：避免同時改多個設定導致無法判斷效果

## 目標設定檔
- `~/.claude/CLAUDE.md` — 全域行為規則
- `~/.claude/rules/` — 自動載入的規則
- `~/.claude/commands/` — 按需載入的指令
- `~/.claude/hooks/` — 自動觸發的鉤子
- `~/.claude/settings.json` — Claude Code 設定
- `~/.claude/templates/` — 文件模板

## Stack
- 語言：Markdown, JavaScript (hooks), YAML (frontmatter)
- 分析工具：Node.js (讀取 Claude Code 源碼), Grep, Bash
