# CLAUDE.md：line-checkin（學生 LINE 定位簽到系統）

每次在這個 repo 工作前先讀完這份。標【待確認】的是還沒跟 Simon 核對過的推論。

## 這個系統做什麼、給誰用

- **使用者**：repo 擁有者 Simon（高職導師）的導師班「觀二甲」，約 14 位學生；角色有學生、家長、老師（試算表「LINE好友」表設定）。
- **流程**：學生在 LINE 打開 LIFF 簽到頁，用手機 GPS 簽到 → 上課後 N 分鐘，系統傳一則「未到名單」給所有老師 → 老師在 LINE 看板確認後按「通知家長」才私訊家長 → 已通知家長的學生補簽後，自動通知家長「已到」。
- **目前的實際用法**：每天只簽一次。課表只有 A1～A5（週一到週五）「到校簽到」08:05–16:10；設定表是簽到提前 60 分、遲到寬限 1 分、通知延遲 1 分，所以老師名單約 08:06 發出。
- **也是範本**：Simon 把它做成「LINE定位簽到系統（範本）」試算表給其他老師複製，`docs/` 的簽到網頁是所有學校共用的。
- 需求與每一次設計判斷都記在 `備忘.md`，改功能前先看那份。

## 架構與檔案

```
LIFF 網頁 docs/（GitHub Pages，main 分支 /docs）
   → Apps Script Web App gas/（綁在 Google 試算表「簽到系統」裡，doGet/doPost）
   → Google 試算表（老師後台：名單、課表、請假、停課、配對、紀錄）
   ↔ LINE Messaging API（推播、回覆、webhook）、LINE Login（ID token 驗證）
時間觸發器每分鐘跑 checkAbsences
```

| 檔案 | 內容 |
|---|---|
| `gas/Logic.gs` | 純邏輯（距離、時間、狀態判斷、設定檢查），Node 測試直接載入 |
| `gas/Sheets.gs` | 工作表名稱與標題（`SHEETS`）、預設設定、讀寫 |
| `gas/Line.gs` | LINE API、ID token 驗證 |
| `gas/Main.gs` | Web App 入口：webhook 與 LIFF 動作、老師看板 |
| `gas/Notify.gs` | 每分鐘未到檢查、通知老師、通知家長、「已到」 |
| `gas/Contact.gs` | 老師傳訊息給未到學生、學生回覆、聯絡紀錄 |
| `gas/Setup.gs` | 試算表選單、觸發器、檢查設定 |
| `gas/Wizard.gs` | 一鍵設定精靈 |
| `gas/appsscript.json` | 時區、V8、Web App 權限、OAuth scopes |
| `docs/index.html`、`docs/config.js` | 簽到網頁；config.js 是觀二甲自己的 LIFF ID 與 /exec 網址 |
| `test/` | `logic.test.js`（單元）、`flow.test.js`（假試算表＋假 LINE 的端到端） |
| `guide/` | 給老師的安裝教學、家長同意書範本 |

## 程式在哪裡、怎麼上線

- **原始碼**：GitHub `simon700424/line-checkin`（**公開 repo**，因為 GitHub Pages 要公開）。repo 最後一次更新是 2026-11-16。
- **上線方式沒有自動化**：沒有 clasp。`gas/*.gs` 是 Simon 手動複製貼到試算表「簽到系統」的 Apps Script 編輯器。合併到 repo **不等於**上線。
- **時間觸發器**跑的是編輯器裡最新存檔的程式；**Web App（doGet/doPost）**跑的是部署版本，改了要在「管理部署作業 → 編輯 → 新版本」更新原本那個部署。不要建立新部署，新部署會換掉 /exec 網址，LIFF 和 webhook 會斷。
- **`docs/` 合併到 main 就立刻上線**，而且影響所有使用共用網頁的學校。
- **範本試算表**有自己的一份程式，要另外貼；發布範本前要刪掉範本的指令碼屬性（LINE token）。

## ⚠️ repo 和線上版不一致（先處理這件事）

2026-12-11～12-13 為了止住 checkAbsences 的失敗信，Simon 直接在 Apps Script 編輯器改了程式，**這些改動沒有回到 repo**：

- 原本的 `checkAbsences` 改名成 `checkAbsencesCore`。
- 新增外層 `checkAbsences`：只在週一到週五 07:00–16:30（台北）執行、用 LockService 防重疊、連續失敗 5 次才丟錯（PropertiesService 計數）；相關常數 `RUN_DAYS`、`RUN_FROM`、`RUN_TO`、函式 `inSchoolHours_()`。
- 新增 `setupSchoolTriggers`：每天上課日 06:45／07:30 建立每分鐘的 checkAbsences 觸發器，16:30 刪掉。
- 12/14 08:11 之後信箱沒有再收到失敗信，所以推測這套已經在跑【待確認：是否已執行 setupSchoolTriggers、目前有哪些觸發器】。

**規則：動 `Notify.gs`、`Setup.gs` 或觸發器之前，先請 Simon 把 Apps Script 編輯器裡的每個 .gs 檔貼出來，把線上版同步進 repo（獨立一個 PR），再開始改。** 不要拿 repo 版直接覆蓋線上版，會把上面的保護拿掉。

## 資料與隱私（學生資料是敏感資料）

- **repo 是公開的**：不可以提交真實的學生姓名、學號、LINE userId、家長資料、電話、Channel access token。測試用假名字和假學號（例如 `S001`、`王小明`）。
- 目前 `備忘.md` 和 `test/flow.test.js`、`test/logic.test.js` 裡**已經有真實學生姓名與學號**。這件事要先問 Simon 怎麼處理（換成假資料、是否連 git 歷史一起清），不要自己改寫歷史。
- 系統**不存經緯度**，只存「距離」和「定位精度」。不要新增存座標的欄位。
- LINE token 只放 Apps Script「指令碼屬性」`LINE_CHANNEL_ACCESS_TOKEN`，不放試算表、不放程式碼。
- `docs/config.js` 的 LIFF ID 和 /exec 網址本來就是公開資訊，可以留在 repo。
- 讀 Simon 的試算表時只讀需要的範圍，不要把學生資料貼進 PR、commit 訊息或 issue。

## 沒有先問 Simon 就不能動的東西

- **試算表資料**：學生、LINE好友、簽到紀錄、通知紀錄、聯絡紀錄、請假、停課。不要寫程式去改舊資料或清資料。
- **工作表名稱與第一列標題**（`SHEETS`）：程式靠標題文字找欄位，改了老師的試算表就讀不到。新增欄位要能向下相容。
- **課程ID**：學期中不能重編（9/30 出過事，簽到紀錄掛到錯的課）。
- **觸發器**：函式名稱維持 `checkAbsences`；不要改觸發頻率或新增／刪除觸發器。
- **部署**：Web App 部署、`appsscript.json` 的 `webapp.access`、`executeAs`、`oauthScopes`（改了每位老師都要重新授權）。
- **`docs/` 共用網頁**：會同時影響所有學校；`?api=` 只接受 script.google.com 的 /exec（`isExecUrl`），`?config=1` 只回 LIFF ID 和學校名稱，這兩條安全規則不能放寬。
- **通知行為**：家長只在老師按下按鈕時才通知；準時簽到不通知；每位學生每堂課只通知一次；學生回「請假」不自動登記請假。這些是 Simon 決定的，改之前要問。
- **LINE 訊息量**：免費方案每月約 200 則。任何會增加推播次數的改動，先估算每月則數並告訴 Simon。
- **防作弊**：11/5 Simon 決定只用 GPS，不做動態簽到碼。不要自己加。

## 寫程式的慣例

- `gas/` 沿用現有寫法：`var`、`function`、不用箭頭函式和 `let/const`（和現有程式一致，也方便 Simon 貼上時看懂）。
- 純邏輯放 `Logic.gs`（不呼叫任何 Google／LINE 服務），才能在 Node 測試；內部輔助函式名稱以 `_` 結尾。
- 時區一律 `Asia/Taipei`；日期字串 `yyyy-MM-dd`；時間 `HH:mm`。
- 學號、時間、日期寫進試算表要是文字格式；多個學號用頓號「、」串接（逗號會被當成千分位數字）。
- 給老師、學生、家長看的文字用繁體中文，口氣簡單。
- 新功能或設計判斷，照現有格式追加到 `備忘.md`（日期、需求、決定、「我自己判斷的事」），但不寫真實學生姓名。
- 一個 PR 一件事；PR 說明寫清楚「Simon 要貼哪幾個檔案、要不要更新部署、要不要更新範本」。

## 怎麼驗證（每次都要做）

雲端工作階段連不到 Google 和 LINE，所以分成兩段：

**A. 你自己在 repo 做**
1. `npm test`（Node 18 以上，不用安裝套件）全部通過。2026-12-25 的基準是 19 項全過。
2. 改了邏輯就在 `test/logic.test.js` 加單元測試；改了流程（簽到、通知、聯絡）就在 `test/flow.test.js` 加情境，至少涵蓋：準時、遲到、請假、停課、重複通知、下課後不通知。
3. 觸發器相關改動要測「非上課時間不讀試算表」（flow 測試有 `stats.reads` 可以檢查）。
4. 檢查 diff 沒有真實學生資料、token 或新的經緯度欄位。

**B. 交給 Simon 上線後實測（寫在 PR 說明裡）**
1. 把改過的 .gs 貼進「簽到系統」的 Apps Script，存檔，確認沒有紅字錯誤。
2. 有改 doGet/doPost 就更新原本部署的版本。
3. 試算表選單「簽到系統 → 3. 檢查設定」顯示沒有問題。
4. 「測試推播給選取列的 LINE 使用者」選自己那一列，手機收得到。
5. 用一個學生帳號和老師帳號各打開簽到頁一次：學生能簽到、老師看得到看板。
6. 下一個上課日 08:06 左右「通知紀錄」新增一列「通知老師」，而且信箱沒有新的「Summary of failures」。
7. 有改共用網頁或 Wizard 的話，提醒 Simon 範本試算表也要更新。

## 已知問題與限制

- checkAbsences 曾在半夜、週末偶發 Google 伺服器錯誤（約 8 分鐘後 server error）；10 月中到 12/14 幾乎每天 1～3 封失敗信。現在靠外層保護和上課日觸發器擋住（見上面「不一致」一節）。
- webhook 無法驗證 LINE 簽章（Apps Script 讀不到 header），所以 webhook 只做低風險動作，簽到和老師功能一律走 ID token。
- ID token 約 1 小時過期，頁面開太久會「登入驗證失敗」。
- 假定位 App 擋不住（Simon 已接受，依校規處理）。
- 10/28 檢查時「聯絡紀錄」沒有任何「學生回覆」，原因沒查清【待確認】。
- 試算表裡有一張「「課表」的副本」是舊的節次課表備份，系統不讀，不要刪。
