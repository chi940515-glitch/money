# Issue #1 App Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建立可部署的 React 記帳工具基礎，完成 Google OAuth 登入、Session 管理、受保護路由與 Supabase RLS 個人資料隔離。

**Architecture:** React + Vite + TypeScript 前端由 Vercel 部署，透過 Supabase JavaScript SDK 直接連接 Supabase Auth 與 PostgreSQL。瀏覽器端只使用公開 key，個人資料的最終授權由 RLS 執行；不建立獨立 API Server。

**Tech Stack:** React、Vite、TypeScript、React Router、Supabase JS、Vitest、React Testing Library、Supabase CLI/local development。

**Spec:** docs/superpowers/specs/2026-12-18-money-foundation-design.md

## Global Constraints

- 使用 React + Vite + TypeScript；網站支援手機與電腦瀏覽器。
- 使用 Supabase Auth + Google OAuth；OAuth 使用 Supabase SDK 支援的 PKCE/session 流程。
- 前端直接連接 Supabase，不建立獨立 API Server。
- 前端只可使用 Supabase publishable/anon key；service_role key 與 OAuth client secret 不得進入前端 bundle、Git 或公開文件。
- 所有個人資料表在應用程式使用前必須啟用 RLS，並以 auth.uid() 限制資料擁有者。
- 使用 GitHub 作為原始碼管理；Vercel 作為前端部署平台。
- 資料庫 schema、RLS policy 與 trigger 必須使用可追蹤的 Supabase migrations。
- 不在本 Issue 實作交易、分類、付款方式、統計、預算、週期記帳、同步、備份或帳號刪除功能。

## Review Focus

- 缺少 Supabase URL 或公開 key：啟動時應明確回報設定錯誤，不應建立無效 client。測試歸 Task 2。
- Session 尚在初始化：受保護頁面不得短暫閃現。測試歸 Task 3。
- OAuth 取消、回呼錯誤或登入失敗：顯示可理解錯誤並允許重試。測試歸 Task 4。
- 未登入或另一位使用者嘗試讀寫 profile：資料庫必須拒絕未授權操作，而不只依賴前端路由。測試歸 Task 5。
- 登出或 Session 過期：前端必須回到未登入狀態，且不得繼續顯示上一位使用者的個人資料。測試歸 Task 3 與 Task 4。

---

## File Structure

預計建立以下檔案；只在任務需要時新增，不預先建立空檔案。

- `src/main.tsx`：React app entry。
- `src/app/App.tsx`：應用程式根元件。
- `src/app/router.tsx`：公開與受保護路由。
- `src/features/auth/types.ts`：Auth 狀態型別。
- `src/features/auth/services/authService.ts`：登入、登出與 Session 服務。
- `src/features/auth/hooks/useAuth.ts`：React Auth 狀態訂閱。
- `src/features/auth/components/ProtectedRoute.tsx`：受保護路由邊界。
- `src/features/auth/pages/LoginPage.tsx`：Google 登入介面。
- `src/features/auth/pages/AuthCallbackPage.tsx`：OAuth callback/loading/error 狀態。
- `src/lib/supabase/client.ts`：唯一 Supabase browser client 建立點。
- `src/lib/supabase/database.types.ts`：資料庫型別。
- `supabase/config.toml`：Supabase local project 設定（由 CLI 產生）。
- `supabase/migrations/<timestamp>_create_profiles.sql`：profiles schema、RLS 與必要 trigger。
- `src/test/setup.ts`：Vitest 與 Testing Library 設定。
- `src/features/auth/**/*.test.ts(x)`：Auth service、hook、route 與頁面測試。
- `supabase/tests/database/profiles_rls.test.sql`：profiles RLS 測試。
- `.env.example`：公開環境變數範本。
- `README.md`：本機啟動、Supabase 設定、Google OAuth、部署與驗收說明。

## Task 1: Scaffold React, Vite, TypeScript and test tooling

**Files:**
- Create: `package.json`, `index.html`, `vite.config.ts`, `tsconfig*.json`（Vite scaffold）。
- Create: `src/main.tsx`, `src/app/App.tsx`, `src/test/setup.ts`。
- Modify: `.gitignore`。
- Test: `src/app/App.test.tsx`。

**Interfaces:**
- Produces: Vite scripts `dev`、`build`、`preview`、`test`、`typecheck`；Vitest + React Testing Library test environment。

- [ ] **Step 1: Scaffold the Vite React TypeScript app**
  - Run: `npm create vite@latest . -- --template react-ts`
  - Expected: Vite React TypeScript project files are created in the repository root. If the CLI refuses a non-empty directory, use its supported current-directory option or scaffold in a temporary directory and copy only generated app files; preserve existing `AGENTS.md` and `docs/`.
- [ ] **Step 2: Install runtime and test dependencies**
  - Run: `npm install`
  - Run: `npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event`
  - Expected: dependencies install and lockfile is created.
- [ ] **Step 3: Configure test and typecheck scripts**
  - Modify `package.json` with `test`, `test:run`, and `typecheck` scripts; configure Vitest to use jsdom and `src/test/setup.ts`.
- [ ] **Step 4: Write the root rendering test**
  - Create `src/app/App.test.tsx` asserting the root app renders the initial application shell heading.
- [ ] **Step 5: Run the test and verify it fails before implementation**
  - Run: `npm run test -- --run src/app/App.test.tsx`
  - Expected: FAIL because the expected application shell is not yet rendered.
- [ ] **Step 6: Implement the minimal application shell**
  - Implement `src/app/App.tsx` and `src/main.tsx` so the React app mounts and renders the shell.
- [ ] **Step 7: Run checks**
  - Run: `npm run test -- --run`
  - Run: `npm run typecheck`
  - Run: `npm run build`
  - Expected: all commands pass.
- [ ] **Step 8: Commit**
  - Run: `git add package.json package-lock.json index.html vite.config.ts tsconfig*.json src .gitignore && git commit -m "chore: scaffold React TypeScript app"`

## Task 2: Add a safe Supabase browser client

**Files:**
- Create: `src/lib/supabase/client.ts`。
- Create: `src/lib/supabase/client.test.ts`。
- Create: `.env.example`。
- Modify: `.gitignore`。
- Modify: `package.json`。

**Interfaces:**
- Produces: `supabase` browser client export and a typed `getSupabaseClient(env)` factory for deterministic configuration tests。
- Consumes: Vite environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (or one consistently chosen publishable-key variable; document the final name in `.env.example` and README)。

- [ ] **Step 1: Install Supabase SDK**
  - Run: `npm install @supabase/supabase-js`
- [ ] **Step 2: Write client configuration tests**
  - Test valid URL/key creates a client; missing URL or key throws an actionable configuration error; secret service-role key is not read from any VITE variable.
- [ ] **Step 3: Run the focused test and verify failure**
  - Run: `npm run test -- --run src/lib/supabase/client.test.ts`
  - Expected: FAIL because the client factory is not implemented.
- [ ] **Step 4: Implement the typed client factory**
  - Implement `getSupabaseClient(env: { url?: string; anonKey?: string }): SupabaseClient` in `src/lib/supabase/client.ts`; export the app singleton from Vite environment values.
- [ ] **Step 5: Add environment template and ignore local secrets**
  - Add only variable names and placeholder values to `.env.example`; ensure `.env.local`, `.env.*.local`, and local credential files are ignored.
- [ ] **Step 6: Run focused and full checks**
  - Run: `npm run test -- --run src/lib/supabase/client.test.ts`
  - Run: `npm run typecheck && npm run build`
  - Expected: PASS.
- [ ] **Step 7: Commit**
  - Run: `git add package.json package-lock.json src/lib/supabase/client.ts src/lib/supabase/client.test.ts .env.example .gitignore && git commit -m "feat: configure Supabase browser client"`

## Task 3: Implement Auth state and protected-route behavior

**Files:**
- Create: `src/features/auth/types.ts`。
- Create: `src/features/auth/services/authService.ts`。
- Create: `src/features/auth/hooks/useAuth.ts`。
- Create: `src/features/auth/components/ProtectedRoute.tsx`。
- Create: `src/features/auth/hooks/useAuth.test.tsx`。
- Create: `src/features/auth/components/ProtectedRoute.test.tsx`。
- Modify: `src/app/App.tsx`。

**Interfaces:**
- `AuthStatus = 'loading' | 'authenticated' | 'unauthenticated'`。
- `AuthState = { status: AuthStatus; user: User | null }`。
- `authService.getSession(): Promise<Session | null>`。
- `authService.subscribe(callback): { unsubscribe(): void }`。
- `ProtectedRoute` renders a loading state during initialization, children only when authenticated, and redirects unauthenticated users to `/login`。

- [ ] **Step 1: Write Auth hook tests**
  - Cover initial loading, session restored to authenticated, no session to unauthenticated, auth state change, and unsubscribe on unmount.
- [ ] **Step 2: Run focused tests and verify failure**
  - Run: `npm run test -- --run src/features/auth/hooks/useAuth.test.tsx`
  - Expected: FAIL because the hook and service are not implemented.
- [ ] **Step 3: Implement Auth service and hook**
  - Wrap Supabase `auth.getSession()` and `auth.onAuthStateChange()`; ensure subscription cleanup occurs on unmount.
- [ ] **Step 4: Write protected-route tests**
  - Assert loading state renders without protected children; unauthenticated state redirects to `/login`; authenticated state renders protected children.
- [ ] **Step 5: Run protected-route tests and verify failure**
  - Run: `npm run test -- --run src/features/auth/components/ProtectedRoute.test.tsx`
  - Expected: FAIL until route guard behavior is implemented.
- [ ] **Step 6: Implement protected route and router**
  - Add React Router; implement public `/login`, `/auth/callback`, and protected application route. Keep the protected content hidden while Auth status is `loading`.
- [ ] **Step 7: Verify sign-out and stale-user state behavior**
  - Add tests asserting a transition to unauthenticated removes protected content and does not retain the previous user object.
- [ ] **Step 8: Run checks and commit**
  - Run: `npm run test -- --run && npm run typecheck && npm run build`
  - Commit: `git add src package.json package-lock.json && git commit -m "feat: add authenticated app routing"`

## Task 4: Add Google OAuth login, callback and logout UI

**Files:**
- Create: `src/features/auth/pages/LoginPage.tsx`。
- Create: `src/features/auth/pages/AuthCallbackPage.tsx`。
- Create: `src/features/auth/pages/LoginPage.test.tsx`。
- Create: `src/features/auth/services/authService.test.ts`。
- Modify: `src/features/auth/services/authService.ts`。
- Modify: `src/app/router.tsx`。

**Interfaces:**
- `authService.signInWithGoogle(): Promise<{ error: AuthError | null }>`。
- `authService.signOut(): Promise<{ error: AuthError | null }>`。
- Login page calls Google OAuth and shows recoverable errors; callback page reports loading/success/error; authenticated shell exposes sign-out.

- [ ] **Step 1: Write login and service tests**
  - Assert Google login calls `signInWithOAuth` with provider `google` and a callback URL; assert provider errors are surfaced; assert sign-out calls Supabase Auth signOut.
- [ ] **Step 2: Run tests and verify failure**
  - Run: `npm run test -- --run src/features/auth/pages/LoginPage.test.tsx src/features/auth/services/authService.test.ts`
  - Expected: FAIL before the functions and UI are implemented.
- [ ] **Step 3: Implement OAuth service methods**
  - Use Supabase SDK OAuth flow with the app callback URL; do not manually expose tokens or secrets to UI code.
- [ ] **Step 4: Implement login and callback states**
  - Add a clear Google sign-in action, disabled/loading state, recoverable error message, and callback loading/error state.
- [ ] **Step 5: Add sign-out control**
  - Add a minimal authenticated application shell with sign-out; on successful sign-out, Auth subscription returns the app to `/login`.
- [ ] **Step 6: Run tests and checks**
  - Run: `npm run test -- --run && npm run typecheck && npm run build`
  - Expected: PASS.
- [ ] **Step 7: Commit**
  - Run: `git add src && git commit -m "feat: add Google OAuth authentication UI"`

## Task 5: Create profiles schema and enforce RLS

**Files:**
- Create: `supabase/config.toml` (generated by Supabase CLI)。
- Create: `supabase/migrations/<timestamp>_create_profiles.sql`。
- Create: `supabase/tests/database/profiles_rls.test.sql`。
- Create: `src/lib/supabase/database.types.ts`。

**Interfaces:**
- Table: `public.profiles(id uuid primary key references auth.users(id) on delete cascade, created_at timestamptz not null default now(), updated_at timestamptz not null default now())`。
- RLS policies: authenticated users may select/update only rows where `id = auth.uid()`; insert is allowed only when `id = auth.uid()`; no anonymous access。
- Profile creation is performed by a narrowly scoped database trigger on Auth user creation or an equivalent server-controlled mechanism; clients cannot create a profile for another user。

- [ ] **Step 1: Initialize Supabase local configuration**
  - Run: `npx supabase init`
  - Expected: `supabase/config.toml` exists; existing project files remain unchanged.
- [ ] **Step 2: Write RLS database tests first**
  - Create pgTAP tests for two authenticated users and the anonymous role: user A can read/update A; user B cannot read/update A; anonymous cannot read profiles; inserting a profile with another user's ID is rejected.
- [ ] **Step 3: Start local Supabase and verify tests fail**
  - Run: `npx supabase start`
  - Run: `npx supabase test db`
  - Expected: tests fail before the migration creates the table and policies.
- [ ] **Step 4: Create the profiles migration**
  - Create profiles table, enable RLS, add owner-scoped SELECT/INSERT/UPDATE policies, and add a constrained Auth-user creation trigger if profile rows are required at signup. Do not grant broad table access.
- [ ] **Step 5: Apply migration and run database tests**
  - Run: `npx supabase db reset`
  - Run: `npx supabase test db`
  - Expected: all pgTAP assertions pass for owner, non-owner, and anonymous cases.
- [ ] **Step 6: Generate database TypeScript types**
  - Run the Supabase CLI type-generation command for the local schema and save output to `src/lib/supabase/database.types.ts`.
  - Expected: generated types include `public.profiles` and are used by the Supabase client generic.
- [ ] **Step 7: Commit**
  - Run: `git add supabase src/lib/supabase/database.types.ts && git commit -m "feat: add profiles schema with owner RLS"`

## Task 6: Document local setup, OAuth configuration and Vercel deployment

**Files:**
- Create or Modify: `README.md`。
- Modify: `.env.example`。
- Modify: `docs/superpowers/specs/2026-12-18-money-foundation-design.md` only if implementation decisions materially differ from the approved design。

**Interfaces:**
- Produces: reproducible setup steps for Node/npm, local environment variables, Supabase project, Google OAuth credentials, Vercel Preview/Production variables, and redirect URL configuration。

- [ ] **Step 1: Write README setup sections**
  - Document prerequisites, install/start/test/build commands, Supabase local workflow, required public environment variables, and migration commands.
- [ ] **Step 2: Document Google OAuth configuration**
  - Specify Google Cloud OAuth client setup, Supabase provider configuration, Supabase callback URI, allowed redirect URLs, and local/Preview/Production callback destinations.
- [ ] **Step 3: Document Vercel deployment configuration**
  - Specify GitHub connection, Vite build command, output directory `dist`, Preview/Production environment variables, and SPA route fallback behavior if required by the router.
- [ ] **Step 4: Check documentation against actual configuration**
  - Follow the documented commands from a clean checkout; correct any missing or inaccurate step.
- [ ] **Step 5: Commit**
  - Run: `git add README.md .env.example docs && git commit -m "docs: document app setup and deployment"`

## Task 7: End-to-end verification and Issue #1 acceptance

**Files:**
- Create: `docs/superpowers/plans/2026-12-18-money-foundation.md` verification notes only if needed, or record results in the GitHub Issue/PR。
- Modify: relevant tests and docs only for defects found。

**Interfaces:**
- Consumes: app shell, Supabase client, Auth routes, profiles migration and RLS policies from Tasks 1–6。

- [ ] **Step 1: Run the complete automated suite**
  - Run: `npm run test -- --run && npm run typecheck && npm run build`
  - Run: `npx supabase test db`
  - Expected: all commands pass.
- [ ] **Step 2: Verify secret hygiene**
  - Search tracked files and built frontend output for service_role key patterns and OAuth client secrets; confirm only public Supabase configuration is exposed.
- [ ] **Step 3: Perform two-user RLS acceptance test**
  - Use two independent test accounts; verify each can access only its own profile and cannot access the other's profile through direct Supabase requests.
- [ ] **Step 4: Perform Google OAuth browser acceptance test**
  - Verify sign-in, callback, page refresh/session restoration, sign-out, OAuth cancellation/error, and direct navigation to a protected route.
- [ ] **Step 5: Verify Vercel Preview and Production**
  - Deploy from the configured GitHub branch; verify environment variables, OAuth redirect URLs, SPA route refresh, and protected-route behavior.
- [ ] **Step 6: Record evidence and update Issue #1**
  - Record actual command output and manual acceptance results; do not mark any check complete unless it was run and observed.
- [ ] **Step 7: Commit final fixes**
  - Commit any verified fixes with a focused message; leave merge decisions to the user.

## Self-Review

- Spec coverage: project scaffold and maintainable boundaries (Task 1); Supabase SDK and environment safety (Task 2); Session and route protection (Task 3); Google OAuth and logout (Task 4); profiles and RLS isolation (Task 5); OAuth/Vercel setup documentation (Task 6); full acceptance and deployment verification (Task 7).
- Step granularity: each task has a failing-test or configuration verification gate before implementation and a passing check after implementation; commands are scoped to the relevant files or subsystem.
- Type consistency: Auth status and service interfaces are defined in Task 3 and reused by Tasks 4 and 7; profile ID is the Supabase Auth UUID and RLS compares it with auth.uid().
- Review Focus: all five identified failure modes are assigned explicit tests in Tasks 2–5.
- Proportion: the plan is split into seven independently reviewable tasks; no later product feature is pulled into Issue #1.

## Execution Handoff

Implementation must not begin until the user has reviewed and approved this plan. The implementation worker must use `superpowers:executing-plans` or `superpowers:subagent-driven-development` as selected by the user, follow the TDD steps, and report only tests actually executed.
