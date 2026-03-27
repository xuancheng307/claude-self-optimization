# Rules 載入機制（已驗證）

日期：2026-03-27
來源：Claude Code v2.1.85 源碼分析 (`cli.js`)

## 結論

### 1. `~/.claude/rules/` 下的 .md 文件分兩類載入

- **無 frontmatter** 或 frontmatter 中沒有 `paths:` key → **每次 session 無條件載入**到 system prompt
- **有 `paths:` frontmatter** → 只在操作匹配文件時動態注入

### 2. Frontmatter key 是 `paths:`，不是 `globs:`

源碼中 `Dl_` 函數只檢查 `frontmatter.paths`：
```javascript
function Dl_(q) {
  let {frontmatter: K, content: _} = KH(q);
  if (!K.paths) return {content: _};  // ← 只認 paths
  // ...
}
```

`Wl_` 函數把 `Dl_().paths` 映射到 info 物件的 `.globs` 屬性：
```javascript
// Wl_ 中：
let {content: $, paths: A} = Dl_(q);
// ...
return {info: {path: K, type: _, content: J, globs: A, ...}, ...}
```

沒有任何代碼讀取 `frontmatter.globs`（已用 `frontmatter[^;]{0,20}\.globs` 搜索確認）。

### 3. 條件載入的觸發點是工具操作文件

`MI1` 函數負責載入條件規則，被 `QDK` 呼叫：
```javascript
async function MI1(q, K) {  // q = 被操作的文件路徑
  // 載入 Managed 和 User 類型的條件規則
  wn6(q, z, "Managed", K, !1)
  wn6(q, Y, "User", K, !0)
}
```

`wn6` 用 `ignore` 庫做 glob 匹配：
```javascript
async function wn6(q, K, _, z, Y) {
  return (await O76({conditionalRule: !0}))
    .filter((A) => {
      let w = jl_(q) ? wl_(O, q) : q;
      return yJq.default().add(A.globs).ignores(w)
    })
}
```

### 4. 當前設定的問題

`latex.md`、`thesis.md`、`nextjs.md` 使用了 `globs:` frontmatter key → 無效 → 實際上每次都無條件載入。

## 未驗證的部分

- 跨磁碟路徑匹配（C: 操作 D: 上的文件）是否正常
- `QDK` 是否在所有工具操作時都被呼叫（只看到了呼叫點，未追蹤完整調用鏈）
- Commands 是否真的像 skills 一樣基於 description 自動觸發

## 源碼位置
所有在 `C:\Users\user\AppData\Roaming\npm\node_modules\@anthropic-ai\claude-code\cli.js`（minified 單檔）
