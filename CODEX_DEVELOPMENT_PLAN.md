# NPO Grant Management — 智慧經費執行與對帳 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建立可由非營利組織獨立部署的經費執行、單據登錄、受控同步、智慧對帳系統，完成合成驗收後再進入組織私有試辦。

**Architecture:** React UI + 純 TypeScript 領域邏輯 + DataStore/Drive/Sheet/AI adapters；組織自有 Apps Script、Google Sheets、Drive。先本機模擬，再驗證 Workspace 身分、主帳原子寫入與外部同步；不依賴開發者伺服器。

**Tech Stack:** TypeScript、React、Tailwind、Vitest、Playwright、GitHub Actions、Apps Script；具 legacy BIFF/OOXML 支援的審查合格解析器、PDF 文字解析、本機繁中 OCR。實際套件與版本於 M0 驗證後固定；不使用未審查依賴。

**Spec:** `PRODUCT_REQUIREMENTS.md`（PRD）及 `SYSTEM_DESIGN.md`（完整設計）。兩份與本檔同置 repository 根目錄；如既有 repo 有文件慣例，可移動但須更新連結。取代舊版規劃的 MVP 及順序；其他相容安全原則沿用。

## Global Constraints

- 首次只執行 M0；每個 milestone 先確認規格、TDD、測試、review、提交成果，經使用者確認再進入下一階段。不可直接部署。
- 先讀 repository 的 AGENTS.md / README / 分支及未提交變更；保留既有工作；若已存在程式，先提出路徑調整對照再執行。以下為空白 repo 建議路徑，不聲稱已存在。
- 繁體中文介面、新臺幣、Asia/Taipei；儲存正規化日期，缺失保持 null。Money 為安全整數分，輸入最多兩位小數；不使用浮點財務加總。
- 不建電子簽核；外部結果另登錄；AI 僅候選，預設關閉；不自動修改財務或對帳確認。
- 各組織獨立持有資料及部署，開發者不持有資料讀取權限，不設中央資料庫或遙測；禁止真實財務/個資/Drive ID/Token/Key 進 repo、CI、issue 或開發日誌。
- 只用合成資料。原始 .xlsm 僅授權組織試辦環境唯讀驗證，不執行巨集、不覆蓋來源。所有測試不能以既有錯誤快取總表作真值。
- 後端授權 fail closed；Google Sheets ACL 另驗證；拒絕跨方案讀寫。正式權限、資料夾、部署及外部 AI 呼叫必須經組織授權。
- 保留歷史、稽核、版本、requestId；不硬刪已入正式帳的支出；失敗不得靜默成功，並提供可重試/還原策略。
- 依契約設定補助規則，不宣稱核銷合法。超支需警示及有權限確認，不掩蓋已發生支出。

## Review Focus

1. 沒有日期的已確認支出不會從全年合計消失；見 M1 T03 / `undated_kept`。
2. 同額不同憑證、同 PDF 多明細、檔案版本更新與重匯不可錯誤合併或重算；見 M2 T04 / `dedup_version_and_split`。
3. 同一個核定池的兩個細項不可各自使用完整池額；見 M1 T03 / `pool_once`。
4. 舊 Excel 快取、合併格、公式與同時編輯可能使映射/同步不可靠；見 M3 T07 / `stale_conflict_formula`，不可假定 CAS。
5. 會計期間不完整、貸方沖銷及相同金額候選不能被當成漏帳或成功；見 M4 T09 / `ambiguous_and_partial_period`。

## File structure

- `src/domain/{types,money,dates,budget,expenses,execution,reconciliation}.ts`: 純領域邏輯，無外部 I/O。
- `src/application/{ports,commands,queries}.ts`、`src/application/usecases/`: 授權、命令與查詢、事務、稽核。
- `src/adapters/{memory,apps-script,documents,sheets,ai}/`: 組織端外部資料存取及測試替身。
- `src/ui/`: 依方案、預算、單據、支出、經費表、對帳、同步、設定分頁，繁體中文。
- `tests/{unit,integration,e2e}/`、`fixtures/synthetic/`: 不含真實業務資料。
- `apps-script/`: 由組織安裝的 manifest、部署指引、伺服器入口；無真實設定。
- `docs/`: 安裝、維運、驗收、版本差異、ADR 及里程碑回報；`docs/superpowers/plans/` 可放各階段細化計畫。

## 里程碑及依賴

| 里程碑 | 獨立可驗收成果 | 對應 PRD |
|---|---|---|
| M0 | 可建置的本機 mock 專案與安全邊界 | P10 |
| M1 | 方案、權限、核定池及預算計算 | P01–P02, P05 |
| M2 | 檔案/候選/支出/外部確認的免費流程 | P03–P04, P09 |
| M3 | 總表、既有格式映射、標準表及受控同步 | P05, P07–P08 |
| M4 | 會計原始帳、群組對帳、差異追蹤 | P06, P08 |
| M5 | 選用 AI 增強，免費模式不受影響 | P1 AI |
| M6 | 撥款、孳息、預留、賸餘款、月結與跨年 | P1 |
| M7 | 實機授權、可靠性與私有案例驗收 | P10, AC01–AC12 |

各 M 有獨立驗收、合成 fixture 及 review gate；不得將 M1 至 M7 一次執行。先實作 M0；實機 Google 服務與 OCR 依賴有不確定性，M0 應先做相容性驗證方案、M1 可做經授權的隔離測試，但不把正式資料接入。若能力不足，維持 mock 並記 blocker。M0 結束前須提出隔離驗證腳本與測試帳號需求；M1 結束前若有授權測試環境，先驗證使用者身分、Apps Script bundle、Sheets 原子批次與 ACL，再繼續選定架構。無測試環境則以 mock 推進，但在實機驗證前不可宣稱該架構可正式部署。

### 共通每項 task 步驟

對每個測試案例寫可執行 Vitest / Playwright 測試，使用以下列出的精確輸入與預期。先跑紅燈，確認因尚無功能而失敗（不是環境錯誤），最小實作後跑綠燈，再執行 `npm run typecheck && npm run lint && npm test && npm run build`。首次 M0 初始化前尚無測試 runner，先建立最小 runner 再完成紅綠循環。僅提交本 task 變更；不推送、不部署，除非收到明確指示。若既有 repo 指令不同，先核對並記錄替代命令。每階段結束執行對應 E2E、列出驗收證據與未測項目，等待確認。

---
### M0 / T01｜專案初始化、開發規範、測試及 CI

**Files（預計建立／修改）:** `AGENTS.md`, `README.md`, `package.json`, `tsconfig.json`, `vite.config.ts`, `vitest.config.ts`, `playwright.config.ts`, `.gitignore`, `.github/workflows/ci.yml`, `src/ui/App.tsx`, `tests/unit/bootstrap.test.ts`。

**Interfaces:** 無；產生 `npm run dev`, `npm test`, `npm run typecheck`, `npm run lint`, `npm run build`, `npm run test:e2e`；App 顯示繁中系統名稱及模擬模式。

- [ ] **Step 1 — Write failing tests:** 在 `tests/unit/bootstrap.test.ts` 寫下列測試（名稱與斷言必須一致）：`mock_default`: 空白環境無外部設定可建置，啟動顯示「模擬資料」；`no_secrets`: CI 掃描 fixture 無真實 Drive ID、憑證或 API key；`no_network`: mock 測試阻擋非本機網路。
- [ ] **Step 2 — Red:** `npx vitest run tests/unit/bootstrap.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 建立 TypeScript/React shell、測試與 CI、lockfile、合成 fixture 規約；README 列出原始工作簿不上傳及禁止部署。AGENTS.md 固定後續財務 TDD、安全界線、技能使用和報告格式。M0 同時記錄 Apps Script bundle/身分、OCR 資產及 BIFF 解析器待驗證方案。
- [ ] **Step 4 — Green:** `npx vitest run tests/unit/bootstrap.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t01: 專案初始化、開發規範、測試及 CI"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** AC10（mock 基線）。

### M1 / T02｜資料模型、授權、事務與重試

**Files（預計建立／修改）:** `src/domain/types.ts`, `src/application/ports.ts`, `src/application/commands.ts`, `src/adapters/memory/store.ts`, `src/application/usecases/projects.ts`, `tests/integration/store.test.ts`。

**Interfaces:** `Money`, `Actor`, `Command<T>`, `Result<T>`, `DataStore.read(scope)`, `DataStore.commit(command, changes)`, `handleCommand(command)` 如 SYSTEM_DESIGN 2.1；新增方案、成員、經費階層。

- [ ] **Step 1 — Write failing tests:** 在 `tests/integration/store.test.ts` 寫下列測試（名稱與斷言必須一致）：`forbidden_scope`: 只授權 A 的承辦讀寫 B 回 FORBIDDEN；`empty_identity`: 空身分 UNAUTHENTICATED；`same_request`: 重送相同 requestId+payload 回原結果且只一筆稽核；`stale_version`: 舊版本 CONFLICT；`tree_cycle`: 循環 INVALID。
- [ ] **Step 2 — Red:** `npx vitest run tests/integration/store.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 建立 schema、記憶體原子提交、後端能力檢查、稽核與版本。任一跨方案分攤需所有範圍授權。輸出不含未授權財務欄位。
- [ ] **Step 4 — Green:** `npx vitest run tests/integration/store.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t02: 資料模型、授權、事務與重試"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P01 P10 AC10。

### M1 / T03｜預算版本、核定池、日期與金額規則

**Files（預計建立／修改）:** `src/domain/money.ts`, `src/domain/dates.ts`, `src/domain/budget.ts`, `src/domain/execution.ts`, `src/application/usecases/budgets.ts`, `src/ui/BudgetPage.tsx`, `tests/unit/budget.test.ts`。

**Interfaces:** `parseMoney(text:string): Money`; `deriveReportMonth(expenseDate, originalMonth): string|null`; `effectiveBudget(version, changes): BudgetView`; `summarizeExecution(view, allocations, reservations): ExecutionView`（型別於 types.ts）。

- [ ] **Step 1 — Write failing tests:** 在 `tests/unit/budget.test.ts` 寫下列測試（名稱與斷言必須一致）：`pool_once`: 核定池 1500000 分，兩成員各支出 800000 分，池餘 -100000 分；`undated_kept`: 已確認 10000 分無日期月份，總額 10000，未歸月 10000；`month_only`: 月份 2026-03，支出日 null；`unapproved_adjustment`: 未核准調整不計；`zero_budget`: 執行率 null。
- [ ] **Step 2 — Red:** `npx vitest run tests/unit/budget.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 依申請/核定口徑計算；核定來源及池合計檢核，不拆分未知配額。Money 為分；日期衝突列待確認，不擅造。提供預算樹、核定池及外部調整記錄 UI。
- [ ] **Step 4 — Green:** `npx vitest run tests/unit/budget.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t03: 預算版本、核定池、日期與金額規則"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P02 P05 AC02 AC04 AC05 AC12。

### M2 / T04｜檔案讀取、單據來源與候選去重

**Files（預計建立／修改）:** `src/adapters/documents/parseOffice.ts`, `src/adapters/documents/parsePdf.ts`, `src/adapters/documents/localOcr.ts`, `src/adapters/documents/driveScanner.ts`, `src/application/usecases/documents.ts`, `src/ui/DocumentsPage.tsx`, `tests/integration/documents.test.ts`。

**Interfaces:** `parseDocument(input: DocumentInput): Promise<ParsedDocument>`；`stageDocument(meta, parsed): Result<StagedBatch>`；產生含 docVersionId、stableCandidateKey、page/row、原文及候選資料的結果。

- [ ] **Step 1 — Write failing tests:** 在 `tests/integration/documents.test.ts` 寫下列測試（名稱與斷言必須一致）：`dedup_version_and_split`: 合成 PDF 含 450000 與 3000 分，產生 2 候選；同 ID/version 重匯仍 2；新版本列待複核；不同文件同額不自動合併。`xls_no_macro`: .xls/.xlsm 解析不執行腳本/外部連結；`ocr_failure`: 失敗可手填；`oversize`: 超限停讀。
- [ ] **Step 2 — Red:** `npx vitest run tests/integration/documents.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 先以合成 .xls/.xlsx/.xlsm/CSV、文字 PDF、掃描圖測試；只允許授權 Drive scope、限批次與大小；OCR 採本機或組織自管，不預設第三方傳輸。人工確認候選，不直接審核。
- [ ] **Step 4 — Green:** `npx vitest run tests/integration/documents.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t04: 檔案讀取、單據來源與候選去重"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P03 P09 AC01 AC03 AC09。

### M2 / T05｜支出分攤、分類、外部審核紀錄

**Files（預計建立／修改）:** `src/domain/expenses.ts`, `src/application/usecases/expenses.ts`, `src/application/usecases/classification.ts`, `src/ui/ExpensesPage.tsx`, `tests/unit/expenses.test.ts`。

**Interfaces:** `validateAllocations(gross:Money, rows:ExpenseAllocation[]): Result<void>`；`recordExternalReview(actor, command): Result<Expense>`；`suggestCategory(candidate,rules): CategorySuggestion[]`。

- [ ] **Step 1 — Write failing tests:** 在 `tests/unit/expenses.test.ts` 寫下列測試（名稱與斷言必須一致）：`pending_to_confirmed`: 預算 100000000 分、已確認 60000000、待審核 8000000；剩餘 40000000、可用 32000000；確認後已確認 68000000、pending 0、可用 32000000；`allocation_sum`: gross 350000、分攤 300000+50000 通過，差 1 分拒絕；`return_release`: 退回釋放；`ai_cannot_confirm`: AI/未授權人員不可改審核結果。
- [ ] **Step 2 — Red:** `npx vitest run tests/unit/expenses.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 規則建議、資料確認及外部審核狀態獨立；同筆多證據、多科目/來源/方案分攤；確認外部結果須有 actor/ref/時間；付款核銷狀態不重算。已確認更正保留原紀錄/沖銷。
- [ ] **Step 4 — Green:** `npx vitest run tests/unit/expenses.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t05: 支出分攤、分類、外部審核紀錄"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P04 P09 AC03 AC04 AC12。

### M3 / T06｜經費執行視圖、跨月檢核與標準模板

**Files（預計建立／修改）:** `src/application/queries.ts`, `src/adapters/sheets/template.ts`, `src/ui/ExecutionPage.tsx`, `src/ui/ReportsPage.tsx`, `tests/unit/execution.test.ts`。

**Interfaces:** `buildExecutionReport(scope, budgetVersionId, asOf): ExecutionReport`；`buildTemplate(report, mapping): SheetWritePlan`；總額、各科目、月份、季度、未歸月與核定對照。

- [ ] **Step 1 — Write failing tests:** 在 `tests/unit/execution.test.ts` 寫下列測試（名稱與斷言必須一致）：`totals_reconcile`: 合成 12 月總額 6100000 分、未歸月 7100000 分，總 13200000（合成案例）；`no_double_count`: 同筆分攤在總表只計一次；`missing_sources`: 未提供憑證顯示未完整，不把無資料當零支出；`formula_injection`: 摘要 =HYPERLINK... 以文字呈現。
- [ ] **Step 2 — Red:** `npx vitest run tests/unit/execution.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 生成標準分頁與管理帳快照；獨立計算再比對輸出，總表公式或呈現值不得漏未歸月。顯示申請/核定分開及資料截至時間。依範圍授權匯出。
- [ ] **Step 4 — Green:** `npx vitest run tests/unit/execution.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t06: 經費執行視圖、跨月檢核與標準模板"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P05 P07 P08 AC05 AC11。

### M3 / T07｜舊表映射、預覽與受控雙向同步

**Files（預計建立／修改）:** `src/adapters/sheets/mapping.ts`, `src/adapters/sheets/sync.ts`, `src/adapters/sheets/outbox.ts`, `src/application/usecases/sync.ts`, `src/ui/SheetMappingPage.tsx`, `src/ui/SyncPage.tsx`, `tests/integration/sync.test.ts`。

**Interfaces:** `inspectWorkbook(input): WorkbookStructure`；`diffSheet(base,current,remote): SyncProposal[]`；`confirmSync(actor,proposal,expectedVersion,remoteHash): Result<SyncJob>`；`deliverOutbox(job): SyncResult`。

- [ ] **Step 1 — Write failing tests:** 在 `tests/integration/sync.test.ts` 寫下列測試（名稱與斷言必須一致）：`stale_conflict_formula`: base 金額 350000、主帳 360000、遠端 385000 -> CONFLICT；公式異動僅警示；`reorder`: stable ID 重排不新增；`delete`: 遠端刪列不刪主帳；`no_exclusive_window`: 未保護自由編輯目標時不覆蓋；`retry_partial`: 外部寫入失敗仍 SYNC_PENDING，可重試不重記帳。
- [ ] **Step 2 — Red:** `npx vitest run tests/integration/sync.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 以 32 分頁合成活頁簿覆蓋 22 細項及非連續欄位；既有 XLSM 僅唯讀，映射及匯入先預覽、備份。主帳、同步基準、遠端三方比較；已對帳支出變更標 STALE。外部寫入非跨服務原子，不保證任意同時編輯安全；採受控區域/時間，否則只輸出提案。
- [ ] **Step 4 — Green:** `npx vitest run tests/integration/sync.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t07: 舊表映射、預覽與受控雙向同步"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P07 P08 AC01 AC08 AC11。

### M4 / T08｜會計原始資料匯入與期間版本管理

**Files（預計建立／修改）:** `src/adapters/documents/parseAccounting.ts`, `src/application/usecases/accounting.ts`, `src/ui/AccountingImportPage.tsx`, `tests/integration/accounting.test.ts`。

**Interfaces:** `parseAccounting(input,mapping): AccountingImportPreview`；`importAccounting(actor,command): Result<AccountingBatch>`；`netExpense(debit:Money,credit:Money):Money`。

- [ ] **Step 1 — Write failing tests:** 在 `tests/integration/accounting.test.ts` 寫下列測試（名稱與斷言必須一致）：`net`: 借 500000、貸 100000 -> 400000；`document_date_only`: postingDate null；`overlapping_batch`: 來源列重疊先提示，不重算；`original_rows`: 原始欄值及列號保留；`wrong_project`: 未授權專案拒絕。
- [ ] **Step 2 — Red:** `npx vitest run tests/integration/accounting.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 支援 Excel 舊 .xls、xlsx、xlsm、CSV/Sheets；保存原始列、傳票、來源、期間及版本。更新批次需確認取代/重疊；不寫正式支出。
- [ ] **Step 4 — Green:** `npx vitest run tests/integration/accounting.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t08: 會計原始資料匯入與期間版本管理"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P06 AC06 AC07。

### M4 / T09｜群組配對、差異處理、歷史對帳

**Files（預計建立／修改）:** `src/domain/reconciliation.ts`, `src/application/usecases/reconciliation.ts`, `src/ui/ReconcilePage.tsx`, `tests/unit/reconciliation.test.ts`。

**Interfaces:** `proposeMatches(expenses, accountingRows,scope): MatchCandidate[]`；`confirmGroup(actor,command): Result<MatchGroup>`；`invalidateMatches(change): MatchGroup[]`。

- [ ] **Step 1 — Write failing tests:** 在 `tests/unit/reconciliation.test.ts` 寫下列測試（名稱與斷言必須一致）：`group_1n`: 系統 453000、會計 450000+3000 -> 差 0；`group_n1`: 100000+200000 對 300000；`group_nn`: 2 對 2 同額仍候選直到確認；`exclusive_members`: 同一列第二活躍群組 INVALID；`ambiguous_and_partial_period`: 同額兩候選不自動 MATCHED、未提供單據不是漏帳；`stale`: 修改摘要/金額/日期/來源標 STALE；`credit`: 貸方沖銷保留。
- [ ] **Step 2 — Red:** `npx vitest run tests/unit/reconciliation.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 確定性配對按證據、期間、科目與限候選數；群組確認需權限和理由，差額定義會計−系統；報表分列掃描總額/確認補助額。可選跨期追蹤；顯示原始列、證據、差異、處理人。
- [ ] **Step 4 — Green:** `npx vitest run tests/unit/reconciliation.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t09: 群組配對、差異處理、歷史對帳"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P06 P08 AC06 AC07 AC08。

### M5 / T10｜選用 AI 增強與成本防護

**Files（預計建立／修改）:** `src/adapters/ai/provider.ts`, `src/adapters/ai/policy.ts`, `src/application/usecases/ai.ts`, `src/ui/AISettingsPage.tsx`, `tests/integration/ai.test.ts`。

**Interfaces:** `suggestWithAI(candidate,approvedFields,limits): Promise<Result<AISuggestion>>`；`AIProvider.suggest(request):Promise<unknown>`；無 API Key 預設 disabled。

- [ ] **Step 1 — Write failing tests:** 在 `tests/integration/ai.test.ts` 寫下列測試（名稱與斷言必須一致）：`disabled`: AI 關閉時 provider 呼叫 0 次；`missing_key`: 使用規則候選；`redacted`: 未允許欄位不出網；`quota`: 超預算拒絕呼叫、免費模式可用；`malformed`: 非 schema 回應不入帳；`prompt_injection`: 文件內指令當資料，不觸發命令。
- [ ] **Step 2 — Red:** `npx vitest run tests/integration/ai.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 以 fake provider 開發，不呼叫外部；依管理者選用的供應商實測授權、模型、費率與傳送資料，key 僅組織後端保管。AI 無權提交管理帳或對帳結果。
- [ ] **Step 4 — Green:** `npx vitest run tests/integration/ai.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t10: 選用 AI 增強與成本防護"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P1 AI AC09。

### M6 / T11｜預留、撥款、孳息、賸餘款與月結

**Files（預計建立／修改）:** `src/domain/advancedFunding.ts`, `src/application/usecases/funding.ts`, `src/application/usecases/snapshots.ts`, `src/ui/FundingPage.tsx`, `tests/unit/advancedFunding.test.ts`。

**Interfaces:** `activeReservationAmount(rows): Money`；`snapshotReport(scope, asOf): ReportSnapshot`；`cloneStructure(project,newYear): ProjectDraft`。

- [ ] **Step 1 — Write failing tests:** 在 `tests/unit/advancedFunding.test.ts` 寫下列測試（名稱與斷言必須一致）：`reservation_transition`: 預留 12000000 轉待審核後不重算；`interest`: 50000 分孳息不增加支出；`return_funds`: 賸餘款紀錄不當作費用；`snapshot`: 後續修正不覆蓋已封存版本；`clone`: 不複製歷史支出/單據/Key/會計明細。
- [ ] **Step 2 — Red:** `npx vitest run tests/unit/advancedFunding.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 進階項目以配置化補助條件、來源、日期與證據；不擅設繳回門檻。報表輸出 XLSX/CSV、月結快照及稽核，封存與重啟記錄。
- [ ] **Step 4 — Green:** `npx vitest run tests/unit/advancedFunding.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t11: 預留、撥款、孳息、賸餘款與月結"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P1 AC12。

### M7 / T12｜Google 實機 adapter、安裝、身分及備份

**Files（預計建立／修改）:** `src/adapters/apps-script/store.ts`, `src/adapters/apps-script/identity.ts`, `src/adapters/apps-script/drive.ts`, `apps-script/appsscript.json`, `apps-script/Code.ts`, `docs/INSTALL.md`, `docs/OPERATIONS.md`, `tests/integration/appsScriptContract.test.ts`。

**Interfaces:** `DataStore` 正式 adapter；`getActorFromSession(): Result<Actor>`；`commit(command,changes)`；`backup.create/restore`；前端 google.script.run 適配。

- [ ] **Step 1 — Write failing tests:** 在 `tests/integration/appsScriptContract.test.ts` 寫下列測試（名稱與斷言必須一致）：`identity_blank`: fail closed；`same_workbook_atomic`: 支出、分攤、稽核、request/outbox 同批，失敗無半筆；`unauthorized_file`: 拒絕任意 ID；`quota_resume`: 續傳不重複；`restore`: 合成備份復原後資料數及合計一致。
- [ ] **Step 2 — Red:** `npx vitest run tests/integration/appsScriptContract.test.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 以 contract fake 先紅綠；經組織明確許可，建立私有測試部署，驗證 Workspace 身分、ACL、最小 scope、同一本原子批次寫入與配額。不得把測試 mock 當真實 Google 驗證。若身分辨識失敗，停止導入、記錄替代部署方案。
- [ ] **Step 4 — Green:** `npx vitest run tests/integration/appsScriptContract.test.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t12: Google 實機 adapter、安裝、身分及備份"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** P10 AC10。

### M7 / T13｜端到端驗收、私有案例驗證及發布門檻

**Files（預計建立／修改）:** `tests/e2e/grant-flow.spec.ts`, `tests/e2e/permissions.spec.ts`, `fixtures/synthetic/`, `docs/ACCEPTANCE.md`, `docs/RELEASE_CHECKLIST.md`。

**Interfaces:** 完整 UI 流程：方案 → 單據 → 待審核 → 外部確認 → 經費表 → 會計匯入 → 群組對帳 → 同步異動 → 報表。

- [ ] **Step 1 — Write failing tests:** 在 `tests/e2e/grant-flow.spec.ts` 寫下列測試（名稱與斷言必須一致）：`full_flow`: 4,530 元兩筆支出、兩來源、對帳配對，不重算；`unauth`: 未授權 API/匯出/報表無外洩；`roundtrip`: 32 分頁映射、公式保護、年度合計及未歸月一致；`no_ai_flow`: 全程不需 API key；`original_hash`: 授權私有試辦前後原 XLSM 雜湊相同。
- [ ] **Step 2 — Red:** `npx playwright test tests/e2e/grant-flow.spec.ts`。預期功能缺失造成指定測試 FAIL；若測試工具尚未安裝，先完成 M0 runner，勿以環境錯誤當 red。
- [ ] **Step 3 — Implement:** 合成 fixture 與 AC01–AC12 逐項驗收；原檔僅組織私有測試，核對真實欄位、有效預算版本、筆數、未歸月、會計批次與群組，記差異不複製錯誤值。OCR 準確率、Google 配額、同步競態、備份還原、稽核與 ACL 未驗證均阻擋正式發布。
- [ ] **Step 4 — Green:** `npx playwright test tests/e2e/grant-flow.spec.ts`；預期指定測試全部 PASS；再跑全套 typecheck/lint/test/build，記錄實際結果。
- [ ] **Step 5 — Review and commit:** 檢查本 task diff、規格、安全與測試；僅 stage 本 task 相關檔案，`git commit -m "t13: 端到端驗收、私有案例驗證及發布門檻"`。若 Git 尚未初始化，先依使用者指定 repo 初始化；不 push 或部署。

**驗收對應：** AC01–AC12。

## 每一里程碑停止條件

- 本 milestone 的 task 均有實際 red/green 證據，CI/建置/型別檢查通過；報告測試數、失敗及未驗證項目，不聲稱 mock 代表真實環境。
- 與規格不一致須記錄理由、提出變更、取得確認；不為了過測試而更改預期。CI 禁止真實資料、秘密或非必要網路。不得以成功測試推論正式核銷合規。
- 若涉及 Google Workspace、OCR/AI、既有表映射，記錄可用性/效能/配額驗證方式；未授權正式環境不進行真實服務存取。
- 回報：變更摘要、檔案、決策、測試命令與實際輸出、風險、下一 milestone 計畫；等待使用者明確指示。

## 規格覆蓋及交付檢核

| 規格 | 實作任務 |
|---|---|
| P01/P02、AC02/AC12 | T02、T03、T05 |
| P03/P04/P09、AC03/AC04/AC09 | T04、T05、T10 |
| P05/P07/P08、AC01/AC05/AC08/AC11 | T03、T06、T07、T09 |
| P06、AC06/AC07 | T08、T09 |
| P1 | T10、T11 |
| P10、AC10、全體 AC | T01、T02、T12、T13 |

M0 前核對技術版本；實際使用組織未確認前僅用 mock。設計者已自查上述覆蓋及命名，但無獨立 subagent review，也未執行任何產品測試。每個 milestone 開始前可依實際 repo 將 task 再拆成更小的 PR，保留相同驗收與安全門檻。原始方案文件與私有參考活頁簿不隨此計畫提交。

## 首次交付 Codex 的指令

請閱讀 repository 根目錄的 PRODUCT_REQUIREMENTS.md、SYSTEM_DESIGN.md、CODEX_DEVELOPMENT_PLAN.md，以本版規格取代舊版規劃；先檢查現況與 AGENTS.md。只執行 M0（T01），先整理檔案結構和相容性風險，建立本機 mock、TDD、CI、開發規範及合成 fixture 原則，不連正式 Drive、Google Sheets 或 AI API，不部署。每項成功以實際測試證據為準，完成後回報並停止，等我確認後再進 M1。
