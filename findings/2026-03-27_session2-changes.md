# Session 2 分析結果與待執行改動

> 日期：2026-03-27
> 來源：使用者 review 上次的完整設定分析

## 已確認要做的改動

### CHANGE-1: 去除 Blueprint Impact Rule 重複（CLAUDE.md）

**現狀**：同一條規則出現 4 次
- L95-99: Change Plan 區塊 — `### Blueprint impact rule` 整段
- L115: Blueprint 區塊 — `During any Change Plan execution: if the change might affect...`
- L147-150: Outcome-Driven 區塊 — `### Blueprint awareness rule` 整段（最泛化版本）
- L178: Integration Checklist — `Any change → ask "Does this affect the Blueprint?"`

**決定**：保留 L147-150（最泛化版本）和 L178（checklist 項目），刪除 L95-99 和 L115。

**具體改動 1** — 刪除 Change Plan 區塊中的重複（~L95-99）：
```diff
-### Blueprint impact rule
-During any Change Plan execution, if you discover the change affects the final product vision:
-1. STOP implementation
-2. Update Blueprint FIRST (features, accept-when, phases)
-3. Then continue the Change Plan
-
 Workflow and stuck handling are documented in the template files.
```

**具體改動 2** — 刪除 Blueprint 區塊中的重複（~L115）：
```diff
 - Each Phase generates a Change Plan. Change Plan's `## Goal` starts with `[Blueprint Phase N]`
-- **During any Change Plan execution**: if the change might affect the final product vision → update Blueprint FIRST, then continue
```

### CHANGE-2: WebFetch 全部允許（settings.local.json）

**現狀**：50+ 條 `WebFetch(domain:xxx)` 逐一列出
**決定**：替換為一條 `"WebFetch"`

**具體改動**：在 `settings.local.json` 的 `permissions.allow` 陣列中：
```diff
-      "WebFetch(domain:dl.acm.org)",
-      "WebFetch(domain:arxiv.org)",
-      ... (刪除所有 50 條 WebFetch domain 規則)
-      "WebFetch(domain:crates.io)",
+      "WebFetch",
       "WebSearch",
```

另外刪除尾部的：
```diff
-      "WebFetch(domain:supabase.com)",
-      "WebFetch(domain:nextjs.org)",
-      "WebFetch(domain:vercel.com)",
-      "WebFetch(domain:docs.railway.com)",
-      "WebFetch(domain:docs.docker.com)",
-      "WebFetch(domain:developer.mozilla.org)",
-      "WebFetch(domain:tailwindcss.com)",
-      "WebFetch(domain:www.typescriptlang.org)",
-      "WebFetch(domain:doc.rust-lang.org)",
-      "WebFetch(domain:docs.python.org)",
-      "WebFetch(domain:docs.npmjs.com)",
-      "WebFetch(domain:stackoverflow.com)",
```

## 執行結果

- **CHANGE-1**: 已完成（由使用者在 CLI session 執行）。Blueprint rule 從 4 處 → 2 處
- **CHANGE-2**: 已完成（由使用者在 CLI session 執行）。WebFetch 從 50+ domain → 1 條全域允許

## 不做的改動

| 建議 | 決定 | 原因 |
|------|------|------|
| Stop Hook 簡化 | 不改 | 使用者不想改 |
| Outcome-Driven 提取為 rule | 不改 | 沒有 glob 的 rule 也會每次載入，沒省 context |
| JWT Token 外置 | 做 | 使用者同意，但未在本次執行 |
| mcp-tools.md 精簡 | 使用者自己改 | — |
| TypeCheck Hook | 不改 | 使用者決定保留 |
| Rules 搬到 skill | 不需要處理 | 使用者另外處理 |

## 7 號問題解釋紀錄

**TypeCheck Hook (typecheck.js)**：PostToolUse hook，每次 Edit/Write `.ts/.tsx` 後自動跑 `npx tsc --noEmit`。找到 tsconfig.json 後在該目錄執行型別檢查。有錯誤就阻擋（exit 2），沒有就靜默通過。30 秒 timeout。使用者決定保留。
