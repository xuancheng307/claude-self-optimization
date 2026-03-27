# Claude Settings Optimization — Reduce Context Bloat & Improve Robustness

## Status: draft

## Goal
精簡 `~/.claude/rules/` 的永遠載入開銷，將場景專用規則轉為按需載入的 command，並強化 CLAUDE.md 中排錯、脈絡維持、錯誤日誌三個機制。

## Done When
- `~/.claude/rules/` 只剩 `mcp-tools.md`（精簡版）
- 場景專用規則（7 個）透過 `~/.claude/commands/` 按需載入
- `verify.md` 和 `testing.md` 的獨特內容已合併入 CLAUDE.md，原文件刪除
- CLAUDE.md 中三個機制已改進，所有引用無斷鏈

## Scope
**修改**：
- `~/.claude/CLAUDE.md` — 更新引用 + 改進三個機制
- `~/.claude/rules/mcp-tools.md` — 精簡至 Decision Matrix
- `~/.claude/templates/error-log.md` — 新增 Working Solution 欄位

**新建**：
- `~/.claude/commands/` 下 7 個 command 文件

**刪除**：
- `~/.claude/rules/verify.md`（合併入 CLAUDE.md）
- `~/.claude/rules/testing.md`（合併入 CLAUDE.md）
- `~/.claude/rules/` 下 7 個場景專用文件（由 commands 承接）

**不動**：settings.json, settings.local.json, .mcp.json, hooks, 其他 templates

---

## TODO

### Part 1: Rules 精簡

- [ ] **1.1** 精簡 `rules/mcp-tools.md`
  - 理由：165 行中大部分是工具函數清單，Claude 已能透過 deferred tools 列表和 ToolSearch 發現工具。真正的價值只有「什麼場景用什麼工具」的路由決策
  - 做法：刪除所有工具函數列表，只保留 Decision Matrix + 3 條關鍵注意事項（Replicate 花錢要問、Stitch timeout 用 script、deploy 後截圖）
  - 預期：165 行 → ~25 行

- [ ] **1.2** 合併 `rules/verify.md` → CLAUDE.md
  - 理由：22 行中有 3 點重複（doc sync、Blueprint check、session end duties），per-language 指令是 Claude 已知知識。獨特價值只有 "No false positives" 和 "Cross-module" 兩點
  - 做法：在 CLAUDE.md "Verify Before Done"（第 199-201 行）加入這 2 點，刪除 verify.md
  - 預期：省 22 行 rules 載入，CLAUDE.md 增加 2 行

- [ ] **1.3** 合併 `rules/testing.md` → CLAUDE.md
  - 理由：18 行中 test-first 原則和 test runner 表都重複或已知。獨特價值只有 test naming 慣例和 [visual] tag
  - 做法：在 CLAUDE.md "Test methodology"（第 152-153 行）替換為這 2 點，刪除 testing.md
  - 預期：省 18 行 rules 載入，CLAUDE.md 增加 2 行

### Part 2: Rules → Commands 轉換

理由：這 7 個文件是場景專用的（LaTeX、論文、Next.js 等），不是每次對話都需要。放在 `rules/` 會無條件載入浪費 context。轉為 command 後只在相關場景被觸發。

- [ ] **2.1** `rules/latex.md` → `commands/latex.md`
  - description: "LaTeX compilation rules — xelatex path, CJK/ctex, compile sequence. Use when creating or compiling LaTeX/PDF documents"
  - 去掉無效的 `globs:` frontmatter，改為 command 的 `description:` frontmatter
  - 刪除 `rules/latex.md`

- [ ] **2.2** `rules/thesis.md` → `commands/thesis.md`
  - description: "畢業論文專案規則 — Python 3.11 env, session sync, ZKLoRA/ezkl. Use when working on thesis or ZKML research"
  - 去掉無效的 `globs:` frontmatter
  - 刪除 `rules/thesis.md`

- [ ] **2.3** `rules/nextjs.md` → `commands/nextjs.md`
  - description: "Next.js App Router project rules — Supabase, CJK handling, build verification. Use when building Next.js applications"
  - 去掉無效的 `globs:` frontmatter
  - 刪除 `rules/nextjs.md`

- [ ] **2.4** `rules/web-design.md` → `commands/web-design.md`
  - description: "Web design pipeline — Stitch UI generation, Replicate image gen, Puppeteer verification. Use when designing or building web interfaces"
  - 刪除 `rules/web-design.md`

- [ ] **2.5** `rules/audit.md` → `commands/audit.md`
  - description: "Project audit workflow — two-phase checklist and inspection process. Use when user asks to review, audit, or inspect a project"
  - 刪除 `rules/audit.md`

- [ ] **2.6** `rules/agent-pipeline.md` → `commands/agent-pipeline.md`
  - description: "Blueprint phase agent pipeline — researcher→architect→implement→test→review→deploy sequence. Use during Blueprint phase execution"
  - 刪除 `rules/agent-pipeline.md`

- [ ] **2.7** `rules/loop.md` → `commands/loop-guide.md`
  - description: "/loop vs /ralph-loop usage guide — when to use which, setup, failure handling. Use when setting up autonomous development loops"
  - 刪除 `rules/loop.md`

### Part 3: CLAUDE.md 引用更新

- [ ] **3.1** 更新所有對已刪除/移動文件的引用（13 處）
  - 理由：避免斷鏈。改為指向 command 或直接 inline
  - 具體變更：
    - L20: `rules/mcp-tools.md` → 保留（文件仍在，只是精簡了）
    - L29: `rules/mcp-tools.md` → 保留
    - L36: "check `~/.claude/rules/`" → 更新為 "check `~/.claude/rules/` and `~/.claude/commands/`"
    - L125-127: audit 段落 → "Trigger: user asks to audit → use `/audit` command"
    - L152-153: testing 引用 → 刪除（內容已合併到此處）
    - L181-182: loop 段落 → "use `/loop-guide` command for setup details"
    - L199-201: verify 引用 → 刪除（內容已合併到此處）
    - L211-214: agent-pipeline → "use `/agent-pipeline` command for full sequence"
    - L220: latex 引用 → 刪除（command 按需載入，不需 CLAUDE.md 指路）
    - L221: web-design 引用 → 刪除

### Part 4: CLAUDE.md 三項機制改進

- [ ] **4.1** 脈絡錨定 — 改進 "Compaction Recovery"（第 3-9 行）
  - 痛點：只在 compaction 後才恢復脈絡，但長對話中不壓縮也會漸漸遺忘計畫
  - 現狀段落名稱：`## ⚠ Compaction Recovery`
  - 改進：
    - 改名為 `## ⚠ Context Maintenance`
    - 保留原有 compaction 恢復指引
    - 新增規則：「執行 Change Plan 期間，每 5 次工具呼叫（Edit/Write/Bash）後，re-read 當前 Change Plan 的 TODO 清單」
    - 新增規則：「切換 TODO item 時，re-read 完整 Change Plan 確認 scope 和 principles」

- [ ] **4.2** 三階段排錯 — 展開 "Self-correct" 規則（第 17 行）
  - 痛點：一句 "only ask when genuinely blocked after 3 attempts" 太模糊，容易在同一思路上微調三次就放棄
  - 現狀：`- **Self-correct first, ask second**: If build/test fails, fix it. Only ask when genuinely blocked after 3 attempts`
  - 改進：保留 Mission 裡的一句話摘要，在下方（或 Rules 段落）展開為：
    ```
    ### Error Escalation Protocol
    - Attempt 1: 局部修復 — 只改報錯的代碼
    - Attempt 2: 同一處再次報錯 → git stash 保留現場 → 明確記錄失敗假設 → 切換完全不同的解法（不同 library / algorithm / architecture）
    - Attempt 3: 硬中斷 — 停止改代碼 → 輸出：已嘗試的 2 種方法、可能錯誤的假設、使用者可執行的診斷指令 → 問使用者
    ```

- [ ] **4.3** 錯誤日誌進化 — 擴展 "Error Logging"（第 46-54 行）
  - 痛點：日誌只記錄「什麼壞了」和「怎麼修」，沒有記錄「最終完整有效的解法」，也沒有從重複錯誤中學習的機制
  - 改進 CLAUDE.md Error Logging 段落：
    - 新增 required field: `Working Solution`（完整有效的解法，不只是 diff）
    - 新增規則：「同類錯誤在 `.claude/errors/` 中出現 3+ 次 → 提煉共性，寫入專案 CLAUDE.md 或該模組 README 作為永久防護規則」
  - 同步修改 `templates/error-log.md`：在 `## Fix Applied` 後新增 `## Working Solution` 欄位

---

## Decision Log

### Commands vs Skills (2026-03-27)
選擇 commands（`~/.claude/commands/*.md`）而非 skills（`~/.claude/skills/*/SKILL.md`）：
- 內容短（4-43 行），不需要 skill 的目錄結構
- Commands 同樣出現在系統的 skill 列表中
- 如果 auto-trigger 效果不佳，之後可升級為 skill

### verify/testing 處理方式 (2026-03-27)
合併入 CLAUDE.md 而非轉為 command：獨特內容只有 2-3 行通用慣例，這些慣例（test naming, visual tag, no false positives）是每次開發都應遵循的，適合永遠載入。
