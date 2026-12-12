# 補助方案管理系統｜系統設計

V2.0｜2026-12-12｜與 `PRODUCT_REQUIREMENTS.md` 配套；第一版聚焦智慧經費執行與對帳。這是設計而非已驗證實作。

## 1. 架構選擇與取捨

曾考慮：直接操作既有試算表（易上手但無一致資料/去重/配對保障）；完全標準化網頁單向輸出（易維護但改變同仁習慣）；統一管理帳 + 既有及標準表 + 受控雙向同步（較複雜，但符合已確認 C）。選擇第三種。AI 採規則優先、選用外部 AI；外部既有簽核只登錄結果。

建議技術（設計者選擇，實機驗證後確定）：React + TypeScript + Tailwind；組織自有 Apps Script HTML Service 及 Google Sheets/Drive API；單一組織一套部署；Vitest + Playwright + GitHub Actions；固定套件版本及 lockfile。先以本機 fake adapter 跑完整流程，再連接組織測試環境。Apps Script UI bundle 需符合執行環境，使用 `google.script.run` 適配層；不可依賴跨網域任意 CORS 或把 OAuth token 暴露給前端。

```
使用者瀏覽器 (UI / 可選本機 OCR / Office 檔解析)
  -> 組織自有 Apps Script 後端 (身分、授權、命令、稽核)
      -> 私有主資料活頁簿 (唯一正式管理帳)
      -> 組織授權 Drive 資料夾 (原始檔/備份/匯出)
      -> 各方案報表活頁簿 (標準或映射，受控同步)
      -> 選用 AI 供應商 (組織授權後最少資料，預設關閉)
開發者 GitHub 僅有程式、文件及合成測試資料，不連正式組織資料。
```

### 限制與安全界線
- 同一 Workspace 網域、單一組織先行；若後端無法可靠辨識實際登入者、身分為空、外網域或停權，拒絕請求。部署者身分不能當成操作者。以組織管理者控制部署，不共用開發者雲端服務。身分/部署組合須測試，失敗時停止實機資料接入，評估組織自行部署的替代後端。
- 主資料活頁簿只給組織必要管理員，不給一般操作員直接寫入。報表按方案可見範圍獨立；Google Sheet 的編輯權不是應用程式角色隔離，分享 ACL 由組織控制。不得自動變更檔案分享，不使用公開連結。
- 文件來源 ID 僅存於組織；讀取授權資料夾內檔案並驗證對應方案，不能任意以 fileId 越權讀取。掃描限批次、游標、大小、時間配額，錯誤重試可控。
- 財務資料與附件可能含個資：最小欄位、最小權限、無遙測、無第三方 CDN 自動傳輸。禁止把真實資料、Key、Token、連結及帳號提交 repo、CI log 或公共 issue。
- AI key 僅後端組織控制的 secret 儲存（如 Script Properties，部署管理/腳本編輯者可讀，故限可信管理者），不送到瀏覽器、不存試算表、不輸出記錄。AI 開啟須管理者確認供應商、傳送內容、保留規則、上限；不預設送完整憑證，遮蔽敏感欄位。AI 只回候選，無寫入權；不把文件中的文字當命令。供應商與費率在開發時驗證，不保證免費。
- 不執行 VBA、外部連結、嵌入腳本、公式內容或文件中的指令；防止公式注入（資料欄以 literal/RAW 寫入，CSV 文字值須防注入）、XSS、檔案炸彈、超大檔與路徑逃逸。只使用可審查的依賴及合成測試。

## 2. 正式資料模型

所有資料表以不可變 UUID 作主鍵，不用列號當識別碼；有 `createdAt,updatedAt,createdBy,updatedBy,version`；日期/月份均字串 ISO，時間戳 UTC，顯示 Asia/Taipei。金額以新臺幣最小單位（分）整數 `Money = number`，必須 `Number.isSafeInteger`；輸入 2 位小數，禁止浮點加總；不允許越界。金額欄位不明為 null，不是 0。資料列禁止硬刪除，採狀態或沖銷。主表以 schemaVersion 管控，升級先備份、dry run。

| 工作表／實體 | 核心欄位（除共通欄位） | 關聯與約束 |
|---|---|---|
| Settings / Users / ProjectMembers | orgId, schemaVersion；userId,email,role,active；projectId,userId,capabilities | 唯一組織；角色與方案能力交集 |
| Projects / Subprojects / Categories | projectId,year,title,startDate,endDate,status；subprojectId,parentId；categoryId,code,parentId,subprojectId | 自訂階層，禁止循環，無子計畫允許；代碼在方案唯一 |
| Funders / FundingSources | funderId,title；sourceId,projectId,type,label | 補助/自籌等，不自行猜來源 |
| BudgetVersions | versionId,projectId,kind(APPLICATION/APPROVED),status,effectiveDate,sourceDocumentId | 草案/生效/取代；核定版本單一有效版本 |
| BudgetLines | budgetLineId,versionId,categoryId,sourceId,amount | 申請細項可按來源；核定非合併項可用單成員池 |
| BudgetPools / PoolMembers / PoolSources | poolId,versionId,amount,label；poolId,categoryId；poolId,sourceId,amount | 共用上限只算一次；每個核定細項對應單池，待確認時阻擋核定池正式歸屬；來源合計須等於池額或顯示未分配 |
| BudgetChanges / BudgetChangeLines | changeId,versionId,status,externalApprovalRef,date；targetType,targetId,sourceId,delta | 僅外部核准/生效調整納入；守恆與核准依據；可記追加/減列理由 |
| Documents / DocumentVersions | documentId,projectId,driveFileId,kind；docVersionId,sha256,modifiedTime,mimeType,scanState | 版本保存；同一內容雜湊為重複候選，不等於同一支出 |
| ImportBatches / ImportRows | batchId,projectId,sourceType,sourceVersionId,periodStart,periodEnd,status；rowId,batchId,sheetName,rowNo,page,raw,parsed,issue | 來源不可變、可重試；單據原文與標準值分離，限必要欄位 |
| Expenses | expenseId,projectId,claimNo,description,expenseDate,claimDate,reportMonth,dateBasis,gross,quantity,unitPrice,dataState,reviewState,paymentState,settlementState,adjustsExpenseId | dataState=NEEDS_REVIEW/VERIFIED；reviewState=DRAFT/PENDING/CONFIRMED/RETURNED/CANCELLED；付款/核銷與審核分離 |
| ExpenseEvidence | expenseId,docVersionId,page,sourceRowId,role | 多對多，來源位置可追查 |
| ExpenseAllocations | allocationId,expenseId,projectId,categoryId,sourceId,amount,allocationBasis | 整筆分攤跨方案可用；先有所有涉及方案的操作權限；分攤等於 gross；未知先待確認，不得正式認列 |
| ExternalReviewEvents | reviewEventId,expenseId,result,externalRef,recordedBy,recordedAt,externalDate,reason | 只記已在外部發生的結果；權限/理由/證據；不得由 AI 或表格直接改狀態 |
| AccountingBatches / AccountingRows | accountingBatchId,projectId,sourceVersionId,periodStart,periodEnd,supersedesId；accountingRowId,batchId,rawRow,documentDate,postingDate,voucherNo,accountCode,departmentCode,projectCode,summary,debit,credit | 保留原始列、會計淨額=debit-credit；未提供正式入帳日則 null；重匯/重疊期間不得重複納入活躍批次 |
| ReconciliationRuns / MatchGroups / MatchMembers | runId,projectId,period,activeBatchIds,asOf；groupId,runId,status,reason,difference,reviewedBy,reviewedAt；groupId,side,expenseId/ accountingRowId,allocationScope,versionSnapshot | 原始掃描支出與補助認列分開；同一範圍每列只在一個活躍群組；分攤比對使用限定來源/方案並保持分攤總額守恆 |
| Issues | issueId,kind,entityId,status,owner,dueDate,reason,resolution | 候選、差異、缺漏、超支、同步衝突均可追蹤 |
| SheetMappings / SyncSnapshots / SyncChanges / SyncOutbox | mappingId,projectId,spreadsheetId,sheetId,headerRow,startRow,keyField,allowedFields,protectedRanges,formatVersion；snapshotId,entityId,version,fieldHash,remoteHash；changeId,baseVersion,remoteHash,diff,status；jobId,requestId,status,attempts | 主帳→輸出；遠端→提案；保留原值/新值/版本，三方比對，寫入前檢核 |
| ClassificationRules / AISettings | ruleId,projectId,pattern,categoryId,sourceId,priority,active；enabled,provider,model,maxRequests,maxCost,approvedFields | 無 secret；規則衝突列待確認，不自行確定 |
| Reservations / FundingReceipts / InterestEntries / ReturnEntries | reservationId,projectId,poolId,sourceId,amount,status,linkedExpenseId；receiptId/sourceId/amount/date；entryId/sourceId/amount/date/evidence/status | P1；預留轉請款後不重算；撥款、利息、賸餘款不當作支出；依規則追蹤 |
| ReportSnapshots / AuditLog / RequestLog / Migrations | snapshotId,scope,asOf,budgetVersionId,period,hash；eventId,actor,action,entity,before,after,reason,at；requestId,commandHash,result；migrationId,from,to,status | 稽核與主帳同批寫入；重試同 requestId 回原結果，不同內容拒絕；備份與還原紀錄 |

### 2.1 共用資料介面（規劃簽名）

`Money` 為整數分；`EntityId` 為 UUID；`DateOnly = string | null`；`Month = string | null`。`Actor` 包含已驗證 userId、orgId、角色；`Command<T>` 包含 `requestId, expectedVersion, payload: T`（建立可無版本）；`Result<T> = {ok:true,value:T} | {ok:false,code:string,details?:unknown}`。`DataStore.read(scope)`、`DataStore.commit(command, changes)` 由介面適配，測試使用 in-memory 實作。正式 API `handleCommand(command)` 必須先驗證身分與權限；前端 actor 欄位不可信。錯誤代碼：UNAUTHENTICATED, FORBIDDEN, INVALID, CONFLICT, DUPLICATE_REQUEST, QUOTA, SYNC_PENDING, NOT_FOUND。

## 3. 核心計算與規則

- 申請細項表以選定申請版本及其已核准調整為口徑；核定池表以核定版本及已核准調整為口徑。兩者不是可相加的兩份預算。合併核定池不可平分或臆造細項額；顯示細項實支及池剩餘。來源未分配另顯示。
- 支出候選（資料未確認）不得變成已確認支出。審核待審核 PENDING 占用；VERIFIED + CONFIRMED 才計入已確認。RETURNED/CANCELLED 不占用；原始支出已確認不可直接取消，使用有來源的修正/沖銷事件及必要外部審核證據。確認與外部付款/核銷均可分離。
- `budget = effectiveApprovedAmount + approvedDeltas`；`confirmed = sum(eligible signed allocations where VERIFIED + CONFIRMED)`；`pending = sum(eligible signed allocations where VERIFIED + PENDING)`；`reserved = active not-yet-linked reservations`；`remaining = budget - confirmed`；`available = budget - confirmed - pending - reserved`；`executionRate = confirmed/budget`（零預算 null 並警示）；`usageRate = (confirmed+pending+reserved)/budget`。負餘額不截斷。退款或沖銷的淨額/已確認支出皆須有來源與狀態，未確認負數不增加可用額。允許記錄實際超支，但不得因預算超支隱藏事實，外部審核結果仍可追蹤；送審前警示、具權限者記理由，非自動核銷合規。
- 日期規則：原始民國/西元保留；`expenseDate` 有效時歸入其月份，若無確切日但原單明確月份則 `reportMonth`；兩者皆缺時 null，仍入全年總額的待歸月；矛盾需人確認。不得以匯入日、會計單據日或請款日臆造支出日。月/季統計需註明基準、跨年及未歸月；年度總額等於 12 月合計 + 未歸月（跨年度另列，不靜默漏計）。
- 支出每筆原始 gross 與政府補助部分分開；資金分攤、科目與來源確認後才能正式認列。跨方案分攤不因報表展開倍增。數量×單價和總額不一致時列候選，不自動改金額。

## 4. 檔案讀取與智慧辨識

管線：掃描授權資料夾（游標/分頁/手動觸發）→ 讀取檔案 metadata 與允許內容 → 保存版本/雜湊 → 格式解析 → 產生候選及來源頁/列 → 規則建議 → 人工確認 → 寫入管理帳。無法解析保留失敗原因，手動輸入可繼續。匯入不能自行完成審核。

- Excel .xls/.xlsx/.xlsm、CSV、Google Sheets：使用可審核支援 legacy BIFF 及 OOXML 的解析器；檔案解析不執行宏/公式，保留快取值與公式標記，檔案原樣封存，必要時人工轉檔；不承諾所有 Excel 格式完全相容。會計舊 .xls 為重要驗收格式。
- PDF 文字層優先；掃描圖像使用瀏覽器本機 OCR（需驗證繁體中文與數字辨識，離線資產組織持有），辨識失敗可人工輸入；不預設送第三方。PDF 多頁逐頁追溯；限制檔案大小、頁數、解析時間，提供分批處理。
- 檔案同 ID 同版本已處理則跳過；相同 hash 不同檔名提示候選；更新版本不得直接新增正式支出。請款單、發票、核銷單可能同筆；一檔拆多筆時各候選來源子索引穩定。不同單據同額不是重複證明。
- 分類：優先使用組織模板、代碼、人工確認規則，再用選用 AI。規則修改只影響未確認候選，不回溯改正式帳。保存分類依據與建議信心；不確定標為待確認。AI 僅傳授權欄位，回應驗證 schema、來源定位、數字限制；API 預算/用量上限，失敗切回免費流程。

## 5. 對帳設計

會計匯入與管理帳隔離。保存原始列 A:I 類資料、轉換日期、原始列號與批次；借貸淨額=借方−貸方。未取得正式入帳日不可推論；每批起訖/來源/範圍及資料完整性顯示。重複或重疊匯入以穩定來源列及版本識別；選擇取代批次須人工確認，保留舊批次與對帳快照。

配對步驟：明確傳票/單據/日期/專案/摘要/金額證據 → 同群組候選（依期間、科目、金額、有限候選數及固定排序）→ 人工確認群組 → 差異原因與下一步。自動候選不等於確認；同額多候選不得自動選。每個群組允許一對一、一對多、多對一、多對多、單邊。對帳比較可以用掃描總額（含待確認）或已確認補助額，必須顯示口徑並禁止混算。預設採原始支出相同方案範圍與會計淨額比較，跨來源或跨方案須先設定範圍，未確定列候選。

狀態：UNMATCHED、CANDIDATE、MATCHED、DIFFERENCE、FOLLOW_UP、STALE。確認 MATCHED 必須群組差額為 0 且證據足夠（人員確認）；金額不等或日期/科目/摘要待確認可用 DIFFERENCE/FOLLOW_UP，不修改原始會計資料。群組差額=會計淨額−系統比較額；每列在一個活躍群組（含單邊）；跨期未配對不得判為漏帳。輸入來源、摘要、金額、日期、分類/分攤、有效批次發生實質異動即標 STALE 並重跑；歷史不覆蓋。

## 6. Google 試算表與 Excel 相容

### 匯入/模板
既有 xlsm/xlsx 原檔唯讀，先盤點分頁、欄位、合併格、公式、隱藏欄及保護設定，建立 mapping 草案及匯入預覽；備份並人工核對。新建原生 Google Sheet 報表或經驗證後連接既有原生 Sheet；不在第一版直接修改含宏 Excel，不能保證轉換後巨集或所有公式保留；不執行宏。輸出 Excel/CSV 副本，明確標記是匯出報表，不假裝原工作簿無損 round-trip。

建議標準分頁：總表、核定補助對照、預算來源與調整、明細（按子計畫或科目、可配置）、單據處理、待確認、會計原始帳、對帳總覽、逐組對帳結果、掃描對帳來源、同步異動。欄位映射至少：ID、單據編號、支出日、摘要、數量、單價、實際金額、政府補助額、資金來源依據、資料確認、檔案/頁碼、請款/核銷、會計單據日、傳票、備註、檢核、原請款日期、彙總月份、歸月計算、日期依據、對帳群組、結果與原因。外部審核結果另設，不從舊資料確認欄推定已簽核。

### 受控雙向同步
- 主帳是正式來源；每筆輸出對應 stable ID，記住上次成功同步的版本/內容 hash 及遠端位置。禁止以列號或顯示文字辨識。新增列無 ID 時給提案 ID，確認才建立主帳 ID；ID 重複/失聯/移動到未映射分頁必須列衝突。
- 本機/表格同時修改，三方比較「上次同步基準、目前主帳、目前表格」；非重疊變更仍需確認，衝突禁止自動覆寫。刪列產生撤銷提案，不硬刪。公式及未知欄位不寫入，不執行表格公式作為業務命令；公式變動只告警。
- 標準模板優先用保護的輸出區與可編輯輸入/異動區（可在 Sheet 直接提出變更）；既有可編輯資料分頁，人工確認前後重讀檢查。Google Sheets 外部使用者同時寫入與 Apps Script Lock 不共享原子 CAS，不能保證自由編輯同一格無競態。因此直接寫入現有任意可編輯分頁，須先經組織驗證的編輯暫停/保護或受控寫入時段；無法可靠保護時只生成提案/獨立輸出，不覆蓋原格。同步完成後校驗；失敗保留 SYNC_PENDING/CONFLICT，可重試或回復，不宣稱同步完成。
- 主資料庫內的多表寫入（支出、分攤、稽核、request log、outbox）以同一 Script Lock + 版本檢核 + Sheets API 同一本活頁簿原子 batchUpdate；外部 Drive/報表無跨服務交易，以 outbox 可重試、重讀確認及補償，不以中途完成冒充全成功。不同部署不可共享同一主資料簿。

## 7. API、權限與安裝

API 命令：`project.create`, `budget.activate`, `budget.adjust.record`, `document.stage`, `expense.create`, `expense.recordExternalReview`, `expense.correct`, `accounting.import`, `reconcile.propose`, `reconcile.confirm`, `reconcile.followUp`, `sheet.map`, `sheet.preview`, `sync.scan`, `sync.confirm`, `report.export`, `settings.updateAI`, `backup.create`, `backup.restore`。查詢按授權 scope 分頁；敏感欄位另授權，拒絕未知命令。每次寫入 validate schema、requestId、expectedVersion、actor capability、scope 與必要理由；只將非敏感錯誤傳給 UI。對帳確認不能由 AI 或表格變更直接觸發。

安裝由機構管理員：取得已審查版本 → 建立私有測試資料簿/Drive 資料夾 → 安裝 Apps Script、設定最少 OAuth scope 及 schema → 網域限定部署與身分驗證測試 → 成員/ACL/備份 → 建立試辦方案及表格對應 → 試算表與對帳驗收 → 授權後才正式啟用。更新前備份、dry-run migration、比對資料數/合計，遇不一致停用寫入並還原。具權限使用者可匯出原始資料與稽核記錄，保留組織自主遷移能力。稽核紀錄防一般使用者修改，但 Sheets 管理者仍可變更；不是不可竄改法定帳冊。

## 8. 驗證與未決事項

對照 PRD AC01–AC12。單元測試以合成資料、整合用 fake adapters、E2E 模擬資料；真實 .xlsm 僅在組織批准的私有環境驗證，原檔 hash 前後一致。正式上線須驗證 Apps Script 實際授權及配額、實際 Excel 格式及公式/巨集依賴、OCR 準確率、報表同步競態、重試及還原。外部補助規則、授權條款、AI 供應商與價格由組織/使用者確認。無 subagent 的本次設計採人工式自我檢查，不宣稱獨立評審或已實作。
