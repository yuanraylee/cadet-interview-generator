# Cadet Interview Generator 系統架構

> Issue：#6 Review Existing Architecture  
> 審查日期：2026-11-30  
> 審查範圍：目前 Repository 中的架構、資料流、部署設定、相依套件、測試與 Supabase 遷移方向

## 1. 文件目的

本文件記錄 Cadet Interview Generator 現有系統架構，作為後續導入 Cloudflare Workers、Supabase 與 PostgreSQL 的基礎。

本次審查只分析現況，不包含：

- 建立 Supabase 專案
- 建立資料庫或執行 SQL Migration
- 修改既有產品功能
- 串接後端 API
- 變更正式部署

## 2. 架構摘要

Cadet Interview Generator 目前是一個純靜態網站。

網站不需要帳號、伺服器端資料庫或 API 金鑰。文章、ATC 樣板、題庫、翻譯與航空詞彙都以 JavaScript 或 JSON 檔案保存在 Repository 中，出題邏輯完全在使用者的瀏覽器內執行。

目前 Cloudflare 只負責發布靜態檔案，尚未使用 Cloudflare Worker、KV、D1、環境變數或 Secret。

### 現有架構

```mermaid
flowchart TD
    A[Cloudflare 靜態網站] --> B[index.html]
    B --> C[資料檔案]
    B --> D[出題邏輯]
    B --> E[畫面與互動模組]

    C --> C1[文章與翻譯]
    C --> C2[ATC 樣板與 Catalog]
    C --> C3[面試題庫]
    C --> C4[航空詞彙與導航台資料]

    D --> F[產生文章]
    D --> G[產生三題 ATC]
    D --> H[產生五題面試題]

    F --> I[currentPaper]
    G --> I
    H --> I

    I --> J[畫面呈現]
    J --> K[顯示答案／複製／列印]
```

## 3. Repository 結構

| 路徑 | 用途 |
|---|---|
| `index.html` | 網頁結構及 JavaScript、CSS 載入順序 |
| `css/` | 網頁、卡片、雙語內容、答案與列印樣式 |
| `js/app.js` | 產生題目的主要進入點 |
| `js/generators/` | 文章、ATC 與面試題產生邏輯 |
| `js/ui/` | 畫面呈現、答案、語言切換、閱讀輔助與匯出 |
| `js/utils/helpers.js` | 共用亂數、格式化、DOM 與應用程式狀態 |
| `data/article-library/` | 可編輯的雙語文章原始資料 |
| `data/articles.js` | 由文章原始資料產生的瀏覽器用文章資料 |
| `data/reading-translations.js` | 由文章原始資料產生的中文翻譯 |
| `data/reading-vocabulary.js` | 舊版精選單字與 Google 查字資料；已決定淘汰 |
| `data/aviation-glossary*.js` | 舊版航空詞彙與延伸說明；已決定淘汰 |
| `data/atc*.js` | ATC 樣板、合成題庫與導航台資料 |
| `data/questions.js` | 航空與面試題庫 |
| `schemas/` | 文章 JSON Schema |
| `scripts/` | 文章驗證與瀏覽器資料產生工具 |
| `tests/` | 文章、ATC 難度與發音測試 |
| `wrangler.jsonc` | Cloudflare 靜態網站設定 |
| `.assetsignore` | Cloudflare 發布排除清單 |
| `.github/workflows/` | GitHub Actions 自動檢查 |

## 4. 執行流程

使用者按下「產生題目」後，`js/app.js` 會執行以下流程：

1. 隨機產生考生編號與畫面用文章編號。
2. 呼叫 `makeQuestions()` 產生五題面試題。
3. 呼叫 `makeAtcSet()` 產生三題 ATC 練習。
4. 呼叫 `chooseOfflineArticle()` 選取一篇符合長度的文章。
5. 將結果保存在瀏覽器記憶體中的 `currentPaper`。
6. 呼叫 `displayPaper()` 呈現文章、ATC 與面試題。
7. 使用者可顯示答案、查看翻譯、複製內容或列印。

`currentPaper` 不會寫入伺服器或瀏覽器永久儲存空間。重新整理頁面後，當次產生的題目就會消失。

目前只有語言偏好使用 `localStorage` 保存。

## 5. JavaScript 載入方式

目前網站使用傳統 JavaScript 全域變數，沒有使用 ES Modules 或前端打包工具。

`index.html` 必須按照固定順序載入：

1. 資料檔案
2. 共用工具
3. 出題與驗證邏輯
4. 畫面模組
5. `js/app.js`
6. 語言切換模組

多個模組會透過 `window` 或共用全域名稱交換資料，例如：

- `window.OFFLINE_ARTICLES`
- `window.CADET_EXTRA_ARTICLES`
- `window.CADET_ARTICLE_TRANSLATIONS`
- `window.CADET_ARTICLE_VOCABULARY`（已決定淘汰）
- `window.CADET_AVIATION_GLOSSARY`（已決定淘汰）
- `window.CadetAtcValidation`
- `window.CadetAtcTeaching`

因此，變更腳本順序可能使網站在執行階段發生錯誤。

## 6. 文章資料

### 6.1 原始資料

文章原始資料位於：

```text
data/article-library/
```

目前共有 27 篇雙語文章：

- 5 篇 `primary`
- 22 篇 `extra`
- 全部為 `legacy-imported`

每篇文章包含：

- `id`
- `title`
- `category`
- `bank`
- `reviewStatus`
- `source`
- `paragraphs[].en`
- `paragraphs[].zh`

`data/article-library/index.json` 負責記錄文章順序及核對 ID、檔名、標題與分類。

### 6.2 驗證與產生流程

文章資料流程如下：

```text
article-*.json
      +
index.json
      ↓
scripts/validate-articles.js
      ↓
scripts/build-article-bank.js
      ↓
data/articles.js
data/reading-translations.js
```

`data/article-library/*.json` 是文章內容的主要資料來源。

`data/articles.js` 與 `data/reading-translations.js` 是為了讓目前的靜態網站直接使用而產生的檔案，不應手動編輯。

### 6.3 目前問題

文章、翻譯與單字之間有部分關聯使用文章標題，而不是文章 ID。

如果文章標題改變，可能造成：

- 找不到中文翻譯
- 找不到文章單字
- 測試或畫面不一定立即回報錯誤

未來應統一使用 `article.id` 建立關聯。

另外，目前所有文章都會被輸出到前端，`reviewStatus` 尚未真正控制文章是否公開。

## 7. ATC 資料與產生方式

ATC 系統由三個主要部分組成：

1. ATC 樣板
2. 亂數產生器
3. 難度與內容驗證

### 7.1 一般 ATC 樣板

一般樣板位於：

- `data/atc.js`
- `data/atc-extra.js`

每個樣板通常包含：

- `id`
- `label`
- `phase`
- `source`
- `build()` 函式

`build()` 會依照呼號、難度及亂數值產生：

- `spoken`
- `readback`
- `fields`
- `note`

目前共有 36 個 `PROCEDURES`，但只有部分樣板有對應的難度驗證設定，因此不是每個樣板都會被正式出題流程選到。

### 7.2 Hard ATC Catalog

`data/atc-80k.js` 宣告 80,000 個可定位的合成題目。

這不是保存 80,000 筆靜態資料，而是使用：

- 8 個題型家族
- Catalog ID
- 數學拆分
- 預先定義的數值陣列

即時計算出指定題目。

目前 Hard 模式只使用其中 5 個已建立驗證規則的家族。

### 7.3 ATC 驗證

`js/generators/atc-validation.js` 會檢查：

- 難度是否存在
- 記憶項目數量是否符合難度
- 欄位是否重複或空白
- 數字是否實際出現在 ATC 原文中
- 句型是否符合對應的驗證規則
- Hard 題目是否來自已核准的家族

這些驗證只確認練習題的結構與記憶負荷，不代表 ATC 指令已通過實際飛航操作驗證。

## 8. 面試題產生方式

五題面試題由以下內容組成：

1. 一題心算
2. 一題航向計算
3. 一題溫度估算
4. 兩題從 `data/questions.js` 隨機選取的航空或情境題

所有計算與抽題都在瀏覽器中完成，不需要後端。

## 9. 閱讀輔助資料

目前仍保留的閱讀輔助功能為 `reading-translations.js` 提供的逐段中文翻譯。

Repository 內另有以下舊版功能：

- `reading-vocabulary.js`：各篇文章的精選單字，並將文章內部分單字轉成 Google 查字連結
- `aviation-glossary.js`：共用航空詞彙
- `aviation-glossary-depth.js`：部分航空詞彙的延伸內容

精選單字面板目前已由 CSS 隱藏，但相關資料、JavaScript 與樣式仍會載入及執行。這形成「畫面功能停用、實作仍存在」的技術債。

### 9.1 已確認的淘汰決策

後續將以獨立清理工作移除：

- 精選單字
- 文章內 Google 查字連結
- 航空詞彙詳解
- `data/reading-vocabulary.js`
- `data/aviation-glossary.js`
- `data/aviation-glossary-depth.js`
- 對應的 HTML、JavaScript、CSS、文件與載入設定

中文逐段翻譯與中英文介面仍保留。Issue #6 只記錄此決策，不在本次架構審查中刪除功能或檔案。

## 10. 外部服務與 API

目前沒有使用執行階段 API。

網站不會主動呼叫：

- Supabase
- Cloudflare Worker
- AI API
- 翻譯 API
- 登入服務

目前使用者點擊部分文章單字時，會開啟 Google 搜尋頁面查詢定義；此功能已決定淘汰，將於後續獨立清理工作中移除。

頁尾提供 Taiwan CAA eAIP 外部連結，但不會自動讀取該網站內容。

## 11. Cloudflare 部署

`wrangler.jsonc` 目前設定：

- 靜態資產目錄為專案根目錄
- 啟用 Preview URL
- 沒有 Worker 入口
- 沒有環境變數或 Secret
- 沒有資料庫或其他 Binding

`.assetsignore` 會排除：

- `.git`
- `.github`
- 測試
- 開發腳本
- Schema
- 原始文章 JSON
- 套件設定
- Markdown 文件
- Wrangler 設定

瀏覽器實際需要的 HTML、CSS、JavaScript、SVG 與產生版資料仍會發布。

### 部署風險

目前採用「發布整個專案根目錄，再排除不需要的檔案」的方式。

未來加入環境設定、Migration 或管理工具後，如果忘記更新 `.assetsignore`，可能意外公開不應發布的檔案。

後續建議建立明確的 `public/` 發布目錄，只放正式網站需要的內容。

## 12. 相依套件

目前沒有正式環境相依套件。

開發相依套件只有：

- `@playwright/test`
- `@types/node`

網站本身不需要 npm 建置即可執行。

Playwright 設定已存在，但目前沒有真正的瀏覽器端測試案例。後續獨立清理工作將移除 `playwright.config.js` 與 `@playwright/test`；`@types/node` 不在本次淘汰範圍內。

## 13. 測試現況

目前 `npm test` 會執行：

### 文章測試

- 驗證 27 篇文章與 Manifest
- 確認 5 篇 primary、22 篇 extra
- 驗證雙語段落
- 比對文章內容雜湊
- 確認產生版 JavaScript 與 JSON 原始資料一致
- 測試缺少翻譯及重複內容時會被拒絕

### ATC 測試

- 測試 Easy、Normal、Hard
- 每個難度產生 2,000 組題目
- 每組包含三題
- 共驗證 18,000 個 ATC 傳輸
- 包含錯誤資料的負面驗證

### 發音測試

- 驗證航空數字、跑道、頻率、飛航空層與縮寫
- 驗證 10 個導航台資料
- 共 52 個發音回歸案例

### 測試缺口

目前尚未涵蓋：

- 使用者實際按下產生按鈕
- 瀏覽器 DOM 呈現
- 語言切換
- 顯示與隱藏答案
- 翻譯面板
- 複製及列印
- 行動版畫面
- Cloudflare 發布內容
- API、資料庫、RLS、CORS 與憑證安全

## 14. 主要技術債

### 14.1 全域變數與腳本順序

模組透過全域名稱互相依賴，載入順序容易成為隱藏錯誤來源。

### 14.2 文章標題被當成關聯鍵

文章與翻譯應統一使用穩定的文章 ID。精選單字功能已決定淘汰，不納入後續資料模型。

### 14.3 ATC 資料與可執行程式混合

ATC 樣板包含 JavaScript 函式，無法直接搬進 PostgreSQL。遷移前必須區分：

- 可編輯資料
- 驗證規則
- 亂數產生演算法
- 畫面呈現資料

### 14.4 不可達的 ATC 樣板

部分樣板存在於 `PROCEDURES`，但沒有相符的難度設定，因此不會被現行產生器使用。

後續需要決定：

- 補上驗證後啟用
- 標記為草稿
- 保留作為未來內容
- 移除不再使用的樣板

### 14.5 審查狀態沒有控制發布

文章的 `reviewStatus` 目前只是一個欄位，沒有影響前端是否能讀取文章。

### 14.6 缺少瀏覽器整合測試

現有測試能保護資料及演算法，但無法偵測 HTML、DOM、腳本順序及 CSS 回歸。

### 14.7 已停用功能仍留在執行路徑

精選單字面板雖然已被 CSS 隱藏，相關資料、DOM、JavaScript 與大量樣式仍會載入。文章內 Google 查字連結及航空詞彙詳解也不再屬於產品目標。後續應以獨立工作完整移除，避免只刪資料檔而留下失效的引用。

Playwright 目前沒有任何實際測試案例，相關設定與相依套件也將在同一項清理工作中移除。

## 15. Supabase 整合建議

建議保留目前前端介面與出題邏輯，先把 Supabase 作為內容資料來源。

不建議第一階段就重寫整個應用程式或把所有 ATC 演算法搬進資料庫。

### 建議架構

```mermaid
flowchart LR
    A[瀏覽器] --> B[Cloudflare Worker API]
    B --> C[Supabase PostgreSQL]
    B --> D[Cloudflare Cache]

    A --> E[內建靜態資料]
    E -. API 無法使用時退回 .-> A
```

### 建議資料表

#### `articles`

- `id`
- `title`
- `category`
- `bank`
- `review_status`
- `source`
- `sort_order`
- `created_at`
- `updated_at`
- `published_at`

#### `article_paragraphs`

- `id`
- `article_id`
- `position`
- `en`
- `zh`

#### `interview_questions`

- `id`
- `type`
- `question`
- `answer`
- `explanation`
- `review_status`
- `is_active`

#### ATC 相關資料

可先規劃：

- `atc_templates`
- `atc_difficulty_profiles`
- `navaids`

但 ATC 的產生演算法第一階段應繼續保留在 JavaScript 中。

80,000 題 Catalog 不需要寫成 80,000 筆資料；應保存演算法版本與產生規則。

## 16. 建議遷移步驟

1. 建立 Supabase 專案。
2. 設計 PostgreSQL Schema。
3. 建立 SQL Migration。
4. 將現有 27 篇文章匯入資料庫。
5. 比對文章數量、段落數量及內容雜湊。
6. 建立唯讀 Cloudflare Worker API。
7. 讓前端透過轉接層讀取 API。
8. API 失敗時退回目前的靜態文章資料。
9. 加入 API 與瀏覽器整合測試。
10. 確認穩定後，再考慮移除重複的瀏覽器資料檔。

## 17. 安全原則

- 未登入訪客只能讀取 `published` 內容。
- 匿名角色不得新增、修改或刪除資料。
- Supabase `service_role` 金鑰不得傳送至瀏覽器。
- 私密金鑰只能存放在 Cloudflare Secret。
- 管理端寫入 API 與公開讀取 API 應分離。
- API 必須驗證輸入資料。
- CORS 應限制正式網域及必要的 Preview 網域。
- Migration 與環境變數範例不得包含真實憑證。

## 18. 避免破壞現有功能的原則

Supabase 遷移期間應保留：

- 現有文章長度選擇
- 文章隨機選取
- Easy、Normal、Hard ATC
- 每次三題 ATC
- 每次五題面試題
- 中文翻譯
- 中英文切換
- 顯示答案
- 複製與列印
- 無帳號也能使用的基本功能

新 API 應先轉換成目前前端已使用的資料格式，避免同時修改資料來源與畫面邏輯。

## 19. Issue #6 完成條件

本文件已確認：

- Repository 檔案結構
- 前端與後端運算邏輯
- 文章資料儲存方式
- ATC 資料與產生方式
- Cloudflare 部署設定
- API 與外部相依項目
- 現有測試範圍
- 需要重構的程式碼
- Supabase 初步整合方式
- 避免破壞現有功能的遷移原則
- 精選單字、Google 查字、航空詞彙詳解及未使用 Playwright 設定的淘汰決策

Issue #6 不執行實際資料庫建立或產品功能修改。

後續工作應由 Issue #7「Initialize Supabase Project」接續。
