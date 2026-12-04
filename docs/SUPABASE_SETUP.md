# Supabase 設定與連線指南

> 適用範圍：Cadet Interview Generator Repository 的 Supabase CLI 與 PostgreSQL 開發設定
> 文件狀態：依目前 Repository 設定撰寫；外部帳戶與正式部署檢查結果另行標示

## 1. Overview

目前網站仍是純靜態前端。文章、ATC 題目與面試題由 Repository 中的資料檔提供，瀏覽器端執行出題；網站尚未連線至 Supabase，也沒有 Supabase API 呼叫、資料庫 Schema 或 Migration。

Supabase 在本專案的定位是未來內容管理與 PostgreSQL 資料儲存層。預期可先管理文章等結構化內容，再由受控的後端介面提供給網站。資料模型、存取政策、API 與部署整合仍需後續設計。現階段的 `supabase/config.jsonc` 是 CLI 專案設定，不代表遠端資料庫已與網站整合。

現有架構與遷移方向詳見 [`ARCHITECTURE.md`](ARCHITECTURE.md)。

## Environment Baseline

以下是 2026-12-04 的維護者驗收基準：

| 項目 | 驗收值 |
|---|---|
| 驗證日期 | 2026-12-04 |
| Node.js | v24.22.0 |
| npm | 11.19.1 |
| Supabase CLI | 3.4.0 |
| Supabase Region | Oceania (Sydney) |
| PostgreSQL 連線方式 | Session Pooler |

## 2. Prerequisites

- **Node.js 20 或以上版本**：目前 Supabase CLI 以 npm 套件方式安裝，並透過 `npx` 執行。
- **npm**：隨 Node.js 安裝。Repository 已將 `supabase` 列為 `devDependencies`。
- **Supabase CLI**：由專案相依套件提供；不必另外全域安裝。
- **VS Code**：用於編輯檔案及執行整合 PostgreSQL 的資料庫擴充套件。擴充套件由開發者自行選擇。
- **Supabase 帳戶及既有專案**：CLI 登入與 `link` 需要帳戶權限及 Project Ref。

只有要在本機啟動完整 Supabase 服務時才需要 Docker 相容的 Container Runtime；登入與連結遠端專案本身不需要啟動本機服務。

## 3. Local Setup

在 Repository 根目錄執行：

```bash
npm ci
npx supabase --version
npx supabase login
npx supabase link --project-ref <PROJECT_REF>
```

1. `npm ci` 依照 `package-lock.json` 安裝專案相依套件。
2. `npx supabase --version` 確認本機 CLI 可執行。
3. `npx supabase login` 開啟 Supabase CLI 登入流程。CLI 存取權杖由 CLI 在本機管理；不要貼入程式碼、文件或聊天內容。
4. 從 Supabase Dashboard 的 Project Settings 或 Connect 資訊取得 Project Ref，將 `<PROJECT_REF>` 換成該值後執行 `link`。不要把含密碼的資料庫連線字串當成 `PROJECT_REF`。

此 Repository 已有 `supabase/config.jsonc`，因此不需再次執行 `supabase init`。`link` 會把目前本機目錄連結至一個遠端 Supabase 專案；執行 CLI 會視命令需要要求額外驗證資訊。CLI 的本機狀態位於 `supabase/.temp/`，已由忽略規則排除。

本任務不建立資料表或 Migration。後續若要啟動本機 Supabase stack，需先準備 Container Runtime，再依 Supabase CLI 文件執行 `npx supabase start`；本機服務不會自動部署至遠端專案。

### 驗收指令與結果

CLI 登入及 Project Link 已驗證成功。確認目前登入帳戶可列出其可存取的 Supabase 專案：

```bash
npx supabase projects list
```

PostgreSQL Session Pooler 連線已驗證可執行唯讀查詢：

```sql
SELECT current_database(), current_user, NOW();
```

查詢正常回傳目前資料庫、連線角色及伺服器時間。Database Password 已由維護者重設，並依維護者政策保存於密碼管理工具；本文件不保存密碼或連線字串。

## 4. Database Connection

### 使用 VS Code PostgreSQL 擴充套件

1. 在 VS Code 安裝可信任、支援 PostgreSQL 的資料庫擴充套件。
2. 在 Supabase Dashboard 開啟目標專案的 **Connect** 面板，選擇 **Session pooler**，從畫面讀取連線參數。不要自行猜測 Pooler Host。
3. 在 VS Code 建立 PostgreSQL 連線，依 Dashboard 顯示值填入：

   | 欄位 | 設定方式 |
   |---|---|
   | Host | Dashboard 顯示的 Session pooler host |
   | Port | Dashboard 顯示的 Session pooler port（通常為 `5432`） |
   | Database | `postgres`，除非專案提供其他資料庫名稱 |
   | User | Dashboard 顯示的 Session pooler 使用者名稱，通常含 Project Ref |
   | Password | 該 Supabase 專案的 Database Password |
   | SSL / TLS | 啟用 SSL；如擴充套件提供模式選擇，使用 `require` 或等效的加密連線設定 |

4. 使用擴充套件的 Secret Storage 儲存密碼；避免把密碼寫入 `.code-workspace`、`.vscode/settings.json`、SQL 檔或截圖。
5. 連線成功後，先執行唯讀查詢（例如檢視目前資料庫版本）確認連線目標，再進行任何資料庫操作。

Session pooler 是供資料庫用戶端或 IPv4 網路使用的連線方式。主機、使用者名稱及連接埠請以 Dashboard 當下顯示值為準；資料庫密碼不應出現在文件或命令歷史中。Supabase 文件指出，第三方資料庫 GUI 可使用共享 Session pooler；連接埠與使用者格式依連線模式而異。

## 5. Configuration Files

| 檔案 | 用途與目前狀態 |
|---|---|
| `package.json` | 將 `supabase` CLI 套件列為開發相依套件；目前沒有 Supabase 執行階段 SDK 或資料庫建置 Script。 |
| `package-lock.json` | 固定 npm 相依套件解析結果；安裝時使用 `npm ci`。 |
| `supabase/config.jsonc` | Supabase CLI 本機專案設定，例如 Project ID、Local API/DB/Studio 連接埠、PostgreSQL major version 與 Migration/Seed 路徑。此檔不含遠端連線密碼。 |
| `supabase/.gitignore` | 忽略 CLI 產生的本機暫存與 branch 狀態。 |
| `.gitignore` | 排除本機 `.env*`、`.dev.vars*`、Supabase 暫存、Cloudflare Wrangler 狀態及其他本機產物。允許提交範例檔名，但範例不得包含真實憑證。 |
| `.assetsignore` | 排除部署資產中的環境檔、整個 `supabase/` 目錄及 Markdown 文件。 |
| `wrangler.jsonc` | Cloudflare 靜態資產設定。目前啟用 Preview URLs，沒有 Worker entry point、Supabase Binding 或環境變數設定。 |
| `docs/ARCHITECTURE.md` | 記錄現有網站架構及建議的 Supabase 遷移方向；不是 CLI 或連線憑證檔。 |

`supabase/config.jsonc` 內的本機資料庫連接埠及開關不會改變 Supabase Dashboard 上的遠端專案設定。修改遠端 Schema 前，需先建立並審查 Migration 工作流程。

## 6. Credential Management

### 可公開的識別資訊

- Project Ref、Project URL 等識別資訊本身不是資料庫密碼或管理權杖；仍應只在確有用途時加入文件或設定。
- **Publishable Key**（格式為 `sb_publishable_...`）是新式低權限 API key，可用於瀏覽器等公開環境；仍須為公開資料表啟用 Row Level Security (RLS) 並設定最小權限 Policies。
- **Legacy Anon Key** 是舊式 JWT API key，對應公開／匿名用途。它與 Publishable Key 是不同格式及生命週期的兩種 key；建立新 key 不會自動撤銷 Legacy Anon Key。

### 機密憑證

- **Secret Key**（格式為 `sb_secret_...`）具有提升權限，只能用於受控的伺服器端；可繞過 RLS，不得放入前端 JavaScript、HTML、公開 Repository、Issue、截圖或文件。
- **Legacy Service Role Key** 是舊式 JWT API key，具有高權限並可繞過 RLS。它與 Secret Key 是不同格式及生命週期的兩種 key；建立 Secret Key 不會自動撤銷 Legacy Service Role Key。
- Database Password、Legacy Service Role Key、Secret Key、CLI Access Token、OAuth/API Secret、Cloudflare Secret 均屬機密。
- 本機開發憑證應使用作業系統 Password Manager 或專用 Secret Storage。若工具只能讀取環境變數，放入已被 Git 忽略的本機環境檔；不要提交該檔。
- 伺服器端正式環境憑證應在未來配置到 Cloudflare Secret 或適當的 Secret Manager，不應寫入 `wrangler.jsonc`。
- `.env.example`、`.dev.vars.example` 僅放變數名稱和明確的假值提示，不可放可用憑證。
- 如果憑證曾誤提交或曝光，應立即在提供者控制台撤銷／輪替，再檢查 Git 歷史與部署產物；只刪除目前檔案並不會清除既有 Git 歷史。

## 7. Security Verification

本節是 **2026-12-04 的歷史驗證快照**，不是持續更新的 Commit 計數。當時 `codex/issue-7-initialize-supabase`、`origin/main` 與 `origin/codex/issue-7-initialize-supabase` 的 HEAD SHA 均為 `074100f864b734cf0bf58be8e9535fd972c974cb`。本機可達歷史範圍以當時的 refs 為準；後續新增的本機 Agent refs 不會改變此快照的歷史範圍或結果。

以下結果只代表指定範圍內的有限檢查，不是完整滲透測試或憑證安全認證。

| 檢查項目 | 結果 | 範圍與證據 |
|---|---|---|
| Git 忽略本機憑證路徑 | **PASS** | `git check-ignore` 確認 `.env`、`.env.local`、`.dev.vars`、`supabase/.temp/` 與 `supabase/.branches/` 符合目前忽略規則。 |
| Cloudflare 資產排除規則 | **PASS（設定檢視）** | `.assetsignore` 包含 `.env*`、`.dev.vars*`、`supabase/` 與 `*.md` 排除規則。此結果只證明 Repository 中存在規則，未證明某次正式部署的實際產物。 |
| Git 歷史憑證樣式掃描 | **PASS（有限範圍）** | 2026-12-04 對當時本機 `git rev-list --all` 可達的 32 筆 Commit 執行有限樣式掃描：17 筆主線歷史及 15 筆本機 Codex Agent Checkpoint。`origin/main` 與 `origin/codex/issue-7-initialize-supabase` 共用 17 筆主線歷史，當時兩者及工作分支 HEAD 均為 `074100f864b734cf0bf58be8e9535fd972c974cb`。相較先前記錄的 30 筆，多出的 `4fb6ae0` 與 `b029693` 是本機 Agent Checkpoint（turn 2 start／turn 2），其 Commit tree 與 parent 相同；補充掃描未發現符合條件的硬編碼機密資訊。掃描僅涵蓋上述本機可達 Commit 與指定憑證樣式。 |
| 工作目錄環境檔 | **PASS（檔案清單檢視）** | 本次列出的工作目錄檔案中沒有 `.env*` 或 `.dev.vars*` 檔案。未檢查作業系統 Password Manager 或外部服務儲存的值。 |
| Cloudflare 正式網址指定路徑 | **PASS（指定路徑驗證）** | 2026-12-04 對 [正式網站](https://cadet-interview-generator.yuanrayleee.workers.dev) 驗證以下 HTTP 狀態：`/` 200、`/index.html` 307、`/.env` 404、`/.dev.vars` 404、`/.git/HEAD` 404、`/supabase/config.jsonc` 404、`/wrangler.jsonc` 404、`/package.json` 404。此結果僅涵蓋列出的路徑，不代表所有部署資產均已驗證。 |
| Supabase 與 Cloudflare 外部 Secret Store | **UNVERIFIED** | 未檢查外部 Secret Store 中的完整憑證內容、存取權限、輪替狀態或其他不可達 Git 歷史。 |
| GitHub 不可達歷史與完整部署資產 | **UNVERIFIED** | 本機掃描不涵蓋 GitHub 上本機不可達的其他歷史；外部 Secret Store、正式部署的完整資產清單及 Cloudflare Preview 環境也未納入指定路徑驗證。 |

正式發布檢查仍應檢視完整部署資產清單，並確認 Cloudflare Dashboard 上 Preview／Production 環境與 Secret 範圍符合預期。不要把部署端的機密值複製到檢查報告。

## 8. Troubleshooting

| 症狀 | 建議處理方式 |
|---|---|
| `npx supabase` 無法啟動 | 確認 Node.js 為 20 或以上，並在 Repository 根目錄完成 `npm ci`。 |
| `supabase login` 登入失敗 | 確認瀏覽器登入的是正確 Supabase 帳戶；完成授權後重試。不要將 CLI Access Token 貼到終端命令或聊天記錄。 |
| `supabase link` 找不到專案 | 確認使用 Dashboard 的 Project Ref、CLI 登入帳戶有該專案權限，且命令是在 Repository 根目錄執行。 |
| VS Code 連線逾時或 Host 無法解析 | 重新從 Dashboard 的 Connect 面板複製 Session pooler Host 與 Port；確認網路允許對應的 PostgreSQL TLS 連線。不要從 Project Ref 自行推算 Pooler Host。 |
| `password authentication failed` | 確認 Database Password，而非 Supabase 帳戶密碼或 API key。若密碼已變更，更新 VS Code Secret Storage 中儲存的值。 |
| `no pg_hba.conf entry`、TLS 或 SSL 錯誤 | 確認連線方式與 TLS 選項符合 Dashboard 的連線資訊；第三方工具建議使用 Session pooler 並啟用 SSL。 |
| 連線成功但找不到資料表 | 目前 Repository 尚無 Migration 或業務資料表；這是目前範圍的預期狀態。 |
| `supabase start` 失敗 | 先確認 Container Runtime 已啟動且可用；本機 Stack 需要下載並執行容器。登入／連結遠端專案不需要啟動它。 |

## 9. Known Limitations

- Cloudflare 正式網址 `https://cadet-interview-generator.yuanraylee.workers.dev` 的指定路徑已於 2026-12-04 完成 HTTP 狀態驗證；完整部署資產清單及 Preview 環境仍為 **UNVERIFIED**。
- GitHub 上本機不可達的其他歷史、外部 Secret Store 的憑證與權限、以及 Preview 部署內容仍為 **UNVERIFIED**。
- `wrangler.jsonc` 設定 `preview_urls: true`，表示設定允許 Preview URL；本次未檢查 Cloudflare Dashboard 的實際部署、存取限制或 Preview Secret 範圍。
- 網站尚未串接 Supabase，沒有 Database Schema、Migration、RLS Policies、API、資料匯入或自動化同步流程。
- VS Code PostgreSQL 擴充套件由使用者自行選擇；不同擴充套件的 Secret Storage、SSL 選項與欄位名稱可能不同。
- 未進行正式環境 Secret 掃描、Cloudflare 部署包取證、外部帳戶 IAM 審查或完整安全測試。

## 參考資料

- [Supabase CLI：Getting Started](https://supabase.com/docs/guides/local-development/cli/getting-started)
- [Supabase：Connect to your database](https://supabase.com/docs/guides/database/connecting-to-postgres)
- [Supabase：Local development workflow](https://supabase.com/docs/guides/local-development/cli-workflows)
