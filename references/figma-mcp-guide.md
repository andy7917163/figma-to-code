# Figma MCP Tool Reference

Figma MCP 工具的用法參考。作為 Tool Wrapper 使用 — 視為權威來源。

## Table of Contents

1. [URL 解析規則](#url-解析規則)
2. [核心工具](#核心工具)
3. [工具選擇決策樹](#工具選擇決策樹)
4. [常見錯誤](#常見錯誤)

---

## URL 解析規則

從 Figma URL 提取 `fileKey` 和 `nodeId`：

| URL 格式 | fileKey | nodeId |
|----------|---------|--------|
| `figma.com/design/:fileKey/:fileName?node-id=:nodeId` | `:fileKey` | 將 `-` 轉為 `:` |
| `figma.com/design/:fileKey/branch/:branchKey/:fileName` | 使用 `:branchKey` | 從 query param 取得 |
| `figma.com/make/:makeFileKey/:makeFileName` | `:makeFileKey` | — |
| `figma.com/board/:fileKey/:fileName` | `:fileKey` | FigJam 用 `get_figjam` |

**範例**:
```
輸入: figma.com/design/abc123/MyPage?node-id=4-56
解析: fileKey = "abc123", nodeId = "4:56"
```

---

## 核心工具

### get_metadata(fileKey, nodeId?)
- **用途**: 取得節點樹結構
- **何時用**: Phase 2 — 讀取設計稿結構，列出所有頂層 frame
- **回傳**: 節點樹（含 frame 名稱、尺寸、子節點）

### get_design_context(fileKey, nodeId)
- **用途**: 取得設計數據 — 回傳參考代碼、截圖、設計提示
- **何時用**: Phase 3 — 逐區塊轉換時，取得每個區塊的設計資訊
- **回傳**:
  - `code` — React+Tailwind 參考代碼（作為參考，非最終產出）
  - `hints` — 顏色、字型、間距等設計提示
  - Code Connect 映射（如有）
  - 組件文件連結（如有）
  - Design annotations（如有）
  - Design tokens as CSS variables（如有）

### get_screenshot(fileKey, nodeId)
- **用途**: 取得節點截圖
- **何時用**:
  - Phase 3.2 — 取得區塊截圖作為視覺參考
  - Phase 5.3 — 取得完整頁面截圖做最終驗收
- **回傳**: 節點的視覺截圖

---

## 工具選擇決策樹

```
需要了解設計稿結構？
  → get_metadata

需要取得某區塊的代碼 + 設計提示？
  → get_design_context

需要視覺截圖做比對？
  → get_screenshot

是 FigJam 檔案？
  → get_figjam
```

---

## 常見錯誤

| 錯誤 | 原因 | 修正 |
|------|------|------|
| nodeId 格式錯誤 | URL 中的 `-` 未轉為 `:` | `4-56` → `4:56` |
| 用 fileKey 而非 branchKey | branch URL 要用 branchKey | 檢查 URL 是否含 `/branch/` |
| get_design_context 的 code 直接當產出 | 它是 React+Tailwind 參考，非最終代碼 | 根據工程師設定重新生成 |
| 忘記 get_screenshot | 缺乏視覺參考會導致佈局偏差 | 每個區塊都要取截圖 |

---

## 代碼適配規則

`get_design_context` 回傳的代碼是 **參考**，不是最終產出。適配順序：

1. **Code Connect 映射** → 直接使用對應的 codebase 組件
2. **組件文件連結** → 跟隨連結取得用法指引
3. **Design annotations** → 遵循設計師的備註和約束
4. **Design tokens (CSS variables)** → 映射到專案的 token 系統
5. **Raw hex / absolute positioning** → 設計結構鬆散，以截圖為主要參考
