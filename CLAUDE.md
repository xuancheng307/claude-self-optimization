# Claude Self-Optimization

專門用於研究和改進 Claude Code 設定的專案。記錄所有分析過程、實驗結果和決策。

## 導讀順序
1. `BLUEPRINT.md` — 目標藍圖：Claude 要成為什麼、5 個優化維度
2. `STATUS.md` — 當前狀態：設定快照、進行中的改動、已知問題
3. `research/` — 進行中的研究和分析
4. `findings/` — 已驗證的發現和結論
5. `.claude/changes/` — 具體的改動計畫

## 專案性質
這不是軟體專案，而是一個**知識管理專案**。所有改動最終作用於 `~/.claude/` 設定。

## 目錄結構
```
├── BLUEPRINT.md        ← 願景 + 5 個優化維度 + 改動追蹤
├── STATUS.md           ← 當前設定快照 + 進行中改動
├── research/           ← 研究過程（含推理路徑和排除的替代方案）
├── findings/           ← 已驗證結論（必須有源碼或實測證據）
├── .claude/changes/    ← Change Plans
└── .claude/decisions/  ← 架構決策記錄
```

## 工作原則
- **先驗證再結論**：任何關於 Claude Code 行為的聲稱，必須有源碼證據或實測結果
- **記錄完整推理過程**：不只記錄結論，也記錄推導路徑和排除的替代方案
- **改動必須可回滾**：修改 `~/.claude/` 設定前，記錄原始內容
- **一次改一個變數**：避免同時改多個設定導致無法判斷效果

## 目標設定檔
`~/.claude/CLAUDE.md`, `rules/`, `commands/`, `hooks/`, `settings.json`, `templates/`

## Stack
Markdown, JavaScript (hooks), YAML (frontmatter), Node.js (源碼分析)
