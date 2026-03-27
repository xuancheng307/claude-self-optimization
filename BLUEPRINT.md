# Claude 自我優化藍圖

## 願景

Claude 應該成為一個**自主、可靠、持續進化的開發夥伴**：
- 從概念到交付，最少人為干預
- 跨 session、跨機器保持連續性
- 從錯誤中學習，不重複踩坑
- 只在真正需要時載入相關知識，不浪費 context
- 多 agent 協作時有清晰的驗證和同步機制

## 優化維度

### D1. Context 效率
> 問題：每次 session 載入大量不相關的規則，浪費 context window
> 目標：只載入當下任務需要的規則，全域 context 最小化

| 面向 | 現狀 | 目標 |
|------|------|------|
| rules/ 永遠載入 | 10 個文件 ~394 行 | 只留通用的 2-3 個，其餘按需 |
| CLAUDE.md 大小 | 222 行 | 精簡到 ~150 行（工作流細節移到 command/template） |
| mcp-tools.md | 165 行工具清單 | ~25 行 Decision Matrix |
| 載入機制 | 全部無條件 | 利用 `paths:` + commands + skills 按需載入 |

**工具箱**：`paths:` frontmatter、commands、skills、templates（各有不同載入時機）

### D2. 健壯性（防幻覺 / 防遺忘）
> 問題：長對話中遺忘計畫、報錯時盲目微調、重複踩坑
> 目標：系統性防護機制，而非依賴模型「記得住」

| 面向 | 現狀 | 目標 |
|------|------|------|
| 脈絡維持 | 只在 compaction 後恢復 | 定期 re-read + compaction 恢復 |
| 排錯策略 | 「失敗 3 次才問」（模糊） | 三階段協議：局部→換思路→硬中斷 |
| 錯誤學習 | 記錄錯誤但不提煉 | 記錄完整解法 + 重複錯誤自動提煉為規則 |

**工具箱**：CLAUDE.md 規則、error-log template、hooks

### D3. 多 Agent 協作
> 問題：子 agent 回報不可靠、跨機器同步缺乏結構
> 目標：清晰的交接介面和驗證機制

| 面向 | 現狀 | 目標 |
|------|------|------|
| Agent 回報 | 自然語言，主觀判斷 | 結構化回報（status + artifacts） |
| 結果驗證 | 5 步驗證規則（已有） | 加入自動化驗證觸發 |
| 跨機器同步 | HANDOFF.md + Telethon | 已運作，待觀察 |

**工具箱**：CLAUDE.md 規則、agent 定義、hooks

### D4. 工具與能力擴展
> 問題：新工具和 MCP server 不斷出現，需要持續評估和整合
> 目標：快速發現和採納有用工具，淘汰無用的

| 面向 | 現狀 | 目標 |
|------|------|------|
| MCP servers | 7 個（部分可能冗餘） | 定期評估使用率 |
| Plugins | 11+（1 個已 disabled） | 清理未用的 |
| 新工具發現 | 靠 CLAUDE.md 的 tool discovery 規則 | 保持，但加入成本效益評估 |

**工具箱**：settings.json、.mcp.json、plugins

### D5. Hooks 與自動化
> 問題：有些 hook 可能過重（typecheck 每次 edit 都跑 tsc）
> 目標：平衡自動化保障和效能

| 面向 | 現狀 | 目標 |
|------|------|------|
| typecheck hook | 每次 Edit .ts 跑 tsc --noEmit | 評估是否改為批次檢查 |
| Stop hook | 每次回覆自我審查 8 條 | 評估效益 vs 延遲 |
| block-dangerous | 阻擋 rm -r / force push 等 | 保持 |

**工具箱**：settings.json hooks

---

## 改動追蹤

| ID | 維度 | 改動 | 狀態 | Change Plan |
|----|------|------|------|-------------|
| OPT-001 | D1+D2 | rules 精簡 + 機制改進 | draft | `.claude/changes/2026-03-27_settings-optimization.md` |

## 已驗證的知識

| ID | 發現 | 文件 |
|----|------|------|
| F-001 | rules/ 載入機制：`paths:` vs `globs:` | `findings/2026-03-27_rules-loading-mechanism.md` |

## 待研究

| ID | 主題 | 優先級 |
|----|------|--------|
| R-001 | Commands 是否真的在 skill 列表中顯示並可被 auto-trigger | 高（影響 OPT-001 Part 2） |
| R-002 | Stop hook 的實際 token 成本和延遲影響 | 中 |
| R-003 | typecheck hook 在大型 Next.js 專案中的執行時間 | 中 |
| R-004 | memory MCP vs auto-memory 的實際使用率比較 | 低 |
| R-005 | sequential-thinking vs extended thinking 的功能差異 | 低 |
| R-006 | 跨磁碟（C: → D:）的 `paths:` glob 匹配是否正常 | 高（影響條件載入可靠性） |
