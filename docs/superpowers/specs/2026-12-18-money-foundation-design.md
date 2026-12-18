# 個人雲端記帳工具 — Issue #1 系統架構設計

## 1. 目的與範圍

建立個人雲端記帳工具的應用程式基礎，完成前端專案架構、Google 帳號登入、受保護路由、使用者個人資料隔離，以及後續功能可共用的應用程式框架。

產品支援手機與電腦瀏覽器，使用新台幣（TWD）。本 Issue 不實作完整交易、統計、預算、週期性記帳、同步、備份或帳號刪除功能。

## 2. 已確認的技術選型

| 層級 | 選型 |
|---|---|
| 前端框架 | React |
| 建置工具 | Vite |
| 語言 | TypeScript |
| 後端平台 | Supabase |
| 資料庫 | Supabase PostgreSQL |
| 身分驗證 | Supabase Auth |
| 第三方登入 | Google OAuth |
| 資料隔離 | PostgreSQL Row Level Security（RLS） |
| 前端部署 | Vercel |
| 原始碼與版本管理 | GitHub |
| 前端資料存取 | Supabase JavaScript SDK，直接由瀏覽器連接 Supabase |

不建立獨立 API Server。未來需要伺服器端秘密或高權限操作時，使用 Supabase Edge Functions 或其他受控伺服器端機制，不得將高權限金鑰放入瀏覽器。

## 3. 系統架構

使用者（手機／電腦瀏覽器）→ React + Vite + TypeScript（Vercel）→ Supabase JavaScript SDK。

SDK 連接 Supabase Auth（Google OAuth）、PostgreSQL（RLS 保護個人資料）；Realtime 留待後續 Issue，Edge Functions 僅在需要伺服器端權限時使用。

GitHub 保存原始碼；Vercel 連接 GitHub 進行建置與部署。Supabase 提供驗證、資料庫與後續即時同步能力。

## 4. 登入與 Session 流程

1. 應用程式啟動時，從 Supabase Auth 取得目前 Session。
2. 沒有有效 Session 時，顯示登入介面，不呈現受保護的個人資料頁面。
3. 使用者點選 Google 登入，透過 Supabase Auth 啟動 OAuth 流程。
4. Google 驗證完成後，使用者返回應用程式設定的 callback URL。
5. Supabase SDK 處理 OAuth callback 並建立或恢復 Session。
6. 前端根據 Auth 狀態顯示登入頁或應用程式。
7. 使用者登出時呼叫 Supabase Auth sign-out，並清除受保護頁面的使用者狀態。

OAuth 使用 Supabase 支援的 PKCE 流程與 SDK Session 管理；實作時需設定 Supabase Site URL、允許的 Redirect URLs，以及 Google Cloud OAuth Authorized redirect URI。

## 5. 個人資料與安全邊界

- Supabase Auth 的使用者 ID（auth.uid()）是資料擁有者識別依據。
- 本階段若建立 profiles，其主鍵同時關聯 auth.users.id。
- profiles 的 SELECT、INSERT、UPDATE、DELETE 均需有符合使用者身分的 RLS policy。
- 任何後續個人資料表都必須在可供應用程式使用前啟用 RLS，並以 auth.uid() 限制資料擁有者。
- 未登入請求不得讀寫受保護資料。
- 前端只可使用 Supabase publishable key（舊專案可能稱 anon key）；該 key 不視為授權邊界，實際權限由 RLS 控制。
- Supabase service_role key、OAuth client secret 及其他秘密只能留在伺服器端或受保護的部署環境，絕不可出現在前端 bundle、Git 或公開文件。
- .env.example 只列出變數名稱及說明，不包含真實憑證。
- Vercel Preview 與 Production 環境變數需分別設定；OAuth redirect allowlist 僅加入必要網址。

## 6. 本階段資料模型

本階段只建立登入與個人資料基礎，不提前建立後續功能資料表。

預計 profiles 欄位：
- id uuid primary key references auth.users(id) on delete cascade
- created_at timestamptz not null default now()
- updated_at timestamptz not null default now()

Profile 建立策略由 Auth 使用者建立流程觸發，需確保不會因使用者輸入而取得其他使用者的 profile。若採用資料庫 trigger，trigger function 必須限制權限與可寫入欄位，並以 migration 管理。

是否需要保存顯示名稱或頭像等 Google profile 資訊，僅在產品 UI 確實需要時再增加；避免不必要地複製第三方個人資料。

## 7. 前端程式結構

預計初始結構如下，實作可在不改變邊界的前提下微調：

    src/
      app/ (App.tsx、router.tsx)
      components/ui/
      features/auth/ (components、hooks、pages、services、types.ts)
      lib/supabase/ (client.ts、database.types.ts)
      styles/
      test/
      main.tsx
    supabase/migrations/
    .env.example

責任邊界：
- lib/supabase/client.ts：唯一建立 Supabase browser client 的模組。
- features/auth/services/：封裝登入、登出及 Session 相關呼叫。
- features/auth/hooks/：提供 React 元件使用的 Auth 狀態。
- features/auth/pages/：登入頁及 OAuth callback 所需畫面。
- app/router.tsx：公開路由與受保護路由。
- supabase/migrations/：版本化資料庫 schema、RLS 與必要 trigger。
- test/：測試設定與共用測試工具。

## 8. 環境設定與部署

預計環境變數：
- VITE_SUPABASE_URL
- VITE_SUPABASE_ANON_KEY（若採用新式 publishable key，變數名稱可在實作時統一調整；不得混用不同 key 類型而未說明）

環境變數規則：
- Vite 的 VITE_* 變數會進入前端 bundle，因此只能放公開設定。
- 不得使用 VITE_* 儲存 service role key 或 OAuth client secret。
- .env.example 提供空值範本。
- 本機 .env.local 必須加入 .gitignore。
- Vercel Preview 與 Production 分開設定。

部署流程：
1. 建立 Vercel 專案並連接 GitHub repository。
2. 設定 Vite build command 與輸出目錄（通常為 npm run build、dist）。
3. 設定 Supabase 公開環境變數。
4. 設定 Supabase Auth Site URL 與允許的 redirect URLs。
5. 設定 Google OAuth consent screen、OAuth client 與 Supabase callback URI。
6. 驗證 Production 與 Preview 的登入回呼及受保護路由。

## 9. 錯誤、載入與空狀態

- Auth 狀態初始化期間顯示明確載入狀態，避免短暫顯示受保護內容。
- 未登入時導向登入頁。
- OAuth 取消或失敗時顯示可理解的錯誤訊息，並允許重新嘗試。
- Session 過期或無效時回到未登入狀態。
- 登出失敗時不得假裝已完成登出，應保留狀態並顯示錯誤。
- Profile 尚未建立或讀取失敗時顯示可恢復的狀態，不得繞過 RLS。

## 10. 測試與驗收策略

自動化測試至少涵蓋：
- Supabase client 使用公開環境變數初始化；缺少必要設定時明確失敗。
- Auth 狀態初始化、登入、登出及錯誤狀態。
- 未登入者不能進入受保護路由。
- RLS：使用者 A 只能讀寫 A 的 profile；使用者 B 不能讀寫 A 的 profile。
- 未登入角色不能讀寫 profile。
- TypeScript 型別檢查與 production build 成功。

整合測試需使用獨立測試 Supabase 專案或本機 Supabase 環境，不得對正式使用者資料執行破壞性測試。Google OAuth 的端到端驗證需在設定測試憑證後執行。

## 11. 本階段不包含

- 交易、分類、付款方式及回收桶。
- 收支統計、圖表及預算。
- 週期性記帳。
- 多裝置即時同步與衝突處理。
- CSV、Excel、JSON 匯出與還原。
- 自動備份。
- 帳號刪除等待期與永久刪除。
- 完整淺色／深色模式與產品頁面視覺設計。

## 12. 實作階段需決定並記錄的細節

以下由實作者依照本設計選擇合理方案並記錄，不阻擋進入實作規劃：
- React Router 或其他路由方案。
- 測試框架及 Supabase 測試環境配置。
- Profile trigger 的具體實作方式。
- OAuth callback route 與錯誤呈現細節。
- Supabase CLI／migration 的本機工作流程。
- Vercel Preview 與 Production 的分支部署規則。

## 13. Issue #1 驗收條件

1. 專案可安裝依賴、執行開發伺服器、通過型別檢查及 production build。
2. 使用者可以使用 Google 帳號登入與登出。
3. 未登入使用者不能存取受保護頁面或個人資料。
4. 每位使用者只能存取自己的 profile；跨使用者讀寫由 RLS 阻擋。
5. 前端 bundle、Git 與公開文件不包含 service_role key 或 OAuth client secret。
6. 專案具備後續記帳功能可擴充的清楚模組邊界。
7. 架構、環境設定及重要決策有文件紀錄。
8. 提供可重現的自動化測試與人工驗收步驟。
