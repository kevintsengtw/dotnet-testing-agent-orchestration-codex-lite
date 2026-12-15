# Changelog

所有重要變更都記錄於此文件，版本格式遵循 Semantic Versioning。

## [Unreleased]

## [v1.2.6] - 2026-12-15

- Lite 用量網頁新增 GPT-6.3 Astra（`gpt-6.3-astra`）的 Standard credits 試算。每百萬 token 的未快取輸入為 200、快取輸入為 10、輸出為 1,000 credits。[官方費率](https://learn.chatgpt.com/docs/pricing#token-rates)
- 可依主代理、Author 與 Verifier 實際記錄的模型和推理強度核對用量。服務模式未記錄時，網頁會標示「Standard 前提試算」。既有 HTML 報告保留原費率。
- Author 與 Verifier 的預設設定維持 `gpt-6.2-sol`／`medium`。升級後如需使用 GPT-6.3 Astra，可在 Codex 選擇主對話模型，並在兩個代理各自的 TOML 指定模型。

## [v1.2.5] - 2026-12-02

- Lite Unit Author 與 Verifier 的預設模型改為 `gpt-6.2-sol`，推理強度為 `medium`。
- 用量報告支援 GPT-6.2 Astra 與 GPT-6.2 Sol 的 Standard credit 換算。每百萬未快取輸入／快取輸入／輸出分別為 200／10／1,000 與 50／2.5／250 credits。[官方費率](https://learn.chatgpt.com/docs/pricing#token-rates)
- Windows 的 Lite .NET 子程序停用常駐 MSBuild 伺服器，修正 .NET SDK 11 在 Codex 沙箱中還原時存取 `obj` 遭拒的問題。Author 自我測試停用建置伺服器。預檢保留原本的停止規則，並在診斷中辨識路徑存取遭拒。
- Windows 的 Lite `dotnet` 子程序停用共用編譯器，避免 Codex CLI 沙箱內的建置在寫入 `obj` 下的 DLL 時發生 `CS2012`。
- Driver 成功回傳的 action 保持純 JSON。用量診斷保存在 run 中，具名代理可透過單一派遣檔參照取得目前階段的完整 payload。
- Lite 技能要求直接執行 Driver 啟動命令，避免 Windows CLI 的 PowerShell 輸出管線把背景用量觀測納入命令完成判定。
- 用量報告在 Codex 未提供代理路徑時，依實際記錄的 Lite 角色顯示 Author 或 Verifier。

## [v1.2.4] - 2026-10-29

本版於 2026-10-27 開始準備，調整與本機人工驗證於 2026-10-29 完成。

### 新增

- NuGet 預檢結果相容新增 `diagnosticSummary`，列出還原專案、status／kind、可取得的
  restore 退出碼、原始執行錯誤與關鍵輸出節錄。Main 在最後回覆直接交付摘要；
  skipped 也在進度中說明原因。缺值、空白輸出與裁切如實標示。
- `bind-agent` 回傳 `completionPath`，以 `advance --completion` 完成交接。
  紀錄綁定目前 run／dispatch／agent，檢查身分與結果路徑，拒絕過期或混用的交接資料。
- 用量 HTML 收錄 gpt-6.1-terra 的 Standard 費率：每百萬未快取輸入／快取／輸出
  25／1.25／125 credits（2026-10-29 查核）。推理強度不另乘倍率，服務模式缺漏時
  明示 Standard 前提；未知模型不套用其他模型費率，原始歷史 HTML 保留。

### 修正

- Main 沿用原始 spawn ID 與 `action.agentId` 進行綁定、等待及 follow-up，避免手動重建
  代理 ID。已確認 run 身分的交接錯誤會停止派遣，保存原始原因、失敗終態及完整報告；
  未執行的 Verifier／測試不列為成功，不可信 manifest 仍拒絕。
- Author 以實際 Fact／Theory 測試建立情境對應，排除替身輔助方法；initial／repair
  交付後執行既有契約 gate 自檢，Driver 再獨立檢查。必填欄位與品質門檻保留。
- 情境明確分類，舊交付缺少分類時顯示「未分類」；Main 保留使用者情境原文、語言及順序。
  Repair 後摘要區分初次 scenarioPlan、最終測試原始碼與 TRX 的統計範圍，不猜測新增分類。
- NuGet 診斷優先保留關鍵錯誤，避免只讀尾段而漏掉前段錯誤；預檢命令與內層 restore
  的退出碼分別交付，不從缺漏資料補造數值或推測根因。

### 相容性與升級

- 更新完整 Lite runtime、兩個角色 TOML、Orchestrator 及 Unit skills；只替換預檢腳本
  不足以涵蓋本版交接、報告與用量修正。既有工作區設定採合併更新，歷史 runs 保留。
- 原有明確 ID 交接介面保留一致性檢查；NuGet 既有 JSON 欄位、最後 4,000 字元的
  `output`、狀態判定與單次呼叫規則保留。略過預檢不代表還原成功，實際還原失敗仍停止。
- Author／Verifier 預設仍為 gpt-6-sol／medium；最多一次 repair、Production 唯讀、
  Verifier 測試完整性與 coverage 規則均維持既有契約。

### 驗證

- 修改後 Node 回歸 316／316 通過，無失敗或略過；涵蓋預檢錯誤分類、退出碼、輸出節錄、
  交接身分、情境映射、報告及 Terra 費率換算。net8／net9／net10 非模型 smoke 各
  22／22 通過，目標 Line／Branch 均 100%，Production integrity 通過。
- ReportGenerator／.NET 8 使用 gpt-5.6-luna／max、gpt-6.1-terra／high，各以 Extension
  與 Windows Terminal CLI 執行，四次均通過；兩次 Terra credit 換算已核對。
- 三代理 gpt-6.1-terra／xhigh 的 r4 隔離配對：ReportGenerator／.NET 8、WeatherAlertService／
  .NET 9、OrderProcessingService／.NET 10 各使用兩入口，共六次均通過，Line／Branch 均
  100%，Production 與 test integrity 通過。Extension 與 CLI 各完成一次品質 repair／final，
  六次用量與 Terra credit 換算均已核對。

### 已知限制

- Credit 為保存費率的 Standard 前提試算，非實際扣款。人工配對各執行一次，生成測試及
  repair 不同，不據此推論入口的速度或成本優劣；runtime 缺少 dispatchAcceptedAt，
  不將 workflow 耗時拆算為純模型時間。
- r4 保留 NU1900 弱點資料查詢警告，以及收尾 git status 因工作區沒有 .git 而失敗的紀錄；
  測試結果仍依實際 build、TRX、coverage 與完整性證據判定。先前 CLI 環境問題的原因
  尚未確認，本版不宣稱已排除。歷史失敗與後續成功分開保留。
- 本機調整與驗證完成；修改後版本的公司必要情境仍待實機驗證。公司 alpha 的使用者
  回報保留為歷史證據，不代替修改後版本驗收。跨平台結果以本版發布 PR 的 CI 紀錄為準。

使用與驗證細節見 [v1.2.4 說明](docs/usage.md#v124-交接與報告調整)。

## [v1.2.3] - 2026-10-26

### 修正與限制

- 單目標與多目標統一使用 handoff 交付；terminal action 附收尾指示，先完成證據整理再
  取得完整正文，保留耗時與必要限制。此提示不保證模型最後回覆完整，仍須實際驗收。
- 新增單一方法 coverage 範圍，將 `targetMethod` 傳遞至派遣、runner、摘要與最終判定；
  driver 以原始 Cobertura 核對方法數值。多載或方法映射不明時保留限制，不改用整類數值。
- 拒絕重複單值 target 參數；新增代理 ID／階段登記，repair／final 不得換代理，終止時保存
  獨立證據快照。Main 仍須確認 runtime 代理停止，driver 不宣稱可自行終止外部代理。
- 新增多目標完整 Markdown 交付介面，保留失敗、耗時與用量網址。契約失敗時保留 Verifier
  最後品質判定，repair 檔案由 Author 正式交付資料帶入，不再依賴選用讀寫紀錄。

- NuGet 前置檢查因執行遭拒、逾時或擷取失敗而無法完成時，以 `skipped` 保留診斷並
  繼續 workflow；工具層無法啟動預檢命令時亦可略過。略過不等於還原通過，不另加
  必須成功的 PowerShell 檢查。已執行的還原明確失敗、輸入／設定錯誤與後續必要 gate
  仍保留原失敗判定，不因略過預檢而放寬。
- 預檢區分檔案資訊存取遭拒與檔案不存在；Windows 執行層回傳的程式錯誤及無法辨識的
  執行結果不會自動略過。略過須有可辨識的系統錯誤或程序中止等證據，並保留原始診斷。
- Windows 的 NuGet 預檢、Driver、MSBuild／build gate、coverage／完整性 gate 與 Python
  查詢共用檔案描述元擷取，stdin 為 ignore，stdout／stderr 分流；其他平台沿用原管線。
  命令不因 EPERM 自動重跑，status 為 0 但有 error 仍失敗。保留原始錯誤、signal 與退出碼。
- 啟動錯誤不再遺失於 coverage，Python 的執行遭拒不誤報為缺少相依；背景 observer 保留
  非同步生命週期，程序失敗停止觀測並標示用量 incomplete。Coverage 暫存產物改置於 output 所在目錄。
- Windows 擷取目錄採延伸路徑格式，修正深層 run 的 `mkdtemp` 發生 `ENAMETOOLONG`；
  暫存仍位於原工作區／run，保留隔離、連結檢查與本次檔案清理。
- Coverage scratch 同樣使用 Windows 延伸路徑；建立失敗時保存已完成的 build、未執行的
  test 與原始檔案錯誤，以 tool_incident 停止，不要求 Author 修測試或放寬寫入邊界。
  Environment stop 即使未通過路徑檢查，仍保留原始錯誤，避免只留下次要契約訊息。
- Verifier 只在 supplement 交付有限 repairable 建議，Driver 產生固定路徑的 repair manifest，
  消除兩份重複交付；保留既有 manifest 相容性與最多一次 repair。契約失敗不再遮蔽已通過
  完整性檢查且由 runner 確認完成的 coverage，整體失敗判定不變。
- Final renderer 的測試描述與耗時說明採明確段落間隔；Main 沿用原文交付。驗收以資訊
  正確、完整且可讀為準，不影響語意及結果顯示的文字、標點與格式差異不列為錯誤或優先修正。
- 用量取樣失敗時，仍獨立讀取 driver 的測試結果；結果無法取得時顯示「無法確認」，
  不再把用量不完整顯示成測試流程尚未完成。
- 同回合多個 workflow 可各自啟動用量觀測；HTML／JSON 明確標示整個主代理回合的共同
  用量與相同範圍識別碼，不將共同用量誤列為單一目標，也不可跨報告相加。
  繫結或 observer 啟動失敗時，terminal 交付與背景收尾仍更新各自的測試判定，保留
  原始量測錯誤及 incomplete 狀態；不以空用量遮蔽已知的測試結果。
- Windows 輸出上限在程序結束後檢查並限制讀入量；超限回報失敗，不具原 maxBuffer 的
  即時終止語意，也不限制同步等待期間的磁碟增長。逾時沿用原設定，無 timeout 的命令仍無
  自動截止時間。暫存清理失敗會留下階段、路徑與原因，詳見 [使用說明](docs/usage.md#windows-子程序擷取與限制)。
- 非模型 public 快照 smoke 擴充為 net8／net9／net10；三平台 CI 由本版發布 PR 執行，
  結果以對應 Actions 紀錄為準。公司受影響環境仍須現場驗證，不宣稱根因已排除。
- 同步更新 Lab README、公開 README／AGENTS／workspace 設定說明，以及使用與架構文件；
  升級使用完整 Lite 部署單位，保留使用者設定、外部 skills 與既有執行證據。

### 本機驗證

- 2026-10-25 handoff 修正後，五個情境完成正式模型驗收：VS Code／CLI 的
  gpt-5.6-luna／max 分別在 EACCES／EPERM 預檢模擬後完成 TemperatureConverter；
  VS Code gpt-6.1-sol／medium 完成 EmployeeService＋Employee 多目標；
  VS Code gpt-6-luna／max 完成 CheckForecastAndAlertAsync 方法範圍；CLI
  gpt-6-sol／medium 完成 Net8 ReportGenerator 完整類別。各目標測試及指定範圍
  Line／Branch 均通過，最後回覆保留完整 handoff，用量已收尾；多目標共用用量只計一次。
  同源前一輪 gpt-6.1 因 Main 誤發無效命令而未完成，失敗證據保留；後續未重現不代表
  成因已修正。部分情境有 NU1900 警告；本機模擬不替代公司環境驗證或跨平台 CI。
- 2026-10-25 完整 Node 回歸 287／287 通過；其後相關變更分別通過 31／31 與
  handoff 契約 36／36 針對性檢查，數字不重複加總為完整測試數。另以實際 Net10
  runner 驗證單一非同步方法，11／11 測試、Line 26／26、Branch 12／12 通過。
- 2026-10-24 Node 回歸合計 267 項通過、0 skipped：沿用未受後續修改影響的 232 項，
  driver 16 項與報告 19 項重跑通過。新增測試檔語法錯誤與追加測試揭露的原始錯誤訊息
  投影問題已修正，原始失敗紀錄保留。
  public 快照 net8／net9／net10 smoke 各 22/22 通過，目標 Line／Branch 均 100%；Net10
  scratch 完整路徑 282 字元，成功取得 TRX／Cobertura。這是開發回歸，r3 模型驗收尚未執行。
- 2026-10-23 長路徑修正後，Windows 完整 Node 回歸 256/256 通過，0 skipped。
  以既有 CLI runtime 紀錄獨立重播用量收集，在 340 字元擷取路徑下收尾為
  `observed-complete`，driver 結果為 pass；原始失敗產物未變更。這是開發復驗，
  不替代修正版本的新一輪模型 workflow 驗收。
- 2026-10-23 後續修正：預檢與共用執行層相關 Node 測試 63/63 通過，0 skipped；
  略過預檢後啟動實際 driver 的定向測試 1/1 通過，未執行模型 Author／Verifier。
- 2026-10-23 前置檢查略過規則完成後，Windows 完整 Node 回歸 242/242 通過，0 skipped；
  包含模擬預檢執行遭拒後仍建立 run 並產生 Author 派遣、實際還原失敗仍停止、
  直接擲出的程式錯誤不誤判為環境限制，以及後續建置失敗不放行。此完整回歸早於上述
  後續修正；尚未完成公司端模型 workflow 驗收。
- 2026-10-22 Windows 完整 Node 回歸 235/235 通過，0 skipped；public 快照的 net8／net9／net10
  smoke 各 22/22 通過，預檢與 MSBuild 專案判定、TRX、Cobertura、production integrity
  均通過，三者的目標 Line／Branch 皆 100%。此結果不代表模型 workflow 或三平台 CI 通過。
- 本機最小探針的舊管線及新檔案擷取均成功，未重現公司端 EPERM；公司端仍須在原環境
  完成最小對照、Author／Verifier 全流程、負向停止及用量收尾驗收。

## [v1.2.2] - 2026-10-07

### 新增

- 用量網頁加入 `gpt-6.1-sol` 的 Standard credit 換算；每百萬 tokens 的未快取輸入、
  快取輸入與輸出費率分別為 50、2.5、250 credits，依 2026-10-07 官方費率查核。
- 網頁分別標示 GPT-6.1 Sol 的查核日期與其他模型保留的費率版本。

### 修正

- Driver 在派遣 Author／Verifier 前建立指定結果檔與停止回報檔的父目錄，
  避免代理交付時才需要建立目錄。保留既有寫入保護、停止回報與缺漏結果檔判定。

### 驗證

- 發布前 Windows 完整 Node 回歸 200/200 通過、0 skipped；獨立 public 快照的
  net10 coverage smoke 22/22 通過，Line／Branch 皆 100%，production integrity 通過。
  公開 README 更正為 v1.2.2；文件更新後部署、快照與 runtime 參照檢查 20/20 通過。
- 用量收集與網頁換算相關 Node 測試 22/22 通過；補上 GPT-6.1 Sol 的各類 token 費率、
  混合用量換算、服務模式缺漏及非 Standard 模式拒絕檢查，並補上 Astra 的換算檢查。
- Windows Codex CLI 第一項人工驗證完成：net10 `TemperatureConverter` 正式 Lite workflow
  32/32 測試通過，Line 39/39、Branch 22/22；主代理記錄為 `gpt-6.1-sol`，
  Author／Verifier 為 `gpt-6-sol`，三者皆為 `medium`。實際用量報表的 Standard 前提
  credit 試算合計 16.37164，與獨立重算一致；三者服務模式未記錄，保留此換算前提。
  保留 6 筆 `NU1900` 警告；詳細用量、證據位置與驗證限制見 `docs/usage.md`。
- 第二項 `WeatherAlertService` 人工驗證的主代理與 Author 均記錄為 `gpt-6.1-sol`；
  workflow 因 Author 正式結果檔缺漏而以 `contract/fail` 結束，未派遣 Verifier。
  用量仍完整收尾，失敗結果正確顯示；兩組 Standard 前提 credit 試算合計 9.13668，
  與獨立重算一致。本輪未涵蓋 Verifier，不將此失敗 run 列為完整 workflow 通過。
- 原始 Author session 確認結果檔與停止回報檔的寫入均因無法建立父目錄失敗；
  補上派遣前目錄準備的回歸，修正前兩項檢查皆重現失敗。修正後 Driver、用量與角色
  契約相關 Node 測試 39/39 通過。
- 修正後以 net10 `SubscriptionService` 完成人工驗證（run
  `20261007065004-SubscriptionService-d75356fe`）：Author／Verifier 正常交付，workflow
  `completed/pass`，54/54 測試通過，Line 76/76、Branch 40/40，未使用 repair；
  production／test integrity 通過，0 build warnings、0 workflow incidents。
  主代理與兩個子代理均記錄為 `gpt-6.1-sol`／`medium`，32 requests、995,118 tokens
  （含快取）；Standard 前提 credit 試算合計 11.77946 與獨立重算及使用者截圖一致。
  三者服務模式仍未記錄，不宣稱帳戶實際扣抵；本輪補足 Verifier 的新模型換算驗證。
- 擴充人工驗證至 net10 `OrderValidator`：Author／Verifier 正常交付，54/54 測試通過，
  品質與完整性通過；Line 34/35、Branch 1/2，未覆蓋項目有公開入口不可達的證據，
  workflow 為 `completed/best_effort`，不列為 `pass`。三個代理均為
  `gpt-6.1-sol`／`medium`；實際報表 credit 合計 12.68613 與獨立重算一致，
  服務模式未記錄，保留 Standard 前提。另保留 6 筆 `NU1900` 警告。
- net10 `OrderProcessingService` 完成一輪測試品質 repair：補足非同步等待與失敗傳遞
  案例後，workflow 為 `completed/pass`，56/56 測試通過，Line 79/79、Branch 44/44；
  品質與完整性通過。三個代理均為 `gpt-6.1-sol`／`medium`，包含 repair 的用量
  收尾完整；Standard 前提 credit 合計 19.29219 與獨立重算及截圖一致。
  保留 6 筆 `NU1900` 警告及 Author 的 NuGet 網路異常回報，詳見 `docs/usage.md`。
- net10 `ConfigurationLoader` 人工驗證完成：Author／Verifier 正常交付，55/55 測試
  通過，Line 96/96、Branch 49/50；剩餘分支因前置篩選而不可由公開入口觸發，
  workflow 為 `completed/best_effort`，品質與完整性通過，未使用 repair。
  三個代理均為 `gpt-6.1-sol`／`medium`，Standard 前提 credit 合計 15.70513
  與實際 HTML、截圖及獨立重算一致；保留 6 筆 `NU1900` 警告與 Author 異常回報。

## [v1.2.1] - 2026-10-02

### 調整

- NuGet 預檢依專案路徑、SDK、套件來源、套件不足及存取診斷提供處理建議；
  不再對所有失敗優先建議 CLI 快取 override，並保留原始還原診斷。
- 一般啟動不需要 `NUGET_PACKAGES`，也不需要為 NuGet 修改 `.codex/config.toml`。
  保留既有選用快取行為：未設定時沿用 NuGet 設定與預設快取，明確設定時檢查並使用
  指定目錄；實際還原失敗仍在建立 run 與派遣 Author／Verifier 前停止。
- 補上隔離本機套件來源的實際 restore 回歸及部署設定保留檢查；發布測試環境明確
  安裝 .NET 10 SDK。部署不注入 NuGet override、不修改使用者層設定或放寬網路與權限。
- 移除三個 Lite 技能副本中 26 個空白行的縮排，修正 public 推送前的行尾空白阻礙；
  不修改上游唯讀鏡像。回歸測試將完整 Lite Skill 內容送入 Git 空白檢查，避免只檢查
  本次差異而漏掉承接的技能更新。

### 驗證範圍

- Windows 本機的預檢、部署、公開快照與兩角色契約局部測試 39/39 通過；
  `node scripts/run-validation.mjs` 完整 Node 回歸 199/199 通過，0 skipped。
  環境為 Node v26.10.0、.NET SDK 10.0.401。
- 發布格式修正前，新增回歸重現 Lite Skill 行尾空白失敗；修正後公開快照與 runtime
  參照局部測試 13/13 通過、0 skipped。第一次發布在 public 推送前停止，未建立 Release；
  後續仍經既定同步 workflow 發布。
- 隔離本機來源的實際 restore 驗證預設快取、`NuGet.Config` 指定快取、明確 override
  優先順序與套件檔案落點；缺少套件時保留 `NU1101` 診斷並非零退出。
  快取讀取拒絕另以模擬 `EACCES` 驗證，不宣稱已完成跨平台 ACL 實測。
- Windows Codex CLI 0.160.0 人工驗證完成（run
  `20261002061822-TemperatureConverter-5358f9d7`）：原始預檢為 `ready`、`packages: null`、
  restore exit 0；Author → Verifier 初次流程 `completed/pass`，未使用 repair。
  TRX 32/32 通過、0 失敗／略過；Cobertura Line 39/39、Branch 22/22（皆 100%）。
  Production 與 Verifier test integrity 通過，預檢 runtime 與工作區設定保持準備時的內容。
- 主代理、Author、Verifier 原始 session 均為 `gpt-6-sol`／`medium`；用量已收尾，
  整個 workflow 合計 1,298,262 tokens（含快取）、39 requests。CLI 退出的 42,991
  不含另列的 487,808 cached，僅為主代理；不視為整個 workflow 用量或受控模型比較。
- 保留 6 筆 `NU1900` build warning（無法取得套件弱點資料）；build/test exit 0、runner
  incidents 為空。原始 session 未記錄完整啟動 argv，不補造此項證據。
  三平台 CI 由發布 PR 的 Lite PR checks 執行，結果以對應 GitHub Actions 紀錄為準。

## [v1.2.0] - 2026-09-23

### 新增

- Lite Orchestrator 在建立 run 與派遣代理前，於目前 Codex 沙箱預檢指定測試專案的
  NuGet 還原；測試專案尚未建立時改檢查 target 對應的來源專案。還原受阻會回報診斷並停止，
  不建立本次 run。
- 預檢可使用預設 NuGet 快取或 `NUGET_PACKAGES` 指定的快取；文件補上單次 Codex CLI
  啟動參數，方便在沙箱中使用本機既有套件。

### 調整

- Lite Unit Author 與 Verifier 改用 `gpt-6-sol`、`medium`。
- Lab 日常開發代理規則同步改用 GPT-6 Luna／Sol，並明確排除 Lite workflow 專用代理，
  避免覆蓋兩份 agent TOML 的模型設定。Orchestrator 派遣 Author／Verifier 時明確使用具名
  `agent_type`，不使用 `default` 或派遣參數覆蓋 TOML 模型。
- 用量網頁加入 GPT-6 Sol 與 Luna 的 Standard credit 費率，依 runtime 模型分組換算；
  保留舊模型費率供歷史紀錄使用，並更新費率查核日期。
- 公開 README、使用說明與架構文件補上指定工作區、NuGet 預檢及 v1.2.0 完整 CLI 驗證；
  2026-09-08 的 GPT-5.6 Sol 截圖明確標為歷史驗收。

### 驗證

- 首次提交時 Node 測試 188/188 通過，涵蓋 NuGet 預檢、用量網頁與發布資產快照；
  派遣規則修正後，相關契約與公開快照測試 17/17 通過。
- net10 sample 的 CLI 完整 workflow 為 32/32 測試通過、Line／Branch coverage 均 100%，
  三個代理均記錄為 `gpt-6-sol`。該次執行早於 NuGet 預檢加入，因此不視為預檢驗證。
- 首次 net9 sample 在 Codex CLI 沙箱因 `nuget.org` 無法連線且未取得所需套件，預檢回報
  `nuget-restore-unavailable` 並停止。指定可讀的 `NUGET_PACKAGES` 後，`Practice.Core.Tests`
  sample 的預檢回報 `ready`，完整 workflow 通過 32/32 測試、Line／Branch coverage 均 100%；
  但子代理受舊開發協作規則影響，實際仍為 `gpt-5.6-sol`。
- 修正派遣規則後，在指定的 Lab 工作區重跑 `Practice.Core.Tests`（run
  `20260923070820-TemperatureConverter-52fa36b7`）：NuGet 預檢 `ready`，完整 workflow
  `pass`，32/32 測試通過，Line 35/35、Branch 14/14。CLI 派遣使用兩個具名角色，runtime
  用量已收尾；主代理、Author、Verifier 均記錄為 `gpt-6-sol`／`medium`，整體用量
  963,642 tokens（含快取）。

## [v1.1.3] - 2026-09-10

### 新增

- 發布流程在建立 GitHub Release 後下載 ZIP 與 tar.gz，逐份拒絕 Full 專用 scripts、
  根目錄 `scripts/` 及其他越界項目，並要求 Lite workflow driver 存在；兩份封存檔的
  SHA-256 會寫入 workflow summary。

### 移除

- Lite runtime 目錄由 `.codex/scripts/dotnet-testing-lite/` 完整遷移為
  `.codex/scripts/dotnet-testing-codex-lite/`，提升與一般 Lite 技能名稱的辨識度；deploy
  更新會移除舊 receipt 管理且內容未變更的 runtime 檔案，保留使用者修改或外來檔案。
- 移除只為早期對照驗證匯入、目前不再使用的原版 Full Unit workflow 共存資產：四個 agents、
  Orchestrator、兩個 scripts、validator、scenario gate、誤置的 `dotnet-test` 鏡像，以及八個
  advanced／Integration／TUnit 技能鏡像；保留基礎導覽與 xUnit v2 升級至 v3 的專門技能。
- Lite coverage runner skill 由 `dotnet-test-lite` 完整重新命名為 `dotnet-testing-lite`；
  部署與移除保留外部 `.codex/skills/dotnet-test`。
- 發布來源檢查加入已退役 Full 資產禁止清單，避免後續誤將整組共存安裝帶回 Lab。

### 驗證

- 已下載既有 `v1.1.2` GitHub Release 的 ZIP 與 tar.gz 實際檢查；兩者各有 278 個原始
  清單項目，`estimate-token-usage.mjs`、`run-state.mjs`、根目錄 `scripts/` 及其他
  `.codex/scripts/` 子項均為 0，必要 Lite driver 存在。
- 最新 Windows Repository Node tests：180/180 通過。

## [v1.1.2] - 2026-09-09

### 新增

- Lite 獨立部署工具與雜湊安裝清單；13 個技術技能改用 `.codex/skills/*-lite/`，保留原始鏡像。
- PR 非模型檢查加入 Windows、macOS、Linux 矩陣與隔離 coverage smoke；最新 CLI／Extension 實際驗收已通過。

- Codex CLI 與 VS Code Extension 以一般提示詞啟動 Lite workflow 時，自動繫結目前主代理回合，
  由背景 observer 收集主代理及其子代理的 runtime 用量，不需要專用啟動腳本、手動收集或 `/exit`。
- 最終報告附上可複製的本機用量網頁網址；網頁顯示各代理與 workflow 合計，並依 runtime
  `turn_context` 分組呈現模型、推理強度及服務模式。
- 網頁提供選用的 Standard credit 前提試算；服務模式缺值時保持未知，且不將觀測值宣稱為帳單。
- 新增跨平台 Node.js cleanup CLI；預設只預覽，支援指定 run、依保存天數、保留最近 N 次及
  清除全部已完成 run，並拒絕刪除 active、未 terminal 或用量 observer 尚未收尾的資料。

### 修正

- 新增 `--retry-build-failed` 受控重跑：核對前次失敗狀態與相同目標，封存原始失敗後才釋放輸出路徑，成功結果仍禁止覆寫。
- 專案標準 bin／obj 寫入受阻可回報環境停止，不放寬 production 原始碼修改範圍。
- 用量啟動失敗且尚無 binding 時，正式報告明示沒有可用統計，並提供已建立的診斷網頁。

- 修正 build_failed／test=null 與 Verifier 決策的契約銜接，確定建置失敗回報 fail 與建置停止原因；補上宿主允許時核准後重跑的指示，不放寬成功判定。

- 用量防重複索引改為工作區內資料，不再寫入使用者家目錄；run 清理同步預覽及移除本次成功刪除 run 的對應索引，另保留孤立索引清理命令。
- Author 指示明確要求 implemented 使用者情境提供對應 scenarioPlan 的 testMethod，補上可由 gate 驗證的範例。
- Lab 的 Windows 驗收工作區集中於 C:/Temp；測試暫存由管理入口收尾清除。此限制不要求使用者把專案安裝在 C:/Temp。

- Runtime 遷移至 `.codex/scripts/dotnet-testing-lite/`，部署參照與升級清理使用 Lite 自有範圍。
- Observer 增加生命週期鎖、收尾標記、啟動失敗診斷與同回合重複繫結防護。
- Cleanup 核對專案身分、完成時間、符號連結與並行狀態；增加只需 Node.js 的中斷復原命令。

- Lite 結果驗證器遇到 `test: null` 時回報契約錯誤，不再因讀取 counts 拋出 TypeError；
  不因此將缺少的測試結果視為通過。

### 移除

- Lite workflow 停止產生與顯示 token 用量估算，移除 Lite 估算器及結算呼叫。
- 結果改為四區；result schemaVersion 升為 3、reportContractVersion 升為 2，
  移除 estimatedTokenUsage、telemetry warnings 與 tokenEstimatePath。
- Observation schemaVersion 升為 2，保留讀寫檔案與技術來源紀錄，移除 token 估算數字。
  既有 tokenEstimateInputs 僅保留作為檔案路徑相容欄位。
- 歷史 benchmark 與原版資產保留，不把舊估算值改稱為 runtime 實際用量。

### 驗證

- 最新 Windows Repository Node tests：171/171 通過。
- 隔離公開快照 net10.0 coverage smoke：22/22，line／branch 100%。
- CLI：34/34 測試通過，line 39/39、branch 22/22；用量正常收尾，共 50 requests、1,769,022 tokens（含快取）。
- VS Code Extension：28/28 測試通過，line 39/39、branch 22/22；用量正常收尾，共 56 requests、2,096,564 tokens（含快取）。
- 兩介面均驗證 NuGet 權限失敗後受控重跑成功，前次失敗證據保留；run／索引預覽及套用清理通過。
- Runtime 提交 `82f3dd3` 的 Windows／macOS／Linux [CI 34243167685](https://github.com/kevintsengtw/dotnet-testing-agent-orchestration-codex-lite-lab/actions/runs/34243167685) 全部通過。

### 資料保存與升級

- 用量網頁、測試證據與工作區索引預設留存；下次啟動不自動清除，使用者以預覽／`--apply` 明確清理。
- 清除單位為整個 run 與其索引；測試原始碼、csproj、bin／obj 及 Codex sessions／SQLite 保留。
- 部署與清除工具只需 Node.js；Python／SQLite 屬用量收集相依。安裝、更新與移除命令見 [使用說明](docs/usage.md)。

## [v1.1.1] - 2026-09-05

### 修正

- 修正部署 `dotnet-test` Skill 的 coverage runner 參照，使用
  `.codex/scripts/lite-unit/run-coverage.mjs`，避免執行時發生 `MODULE_NOT_FOUND`。
- 對齊 Skill 的 build 參數、完整專案測試、production baseline、output 與 repair 說明；
  更新現行共存安裝與 coverage 操作指引。
- 公開快照驗證加入部署 Skill 命令、agent 指示、runtime 相對 module 與子程序路徑
  檢查；回歸測試涵蓋舊入口及遺失相依檔案，歷史 changelog／benchmark 文字保留。

### 驗證

- 本機必要 Node 測試 129/129 通過；回歸檢查可攔下修正前的 Skill 舊入口。
- 隔離公開快照的 net10.0 Skill coverage smoke：22/22 通過，line／branch 皆 100%，
  production integrity 通過。
- net8.0 T01 live：28/28 通過，line 35/35、branch 14/14；Author→Verifier 完成、
  未使用 repair，production／test integrity 與 final handoff 通過。
- 本機驗證使用 Windows；未涵蓋 Linux／Node 20、net9.0 live 或下游 Extension。

### 升級

- 更新完整 Lite 部署資產；runtime 維持集中於 `.codex/scripts/lite-unit/**`，不加入舊入口 shim。
- 下游需在新版 stable Release 發布後取得新的 exact commit archive 與 SHA-256；
  不移動或覆寫 v1.1.0 tag。

## [v1.1.0] - 2026-09-01

因應`dotnet-testing-agent-skills v2.4.2`完成Lite Unit Test workflow重整。模型只負責
Author／Verifier的測試語意工作，workflow state、machine truth、integrity、artifact、
timing、token estimate與繁中final改由集中式deterministic runtime維護。

### 變更

- 將Lite runtime完整集中至`.codex/scripts/lite-unit/**`，由`workflow.mjs`提供唯一
  lifecycle與action入口；public snapshot不再包含根目錄`scripts/`。
- 精簡Lite Orchestrator、Author與Verifier責任：Orchestrator只依driver action調度，Author
  建立或修正test-only交付，Verifier唯讀驗證build、test、target-scoped coverage與測試價值。
- 保持固定Author→Verifier拓樸、每target最多一次repair、GPT-5.6 Sol／medium預設模型及
  13個Unit skills部署邊界。
- 同步上游v2.4.2在既有Unit範圍內的技術資產，不加入TUnit、Integration、Aspire或advanced
  workflow。

### 修正

- 一般測試、no-test、blocked、not-suitable與environment protection路徑共用可驗證的
  lifecycle、project gate、integrity與terminal projection。
- No-test Author artifact可保留描述候選valuable behavior的自然`scenarioPlan`，不再把尚未
  交付的候選test method誤判為既存C#方法；一般test delivery的scenario-to-method gate維持。
- Environment protection正確產生`stopped` phase與`stoppedAt`，不再同時標示`completedAt`。
- Runner在完整TRX／Cobertura產生後才非零退出時，保留machine truth並明確記錄tool incident。
- Presentation replay fixture以CRLF→LF正規化後的文字SHA-256驗證candidate檔案，避免Windows與
  Ubuntu checkout換行差異造成錯誤失敗。
- 繁中final固定由artifacts投影結果摘要、測試內容、修正與異常、耗時及estimated token usage，
  Main只逐字交付driver結果。

### 驗證

- Repository Node tests：125/125通過，其中Lite runtime tests為114項、release／lab tests為11項。
- Lite Orchestrator skill validation與兩個Lite agent TOML解析通過。
- Public consumer snapshot：179個檔案、2個Lite agents、13個Unit skills，白名單驗證通過。
- Final candidate `28615eb`的影響導向live批次為3/3 `hard-pass`，涵蓋no-test contract、
  environment stop lifecycle及一般完整路徑與唯一repair；production mutation為0。

### 發布邊界

- Public repo只接收白名單consumer資產；lab驗證文件、controllers、tests、raw sessions、run
  workspace與其他artifacts不發布。
- Lab repo不建立tag或Release；`v1.1.0` tag與GitHub Release只建立在public consumer repo。

## [v1.0.0] - 2026-08-08

正式穩定版將 Lite runtime 隔離至專屬 script 命名空間，讓原版與 Lite workflow
可以安裝在同一個 workspace，並以完整 Luna max 10-run matrix 驗證改名後的流程。

### 不相容變更

- Lite coverage runner 改名為 `.codex/scripts/lite-run-unit-coverage.mjs`。
- Lite result validator 改名為 `.codex/scripts/lite-validate-unit-result.mjs`。
- Lite helper 由 `.codex/scripts/lib/**` 移至 `.codex/scripts/lite-lib/**`。
- 直接引用舊內部路徑的自訂整合必須改用新的 Lite 路徑；隨版本發布的 agent、skill
  與 runtime 引用已同步更新。

### 變更

- 更新 Lite Verifier 與所有可追蹤引用，完整使用新的 script 命名空間。
- 保留原版 workflow 的通用 script 路徑，避免兩套 workflow 安裝時互相覆寫。
- 強化 public snapshot 白名單，只發布 Lite agent、Lite Orchestrator 與必要的 Lite
  runtime；原版 agents、原版 Orchestrator、lab controller 與測試不會進入公開版。
- README 與公開 README 補充共存安裝方式、命名空間邊界及重新驗證結果。

### 驗證

- Repository tests：120/120 通過。
- GPT-5.6 Luna max Lite matrix：10/10 outer runs、12/12 target executions 完成。
- Terminal decision：8 pass、4 best_effort；quality gate：12/12 pass；6/12 targets
  使用一次 repair。
- Aggregate raw input + output：15,834,891 tokens；workflow duration 合計
  8,833,270 ms（約 2:27:13）。這是 outer 與 Lite agents 的 aggregate telemetry，
  不是 Luna 單一模型的實際帳單。
- 所有 run 都使用新的 Lite runtime 路徑，舊通用 Lite 路徑不存在；production source
  mutation 為 0。

### 發布邊界

- Public repo 只接收白名單 consumer snapshot 與驗證摘要，不發布本次驗證的 raw
  `.workflow`、controller、incident、run workspace 或其他 lab-only 資產。
- Lab repo 不建立 tag；`v1.0.0` tag 與 GitHub Release 只建立在 public consumer repo。

## [v0.2.0] - 2026-08-07

Lite Author 與 Lite Verifier 的預設模型更新為 GPT-5.6 Sol medium，並公開模型
計價、30-run 實驗結果與容量規劃估算。

### 變更

- 將兩個 `dotnet-testing-lite-unit-*` agent 的預設模型由 GPT-5.5 medium 更新為
  GPT-5.6 Sol medium。
- 補充兩個 Lite agent 的預設模型、推理強度與採用理由；GPT-5.6 Sol 與
  GPT-5.5 使用相同單位費率。
- 公開 GPT-5.5 medium、GPT-5.6 Sol medium、GPT-5.6 Terra max 與
  GPT-5.6 Luna max 的 API／Codex Credit 費率比較。
- 公開三組各 10 runs、共 30 runs／36 target executions 的正規化實驗結果、
  token usage、品質、耗時與成本估算。
- 保持 Lite workflow topology、repair 額度、coverage 規則與品質門檻不變。

### 發布邊界

- Public snapshot 仍只包含兩個 Lite agent、Lite Orchestrator、必要 Unit skills、
  deterministic runtime、公開文件與空白 practice samples。
- 實驗只發布正規化的結案報告、技術摘要與 machine-readable 結果；不發布 raw
  `.workflow`、run workspace、controller、incident 或 lab 開發資產。

## [v0.1.0] - 2026-08-03

Codex Lite 首個公開預覽版，提供自含式 .NET Unit Test workflow。

### 新增

- Lite Orchestrator → Lite Unit Author → Lite Unit Verifier 的兩角色流程。
- 最多一次 repair 的 coverage／quality feedback loop。
- build-first xUnit 執行與 target-scoped Cobertura line／branch coverage truth。
- 13 個自含 Unit testing skills、兩個 Codex Lite agents 與 runtime scripts。
- net8.0、net9.0、net10.0 空白 Unit practice scaffold。
- public 白名單同步、版本驗證與 GitHub Release 自動化。

### 發布邊界

- 不發布 benchmarks、securities-trading 實驗樣本、lab 開發 scripts 或 run artifacts。
- lab repo 不建立 tag；版本 tag 與 Release 只存在於 public consumer repo。
