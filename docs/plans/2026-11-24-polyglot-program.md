# 多語言計畫：同一份契約，多個後端與前端系列（英文優先）

- 指揮台：第二十個指揮窗（2026-12-07 接手，驗收 cs-shop ch11、派 P2）。第十九個指揮窗 `local_0f7da485-1c6b-4df4-b629-c45b27478632`（2026-12-07 接手，收 ch09、ch10、P0f，派 ch11）因 context 過長交接。第十八個指揮窗 `local_839b7ee9-be79-4862-a5d3-f49c9676c513`（2026-12-07 接手，重派 P0f 驗收、驗收 P0g、ch08 第 3 輪複審）因 context 過長交接。第十七個指揮窗 `local_218c8754-aef4-4ab5-a0a7-925a29b5b6e3`（2026-12-04 接手，新增 P0g 並派出、事後驗收 ch08 到修正第 2 輪、P0f 併入產線）因 context 過長交接。第十六個指揮窗 `local_e23d21ed-37d6-45a1-938f-ac55fae91365`（2026-12-03 接手，P0b 收成 accepted、收 ch06、派 P0f、開 ch07）已封存。第十五個指揮窗 `local_8d3d3c2a-1b89-453e-9328-fd2cdd95a121`（2026-12-02 接手，ch06 與 P0b 驗收審查全過、等作者按合併）因 context 過長交接。第十四個指揮窗 `local_9dbe72c9-378b-4b88-94e2-0047b129e72e`（2026-12-02 接手，驗收 ch06 與 P0b 第 1 輪、兩片都送回修正）因 context 過長交接。第十三個指揮窗 `local_8ef52847-85a2-4220-a97b-7d030bc67123`（2026-12-01 接手，收 ch05、開 ch06）因 context 過長交接。第十二個指揮窗 `local_2c3911d7-3767-4bf0-bfac-aaaf7d0a4662`（2026-12-01 接手，收 ch03、ch04）因 context 過長交接。第十一個指揮窗 `local_93900b1c-064d-4e5b-9d84-88a6bbc584af`（2026-11-29 接手，收 ch02、逐章驗收 P1 第三段到 ch03 審查通過）因 context 過長交接。第十個指揮窗 `local_31da6250-4184-423c-9f1b-e64191957105`（2026-11-29 接手，收 C# 先行章、規劃並驗收 P1 第三段 ch02）因 context 過長交接。第九個指揮窗 `local_c1ade8f2-96c7-48d4-b986-bdcbad3f6969`（2026-11-28 接手，驗收 P1 第二段到 decision）因 context 過長交接。第八個指揮窗 `local_b360d988-1f93-4ac7-87fc-b92b946b47c3`（2026-11-28 接手，派 P1 第二段、盯 P0b 其餘 12 章）因 context 過長交接。第七個指揮窗 `local_4aa85eac-329d-4c94-90b8-400d4d16c8bf`（2026-11-28 接手，驗併 P0b 產線分支）因 context 過長交接。第六個指揮窗 `local_07f03056-2122-4b77-8a5a-38b33e26fa89`（2026-11-26 接手，由第五個指揮窗開出）交接。第五個指揮窗 `local_ab8343fc-3c7f-4c21-8c4a-b57231401f97`（2026-11-26 接手）交接。第四個指揮窗 `local_49776d97-14be-43c4-89c4-23daa6dc0ed8`（2026-11-25 接手）因 context 過長交接。前三個指揮窗 `local_9ef31a99-8861-49a4-aa06-35dde6b89f39`、`local_ec80beeb-5c15-42d2-9d13-ba4177f78c20`、`local_2e9951ea-e36b-4957-bf04-350ce6475691` 都因 context 過長交接。規劃窗是 `local_cb9273e6-fc32-4611-bbf8-15ccb22061e0`。工作鍵 `newhand31/go-shop:polyglot-program`
- 決策（示範店面與全端旗艦片）：見 `state/DECISIONS.md` 2026-11-24「前後端同片」那一條
- 決策：`state/decisions/2026-11-24-204538-5d23bfb0.md`（英文優先與配音）、`state/decisions/2026-11-24-204539-f51a378a.md`（多語言計畫）
- 使用者點頭：2026-11-24 同意全部排程、自動推進、每系列先行章把關。2026-11-25 同意把各片的點頭欄填成 2026-11-24，P7 除外（動工前先問作者）
- tick：off（2026-12-25 作者在 go-shop 指揮窗決定。go-shop 指揮窗是常駐窗，本計畫的推進一律由它排；排程 tick 只能讀，不派工、不推分支。12-17 shop-web PR 5 兩個 tick 窗與指揮窗同時派修正，撞過一次。）
- 時盒：沒有期限。同時最多兩條線。

## 現況（2026-11-24 查）

- go-shop 的 13 章程式碼、tag、主張清單都做完。CI 每次 push 跑嚴格主張檢查。
- 影片產線在 `go-shop-video`：分鏡 → 配音 → 字幕 → Remotion。目前是中文配音（edge-tts），字幕燒在畫面上。
- `api/openapi.yaml` 只有 6 支 API（商品、購物車、結帳）。綠界回呼與限時搶購不在契約裡。「開始付款」與「查訂單」兩支 API 不存在，前端走不完付款流程。
- Kokoro 試作完成：第 5 章前 9 段英文口播，三個聲音。只用 CPU，2 分鐘音檔約 30 秒產生。`C#` 要寫成 `C sharp`、`ep05` 要寫成 `ep-05` 才念得對。

## 目標

同一組事故，用不同語言各做一個系列。每個系列的成品是一支分章節的長片，加上推廣它的 Short。任何一個前端接任何一個後端都能跑，由同一套契約測試與 E2E 證明。

## 約束

- 成品形式（2026-11-24 決策）：一個系列上傳一支長片，各章是長片裡的章節（YouTube 章節時間戳）。章不單獨上傳。Short 的用途是推廣長片：每支 Short 講一個事故，結尾指向長片的對應章節。
- 長度：每章 8–10 分鐘。13 章的長片約 2 小時，8 章的約 1 小時 10 分。字幕檢查時每章配音長度要落在 8–10 分鐘，超出就擋下。
- 口播結構：長片開場 15 秒內講痛點；每章先跑錯的寫法、再改成正解；每做完一個功能就跑一次看結果；每章最多一個生活比喻（不是 repo 事實，不掛主張編號）；長片結尾依序是回顧、限制、下一步。不放贊助段。
- 英文口播是唯一正本。長片上傳英文與中文兩條 CC，畫面不燒字幕。Short 燒英文字幕，另附中文 CC。
- 示範店面（2026-11-24 決策）：後端長片用一個現成的示範店面當驗收畫面，不教它的程式碼。每章開場在店面上重現事故，接著看後端錯的寫法、改成正解、跑契約測試，結尾回到店面確認事故不再發生。Go、C#、Rust 三支長片用同一個店面，證明換後端、前端不用改。店面畫面用 Playwright 自動錄。前端只出現在每章的開場與結尾，口播不解釋前端程式碼；後端長片結尾指向前端系列。限流、可觀測性、優雅關機這類店面上看不出差別的章不硬套，照舊用終端機與壓測圖。
- 配音：Kokoro-82M、聲音 `af_heart`。影片說明欄加一行模型致謝。
- 各系列以自己的語言為主角。語言對照以 C# 為主、Java 為輔。C# 系列對照 Go 版的同一個事故。前端只在有真正對應的概念時才提 C#。
- 一個系列一個 repo。go-shop 既有的 tag 不移動。
- 新 repo 先建成私人的。轉公開、上傳 YouTube 一律由作者決定，排程不自動做。
- 每章只引入一個主要概念。每句 repo 事實都要對應一條主張。
- 公開 repo 不放密鑰、個人資料、本機路徑。

## 中文版

作者 2026-11-26 定：「要中文配音」、「BreezyVoice」、「另外上傳」、「另開中文頻道」，並同意下面第 1–3 條（「可以，寫進去」）。第 4 條是原本就有的約束。

1. 每個系列（P1–P6，P7 確定範圍後也算）都出一支中文長片。它跟英文版在同一次章節組裝裡產出，用同一份 `{ en, zh }` 分鏡。
2. 如果 P0f 量到 BreezyVoice 在 GPU 上太慢，就改成中文版落後英文版一個系列。這樣英文線不會被擋住。
3. 中文版保留英文版的 C#／Java 對照。
4. 英文口播仍是內容正本，中文稿照英文稿翻。

## 你介入的時點

1. 先行章做完：由全新 context 的審查者對照 `docs/plain-style-guide.md` 與分鏡驗收成片，過了就放行其餘章。作者只在每個系列公開發佈前看一次長片。各片「完成的樣子」裡的「先行章作者看過說可以」一律改照本條（2026-12-09 決策 `state/decisions/2026-12-09-042059-c9e69abd.md`；作者 2026-12-10 在指揮窗確認）。
2. 機器擋下某條線，自己修了三輪還不過：那條線停下，寫一筆 todo。其他線繼續。
3. 公開發佈。包含建立中文頻道。
4. 全端旗艦片（P7）動工前：長度、排在哪、與 Go 系列和 React 系列重複的內容怎麼處理，都由作者決定。

## 每章的驗收（機器把關）

| 檢查 | 後端章 | 前端章 |
|---|---|---|
| 該章的 tag 已打 | ✓ | ✓ |
| 契約測試通過到該章的等級 | ✓ | — |
| 主張清單全部 `PASS`（`claimcheck -strict`） | ✓ | ✓ |
| 字幕檢查：口播的主張編號都在清單裡；en 與 zh 句數相同 | ✓ | ✓ |
| Playwright E2E、axe 零違規、截圖差異在門檻內 | — | ✓ |
| 中文版成片存在、時間軸對得上中文配音、中文念錯檢查與 CER 通過 | ✓ | ✓ |

一個系列的各章都過了，再組長片。長片的驗收：章節時間戳從各章長度算出、第一個是 `0:00`、每章至少 10 秒；英文與中文 SRT 接起來後時間不重疊；中文長片有自己的章節時間戳與中文 SRT；每支 Short 的說明欄有長片連結的欄位（網址由作者上傳後填）。

## 契約測試等級

後端的 `chNN` tag 要通過第 N 章以前的所有等級。

| 等級 | 對應章 | 怎麼驗 |
|---|---|---|
| L1 商品 | ch01–02 | Hurl |
| L2 統一錯誤格式 | ch03 | Hurl＋Schemathesis |
| L3 限流 | ch04 | Hurl 連打，預期 429 |
| L4 購物車跟著 session | ch05 | Hurl 帶 cookie |
| L5 不超賣 | ch06 | k6 併發 |
| L6 付款回呼冪等 | ch07 | 同一個回呼送兩次，只入帳一次 |
| L7 確認信一定寄出 | ch08 | 測試用郵件伺服器收信 |
| L8 逾期訂單釋放庫存 | ch09 | 逾期時間設成幾秒 |
| L9 搶購背壓 | ch10 | k6 |
| L10 可觀測性 | ch11 | `/metrics`＋`traceparent` |
| L11 優雅關機 | ch12 | 壓測中送 SIGTERM，請求零失敗 |

## repo

| repo | 內容 | 狀態 |
|---|---|---|
| `go-shop` | Go 系列（本 repo） | 已有 |
| `go-shop-video` | 影片產線，擴充成支援多個 repo 與雙語 | 已有 |
| `shop-contract` | 完整契約、共用 migration、契約測試（Hurl、Schemathesis、k6） | 已建（私人） |
| `cs-shop` | C# 系列：.NET 10、ASP.NET Core Minimal API | 待建 |
| `rs-shop` | Rust 系列：axum＋sqlx | 待建 |
| `shop-web` | 前端 monorepo：`packages/core`（產生的 API client＋TanStack Query 查詢定義）、`packages/tokens`、`packages/e2e`、`apps/next`、`apps/nuxt`、`apps/sveltekit`、`apps/angular` | 已建（私人） |

## 分片

每片一節，排程 tick 照這個格式讀。狀態只寫裸字：`planned`、`running`、`verifying`、`fixing(n)`、`merging`、`decision`、`accepted`、`handoff`、`dropped`；附註寫在證據欄。等作者看先行章時狀態寫 `decision`。「點頭」欄只由作者填或同意後才填，沒有日期的片 tick 不派。證據以 git 與 gh 實查為準，不採執行者自述。

### P0a 產線雙語化

- id：P0a
- 目標：產線雙語化：分鏡 `narration: { en, zh }`、句數檢查、Kokoro 配音、念法對照表、音量正規化、whisper 取時間點、英文與中文 SRT、長片不燒字幕。長片組裝：把各章接成一支、產生章節時間戳與合併後的 SRT。補英文口播規範與口播結構到 `docs/plain-style-guide.md`
- repo：go-shop-video、go-shop
- 檔案：`go-shop-video` 整個 repo；`go-shop` 的 `docs/plain-style-guide.md`
- 驗收指令：產線分支上 `npm run verify` exit 0；`go-shop` 的 PR 只動 `docs/plain-style-guide.md` 且 `go run ./cmd/claimcheck -strict` 通過。
- 完成的樣子：產線能從 `{ en, zh }` 分鏡做出英文配音、兩條 SRT 與不燒字幕的長片；口播規範補進 `docs/plain-style-guide.md`。
- 依賴：無
- 先行章：無
- 執行者：`agent:worker`（2026-11-24 派出）；分支／工作鍵 產線：`local/go-shop-video:feat/bilingual-pipeline`（該 repo 沒有 remote，只在本機）；口播規範：`newhand31/go-shop:feat/english-narration-guide`
- 點頭：2026-11-24
- 狀態：accepted
- 證據：完成。產線分支 2026-11-25 併進產線 `main`（本機 merge commit `5d7f194`，作者說由指揮窗併；這個 repo 沒有遠端）。併完在產線主 checkout 跑單元測試：46 過、1 不過。不過的是「沒搬的集數配音會失敗且不產生輸出」那一條，它假設 `public/ch05` 不存在，但主 checkout 留有舊的配音輸出；在乾淨的 worktree 會過。這是測試寫法的問題，排進「產線插入錄影片段」那一片修。以下是併之前的驗收紀錄。產線分支在第 1 輪修正後多 6 個 commit（head `7570c70`）；指揮窗清掉快取重跑 `npm run verify` exit 0，12 段配音與 12 段轉錄都沒走快取。全新 checker 第 2 輪：通過，0 個高、2 個中、3 個低。兩個中等問題是環境變數能放寬檢查（`ALLOW_FAKE_TIMINGS`、`PIPELINE_CONFIG`、`CLAIMS_LOCAL`），排進「產線插入錄影片段」那一片一起修。口播規範的 PR 26 已併（merge commit `cdb24cc`）。舊的 39 集字串分鏡現在會直接報錯、不能配音，要搬成 `{ en, zh }` 才能用，這在 P0b 處理

### P0b Go 英文版

- id：P0b
- 目標：Go 英文版：一支長片（13 章，英文口播與中文 CC）、13 支 Short。改 `CLAUDE.md`、README 的語言說明
- repo：go-shop、go-shop-video
- 檔案：`go-shop` 的 `docs/claims/**`、`docs/transcripts/**`、`docs/plain-style-guide.md`、`README.md`、`CLAUDE.md`；`go-shop-video` 整個 repo。先行章這一段不動 `README.md`、`CLAUDE.md`
- 驗收指令：產線分支上 `npm test`、`npm run typecheck`、`npm run verify` 都 exit 0，設了 `ALLOW_FAKE_TIMINGS`、`PIPELINE_CONFIG`、`CLAIMS_LOCAL` 也不能放寬嚴格檢查；ch05 清掉快取後整條建置 exit 0，配音長度 8–10 分鐘，en 與 zh 句數相同，成片裡有店面的兩段錄影，長片版沒有燒字幕；`go-shop` 分支 `go run ./cmd/claimcheck -strict` exit 0。P0b 這一段不動 `api/`、`cmd/`、`internal/`、`docs/episodes.md`。
- 完成的樣子：先行章 ch05 的成片、兩條 SRT、Short、縮圖候選都在，作者看過說可以；之後 13 章接成一支長片，每章都過「每章的驗收」。
- 依賴：P0a,P0e1
- 先行章：ch05
- 執行者：`session:local_fa860364-f52d-4995-abab-ed8e9681a99f`（2026-11-25 派出，sonnet）；分支／工作鍵 `newhand31/go-shop:feat/p0b-english-series`、`local/go-shop-video:feat/p0b-english-series`（先行章，已完成）；其餘 12 章 `session:local_4753e6ab-e501-46b2-93dd-4579e9d79638`（由先行章窗開出；工作鍵 `newhand31/go-shop:feat/p0b-chapters-a`、`local/go-shop-video:feat/p0b-chapters-a`），context 滿後 2026-12-01 由 `session:local_502339a4-6757-4173-a83c-702c27e2087b` 接手（第十二個指揮窗出卡、作者點卡，sonnet，同兩個工作鍵）
- 點頭：2026-11-24
- 狀態：accepted
- 證據：**accepted（2026-12-03 第十六個指揮窗）**：`newhand31/go-shop#57` 已由作者合併（MERGED，merge commit c854017，head 5f36b8e，`gh pr view` 實查）；產線本機 `main` merge commit 2d5490b；第 3 輪 checker PASS（`checker-p0b-r3.md`）。N4（Double 11／Singles' Day）與 `chapters.txt` 過期留給組裝長片那片。執行窗 2026-12-03 收尾（停點 none，兩個認領 coord 實查已 closed）；預告卡修正後的重渲染完成 ch01、02、07、08、11，ch09、ch12 沒重渲染完（out/ 不進 git），組裝長片前要重渲染這兩章。**2026-12-02 第十五個指揮窗：機器驗收全過，產線已併，PR 57 等作者按合併**：worker 在產線 bf5aca5 全新 clone 冷跑：`npm ci`、`uv sync --frozen`、`npm test`（63 過）、`typecheck`、`VERIFY_COLD=1 verify` 都 exit 0；24 支 voice、align（`PRONUNCIATION_STRICT=1`）、captions（`CLAIMS_REF=origin/feat/p0b-chapters-a`）全 exit 0，Kokoro 與 whisper 0 段來自快取、0 句念錯；12 長章配音 513.5–568.0 秒（都在 480–600）；`go-shop` 5f36b8e 全新 clone `claimcheck -strict` 150 passed、0 failed、23 reference。218cdad 只改畫面文字（lockfile 沒變），同一 clone 切到 218cdad 重跑 `npm test`、`typecheck`、`VERIFY_COLD=1 verify` 都 exit 0。產線本機 `main` 已 `git merge --no-ff feat/p0b-chapters-a`（merge commit 2d5490b，分支保留；merge-verdict-guard 提示沒有 verdict.py 戳記，本片的閘門是第 3 輪全新 checker PASS）。`gh pr merge 57 --merge --match-head-commit 5f36b8e` 被 auto mode 擋，請作者按合併；併後標 accepted、派 P0f。執行窗重渲染 7 支中（成片給作者看，不影響合併）。**2026-12-02 第十五個指揮窗：第 3 輪 checker PASS**：修正第 2 輪只有產線 218cdad（go-shop 仍 5f36b8e）：7 章預告卡改成下一章 title.en、ch11 兩張卡改「Every request log line」、verify 新增 `teasers` 步驟（12 張卡逐字比對，附 4 條測試）。全新 checker 第 3 輪 PASS（0 高、0 中、3 低：L1 只比卡片不比口播、L2 章數寫死 13、L3 ch12 卡片雙冒號），口播 0 行改動、不用重配音，結論檔 `checker-p0b-r3.md`。N4（Double 11／Singles' Day）指揮窗決定維持現狀、記 todo。執行窗重渲染 ch01、02、07、08、09、11、12 中。待：冷跑 worker（bf5aca5 的 24 支 voice/align/captions、claimcheck）結果；218cdad 全新 clone 的 `npm test`、`typecheck`、`VERIFY_COLD=1 verify`；之後併 PR 57、產線 merge --no-ff、標 accepted。**2026-12-02 第十五個指揮窗：第 2 輪 checker FAIL，送回修正第 2 輪（最後一輪）**：0 高、2 中、3 低。M2、M3、L1–L4 修好；N1（M1 沒修完）7 章的下一章預告卡畫面文字仍是舊章名（ch01、02、07、08、09、11、12），口播已改；N2（M4 沒修完）ch11 s17 標題卡、s31 bullet 仍寫「Every log line」。低：N3 兩行 log 不帶 trace id（可接受）、N4 Double 11／Singles' Day 名稱不一、N5 `chapters.txt` 過期（不擋本片，組裝長片那片重生）。align.ts 放行經 243 詞突變 0 假通過，測試有效；24 份逐字稿 en／zh 0 段不符；C12-11 突變有效。結論檔 `checker-p0b-r2.md`（第十二指揮窗共用筆記資料夾）。已送回執行窗，請它在 verify 加「預告卡 title 等於下一章 title」檢查。以下為修正第 1 輪複審：執行窗回報 `go-shop` `feat/p0b-chapters-a` 5f36b8e（修正 commit 615158c、5f36b8e，已在 origin，PR 57 head 同），產線 bf5aca5（修正 commit d38faa2、bf5aca5，本機）。改動仍只在 `docs/claims/`、`docs/transcripts/`。重配音重渲染 ch01–03、07–13、short02、short11、short13。指揮窗派 worker 在全新 clone 冷跑（verify、24 支 voice/align/captions、claimcheck -strict），開全新 checker 第 2 輪增量複審（結論檔 `checker-p0b-r2.md`）。`rounds.py` 帳本在第十四窗的暫存 clone 裡，主 checkout 查不到，輪數以本欄 `fixing(n)` 為準。執行窗提醒 `docs/transcripts/chapters.txt` 是舊版章節表沒更新，交 checker 判。**2026-12-02 第十四個指揮窗：12 章可驗停點驗收中**：執行窗回報 `go-shop` `feat/p0b-chapters-a` e94b9ad（已在 origin，改動只在 `docs/claims/`、`docs/transcripts/`，還沒有 PR，已請它開）、產線 `feat/p0b-chapters-a` ced168e（本機）；成片在 out/（12 長片 545–600 秒、12 Short、12 縮圖草稿）。指揮窗在全新 clone 冷跑 VERIFY_COLD verify 與 24 支的 voice/align/captions、claimcheck -strict 全量，並開全新 checker 第 1 輪。PR `newhand31/go-shop#57`（head e94b9ad）。checker 第 1 輪 FAIL（rounds.py REJECT 1/3），0 高、4 中、4 低：M1 下一章預告與下一章 title、開場對不上（ch09→ch10 最嚴重，另 ch01、02、07、08、11、12，zh 開場與 title.zh 也不同）；M2 ch13 s20b 排在 FAIL 段之後卻說兩個測試都過；M3 ch13 s13b「no tool will catch this」說太滿；M4 ch11「每一行 log 都帶 trace id」不成立。低：C12-11 只比註解、short02 標題沒講限制、千分位合併誤併列舉、音量補救沒測試。結論檔在第十二指揮窗共用筆記資料夾 `checker-p0b-r1.md`。已送回執行窗修。未做：縮圖作者審、ch02/X10-2/X11-2/X13-3 措辭複查、下一章標題統一。**2026-12-01 第十三個指揮窗：P0b 換窗完成**：前窗 `local_4753e6ab…` 回報已交棒，兩個工作鍵 coord 實查已結案；`go-shop` 的 `feat/p0b-chapters-a` 本機 e94b9ad（12 章與 Short 英文逐字稿，未推），產線 `feat/p0b-chapters-a` 126e895、工作樹乾淨；claimcheck -strict 全量被前窗停掉，新窗 `local_502339a4…` 背景重跑。已轉告新窗可以接手。**2026-11-29 第九個指揮窗實查**：產線 `feat/p0b-chapters-a` 已 merge 產線 `main` 3d39216（merge commit 44c538e），HEAD 11937b0，worktree 乾淨；12 章窗回報 12 長片＋12 Short 的 prep/voice/align/captions 與 `npm test`/`typecheck`/`verify` 都 exit 0（自述，未驗）。還沒錄影與渲染，不是可驗停點；它開錄影、渲染前先通知指揮窗排序列。**2026-11-28 第八個指揮窗實查 12 章**：產線 `feat/p0b-chapters-a` 仍只有 66a6073，還沒含產線 `main` 的 3d39216；它的 worktree 有未 commit 的 `src/align.ts`、`config/pronunciation.json` 與 ch01–03 分鏡改動；`go-shop` 的 `feat/p0b-chapters-a`（b8573a9）還沒推上 origin，沒有 PR。**先行章段完成（2026-11-28 第七個指揮窗實查）**：作者看過 ch05 放行；`go-shop` 的 PR 49 已併（merge commit 32c0b7a，ch05 與 short05 逐字稿）。產線分支 `feat/p0b-english-series` 併進產線 `main`（merge commit 3d39216，含 034de2e、5740ffd、bd89fd5、修正 4a16a89）。驗收：全新 clone 冷跑（Kokoro 與 whisper 0 段來自快取）`npm ci`、`uv sync --frozen`、`npm test`、`npm run typecheck`、`npm run verify` 在 bd89fd5 與 4a16a89 都 exit 0。全新 checker 第 1 輪 FAIL（M1 放寬開關的測試只比對原始碼、M2 `ALLOW_FAKE_TIMINGS` 在非 strict 時能讓正式章節用假時間），修正 1 輪後第 2 輪 PASS（rounds.py 記錄 REJECT→APPROVE）；checker 結論檔只在本機。ch05 清快取整章重建這次沒有重跑（作者已看過成片）。**其餘 12 章**：執行窗 `local_4753e6ab…`，`go-shop` 分支 `feat/p0b-chapters-a` 有 b8573a9（第 1、7、10、12 章主張），產線分支有 66a6073（ch01–04、06–10、12 與其 Short 的英文分鏡）；ch11、ch13 的子代理在等作者核准 Bash 權限。已請它把產線 `main` merge 進 `feat/p0b-chapters-a`。ch05 的 PR 49 審查留下 4 個小問題（F1–F4，改分鏡要重配音重渲），等 12 章配音告一段落再修。以下為舊紀錄：2026-11-25 第三個指揮窗實查：執行窗仍卡在它窗裡一個只有作者能答的提問，指揮窗看不到內容、也不代答；產線分支還是只有一個 commit `034de2e`（錄影片段的分鏡、正式章節拒絕測試用開關）；`go-shop` 的分支沒有新 commit、還沒推上 origin，沒有 PR。新指揮窗不等完成通知，用 git 實查分支進度。這一段只做先行章 ch05，做完停下等作者看。同一段做「產線插入錄影片段」、修產線的兩個中等問題與那條只在乾淨目錄會過的單元測試、查證畫面與縮圖風格

### P0c 契約與契約測試

- id：P0c
- 目標：建 `shop-contract`：完整契約（含付款回呼、搶購）、L1–L11 契約測試，拿 go-shop 跑到全綠
- repo：shop-contract
- 檔案：`shop-contract` 整個 repo
- 驗收指令：`shop-contract` 的全跑指令對 `go-shop` 的 `main`，L1–L11 都 `PASS`；`go-shop` 做不到的級標 `BLOCKED` 並記在 `shop-contract` 的 `docs/gaps.md`，由指揮窗決定怎麼補。
- 完成的樣子：完整契約與 L1–L11 契約測試都在 `shop-contract`，對 `go-shop` 跑得出每一級的結果。
- 依賴：無
- 先行章：無
- 執行者：`agent:worker`（2026-11-24 派出）；分支／工作鍵 `newhand31/shop-contract:feat/contract-l1-l11`
- 點頭：2026-11-24
- 狀態：accepted
- 證據：完成。PR `newhand31/shop-contract` 1 號已併（merge commit `b1d961c`，作者 2026-11-25 說由指揮窗併）。指揮窗自己跑全跑指令：結束碼 2，L1–L6、L9、L11 `PASS`，L7、L8、L10 `BLOCKED`，沒有 `FAIL`。全新 checker 第 1 輪：通過，0 個高、4 個中、8 個低。被擋的三級與 4 個中等問題併進 P0d

### P0d 付款與查訂單 API、補契約缺口

- id：P0d
- 目標：go-shop 新增一章：「開始付款」與「查訂單」兩支 API，進契約，打新 tag。同一片補 P0c 找到的三個缺口，讓 L7、L8、L10 變 `PASS`：用設定選的 SMTP 寄信、訂單逾期時間與清掃間隔可設定、接受進來的 `traceparent`（既有 tag 不動，改在 `main` 上）。契約測試那邊補四件：被擋的級在缺口補上後要變紅、L10 的缺口只認「追蹤編號不同」這一種失敗、L5／L6／L9／L11 各做一次故意弄壞的驗證、L11 加一個慢請求
- repo：go-shop、shop-contract
- 檔案：`go-shop` 的 `api/**`、`cmd/**`、`internal/**`、migration 與 sqlc 的路徑、`docs/episodes.md`、`docs/architecture.md`、`go.mod`、`go.sum`、設定範例檔、`Makefile`、`docker-compose*.yml`；`shop-contract` 整個 repo
- 驗收指令：`go-shop` 分支上 `go build ./... && go vet ./... && go test ./... && go run ./cmd/claimcheck -strict` exit 0；既有 tag 的 sha 不變；`shop-contract` 分支的全跑指令對 `go-shop` 的 P0d 分支 exit 0，L1–L11 都 `PASS`、沒有 `BLOCKED`，兩支新 API 的測試有跑到；對 `go-shop` 的 `main`（缺口還沒補）時 L7、L8、L10 不是 `PASS`；L5、L6、L9、L11 的「故意弄壞」驗證有可重跑的做法。檔案分工：P0d 不動 `README.md`、`CLAUDE.md`、`docs/claims/`、`docs/transcripts/`、`docs/plain-style-guide.md`。新 tag 等 PR 併進 `main` 後由指揮窗打。
- 完成的樣子：兩個 repo 各一支 PR 併進主幹；新章的 tag 由指揮窗在 merge commit 上打；L1–L11 全 `PASS`。
- 依賴：P0c
- 先行章：無
- 執行者：`session:local_291204f3-5fc5-4dea-9029-a4b5f237722c`（2026-11-25 派出，sonnet）；分支／工作鍵 `newhand31/go-shop:feat/p0d-pay-and-orders`、`newhand31/shop-contract:feat/p0d-gates`
- 點頭：2026-11-24
- 狀態：accepted
- 證據：完成。newhand31/go-shop#32 已併（merge commit `57b168f`，head `54929d5`），tag `ep14-pay-and-orders` 打在這個 merge commit 上；newhand31/shop-contract#2 已併（merge commit `7373bff`，head `04f15ab`，`go-shop` 併完後重跑 CI 是綠的）。合併依據：作者在規劃窗授權指揮窗審查與合併（由規劃窗轉達），驗收指令過、全新 checker 通過、指揮窗沒有疑慮才併。上一版交接寫「shop-contract#2 沒有新 commit」是過期資訊：`04f15ab` 修了 L6 的兩題。指揮窗 2026-11-25 第 2 輪驗收（全新 clone）：`go build`、`go vet`、`go test`、`claimcheck -strict` 結束碼 0（148 條過）；契約全跑對 P0d 分支結束碼 0，L1–L11 全 `PASS`；對併之前的 `main` 結束碼 1，L7、L8、L10 是 `FAIL`（L2、L6 也紅，因為當時 `main` 沒有兩支新 API）；`scripts/mutation-check.sh` 的五個故意弄壞驗證（5、6、6b、9、11）都被抓到；改動都在檔案清單內，既有 tag 沒動。全新 checker 第 2 輪：通過，0 個高、0 個中、5 個低，三個中等問題都修掉，交易編號的新格式對過綠界官方文件。規劃窗另開的一個獨立 checker 結論相同（0 高、0 中）。兩個 checker 的結論檔只在本機。留下的低等問題記在「其他紀錄」。跑契約測試的注意事項：這台機器的埠 15432 被另一個專案的資料庫占用，要帶 `SC_POSTGRES_PORT=25432`；`SRC_DIR` 要寫成 `C:/…` 的形式，寫 `/c/…` 時 `mutation-check.sh` 匯不出原始碼。以下是第 1 輪的紀錄（當時 go-shop#32 的 head 是 `44a274b`）。指揮窗 2026-11-25 第 1 輪驗收：兩個 head 都在 origin；改動都在檔案清單內；既有 tag 的 sha 沒變；全新 clone 上 `go build`、`go vet`、`go test`、`claimcheck -strict` 結束碼 0（148 條過）；契約全跑對 P0d 分支結束碼 0，L1–L11 全 `PASS`；同一份契約測試對 `go-shop` 的 `main` 結束碼 1，L7（結帳後寄信、信件伺服器斷線後補寄）、L8（三項檢查）、L10（log 裡的追蹤編號）是 `FAIL`，符合「缺口沒補時不是 `PASS`」。全新 checker 第 1 輪：不過，0 個高、3 個中、9 個低。三個中等問題：L6「開始付款兩次」比對簽章，跨秒時正確的後端也會紅；L6「只開始付款不會入帳」的檢查永遠不會失敗；每張付款表單用同一個交易編號，綠界可能拒絕第二次付款（未證實，要查官方文件）。已請執行窗修

### P0e1 示範店面前三段

- id：P0e1
- 目標：示範店面前三段：一個 Next.js 店面，就是 `shop-web` 的 `apps/next` 最小版，先做商品、購物車、結帳（現有的 6 支 API 就夠用），後端網址用設定切換。每個事故一支 Playwright 腳本，自動錄下「事故發生」與「事故不再發生」兩段畫面。產線能把錄好的片段插進分鏡。作者 2026-11-24 同意先做這三段，P0a 或 P0c 的線一空出來就開
- repo：shop-web、go-shop-video
- 檔案：`shop-web` 整個 repo
- 驗收指令：`pnpm verify`（typecheck、lint、build、E2E 對 `go-shop` 的 `main`）exit 0；`pnpm record ch05` 產出事故發生與事故不再發生兩段錄影。
- 完成的樣子：店面能走完商品、購物車、結帳，並錄下第 5 章的兩段畫面。
- 依賴：無
- 先行章：無
- 執行者：`agent:worker`（2026-11-24 派出）；分支／工作鍵 `newhand31/shop-web:feat/storefront-first-three`
- 點頭：2026-11-24
- 狀態：accepted
- 證據：完成。PR `newhand31/shop-web` 1 號已併（merge commit `0b16268`，作者 2026-11-25 說由指揮窗併），兩輪修正後 head 含 `42a5942`、`13549ed`（repo 是私人的）。指揮窗從全新 clone 跑安裝、`pnpm verify`、`pnpm record ch05` 都 exit 0，跑前跑後 `go-shop` 的 worktree 清單完全相同。全新 checker 第 3 輪：通過，0 個高、1 個中、3 個低。剩下的中等問題：兩個啟動器同時跑時，後到的失敗後會清掉先到的暫時 worktree（只傷啟動器自己的暫存）。第 5 章的事故補丁查過是真的改後端，沒有造假。第 6 章超賣的錄影還沒做，留到 P0b 做到那一章時補。產線插入錄影片段的部分等 P0a 的分支併進產線 `main` 再做

### P0e2 示範店面後兩段

- id：P0e2
- 目標：示範店面後兩段：付款與查訂單，補上對應事故的 Playwright 腳本。同一片修 P0e1 留下的中等問題：啟動器拿不到鎖時，收尾不能清掉另一個啟動器的暫時 worktree
- repo：shop-web
- 檔案：`shop-web` 整個 repo
- 驗收指令：全新 clone 上 `pnpm install --frozen-lockfile && pnpm verify` exit 0（E2E 對 `go-shop` 的 `main`，涵蓋付款成功與查訂單三種狀態）；`pnpm test:scripts` exit 0，含啟動器鎖的新測試；`pnpm record ch14`（前端沒地方付錢）與 `pnpm record ch09`（庫存被佔）各 exit 0、各產出事故與修好兩段錄影；`pnpm record ch05` 仍然 exit 0。
- 完成的樣子：店面能走完付款與查訂單，對應事故各有一支錄影腳本；啟動器的鎖問題修掉。
- 依賴：P0e1,P0d
- 先行章：無
- 執行者：`session:local_6a2b2027-1ed9-40b2-9515-ea2543750e80`（2026-11-25 派出，sonnet）；分支／工作鍵 `newhand31/shop-web:feat/p0e2-pay-and-orders`
- 點頭：2026-11-24
- 狀態：accepted
- 證據：完成。PR `newhand31/shop-web#2` 2026-11-26 由第五個指揮窗合併（merge commit `62dbdf5`，兩個 parent，分支沒刪），合併時 head `6664804`、PR 沒有 CI。修正兩輪：第 1 輪的中等問題（啟動器把整個環境變數傳給後端，設了綠界正式商店變數會打到正式站）第 2 輪確認修掉；第 2 輪 `pnpm verify` 因付款導頁競速結束碼 1，第 3 輪確認修掉。第 3 輪驗收由 tick 在全新 clone（HEAD `6664804`）跑：安裝、`pnpm verify`、`pnpm test:scripts`、`pnpm record ch14`、`pnpm record ch09`、`pnpm record ch05` 都結束碼 0，跑前跑後 `go-shop` 的 worktree 清單相同。全新 checker 第 3 輪（增量 `5964324..6664804`）：通過，0 高、0 中、2 低，結論檔只在本機。指揮窗合併前自己讀過 `scripts/lib/backend.mjs` 的 `apiEnv`：後端只繼承 12 個系統變數的白名單，綠界三個商店變數最後強制清空、`extra` 蓋不回來。兩個低等問題沒修，記在「其他紀錄」。各輪細節在本檔的 git 歷史裡。

### P0f 產線中文配音版

- id：P0f
- 目標：產線從分鏡的 `zh` 用 BreezyVoice 產生中文配音，每個系列**另外上傳一支中文長片**（作者 2026-11-26 定：「另外上傳」）。中文長片的時間軸照中文配音重排，有自己的章節時間戳與中文字幕，不用 YouTube 多語言音軌。英文口播仍是內容正本，中文稿照英文稿翻。中文長片上傳到另開的中文 YouTube 頻道（作者 2026-11-26 定：「另開中文頻道」）。頻道由作者建，上傳由作者做，排程不碰。中文頻道有自己的中文 Short：燒中文字幕，結尾指向中文長片的對應章節。英文頻道的 Short 不變。要做的四件事：①產線能用中文配音當時間軸主軸 render 中文版（段落長度跟中文配音走，畫面跟著延長）；②中文念法對照表與中文念錯檢查（whisper 用多語模型）、中文配音 CER 檢查；③中文長片組裝：中文章節時間戳、中文字幕檔；④章長檢查分開看英文版與中文版。用 ch05 當試作。試作要加量 BreezyVoice 在 GPU 上的速度：每分鐘運算能產出幾秒音訊。這個數字決定「中文版」第 2 條要不要落後一個系列。
- repo：go-shop-video、go-shop
- 檔案：`go-shop-video` 整個 repo；`go-shop` 的 `docs/plain-style-guide.md`（中文稿要念得順的規則）
- 驗收指令（2026-12-03 第十六個指揮窗改寫成 cs-ch01）：產線分支 `feat/p0f-zh-voice` 的全新 clone 上 `npm ci`、`uv sync --frozen`、`npm test`、`npm run typecheck`、`VERIFY_COLD=1 npm run verify` 都 exit 0；cs-ch01 清快取（Kokoro、BreezyVoice、whisper 都 0 段來自快取）重建中文版 exit 0，且由新增的程式檢查（進 `verify` 或獨立 `npm run verify:zh -- cs-ch01`，exit 0 才算過）確認：中文版成片長度等於中文配音加 pad（誤差 ≤0.5 秒）、中文 SRT 每句時間落在對應中文配音段落內、en 與 zh 句數相同、中文念錯檢查 `PRONUNCIATION_STRICT=1` 通過、中文配音以 whisper 多語模型轉回文字對中文稿逐段算 CER，全章 CER 在門檻內；cs-ch01 英文版成片、英文音軌與兩條 SRT 的既有檢查結果不變；試作回報 BreezyVoice 在 GPU 上「每分鐘運算產出幾秒音訊」。CER 門檻：執行窗先量 cs-ch01 實測值與逐段分布，提出門檻（例如全章 ≤ 實測值＋緩衝），指揮窗轉作者點頭後寫死進檢查；寫死前驗收不算過。
- 完成的樣子：ch05 有一支中文配音版，時間軸、章節時間戳、中文字幕都對得上中文配音，作者看過說可以；之後各系列都能出一支另外上傳的中文長片。
- 依賴：P0b
- 先行章：cs-ch01（2026-12-01 改：作者想先看 C# 中文版，素材用已驗收的 cs-ch01 冷跑產出，分鏡已有 zh）；原定 ch05
- 執行者：`session:local_d6581f82-935e-411f-9f12-253c831a5eb9（工作鍵 local/go-shop-video:feat/p0f-zh-voice-2）`，接手前窗，同分支 `feat/p0f-zh-voice`，產線 worktree `go-shop-video-p0f`；前窗 `session:local_716ee482-1a9b-41cc-8111-6de056346a6d（工作鍵 local/go-shop-video:feat/p0f-zh-voice）`，sonnet，卡由第十六個指揮窗 2026-12-03 出，作者 2026-12-03 點卡
- 點頭：2026-12-01（作者在第七個指揮窗原話「我想先看到C#中文，CosyVoice 授權是?」，由第七個指揮窗轉達為對 P0f 的點頭、先行章 cs-ch01）
- 狀態：accepted
- 證據：**accepted（2026-12-07 第十九個指揮窗）**：全新 clone 冷跑與 `verify:zh -- cs-ch01` 通過、全新 checker r2 PASS（0 高、0 中、3 低，結論檔 `checker-p0f-r2.md`）；作者看過中文成片回「可以，併進產線」。產線本機 `main` `--no-ff` 併成 2e3daca（tree 與 7f2c7b0 相同），併後 `npm test` 106 過、`typecheck` exit 0。**修正第 1 輪驗收通過，等作者看中文成片（2026-12-07 第十九個指揮窗）**：全新 clone `gsv-cold-c19`（7f2c7b0）`VERIFY_COLD=1 npm run verify:zh -- cs-ch01` exit 0：BreezyVoice 43 段合成、0 快取、0 重用，whisper 43 段、0 快取，全章 CER 4.41%（98/2222），7 句標記，成片 845.3 秒等於中文配音加 pad，205 句中文字幕；同一 clone `EP=cs-ch01 npm run build` exit 0（英文 43 段、0 快取、9.9 分鐘、0 句標記、205 cues）。本次 BreezyVoice 速度每運算分鐘約 10.5 秒音訊（運算 4661 秒、載入 395 秒），遠慢於上次的 42.6，原因未查；是否啟用「中文版落後一個系列」由作者決定。下一步：作者點頭後 `--no-ff` 併進產線 `main`。**修正第 1 輪驗收中（2026-12-07 第十九個指揮窗）**：產線 `feat/p0f-fix1` head 7f2c7b0（87cc8b9、8736196、7f2c7b0）。指揮窗全新 clone 上 `npm ci`、`npm run setup`、`uv sync --frozen`、`npm test`（106 過）、`npm run typecheck`、`VERIFY_COLD=1 npm run verify` 都 exit 0（Kokoro 12 段、whisper 12 段，0 段來自快取）；全新 checker r2 PASS（0 高、0 中、3 低），結論檔 `checker-p0f-r2.md`。還欠：cs-ch01 中文 GPU 冷重建＋`verify:zh`（等顯卡；執行窗自述的 CER 4.41% 不算驗收），之後作者看中文成片、`--no-ff` 併進產線 `main`。以下是先前紀錄。**修正第 1 輪已派（2026-12-07 第十八個指揮窗）**：P0g 併進產線 `main`（8fd1756）後，SendMessage 請 P0f 窗 `local_d6581f82-935e-411f-9f12-253c831a5eb9` 從 8fd1756 開 `feat/p0f-fix1`，修 `checker-p0f-r1.md` 的 M1–M4、zh render 逾時，低等能修就修；檔案限 `scripts/`、`src/`、`config/`、`tests/`、`README.md`、`state/`。回報後指揮台冷跑、開全新 checker 第 2 輪。**驗收第 1 輪 FAIL，修正排在 P0g 併進產線 `main` 之後（2026-12-07 第十八個指揮窗）**：全新 clone `gsv-cold-p0f-r18`（8f205ed）冷跑：`npm ci`、`uv sync --frozen`、`typecheck` exit 0；`npm test` 與 `VERIFY_COLD=1 verify` exit 1（fixture 設定的 `whisperZh.maxCer` 仍是 null、真設定是 0.05，P0g 分支 461acdb 已修同一處）；`verify:zh -- cs-ch01` 冷跑 voice 43 段、whisper 43 段都 0 快取，全章 CER 3.92%（87/2218，最差 s32 17.6%），但 render 步驟 remotion「setting up the headless browser」逾時 30 秒，重跑兩次同處失敗，沒有中文成片；英文 `EP=cs-ch01 npm run build` exit 0（配音 592.09 秒；全新 clone 要先 `npm run setup` 才有 Kokoro 模型，文件缺口）。BreezyVoice GPU 速度：每運算分鐘約 42.6 秒音訊（含載入約 27.7）。全新 checker r1 FAIL（0 高、4 中、9 低），結論檔 `checker-p0f-r1.md`（第七個指揮窗共用筆記資料夾）：M1 `config/pronunciation.zh.json` 三條 `"\b"` 規則被 JSON 解成 backspace、永不生效；M2 `PIPELINE_CONFIG` 能讓 maxCer 變 null、照樣 exit 0；M3 每段最後一句之後多念的字不算進 CER；M4 `VOICE_ZH_REUSE_DIR` 重用 wav 不驗稿、會騙過冷跑檢查。修正連同 render 逾時、fixture 一起交回配音窗 `local_d6581f82…`；因為與 P0g 動同一批產線檔、且同時最多兩條線，等 P0g 併進產線 `main` 後從新 `main` 開修正分支。**2026-12-06 交接：P0f 驗收沒跑完**：第十七個指揮窗派的冷跑 worker 與 checker 在 app 重啟時中斷，沒有留下結論檔或 clone；下一窗要重派（同樣的驗收指令，checker 結論檔 `checker-p0f-r1.md`）。**驗收中（2026-12-04 第十七個指揮窗）**：配音窗把 `feat/p0f-zh-voice`（cb76b9e）以 --no-ff 併進產線本機 `main`（merge commit 8f205ed，parents 2d5490b、cb76b9e，`git show` 實查；22 檔）。它自述冷重建 `verify:zh` exit 0、CER 4.19%（未驗）。併時沒有審查戳記。指揮窗派 worker 在全新 clone 冷跑驗收指令，並開全新 checker 第 1 輪（結論檔 `checker-p0f-r1.md`，在第七個指揮窗的共用筆記資料夾）。作者還沒看過 cs-ch01 中文成片。P0f 已空出線，P0g 已出卡待作者點。**2026-12-04 第十七個指揮窗實查：中英夾雜念法表已 commit，重合成中**：產線 `feat/p0f-zh-voice` 新增 1a50cae、7de3d91、9ec1700、a66e002、4eabc6a（本機，`git log main..` 實查）；4eabc6a 是中英夾雜念法表、CER 不計英文單位。產線 `state/TODO.md` 記作者 2026-12-04 的答覆：CER 全章 ≤5%、單句 30% 只標記；中文章長暫定 480–1200 秒；中英夾雜（念得對的術語照英文念，長識別字改寫成中文描述）；畫面英文不翻；加 opencc；whisper 用 medium。`node scripts/voice.mjs` 09:11 起在跑；GPU 同時被 vault 的 `yt_asr.py` 佔用（11.5/12 GB）。待：strict 念錯、CER 實測、`verify:zh`、全新 clone 冷重建。**2026-12-03 第十六個指揮窗：程式完成、等 GPU**：產線 `feat/p0f-zh-voice` 有 c9cfee7、71432ed、6d58cfa（本機，指揮窗 `git log main..` 實查；改動 21 檔都在產線 repo）。執行窗回報全新 clone（71432ed）`npm ci`、`uv sync --frozen`、`npm test`、`typecheck`、`VERIFY_COLD=1 verify` 都 exit 0（Kokoro、whisper 各 12 段冷跑），指揮窗讀 verify log 結尾確認。中文冷重建、`verify:zh`、CER 實測等 GPU：llama-server（作者本機模型）佔約 5.6 GB，等作者決定能不能關。錄影用 P1 第二段 shop-web worktree 的 `recordings/`（以 `SHOP_RECORDINGS_DIR` 指定，不進 repo）。待作者答：中文章長 480–1200 秒、畫面英文字不翻、加 opencc 讓英文快取重跑一次、CER 門檻（實測後提）。**派工前待定處理（2026-12-03 第十六個指揮窗）**：①P0b 已 accepted，P0f 接 P0b 的線（另一條是 P1）；②P0b 產線分支已併進產線 `main`（2d5490b），沒有重疊的寫入窗，檔案不限縮，P0f 從產線 `main` 開 `feat/p0f-zh-voice`（產線沒有 origin，驗收看本機分支 sha）；③GPU：執行窗正式跑 BreezyVoice 前先跑 `nvidia-smi` 看顯示記憶體與是否有 ComfyUI 行程，被佔用就停下回報、不搶；④驗收指令已改寫成 cs-ch01；CER 門檻改成先量再定（見驗收指令）。產線 `main` 工作樹有一個不是本計畫的未追蹤資料夾 `episodes/measure01/`，P0f 不得動它。**派工前待定（2026-12-01 第十二個指揮窗）**：①兩條線上限不放寬：作者 2026-12-01 在第七個指揮窗答「先完成目前，再排入」，P0b 與 P1 先做完手上的；作者 2026-12-01 在第十二個指揮窗再定「等 P0b 做完再派」，P0f 接 P0b 的線（也避開跟 P0b 產線檔案重疊）；②P0f 檔案（產線整個 repo）跟 P0b 12 章窗重疊，派前要嘛限縮到新增的中文配音模組與 `episodes/cs-ch01` 的 zh 輸出、要嘛排在 12 章窗改完 `scripts/`、`src/` 之後；③BreezyVoice 正式跑要 GPU，要跟跑 ComfyUI 的窗協調時段；④驗收指令草案還寫 ch05，派前改寫成 cs-ch01。**2026-11-26 試聽（規劃分支窗 `local_ca39491d-38f1-4ddc-bfcc-11efd8a096ff` 做、轉達）**：取 ch05 前 9 段，中文稿取 P0b 分支上的 ch05 分鏡，沒有新下載（用本機已有的 BreezyVoice 映像與模型 volume）；試聽檔在產線 repo 的 `out/experiments/zh-voice-trial/`（gitignored）。結果：英文 af_heart 110.6 秒；BreezyVoice（台灣口音）140.1 秒，9 段裡 8 段比英文長，最長 2.99 倍；Kokoro zh 92–101 秒但是大陸口音。作者聽完選「BreezyVoice」。後果：BreezyVoice 塞不進英文時間軸，所以交付預設改成方案 B：另外上傳一支中文版，時間軸照中文配音重排，不用多語言音軌。作者 2026-11-26 確認方案 B（被問「另外上傳中文版，還是同一支片掛中文音軌」，回答「另外上傳」），本節目標已照 B 改寫；下面原始紀錄裡關於多語言音軌與 YouTube 進階功能權限的部分不再適用。效能：CPU 上每段約 20 分鐘以上（ComfyUI 佔了約 10 GB 顯示記憶體、RAM 吃緊），正式跑要用 GPU，要跟跑 ComfyUI 的窗協調時段。授權：已查證（2026-12-01 第七個指揮窗，gh api 與 Hugging Face API）：FunAudioLLM/CosyVoice 程式碼 Apache-2.0、CosyVoice-300M 模型 apache-2.0、mtkresearch/BreezyVoice 程式碼 Apache-2.0、MediaTek-Research/BreezyVoice 模型卡 apache-2.0，沒有額外的商用或用途限制；說明欄照 Apache-2.0 註明來源致謝。Short 維持英文。whisper CER 檢查試聽時因記憶體不足（mkl_malloc）沒跑成，已加進驗收草案。先前的「試作第一步」與聲音候選段落由這次試聽取代。以下為加入本片時的原始紀錄：還沒開始。2026-11-26 由討論窗 `local_3f1e9053-962a-4d4b-98a1-ea4c98c43289` 轉達作者的方向，第五個指揮窗寫入；作者只同意了方向（「對，加中文音軌」），還沒點頭讓它自動推進，所以點頭欄空著、tick 不派，decision 也還沒記。依賴寫 P0b，實際要等的是 P0b 的產線分支併進產線 `main`（兩片都改 `go-shop-video` 整個 repo），不必等 P0b 的 13 章全做完；派工時由指揮窗判斷。先行做法：先出聲音試聽給作者選，再做整章；作者看 P0b 先行章時同一次聽中文音軌。聲音候選（2026-11-26 查官方頁，速度與念法都沒實測）：Kokoro v1.1-zh（程式與權重 Apache-2.0，最輕，非台灣口音）；BreezyVoice（MediaTek Research，Apache-2.0，台灣華語，CPU 官方說可行但沒給速度，安裝較難）；MeloTTS（MIT，有中英混合聲音，非台灣口音，權重授權未確認）。排除：F5-TTS（權重 CC-BY-NC）、IndexTTS（授權說法互相矛盾）。試作第一步：拿 3 分鐘的稿量量各候選在 CPU 的合成速度，聽 goroutine、middleware、C# 的念法。YouTube 端（官方說明頁 answer 13338784）：多語言音軌要頻道有「進階功能」權限，沒有訂閱數門檻；長片與 Short 都支援；音軌是純音訊檔、長度大致等同影片、發佈後可補，替換要先刪再傳；自動配音不支援英翻中。**作者要先確認**頻道有沒有這個權限（YouTube Studio 的「語言」頁）；沒有就回頭重談方案。試作時要問作者：Short 燒的是英文字幕，要不要另出燒中文字幕的中文 Short；中文稿現在是照字幕寫的（每句 30 字內），念起來順不順。建議（還沒定）：P1–P7 的「每章的驗收」表加一列「中文音軌存在、長度對得上、中文念錯檢查過」，等本片通過再改表。

### P0g 組裝 Go 英文長片＋公開前清理

- id：P0g
- 目標：把 P0b 的 13 章接成第一支能上傳的 Go 英文長片，並清掉公開前必清的項目。五件事：①重新渲染 ch09、ch12（P0b 預告卡修正後這兩章沒重渲染完，`out/` 不進 git）；13 章成片都要出自同一個產線 commit，舊產線 commit 渲染的章要重渲染，或用渲染戳記證明輸入沒變。②修 N4：Double 11／Singles' Day 全系列只留一種說法（執行窗提選哪個、理由寫進 PR），動到口播的段要重配音、重對齊，`go-shop` 的逐字稿與主張跟著改；更新過期的 `go-shop` `docs/transcripts/chapters.txt`，內容等於長片的章節時間戳。③跑 `npm run longfilm` 接 13 章，照「長片的驗收」驗。④公開前清理：產線分鏡的 `repo` 欄改成環境變數或 gitignored 設定（見「其他紀錄」）；`go-shop` `docs/plans/2026-11-17-trial-v1.md` 第 7 行的本機路徑，以及 `go-shop` 整棵樹的其他本機路徑。⑤影片說明欄草稿：章節時間戳、repo 連結、Kokoro 與 BreezyVoice 的 Apache-2.0 致謝。成品交作者看。
- repo：go-shop-video、go-shop
- 檔案：`go-shop-video` 的 `episodes/**`（不含 `episodes/measure01/`）、`scripts/`、`src/`、`tests/`、`config/`、`README.md`、`state/`；`go-shop` 的 `docs/transcripts/**`、`docs/claims/**`、`docs/plans/2026-11-17-trial-v1.md`、`docs/release/**`（新增，說明欄草稿），以及本機路徑命中的檔（逐檔列在 PR 說明）
- 驗收指令：全部 exit 0。①產線分支 `feat/p0g-longfilm` 全新 clone 上 `npm ci`、`uv sync --frozen`、`npm test`、`npm run typecheck`、`VERIFY_COLD=1 npm run verify`。②在組裝用的 checkout 跑新增的程式檢查 `npm run verify:long`（進 `npm test` 要有測試），它要確認：13 章的 `out/chNN.mp4`、`.en.srt`、`.zh.srt` 都在；每章有渲染戳記（例如 `out/chNN.render.json` 記產線 commit 與分鏡雜湊），分鏡雜湊等於目前 HEAD 的分鏡；`out/long.mp4` 長度等於 13 章長度總和（誤差 ≤1 秒）；`long.mp4` 只有一條影像、一條音訊、沒有字幕軌；`long.chapters.txt` 13 行、第一行 `0:00`、每章 ≥10 秒、標題等於分鏡 `title.en`；`long.en.srt`、`long.zh.srt` 時間遞增不重疊、最後一句不超過長片長度；每章英文配音 480–600 秒。③動到口播的章（ch09、ch12 若有改、N4 涉及的章）`PRONUNCIATION_STRICT=1` align 與 captions exit 0，Kokoro 與 whisper 對改過的段不走快取。④產線分支與 `go-shop` 分支 `git grep -nE "[A-Za-z]:[/\\\\](Users|w)[/\\\\]|AppData" -- . ":!docs/plans/2026-11-24-polyglot-program.md"` 都沒有命中（排除本計畫檔，因為它自己寫著這些樣式；本計畫檔不寫真的本機路徑），另用作者帳號名再搜一次、只回報有沒有命中，不把帳號名寫進任何檔。⑤兩個 repo 同樣排除本計畫檔後 `git grep -nE "Double 11|Singles'? Day"` 只剩選定的那一種說法。⑥`go-shop` 分支 `go run ./cmd/claimcheck -strict` exit 0；`diff docs/transcripts/chapters.txt <組裝 checkout>/out/long.chapters.txt` exit 0；說明欄草稿 `grep -c` 找得到 `Kokoro`、`BreezyVoice`、`Apache-2.0`，章節段等於 `long.chapters.txt`。
- 完成的樣子：作者拿到一支 13 章、約 2 小時的英文長片（`long.mp4`）、兩條 SRT、章節時間戳與說明欄草稿，看過說可以；兩個 repo 沒有本機路徑；N4 統一。上傳由作者做。
- 依賴：P0b,P0f
- 先行章：無（P0b 各章已 accepted）
- 執行者：`session:local_9f50ce09-9099-4edc-b7e1-8a41d6ef1c5b`（sonnet，第十七個指揮窗出卡、作者 2026-12-04 點卡），工作鍵 `local/go-shop-video:feat/p0g-longfilm`、`newhand31/go-shop:feat/p0g-longfilm`
- 點頭：2026-12-04
- 狀態：accepted
- 證據：**accepted（2026-12-07 第十八個指揮窗）**：作者看過說「可以，幫我併」。指揮窗 `gh pr merge 60 --merge --match-head-commit`：`newhand31/go-shop#60` MERGED（merge commit 4ff4c85，分支保留）；產線本機 `main` `git merge --no-ff feat/p0g-longfilm`（merge commit 8fd1756，親代 8f205ed、4462146）。成片在組裝 checkout `out/long.mp4`，上傳由作者做。審查依據是 `checker-p0g-r2.md`（未另打 verdict.py 戳記）。P0f 修正線因此空出、已派。**第 2 輪機器驗收與審查全過，等作者看成片（2026-12-07 第十八個指揮窗）**：冷跑 worker（log `gsv-p0g-r2logs/`）：全新 clone 4462146 `npm ci`、`uv sync --frozen`、`npm test`（96 過）、`npm run typecheck`、`VERIFY_COLD=1 npm run verify` 都 exit 0，Kokoro／whisper 12 段 0 快取；組裝 checkout `verify:long` ok 13 章 122.9 分，long.mp4 7375.709 秒、1 影像 1 音訊 0 字幕、13 章總和差 0.04 秒，13 份戳記 commit a467a69、dirty=false；複本換掉 ch03.mp4 後 verify:long exit 1（mp4Hash 不符）；兩 repo 無本機路徑、無帳號名；英文只剩 Singles' Day（「雙 11」只在中文舊稿 ep01／ep10 與 go-shop 中文文件，不在長片）；go-shop 85400ad claimcheck 150 passed；chapters.txt 等於 long.chapters.txt；說明欄 Kokoro 1、BreezyVoice 1、Apache-2.0 2。全新 checker 第 2 輪增量複審 PASS（0 高、0 中、1 低、3 資訊），結論檔 `checker-p0g-r2.md`：M1–M3、L1–L5 都修好，checker 自做 mp4 翻位元、改戳記、刪 manifest、改 code.json、改 clip 等突變都變紅；低：`sourceRepoPath` 兩條解析路徑沒測試。作者看過說可以後：併 `newhand31/go-shop#60`（head 85400ad）、產線 `git merge --no-ff feat/p0g-longfilm`（4462146），標 accepted。**修正第 1 輪已交，第 2 輪驗收中（2026-12-07 第十八個指揮窗）**：實查產線 `feat/p0g-longfilm` 4462146（461acdb 之上 a467a69、4462146），PR 60 head 85400ad；組裝 checkout `out/` 13 章已用 a467a69 重新戳記（render.json 含 codeHash、clipsHash、mp4Hash），long.* 重接。指揮台重派冷跑 worker（log 在 `gsv-p0g-r2logs/`，含換 mp4 的突變）與全新 checker 第 2 輪增量複審（結論檔 `checker-p0g-r2.md`）。ch09 的冷跑與 checker 在上一個行程結束時中斷，也已重派。**冷跑全過、checker r1 FAIL，修正第 1 輪已交（2026-12-07 第十八個指揮窗）**：實查產線 `feat/p0g-longfilm` 461acdb（main=8f205ed 之上 4 個 commit：ae35c09、8551cf6、4141242、461acdb），PR 60 head 03cab78。改動清單外：產線 `.gitignore`、`package.json`，go-shop `state/TODO.md`，checker 判合理無夾帶。CPU 冷跑 worker（`CUDA_VISIBLE_DEVICES=-1`）①–⑥全 exit 0：全新 clone verify Kokoro／whisper 12 段 0 快取；`verify:long` ok 13 章；ffprobe long.mp4 7375.709 秒、1 影像 1 音訊無字幕軌、13 章總和差 0.04 秒；13 份 render.json 都是 8551cf6、dirty=false，ch01／09／12 分鏡雜湊自算相符；chapters 13 行、兩條長 SRT 各 2407 句遞增不重疊；每章英文配音 503.4–568.0 秒；ch09、ch10、ch12 strict voice／align／captions 0 快取、0 句念錯；兩 repo 無本機路徑、無帳號名；只剩 Singles' Day；claimcheck 150 passed；chapters.txt 與說明欄章節段等於 long.chapters.txt。log 在 `gsv-p0g-r18logs/`。全新 checker r1 FAIL（0 高、3 中、5 低），結論檔 `checker-p0g-r1.md`：M1 渲染戳記漏 code.json 與 clip 錄影；M2 戳記沒綁輸出 mp4，換舊 mp4 仍過；M3 go-shop `docs/claims/ch10.json:3` 標題仍是「雙 11」。已 SendMessage 送回執行窗修（含 L1–L5）。**到可驗停點、待驗收（2026-12-06 第十七個指揮窗交接）**：執行窗自述 13 章同一 commit 重渲染、驗收①–⑥都 exit 0、`long.mp4` 7375.7 秒（未驗）。`newhand31/go-shop#60`（head 03cab78）OPEN，`gh pr view` 實查；產線分支 `feat/p0g-longfilm` 在本機（自述 ae35c09 起數個 commit，未實查）。下一窗：照 orchestrate 第 3 節實查兩邊 sha、改動在清單內、全新 clone 跑①④⑤⑥、組裝 checkout 跑②，再開全新 checker 第 1 輪；過了才把成片交作者看。`docs/plans/2026-11-17-trial-v1.md` 原本由另一個窗宣告；2026-12-04 第十七個指揮窗 `coord list` 實查沒有 go-shop 的其他開著的認領，P0g 可以改它第 7 行。`go-shop` 是公開 repo，本機路徑已在 git 歷史裡；P0g 只清 tip，要不要改寫歷史由作者決定。2026-12-04 實查成片位置：產線 worktree `gsv-p0c`（`feat/p0b-chapters-a` 218cdad）有 ch01–04、06–08、10、11、13 的 mp4，缺 ch09、ch12；ch05 在產線 worktree `gsv-p0b`（4a16a89，2026-11-27 渲染）。**依賴欄原附註（2026-12-16 移來，欄位只留片 id）**：線：排在 P0f 之後（作者 2026-12-04 原話「排在 C# 中文配音之後」）：P0f 的 cs-ch01 先行章做完、空出線之後才派，維持同時最多兩條線。P0f 與 P0g 都會動產線的 `scripts/`、`src/`、`config/`，所以 P0g 要從 P0f 併進產線 `main` 之後的 `main` 開分支。

### P0h 中文版畫面字卡跟中文口播

- id：P0h
- 目標：分鏡字卡欄位（label、kicker、title、subtitle、heading、items）改存 `{ en, zh }`；中文版 render 用 zh 字卡，zh 字卡是同段 zh 口播的濃縮、平實體；程式名詞原樣，程式碼、終端機、店面畫面不翻；產線加「zh 字卡用詞對同段口播」檢查；中文縮圖；C# ch01 中文成片重 render。
- repo：go-shop-video（本機）
- 檔案：派之前定（分鏡格式與 render，跟 P0f、P1 配音線同一批檔）
- 驗收指令：派之前寫成可執行指令
- 完成的樣子：中文成片的字卡是中文且對得上同段口播；英文版畫面不變。
- 依賴：P0f
- 執行者：
- 點頭：
- 狀態：planned
- 證據：等配音線空出再派（2026-12-16 由依賴欄移來）。2026-12-09 由 go-shop 指揮窗 `local_83169718` 轉達作者決定（收窄 12-04「畫面英文不翻」）。決策 PR（分支 `feat/zh-scene-cards-decision`）查詢時還不存在；決策已進 main（`newhand31/go-shop#62` MERGED，0ce2af7，`state/decisions/2026-12-09-030632-7bd1372b.md`，指揮窗實查）。

### P1 C# 系列

- id：P1
- 目標：C# 系列 13 章：程式碼、tag、主張清單、一支長片、Short
- repo：cs-shop
- 檔案：`cs-shop` 整個 repo（待建，先建成私人的）
- 驗收指令：分兩段派。**第一段（2026-11-26 派）只做 ch01 的程式、tag 與主張，不做配音與影片**，因為產線 `go-shop-video` 整個 repo 正被 P0b 改著，兩片的檔案不能重疊。第一段的檔案：`cs-shop` 整個 repo，加上 `shop-contract` 的 `backends/cs-shop.sh`、`backends/cs-shop.Dockerfile`（若需要）與 `README.md`／`docs/gaps.md` 裡講 backend 清單的段落。第一段的驗收指令，全部 exit 0：① `gh repo view newhand31/cs-shop --json visibility -q .visibility` 印 `PRIVATE`；② `cs-shop` 的 tag `ep01`（照 `go-shop` 的集數 tag 命名）在 origin，在它的乾淨 checkout 上 `dotnet build` 與 `dotnet test` exit 0；③ 在 `go-shop` 用 `go build -o <暫存>/claimcheck.exe ./cmd/claimcheck` 建出檢查器，到 `cs-shop` 的 `ep01` checkout 跑 `<暫存>/claimcheck.exe -strict docs/claims/ch01.json` exit 0，每條主張有 `claim_en`；④ `shop-contract` 的分支上 `BACKEND=cs-shop LEVEL=1 SRC_DIR=C:/<cs-shop 的 ep01 checkout> SC_POSTGRES_PORT=25432 ./run.sh` exit 0；⑤ 同一分支上 `BACKEND=go-shop SRC_DIR=C:/<go-shop main 的 checkout> SC_POSTGRES_PORT=25432 ./run.sh` 的結果跟 `shop-contract` 的 `main` 一樣（go-shop 不被改壞）；⑥ `cs-shop` 與 `shop-contract` 的分支 `git grep -nE "C:[/\\\\]Users|AppData"` 沒有命中，沒有密鑰。第二段（2026-11-28 第八個指揮窗派）：ch01 的英文口播與中文 CC、配音、店面錄影，照「每章的驗收」後端章欄；做完停下請作者看先行章，說可以才做其餘 12 章。第二段的檔案：產線（本機 repo，無遠端）分支 `feat/p1-cs-ch01` 只新增 `episodes/cs-ch01/**`、`episodes/cs-short01/**`，不動 `scripts/`、`src/`、`config/`、`tests/`（P0b 12 章窗正在改它們；要新的念法規則就交給指揮窗轉 12 章窗）；`cs-shop` 分支 `feat/ch01-narration` 只動 `docs/claims/**`（口播要新主張時才開，`ep01` tag 不動）；`shop-web` 分支 `feat/cs-shop-backend` 只動 `scripts/**`、`backend/**`、`README.md`，讓啟動器能起 cs-shop。產線章 id 用 `cs-ch01`：產線的章長閘門只認 `^ch\d+$`，所以驗收另外量。第二段的驗收指令，指揮窗在全新 clone 冷跑，全部 exit 0：① 產線 `git diff --name-only main...feat/p1-cs-ch01` 每一行都在 `episodes/cs-ch01/` 或 `episodes/cs-short01/` 底下；② 產線分支的全新 clone 上 `npm ci`、`uv sync --frozen`、`npm test`、`npm run typecheck`、`npm run verify` 都 exit 0；③ 同一個 clone 不設 `CLAIMS_REF`、`CLAIMS_LOCAL`、`PIPELINE_CONFIG`、`ALLOW_FAKE_TIMINGS`，`SHOP_RECORDINGS_DIR` 指向 ⑤ 錄出的資料夾，`EP=cs-ch01 npm run build` 與 `EP=cs-short01 npm run build` 都 exit 0，Kokoro 與 whisper 0 段來自快取；④ `node -e` 讀 `src/generated/cs-ch01.audio.json` 把 `seconds` 加總，落在 480–600；兩支分鏡每段的 `narration.en` 與 `narration.zh` 都非空；`cs-ch01` 的 `format` 是 `long`、`source.ref` 是 `ep01`、`claimsFile` 是 `docs/claims/ch01.json`，至少有兩段 `clip` 場景（事故發生、事故不再發生）；⑤ `shop-web` 分支的全新 clone 上 `pnpm install --frozen-lockfile`、`pnpm verify`、`pnpm test:scripts`、`pnpm record ch05` 都 exit 0，cs-shop 的錄影指令（執行窗定名，寫進 README）對 `cs-shop` 的 `main` exit 0、產出兩段錄影，跑前跑後 `go-shop` 與 `cs-shop` 的 worktree 清單相同；⑥ 有開 `cs-shop` 分支時，在該分支用 `go-shop` 建的 `claimcheck.exe -strict docs/claims/ch01.json` exit 0，`git rev-parse ep01^{commit}` 仍是 3468d70；⑦ `shop-web` 與 `cs-shop` 分支 `git grep -nE "C:[/\\\\]Users|AppData"` 沒有命中（這一條看的是 git grep exit 1）。交作者看的成品：`out/` 裡的 cs-ch01 長片、英文與中文 SRT、cs-short01、縮圖候選。**第三段（2026-11-29 第十個指揮窗規劃）：其餘 12 章的程式、tag 與主張，不做配音與影片**。理由跟第一段一樣：產線正被 P0b 12 章窗錄影、渲染，這段只動別的 repo，不搶產線。章對照 `go-shop` 的 `docs/episodes.md`：ch02–ch12 各對一集，ch13 對番外（踩坑合集，改講 C# 自己的坑，題目由執行窗在 ch13 的 PR 說明裡提，指揮窗看過再做）。`go-shop` 第 14 集補的付款、查訂單與三個設定（SMTP、訂單逾期與清掃間隔、`traceparent`）在 cs-shop 不另開一集：放進需要它的那章，該章契約等級要用到就要有，並在主張裡寫明。一章一個 PR，照章序做，前一章的 tag 打好才開下一章。第三段的檔案：`cs-shop` 整個 repo（分支 `feat/chNN`）；`shop-contract` 只能動 `backends/cs-shop.sh`、`backends/cs-shop.Dockerfile`，契約測試本身要改就停下來問指揮窗。每章的驗收指令，指揮窗在全新 clone 冷跑，全部 exit 0：① `cs-shop` 的 PR 以 merge commit 併進 `main`、分支保留，tag 打在那個 merge commit 上並推到 origin；tag 名照 `go-shop`（`ep02`…`ep12`，ch13 是 `ep13-pitfalls`）；之前的 tag 都沒移動（`ep01^{commit}` 仍是 3468d70）；② 在該 tag 的乾淨 checkout 上 `dotnet build` 與 `dotnet test` exit 0；③ 用 `go-shop` 建的 `claimcheck.exe -strict docs/claims/chNN.json` exit 0，每條主張有 `claim_en`；「改成錯的寫法測試要失敗」這類主張要帶 `output_contains`，比對到失敗的那個測試名；④ `shop-contract` 的 `main`（或只改了上面兩個檔的分支）上 `BACKEND=cs-shop LEVEL=<等級> SRC_DIR=<該 tag 的 checkout> SC_POSTGRES_PORT=25432 ./run.sh` exit 0，等級照「契約測試等級」表：ch02 是 L1，ch03–ch12 是 L(N−1)，ch13 是 L11；**④ 修訂（2026-11-29 第十一個指揮窗，ch03 執行窗提出）**：契約等級是照 `go-shop` 的 `main` 寫的，L2 的錯誤格式與 Schemathesis 會打購物車、結帳、訂單路由，L3 會查 `/metrics`，所以早期章的 tag 不可能照 L(N−1) 累計全過；`go-shop` 自己的集數 tag 也不是（`shop-contract` 的 `docs/level-matrix.md`）。改成：每章在 PR 說明列「本 tag 必過的等級清單」（用 `LEVEL=1,4,…` 跑），每個沒列進去的等級寫明缺哪條路由或功能、哪一章會補；清單只增不減，前一章過的等級這章不能掉；本章概念自己的檢查（例如 ch03 的統一錯誤格式）沒有契約等級可過時，用 `cs-shop` 自己的測試加帶 `output_contains` 的主張證明；ch12 與 ch13 的 tag 要 L1–L11 全 PASS，跟 `go-shop` 的 `main` 同一個終點。ch03 必過清單是 L1。契約測試本身不拆（拆要改 `shop-contract` 的等級，影響 `go-shop`）；⑤ 有改 `shop-contract` 時，`BACKEND=go-shop` 的結果跟 `main` 一樣；⑥ `cs-shop` 與 `shop-contract` 的分支 `git grep -nE "C:[/\\\\]Users|AppData"` 沒有命中（看 git grep exit 1），沒有密鑰。時段規則：跑 k6 併發、Docker 契約測試這類重活前，先 SendMessage 問 12 章窗。執行窗用 sonnet；context 快滿時照 wrapup 交接，不硬撐。第四段（12 章的配音與影片、shop-web 的 cs 錄影）等 P0b 的錄影渲染做完、指揮窗放寬章長閘門（M3）之後再規劃。
- 完成的樣子：該系列每章都過「每章的驗收」，長片過長片的驗收；先行章作者看過說可以。
- 依賴：P0a,P0c,P0e2
- 先行章：ch01
- 執行者：第一段 `session:local_e192a284-fdb6-42d7-a1ab-d6babe066f2a（工作鍵 newhand31/cs-shop:feat/ch01、newhand31/shop-contract:feat/cs-shop-backend）`，sonnet；卡由第五個指揮窗 2026-11-26 出，作者 2026-11-26 點卡。第二段 `session:local_5f2524e0-7eb3-4935-adf0-0ca23448019f（工作鍵 local/go-shop-video:feat/p1-cs-ch01、newhand31/shop-web:feat/cs-shop-backend、newhand31/cs-shop:feat/ch01-narration）`，sonnet，第八個指揮窗 2026-11-28 派；重活前它直接問 12 章窗時段。第三段 `session:local_b817b226-3cd8-4713-bb2f-009124c2b521（工作鍵 newhand31/cs-shop:feat/chNN，每章一個）`，sonnet；卡由第十個指揮窗 2026-11-29 出，作者 2026-11-29 點卡。ch11 `session:local_a7a587bf-fab7-4482-99a8-c269edddea64（工作鍵 newhand31/cs-shop:feat/ch11）`，sonnet，第十九個指揮窗 2026-12-07 派
- 點頭：2026-11-24
- 狀態：running
- 證據：**ch12 已併（2026-12-16 `gh` 實查）**：`newhand31/cs-shop#13` MERGED（2026-12-10，merge commit dbde84b，head 96e6e50）；`newhand31/shop-contract#8` MERGED（2026-12-10，merge commit 7fc2a4b）。`ep12` tag 還沒打；96e6e50 的驗收結果這裡沒有紀錄，未查。**ch12 `fixing(2)`（2026-12-10，最後一輪）**：c65bb12 冷跑首跑 claimcheck C12-4 紅 1 支，之後 91 次沒重現；`ShutdownTests` 有固定秒數與固定埠 8080 的依賴，已送回 `session:local_aa6444e3-6cbc-4712-b836-527cb02a49fc` 改。shop-contract#8 等 cs-shop#13 一起併。另記：`FlashSaleTests.ASoldOutCounterNeverReachesTheStore` 首跑整合測試紅過一次（5 秒耐心值），本章沒修。**shop-contract#8 第 2 輪複審 PASS（2026-12-09）**：a18e646，0 高、0 中、1 低（`docker kill` 失敗時慢請求行程多活約 60 秒，不假過）；新順序斷言經突變證明會紅。cs-shop c65bb12 加 shop-contract a18e646 的冷跑已派。**shop-contract#8 修正第 1 輪已推（2026-12-09）**：head a18e646，增量複審已派；通過後跑 cs-shop 冷跑。**shop-contract#8 `fixing(1)`（2026-12-09）**：checker FAIL（0 高、1 中、2 低）：慢請求不保證在 SIGTERM 時仍在途，「停機只撐 1 秒」的突變 4 次 2 次存活。已送回執行窗改成事件決定時序。cs-shop c65bb12 的文字複審 PASS（0 高、0 中、1 低）；cs-shop 冷跑等 shop-contract 定案。**L11 時序 PR 驗收中（2026-12-09）**：`newhand31/shop-contract#8` head 2acf0f6，checker 已派。cs-shop 另改過時的 README 句子（只改文字），之後增量複審加冷跑。**ch12 第 2 輪複審 PASS（2026-12-09）**：b7f7013，0 高、0 中、1 低（`checker-cs-ch12-r2.md`）。還缺：shop-contract L11 時序 PR 的驗收、cs-shop 冷跑。**ch12 修正第 1 輪已推、L11 不穩（2026-12-09）**：head b7f7013；執行窗回報 cs-shop L11 6 次 3 過 3 敗，判斷是 Kestrel 最低傳輸速率與停機賽跑（指揮窗未複驗）。作者 2026-12-09 用選項選「改契約測試時序」；執行窗另開 `newhand31/shop-contract:feat/l11-timing`（要附反面證明與兩個後端各 10 次）。cs-shop 第 2 輪複審已派。**ch12 `fixing(1)`（2026-12-08）**：checker r1 FAIL（0 高、1 中、1 低，`checker-cs-ch12-r1.md`）：M1 章節標題講了 ep11 不會發生的事故。作者 2026-12-08 用選項選新標題「停機超時卻回報成功」。已送回執行窗（併修 L1 寬限上限）；冷跑等新 head。**ch12 驗收中（2026-12-08）**：作者點卡開窗 `local_aa6444e3-6cbc-4712-b836-527cb02a49fc`（工作鍵 `newhand31/cs-shop:feat/ch12`）；`newhand31/cs-shop#13` OPEN head 5e409af（`gh pr view` 實查），遠端無 `ep12`；全新 checker r1 已派，冷跑排在它之後。**ch11 accepted（2026-12-08 第二十個指揮窗）**：`newhand31/cs-shop#12` MERGED，merge commit e78bcda（head 1fad978）；tag `ep11` 在 e78bcda，`ep01` 仍是 3468d70。冷跑（子代理，log 抽查相符）：build 0 警告、test 265 過 45 略、整合 310 過、claimcheck ch01–ch11 共 124 passed、契約 L1–L10 cs-shop 與 go-shop 全 PASS（L11 留給 ch12）。真 tag 重跑 ch11 claimcheck 11 passed。已請執行窗收尾。ch11 認領 2026-12-08 coord 實查已結；ch12 的開窗卡已出（task_af3fe883），等作者點。**ch11 第 2 輪複審 PASS（2026-12-08）**：0 高、0 中、2 低（`checker-cs-ch11-r2.md`）；1fad978 冷跑進行中。**P2 冷跑**：426eeb5 全過記在 P2 節。**ch11 修正第 1 輪已推（2026-12-08）**：head 1fad978（改到程式碼），第 2 輪複審已派，冷跑還沒重跑。**ch11 `fixing(1)`（2026-12-08）**：全新 checker r1 FAIL（0 高、1 中、5 低）：M1「每一行 log 都帶 trace id」不成立。已送回執行窗。冷跑沒做完（可用 commit 低於 4 GB 停手；build、測試、claimcheck ch01–ch06 過，ch07–ch11 與契約測試沒跑），修正後的新 head 要整套重跑。**ch11 驗收中（2026-12-08 第二十個指揮窗）**：`newhand31/cs-shop#12` head 13383a0（commit 978770c、13383a0，都在 origin；13 檔都在 cs-shop），執行窗自報必過 L1–L10。全新 checker r1 已派（結論檔 `checker-cs-ch11-r1.md`）；冷跑排在 P2 冷跑之後。**ch10 accepted（2026-12-07 第十九個指揮窗）**：作者說代併，`newhand31/cs-shop#11` 併成 d92c3b2（`--match-head-commit` d3991ea）；annotated tag `ep10` 在 d92c3b2，已推；全新 clone 上用真 tag 重跑 claimcheck ch10 exit 0（19 passed、2 reference）；`ep01^{commit}` 仍是 3468d70。ch11（L1–L10，可觀測性）接著派。**ch10 驗收通過，等作者併（2026-12-07）**：`newhand31/cs-shop#11` head d3991ea（比 checker 審的 d708c19 只多改 README 一列）。全新 clone 冷跑：`dotnet build -warnaserror`、`dotnet test`（241 過、44 略過）、整合測試（285 過）、claimcheck ch10（19 passed、2 reference，無缺 `claim_en`）、本機路徑 grep 無命中、`shop-contract` main 1423c75 上 cs-shop 與 go-shop（4ff4c85）的 L01–L09 全 PASS；`ep01^{commit}` 仍是 3468d70。全新 checker r1 PASS（0 高、0 中、2 低），結論檔 `checker-cs-ch10-r1.md`。下一步：併 PR 11 → merge commit 打 `ep10` → 真 tag 重跑③。**ch10 驗收中（2026-12-07）**：`newhand31/cs-shop#11` head d708c19（commit 8b5fc3b、d708c19），base 3107760；全新 checker r1 已派（結論檔 `checker-cs-ch10-r1.md`），冷跑②–⑥等 P0f 的中文冷跑結束再做。**ch09 accepted（2026-12-07 第十九個指揮窗）**：作者說代併，`newhand31/cs-shop#10` 併成 3107760（分支保留），annotated tag `ep09` 打在上面並推到 origin；真 tag 的全新 clone 跑③ claimcheck exit 0（13 passed、0 failed、2 reference）；3107760 的內容與審過的 bfce2e5 相同；`ep01^{commit}` 仍是 3468d70。②④⑤⑥沿用 d4a6cad 的冷跑（之後只改 README 與主張檔）。**ch10 running**：定案執行者 `session:local_4fefc3aa-789b-4acb-a1fe-44dc62b565ed（工作鍵 newhand31/cs-shop:feat/ch10）`（2026-12-07 18:38:24 持有認領）。卡啟動的 `local_8fa8c87d-a5d6-42c9-914f-a636f95d539f` 停手。重複派工期間兩窗曾互相讓位，都沒留下 commit。**ch09 修正第 1 輪驗收通過（2026-12-07 第十九個指揮窗），等作者併**：`newhand31/cs-shop#10` head bfce2e5，比 d4a6cad 只多改 `README.md` 與 `docs/claims/ch09.json`；全新 clone 上本地打 `ep09` 跑 `claimcheck -strict docs/claims/ch09.json` exit 0（13 passed、2 reference）；`git grep` 本機路徑無命中；全新 checker r2 PASS（0 高、0 中），結論檔 `checker-cs-ch09-r2.md`。下一步：作者併 PR 10 → merge commit 打 `ep09` 推上去 → 真 tag 重跑③ → ch09 accepted → 接 ch10。以下是先前紀錄。**ch09 `fixing(1)`（2026-12-07 第十八個指揮窗）**：全新 clone 冷跑 d4a6cad（log `logs18/ch09b/`）全過：② `dotnet build -warnaserror` 0 警告、`dotnet test` 201 過 38 略過、整合設定 239/239；③ ch09 13 passed、0 failed、2 reference，15 條都有 `claim_en`，ch01–ch08 都 exit 0；④ shop-contract main 1423c75 cs-shop `LEVEL=1-8` L01–L08 全 PASS（L08 一次過）；⑥ 無本機路徑、無真密鑰。全新 checker 第 1 輪 FAIL（0 高、2 中、2 低、4 資訊），結論檔 `checker-cs-ch09-r1.md`：M1 README 沒寫已知限制（清掃後才到的付款回呼仍標 paid、庫存已先釋放不扣回有超賣風險；SKIP LOCKED 沒驗雙實例）；M2 C9-8 `claim_en` 沒講庫存已先釋放、沒有端到端測試。checker 自做三個突變（拿掉 SKIP LOCKED、還庫存移出交易、拿掉期限）都紅在斷言。已送回 ch09 窗修（只動 README.md、docs/claims/ch09.json）。中斷前的那次冷跑與 checker 沒有結論，已重派。**ch09 驗收中（2026-12-07 第十八個指揮窗）**：執行窗 `local_9be9a6a7-2769-4dfe-a421-2a0548ed5af4`（工作鍵 `newhand31/cs-shop:feat/ch09`）回報 `newhand31/cs-shop#10`（`feat/ch09`，head d4a6cad，單一 commit，base 8bdf1ce，`gh pr view` 與 compare 實查；15 檔都在 cs-shop），shop-contract 沒改，自報必過清單 L1–L8。指揮台派 worker 在全新 clone 冷跑②③④⑥（本機暫時 tag `ep09`，log 在 `logs18/ch09/`），並開全新 checker 第 1 輪（結論檔 `checker-cs-ch09-r1.md`，第七個指揮窗共用筆記資料夾）。**cs-ch01 縮圖定案（2026-12-07 第十八個指揮窗）**：作者選 1「Open tomorrow?」（`cs-ch01-thumb1.png`）。**ch08 accepted，開 ch09（2026-12-07 第十八個指揮窗）**：新 `ep08`（8bdf1ce）全新 clone 冷跑全過：② `dotnet build`、`dotnet test` exit 0（187 過、30 略過），整合設定 217 過 0 略過；③ claimcheck `-strict` ch08 10 passed、0 failed、2 reference，12 條都有 `claim_en`，ch01–ch07 也都 exit 0；④ shop-contract main（1423c75）cs-shop `LEVEL=1-7` L01–L07 全 PASS（含 Mailpit）；⑤ 不適用（shop-contract 沒改）；⑥ 無本機路徑，密鑰粗查命中都是註解、測試值或綠界公開 sandbox 值。log 在 `logs18/`。已請修正窗 `local_81e70c9f…` 開 ch09（工作鍵 `newhand31/cs-shop:feat/ch09`，必過清單至少 L1–L7）。**ch08 修正已合併、ep08 已搬（2026-12-07 第十八個指揮窗）**：作者說「幫我按」後指揮窗 `gh pr merge 9 --merge --match-head-commit 4a57051`：`newhand31/cs-shop#9` MERGED（merge commit 8bdf1ce，分支保留）。`ep08` 重打成 annotated（訊息同舊 tag）指 8bdf1ce，`git push --force origin ep08`（tag 物件 40f574c→5083e6f）；`git ls-remote` 實查 ep01–ep07 沒動（`ep01^{}` 3468d70、`ep07^{}` 7ff1a3b）。各本機 clone 要 `git fetch --tags --force`。已派 worker 在新 `ep08` 全新 clone 冷跑②–⑥。**ch08 第 3 輪 checker PASS（2026-12-07 第十八個指揮窗）**：全新 checker r3 增量複審（`git diff 60c8747 4a57051`，PR 9 head 4a57051 實查）PASS，0 高、0 中、0 低、4 資訊，結論檔 `checker-cs-ch08-r3.md`。M1 已修：checker 自做三個突變（交易外 `dataSource.CreateCommand` 寫 outbox、commit 前另一條連線寫、commit 後同連線新交易寫），`APlacedOrderLeavesItsConfirmationInTheOutboxInTheSameTransaction` 都紅在 `:37` 的 xmin 斷言；C8-2 的 `output_contains` 指向該測試；`dotnet test` 187 過 30 略過；停止、取消、SMTP 失敗測試 20/20 綠；無本機路徑。claimcheck 要在移過的 `ep08` 上才 exit 0（scratch clone 本機移 tag 到 4a57051 實測 10 passed、2 reference）。`gh pr merge 9 --merge --match-head-commit` 被 auto mode 擋，請作者按。併後：`ep08` 移到 merge commit 並 `git push --force origin ep08`（作者 12-04 決策），冷跑②–⑥，標 ch08 accepted，修正窗接 ch09。**2026-12-06 交接：ch08 修正第 2 輪已交、待第 3 輪 checker**：`newhand31/cs-shop#9` OPEN，head 4a57051（`gh pr view` 實查）；修正窗自述②–⑥過、claimcheck ch08 10 passed。下一窗開全新 checker 第 3 輪增量複審（重點：第 2 輪的 M1，結論檔 `checker-cs-ch08-r3.md`）；過了請作者併 PR 9、把 `ep08` 搬到 merge commit（見作者 12-04 決策），再冷跑②–⑥；不過就轉待拍板。**ch08 修正第 2 輪（最後一輪，2026-12-04 第十七個指揮窗）**：修正窗 `session:local_81e70c9f-2c63-4af5-ab3c-5556fe4e8058（工作鍵 newhand31/cs-shop:feat/ch08-fix）`，sonnet，作者 2026-12-04 點卡。`newhand31/cs-shop#9`（`feat/ch08-fix`，head 60c8747，單一 commit，改 6 檔都在 ch08 範圍）OPEN。全新 checker 第 2 輪 FAIL（0 高、1 中、3 低，結論檔 `checker-cs-ch08-r2.md`）：M2、M3 已修（M2 單跑 20 次全綠；M3 改成「至少寄一次」說法）；M1 只修一半：「先 commit、再在交易外寫 outbox」的錯寫法仍 8/8 綠，主張的突變紅在 `Transaction is already completed`，C8-2 不成立。已送回修正第 2 輪（建議斷言兩列 `xmin` 相同）。第 2 輪後仍不過就轉待拍板。**ch08 事後驗收：冷跑全過、checker 第 1 輪 FAIL（2026-12-04 第十七個指揮窗）**：worker 在 77282a9 打 annotated tag `ep08`（物件 40f574c，`git ls-remote` 實查；ep01–ep07 沒動，`ep01^{}` 仍是 3468d70）。全新 clone 冷跑：②`dotnet build`、`dotnet test` exit 0（186 過、29 略過）；③ch01–ch08 `claimcheck -strict` 全 exit 0（ch08 10 passed、2 reference，12 條都有 `claim_en`）；④cs-shop `LEVEL=1-7` L01–L07 PASS；⑤go-shop main 同等級全 PASS、檢查數相同；⑥沒有本機路徑，密鑰粗查命中都是註解、測試值或公開 sandbox 值。全新 checker 第 1 輪 FAIL（0 高、3 中、3 低、4 資訊，結論檔 `checker-cs-ch08-r1.md`，在第七個指揮窗的共用筆記資料夾）：M1 沒有測試證明 outbox 與訂單同一個交易（把寫入搬到交易外 7 支測試仍綠，C8-2 說過頭）；M2 `TheWorkerStopsWhenTheHostAsksItTo` 有競態，單跑 12 次紅 11 次，C8-10 不可靠；M3 一批最多 20 封寄完才 commit、沒有 `Message-ID`，實際只做到「至少寄一次」，C8-3、C8-4、README 說成不會重寄。ch07 兩個低已修。程式已併、ep08 已打，修正要開 ch08 修正 PR；`ep08` 搬到修正後的 merge commit：作者 2026-12-04 在第七個指揮窗用選項選「搬到修正後」，選項說明是「ep08 指向修正後的 merge commit。計畫檔記下『未公開前可移，公開後不移』這個例外，本機的 clone 要強制重新抓 tag」。**tag 規則的例外**：cs-shop 轉公開前，事後驗收沒過的集數 tag 可以搬到修正後的 merge commit；公開後一律不移。ch08 修正的驗收①改成：修正 PR 以 merge commit 併進 `main`，`ep08` 指向那個 merge commit（`git push --force origin ep08` 由指揮台或作者做），ep01–ep07 都沒動（`ep01^{commit}` 仍是 3468d70）；本機各 clone 用 `git fetch --tags --force` 重新抓。②–⑥照舊在新的 `ep08` 上冷跑，再開全新 checker 第 2 輪增量複審 M1–M3。原執行窗已不在執行，修正與 ch09 起要開新執行窗。**ch08 已由作者合併、事後驗收中（2026-12-04 第十七個指揮窗）**：`newhand31/cs-shop#8` MERGED（merge commit 77282a9，2026-12-04 06:24 作者按）、`newhand31/shop-contract#7` MERGED（1423c75），`gh pr view` 實查；合併時指揮台的冷跑與 checker 都還沒做，`ep08` 還沒打。第十七個指揮窗派 worker 在 77282a9 打 `ep08`、全新 clone 冷跑②–⑥，並開全新 checker 第 1 輪（結論檔 `checker-cs-ch08-r1.md`，在第七個指揮窗的共用筆記資料夾 `local_4aa85eac…`）。第三段執行窗 `local_b817b226…` 已不在執行（app 顯示 live=false），ch09 起換新執行窗。**ch08 到可驗停點，待驗收（2026-12-04 第十六個指揮窗）**：`newhand31/cs-shop#8`（`feat/ch08`，head ce4de44，單一 commit）與 `newhand31/shop-contract#7`（head b5a34dd，只改 `openapi.yaml` 的 `~`→`%7e` 說明文字），`gh pr view` 實查都 OPEN。執行窗自述②③④⑤⑥都 exit 0（L1–L7 PASS，L7 用 Mailpit；claimcheck 10 passed、2 reference；go-shop L1–7 與 main 相同），ch07 兩個低已帶。指揮台還沒驗：下一窗派全新 clone 冷跑（④`LEVEL=1-7` 用 shop-contract#7 分支、⑤比對 go-shop）＋全新 checker 第 1 輪（結論檔 `checker-cs-ch08-r1.md`）。執行窗 context 很長，ch09 起建議換新執行窗。**ch07 accepted，開 ch08（2026-12-04 第十六個指揮窗）**：`ep07`（tag 物件 de7cb2b）在 origin 指向 7ff1a3b（`git ls-remote` 實查）；執行窗在 `ep07` 全新 clone `claimcheck -strict docs/claims/ch07.json` exit 0（12 passed、0 failed、2 reference）。已請執行窗開 ch08（`feat/ch08`，加 L7 確認信一定寄出），帶 ch07 兩個低：shop-contract `openapi.yaml` 簽章配方補 `~`→`%7e`（獨立小 PR，只改說明文字）、`EcpayTests.cs` 類別註解。**ch07 已合併，等 ep07 重跑（2026-12-04 第十六個指揮窗）**：作者要指揮窗代按，`gh pr merge --merge --match-head-commit`：`newhand31/shop-contract#6` MERGED（0fea483），`newhand31/cs-shop#7` MERGED（7ff1a3b），`feat/ch07` 分支保留。已請執行窗在 7ff1a3b 打 `ep07`、真 tag 全新 clone 重跑③。**ch07 第 2 輪 checker PASS（2026-12-04 第十六個指揮窗）**：0 高、0 中、2 低、2 資訊，結論檔 `checker-cs-ch07-r2.md`。M1、L1–L5 都對照原始碼確認已修；checker 自寫腳本照官方規則算簽章（先用 ECPay 文件範例校準），三組向量與測試期望值、shop-contract `sc.py` 輸出都一致；`~` 突變、SimulatePaid 突變、先驗章突變實跑都變紅。低（不擋，帶到 ch08）：L1 shop-contract `openapi.yaml` 的簽章配方文字沒寫 `~` 要編 `%7e`；L2 `EcpayTests.cs` 類別註解仍說所有值來自 Python signer。資訊：C7-3 常數時間仍只用 contains 檢查（可接受）；C7-6 寫「三個測試」實列兩個。冷跑 worker（0e3caa5、shop-contract 5beba20）全過：舊 tag 沒移動；② build 0、`dotnet test` 169 過 22 略過、加 integration.runsettings 191/191；③ 本機暫時 tag `ep07` `claimcheck -strict` 12 passed、0 failed、2 reference，14 條都有 `claim_en`；④ fix 分支 `LEVEL=1-6` L01–L06 全 PASS；⑤ go-shop 在 fix 分支與 main（ccdacca）L01–L06 結果與結束碼完全相同；⑥ 兩 repo 都無命中。**機器驗收與審查全過，等作者按合併 `newhand31/shop-contract#6`（head 5beba20）與 `newhand31/cs-shop#7`（head 0e3caa5）**（`gh pr merge` 被 auto mode 擋）；併後請執行窗在 cs-shop merge commit 打 `ep07`、真 tag 全新 clone 重跑③，標 ch07 accepted、開 ch08（帶 openapi.yaml 簽章配方補 `~`、EcpayTests 類別註解兩個低）。**ch07 修正第 1 輪後複審中（2026-12-03 第十六個指揮窗）**：執行窗回報 cs-shop `feat/ch07` 新 head 0e3caa5（`gh pr view` 實查，PR 7 仍 OPEN）；`newhand31/shop-contract#6`（`fix/ecpay-tilde`，head 5beba20，只改 `lib/sc.py`）。M1 與 L1–L5 都說已修（`~` 編成 `%7e`、新向量照官方表獨立算、SimulatePaid=1 不入帳、先驗章檢查、測試改名、刻意簡化註解）。指揮窗已派 worker 在全新 clone 冷跑②③④⑤⑥（④用 fix 分支 signer，⑤比對 go-shop 在 fix 分支與 main 結果相同），並開全新 checker 第 2 輪增量複審（結論檔 `checker-cs-ch07-r2.md`，同一共用筆記資料夾）。兩者都過 → 請作者按合併 shop-contract#6 與 cs-shop#7，執行窗打 `ep07` 重跑③，標 ch07 accepted、開 ch08。**go-shop 同樣有 `~` 編碼錯**（執行窗回報，未改）：`internal/payment/ecpay/ecpay.go` 用 `url.QueryEscape`，Go 不編 `~`；要另開一片修 go-shop（改實作、加含 `~` 的獨立向量），等作者決定時機。**ch07 `fixing(1)`（2026-12-03 第十六個指揮窗）**：`newhand31/cs-shop#7`（`feat/ch07`，head d179d65，commit e1f587d、d179d65，19 檔都在 cs-shop）。全新 checker 第 1 輪 FAIL（0 高、1 中、5 低），結論檔 `checker-cs-ch07-r1.md`（第十五指揮窗共用筆記資料夾）：M1 ECPay URL 編碼把 `~` 保留原字元，官方轉換表要 `%7e`，測試向量照 shop-contract 的 Python signer 算，把錯誤固定成答案；低：L1 沒處理 SimulatePaid、L2 註解「Do not retry」與重送行為不符、L3 C7-3「先驗章」沒有檢查、L4 測試名誤導、L5 `/orders/{id}` 可被列舉（標明刻意簡化）。冪等（UNIQUE＋ON CONFLICT 同交易）、常數時間驗章、`1|OK` 回應、`afterRowRead` 接縫不洩漏、兩個競態測試確定性都審過。已送回執行窗修；授權它在 shop-contract 開 `fix/ecpay-tilde` 只改 signer，⑤ go-shop 結果要跟 main 一樣，並查 go-shop 有沒有同樣的 `~` 問題（只回報）。全新 clone 冷跑 worker（d179d65）全過：舊 tag 沒移動（ep01→3468d70、ep06→faa7be2）；② `dotnet build` 0、`dotnet test` 165 過 22 略過、加 integration.runsettings 187/187；③ 本機暫時 tag `ep07` 跑 `claimcheck -strict` 12 passed、0 failed、2 reference，每條有 `claim_en`；④ shop-contract main（ccdacca）`LEVEL=1-6` L01–L06 全 PASS；⑥ 沒有本機路徑、沒有真密鑰。修正後要在新 head 重跑②③④⑤⑥。**ch06 accepted，開 ch07（2026-12-03 第十六個指揮窗）**：`ep06`（tag 物件 9b9543a）在 origin 指向 faa7be2（`git ls-remote` 實查）；執行窗在 `ep06` 全新 clone 跑 `claimcheck -strict docs/claims/ch06.json` exit 0（11 passed、0 failed、2 reference，指揮窗讀 log 結尾確認）。已請執行窗開 ch07（分支 `feat/ch07`，L6 付款回呼冪等），帶兩件：L2 補 `/orders/{id}`；ch06 checker L5 的兩個競態 mutation 改成確定性（barrier 讓每個交易先拿到第一把鎖，或比照 go-shop 的 `slowBegin`）。**ch06 已合併，等 ep06 tag 重跑（2026-12-03 第十六個指揮窗）**：`newhand31/cs-shop#6` 已由作者合併（MERGED，merge commit faa7be2，head 4ef3e88，`gh pr view` 實查）；已請執行窗 `local_b817b226…` 在 faa7be2 打 `ep06`、用真 tag 全新 clone 重跑 `claimcheck -strict docs/claims/ch06.json`，過了 ch06 才算 accepted、開 ch07。**第三段 ch06 機器驗收與審查全過，等作者按合併（2026-12-03 第十五個指揮窗）**：修正後 `newhand31/cs-shop#6` head 4ef3e88（修正 commit 4ef3e88，只動 `docs/claims/ch06.json`、`tests/Shop.Tests/OrderStoreIntegrationTests.cs`）。全新 clone（本機暫時 tag `ep06`）：② `dotnet build`、`dotnet test` exit 0（111 過、16 略過），整合設定 127 過、0 略過；③ `claimcheck -strict docs/claims/ch06.json` 11 passed、2 條參考，13 條都有 `claim_en`，C6-2 的 `output_contains` 指 `WithoutALockMoreThanTheStockIsSold`，17 條正向 dotnet test 有 16 條帶 FailSkips（C6-11 刻意只跑預設）；④ 另一份 clone 對 `shop-contract` main 跑 `LEVEL=1,3,4,5` L01、L03、L04、L05 PASS；⑥ git grep 無命中；`ep01`–`ep05` 沒動。全新 checker 第 2 輪增量複審 PASS（0 高、0 中、1 低：L5 死結與 FOR UPDATE 突變的失敗是機率性的，留給 ch07），結論檔 `checker-cs-ch06-r2.md`（第十二指揮窗共用筆記資料夾）。`gh pr merge 6 --merge --match-head-commit 4ef3e88` 被 auto mode 擋，請作者按合併；併後請執行窗在 merge commit 打 `ep06`、用真 tag 重跑③、標 ch06 accepted、開 ch07（帶 L2 補 `/orders/{id}` 與 L5）。**第三段 ch06 驗收中（2026-12-02 第十四個指揮窗）**：`newhand31/cs-shop#6`（head 0d1cd98，commit 076d7de、eb1f002、0d1cd98），`shop-contract` 沒改，自報必過清單 L1、L3、L4、L5（L2 缺 `/orders/{id}`，ch07 補）。N1 記缺口（C6-10 只靠原始碼檢查），N2、N3 自報已修。指揮窗在全新 clone 冷跑②③⑥，Docker 項④另開一份 clone，並開全新 checker 第 1 輪。全新 clone 上② `dotnet build`、`dotnet test` exit 0（111 過、15 略過）；③本機暫時 tag，`claimcheck -strict docs/claims/ch06.json` 11 passed、2 條參考；④ `shop-contract` main（ccdacca）上 cs-shop `LEVEL=1,3,4,5` L01、L03、L04、L05 PASS；⑥ git grep 無命中；`ep01`–`ep05` 沒動。全新 checker 第 1 輪 FAIL（rounds.py REJECT 1/3），0 高、1 中、4 低：M1 沒有測試重現超賣（相對寫法加 CHECK，拿掉 `FOR UPDATE` 時是撞 CHECK 變 500，不是超賣；go-shop ep06 有 naive store 的超賣測試）；低：死結測試沒熱連線與 gate、`SetMinThreads` 沒還原、C6-11 沒 FailSkips、PR 說明 Docker 測試數寫錯。結論檔在第十二指揮窗共用筆記資料夾 `checker-cs-ch06-r1.md`。已送回執行窗修。**第三段 ch05 accepted（2026-12-01 第十三個指揮窗）**：執行窗打 `ep05`（annotated 4864343）指 merge commit 3d951cc，在 `main` 上，`ep01`–`ep04` 沒動。真 tag 的全新 clone：`dotnet build`、`dotnet test` exit 0（100 過、10 略過），`claimcheck -strict docs/claims/ch05.json` 9 passed、2 條參考（含 C5-1 的 Docker 檢查），git grep 無命中。ch06 交執行窗開，帶 N1–N3。以下為併前紀錄：修正後 head e8cf27f（修正 commit b03586b、e8cf27f）；全新 clone 上②③④⑥重跑 exit 0（100 過、10 略過；claimcheck 9 passed，C5-1 含 Docker 檢查；L01、L03、L04 PASS；整合設定 110 過 0 略過）。全新 checker 第 2 輪增量複審 PASS（rounds.py APPROVE），M1、M2、L1–L6 都修好，FailSkips 有實測；新 low 三條留給 ch06：N1 C5-3「作業系統亂數產生器」沒有檢查，N2 quantity 溢位時 C# 回 `quantity`、go-shop 回 `productId`，N3 整合測試主機沒 Dispose。指揮窗合併 `newhand31/cs-shop#5`（merge commit 3d951cc，分支 `feat/ch05` 保留），請執行窗打 `ep05`，之後用真 tag 重跑③。以下為第 1 輪：`newhand31/cs-shop#5`（head e6ef028，commit b391664、16d272f、6f61666、e6ef028），`shop-contract` 沒改。全新 clone 上①改動只在 cs-shop 的 `src`、`tests`、主張、README，`ep01`–`ep04` 沒動；② `dotnet build`、`dotnet test` exit 0（85 過、8 略過）；③本機暫時 tag，`claimcheck -strict docs/claims/ch05.json` 9 passed、2 條參考；⑥ git grep 無命中。④ `shop-contract` main（ccdacca）上 cs-shop `LEVEL=1,3,4` L01、L03、L04 PASS；Redis 整合設定 93 過、0 略過。全新 checker 第 1 輪 FAIL（rounds.py REJECT 1/3），0 高、2 中、6 低：M1 C5-1、C5-3–C5-7 的正向檢查只比對測試名，測試被 Skip 時照樣綠（ch01–04 同寫法，tag 不移、PR 說明記缺口）；M2 C5-1 說購物車在 Redis，但沒有檢查碰到 `RedisCartStore` 或 DI 註冊；低：128 位元只靠 grep、測試名比內容多、cookie 24h 對 7 天 TTL 要註解、`rediss://` 不開 TLS 也不報錯、cookie 值沒驗格式就查 Redis、quantity 溢位回 `field: body`。已送回執行窗。結論檔在第十二指揮窗的共用筆記資料夾 `checker-cs-ch05-r1.md`。**第三段 ch04 accepted（2026-12-01 第十二個指揮窗）**：修正後 head 465959f；全新 clone 上②③⑥重跑 exit 0（43 過、2 略過；claimcheck 8 passed），④ `shop-contract` main 上 cs-shop `LEVEL=1,3` L01、L03 PASS。全新 checker 第 2 輪增量複審 PASS（rounds.py APPROVE），M-1、L-1–L-4 都修好、重放過變異；新 low N-1：`/metrics/<任何>` 也不限流，留給 ch05。指揮窗合併 `newhand31/cs-shop#4`（merge commit 5edcfa4，分支 `feat/ch04` 保留）；執行窗打 `ep04`（annotated 5b15e35）指 5edcfa4，在 `main` 上，`ep01`–`ep03` 沒動。真 tag 的全新 clone：`dotnet build`、`dotnet test` exit 0（43 過、2 略過），`claimcheck -strict docs/claims/ch04.json` 8 passed、1 條參考，git grep 無命中。ch05 交執行窗開。以下為第 1 輪：`newhand31/cs-shop#4`（head 0b86e49，commit 3838d5b、0b86e49），`shop-contract` 沒改。全新 clone 上①改動只在 `src/Shop.Api`、測試、主張、README，`ep01`–`ep03` 沒動；② `dotnet build`、`dotnet test` exit 0（33 過、2 略過）；③本機暫時 tag，`claimcheck -strict docs/claims/ch04.json` 8 passed、1 條參考，9 條都有 `claim_en`；④ `shop-contract` main（ccdacca）上 cs-shop `LEVEL=1,3` L01、L03 PASS（必過清單 L1、L3）；⑥ git grep 無命中。全新 checker 第 1 輪 FAIL（rounds.py REJECT 1/3），0 高、1 中、4 低：M-1 C4-7 說設定壞了啟動失敗，實際 `RateLimiter` 由工廠註冊、`ValidateOnBuild` 不執行，壞值照常啟動、每個請求 500，NaN／Infinity 也過得了建構子；L-1 沒測試抓清掃門檻太早；L-2 C4-3 只靠 grep；L-3 `/metrics/` 會被限流；L-4 用牆上時間。N1、N2 確認已修。已送回執行窗。結論檔只在本機。**第三段 ch03 accepted（2026-12-01 第十二個指揮窗）**：作者 2026-12-01 說「你幫我」後指揮窗合併：`newhand31/cs-shop#3` 併（merge commit 86c8af4，分支 `feat/ch03` 保留），`newhand31/shop-contract#5` 併（merge commit ccdacca）。執行窗打 `ep03`（annotated）指 86c8af4，在 `main` 上；`ep01^{commit}` 仍是 3468d70、`ep02` 仍是 0853a6a。真 tag 的全新 clone：`dotnet build`、`dotnet test` exit 0（20 過、2 略過），`claimcheck -strict docs/claims/ch03.json` 8 passed、1 條參考，git grep 無命中。ch04 交執行窗開，一起修 N1、N2。以下為併前紀錄：**第三段 ch03 機器驗收與審查全過（2026-12-01 第十一個指揮窗）**：修正後 `newhand31/cs-shop#3` head 04adefb（修正 commit ec077c6、04adefb），`newhand31/shop-contract#5` 沒動（d4da558）。全新 clone 上②③⑥重跑 exit 0（20 過、2 略過；claimcheck 8 passed），④ cs-shop L1 PASS。全新 checker 第 2 輪增量複審 PASS（rounds.py APPROVE），M1–M3、L1、L3、L4 都修好，重放過變異；新 low 兩條留給 ch04：N1 空內容的 429、503 會被標成 `invalid_request`、`internal_error`，契約要 `rate_limited`、`busy`；N2 `ApiError.cs` 註解用語跟 C3-2 不一致。`gh pr merge` 被 auto mode 擋，請作者按。併後執行窗在 merge commit 打 `ep03`，指揮窗用真 tag 重跑③。以下為第 1 輪：`newhand31/cs-shop#3`（head 1c5a162）、`newhand31/shop-contract#5`（head d4da558，只動 `backends/cs-shop.sh`）。全新 clone 上①改動只在 HTTP 層與主張，`ep01`、`ep02` 沒動；② `dotnet build`、`dotnet test` exit 0（20 過、2 略過）；③本機暫時 tag，`claimcheck -strict` 8 passed、1 條參考；④ cs-shop L1 PASS；⑤ go-shop 在 PR 5 上 L1–L11 全 PASS；⑥ git grep 無命中。全新 checker 第 1 輪 FAIL（rounds.py REJECT 1/3），0 高、3 中：M1 PR 的等級表沒有逐級列缺什麼；M2 C3-4 正向檢查沒有 `output_contains`，測試改名仍綠；M3 C3-2 說 Errors 是唯一出口，但 500 的處理直接 new。另修 L1（`http_error` 不在契約 enum）、L3、L4。已送回執行窗。結論檔只在本機。待排的低等問題：`shop-contract` 的 `docs/gaps.md` 說每個 tag 會通過到自己章節的等級，跟④修訂矛盾，要改文字。**第三段 ch02 accepted（2026-11-29 第十一個指揮窗）**：`newhand31/cs-shop#2` 併（merge commit 0853a6a，分支 `feat/ch02` 保留），`newhand31/shop-contract#4` 併（merge commit 0f788d9）。tag `ep02` 在 origin 指 0853a6a，在 `main` 上；`ep01^{commit}` 仍是 3468d70。真 tag 的全新 clone：`dotnet build`、`dotnet test` exit 0（11 過、2 略過），`claimcheck -strict docs/claims/ch02.json` 11 passed、1 條參考，git grep 無命中。下一章 ch03 交執行窗開。以下為併前紀錄：`newhand31/cs-shop#2`（head 00a7970）、`newhand31/shop-contract#4`（head 8c1a756，只動 `backends/cs-shop.sh`）。全新 clone 上：② `dotnet build`、`dotnet test` exit 0（11 過、2 略過，略過的兩個整合測試由主張帶 runsettings 跑）；③ 本機暫時 tag `ep02` 指 00a7970，`claimcheck -strict` 11 passed，合併後用真 tag 要再跑一次；④ cs-shop L1 PASS；⑤ go-shop 在分支上第一次 L08 失敗（新訂單讀到 expired，逾期時間只有幾秒），重跑 L01–L11 全 PASS，跟 `main` 一樣，判定為時序抖動；⑥ git grep 無命中；`ep01^{commit}` 仍是 3468d70。全新 checker 第 1 輪 PASS，6 條 low（C2-4、C2-8 只靠字串比對；正向檢查單獨看在略過時也會綠；`ListReturnsSeededProducts` 沒驗商品名；整合測試多起容器；`cs-shop.sh` 註解說 embeds 實為複本；`MigrateAsync` 沒 advisory lock）。待排：shop-contract L08 在慢機器上會抖，另開一片放寬時間。**先行章 ch01 accepted（2026-11-29 第十個指揮窗）**：作者看過冷跑成品後放行（第九個指揮窗原話「可以，放行」，第七個指揮窗原話「OK」）。產線本機 `main` 已 `git merge --no-ff feat/p1-cs-ch01`（merge commit 08faee2，分支保留）。`newhand31/shop-web#3`（head c6a3151）由作者按合併。縮圖三張候選作者還沒選。整片目標是 13 章，所以狀態回到 `running`：其餘 12 章由指揮窗規劃驗收指令後再派，規劃好之前不派。**第二段機器驗收全過，等作者看先行章（2026-11-29 第九個指揮窗）**：產線 `feat/p1-cs-ch01` 00d71f8 的全新 clone、不設放寬開關、`SHOP_RECORDINGS_DIR` 指向⑤冷跑錄出的資料夾：`npm ci`、`uv sync --frozen`、`npm test`、`npm run typecheck`、`npm run verify`、`EP=cs-ch01 npm run build`、`EP=cs-short01 npm run build` 都 exit 0，Kokoro 43＋5 段全新合成、whisper 0 段來自快取、0 句念錯；cs-ch01 配音加總 592.1 秒（480–600 內）。全新 checker 第 2 輪增量複審 PASS（rounds.py APPROVE，M1、M2、L3、L4 都修好；新 low：主張 C1-10 沒寫「11 個測試」）。交作者看的成品是這次冷跑的產出（cs-ch01 長片、英文與中文 SRT、cs-short01、三張縮圖候選；縮圖的 `thumbnail.json` 修正沒動，沿用執行窗渲染的），只在本機。作者說可以後：併 `newhand31/shop-web#3`、產線 `git merge --no-ff feat/p1-cs-ch01`，再派其餘 12 章。M3（章長閘門 regex 不認 `cs-chNN`）等 P0b 不再改產線 `scripts/` 後另開切片。以下為第 1 輪紀錄：執行窗回報產線 `feat/p1-cs-ch01` e4f633b、afee3c7，`newhand31/shop-web#3`（head cf98ffd），`cs-shop` 沒開分支（口播只用 `ep01` 既有主張，⑥不適用）。全新 clone 已過①（改動只在 `episodes/cs-ch01/`、`episodes/cs-short01/`）、④的靜態部分（long／ep01／ch01.json、兩段 clip、en 與 zh 都非空）、⑦（`shop-web` 分支 git grep 無命中）；②③⑤與配音長度等 12 章窗給時段後冷跑。全新 checker 第 1 輪 FAIL（rounds.py REJECT 1/3）：M1 `shop-web` 的 cs-ch01 錄影釘 `main` 不釘 `ep01`；M2 s30「整段不到一秒」沒有主張且誇大；M3 產線章長閘門 regex 不認 `cs-ch01`（不交執行窗，指揮窗在④另量；之後另開切片放寬）。另附 L3、L4 一起修，L5–L7 低等。修正第 1 輪已送回執行窗。修正 commit：產線 00d71f8、`shop-web` c6a3151（錄影釘 `ep01`、加驗價格）；執行窗不重配音，改由指揮窗冷跑產出交作者。⑤ 在 c6a3151 的全新 clone 冷跑過：`pnpm install --frozen-lockfile`、`pnpm verify`、`pnpm test:scripts`、`pnpm record ch05`、`pnpm record cs-ch01` 都 exit 0，cs-ch01 兩段錄影（broken 用 `ep01` 的第一個 commit、fixed 用 `ep01`），跑前跑後 `go-shop`、`cs-shop` 的 worktree 清單相同。**第二段進行中（2026-11-28 第八個指揮窗實查）**：產線 `feat/p1-cs-ch01` 還沒有 commit（分鏡與縮圖寫好未 commit，cs-ch01 的完整 build 在背景跑）；`shop-web` 的 `feat/cs-shop-backend` 有本機 commit cf98ffd（cs-shop 啟動器 `scripts/lib/cs-backend.mjs`、`scripts/record.mjs`、`scripts/recordings/cs-ch01.mjs`、測試、README），還沒推、沒有 PR，cs 錄影已跑過；`cs-shop` 還沒開分支。時段規則（12 章窗 2026-11-28 定）：P1 每個重活（build、docker 錄影、重配音、重渲染）前先 SendMessage 問 12 章窗，它回「可以」才跑；12 章窗之後會在自己的 `shop-web` 分支 `feat/p0b-recordings` 加錄影腳本，避開 P1 動過的 `scripts/record.mjs`、`README.md`。新念法規則由指揮窗轉 12 章窗加。**第一段 accepted（2026-11-27）**：`newhand31/cs-shop#1` 併（merge commit 9fb1f60，分支保留），`newhand31/shop-contract#3` 併（merge commit b7ca167，CI 綠）；`ep01` 指向 3468d70（tag 物件 8431b16），移過一次、不再動。第 2 輪驗收：全新 clone 上②③④⑥重跑都 exit 0（11 個測試、12 條主張、L01 PASS），①⑤沿用第 1 輪（repo 與 `shop-contract` 分支沒變）；全新 checker 第 2 輪 PASS，三條舊問題都解了。留給 ch02 的 low：C1-5 那條「改成 false 測試要失敗」的檢查沒有比對輸出，任何失敗都會算過，ch02 起的主張要加 `output_contains`。cs-shop 還沒有 CI。第二段（配音與影片）等 P0b 的產線分支併進產線 `main` 才派。以下為第 1 輪紀錄：第一段 PR `newhand31/cs-shop#1`（`feat/ch01` 39a8def）、`newhand31/shop-contract#3`（b0d32f8）。第 1 輪驗收 2026-11-26：全新 clone 上①–⑥都 exit 0，⑤分支與 `main` 都是 L01–L11 全 PASS；全新 checker PASS，但有一條 medium：主張 C1-5 的檢查在 Development 環境跑，證不出 `ValidateOnBuild = true` 是原因。修這條要改 `ep01` 上的主張檔，作者 2026-11-26 同意**只此一次**把 `cs-shop` 的 `ep01` 移到修正後的 commit（它還沒併、沒被引用）；其他 tag 照舊不動。修正第 1 輪已送回執行窗。第二段等 P0b 的產線分支併進產線 `main`。

### P2 前端共用篇

- id：P2
- 目標：前端共用篇 4 章（一支長片）：從契約產生 client、設計 token、錯誤碼對照、同一份 E2E
- repo：shop-web（第二段另有影片產線）
- 檔案：`shop-web` 的 `packages/**`、`apps/next/**`（只為接上共用套件）、`e2e/**`、`scripts/**`、`docs/claims/**`、`README.md`、`package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml`
- 驗收指令：分段派，比照 P1。**第一段只做 ch01「從契約產生 client」的程式、tag 與主張，不做配音與影片。** 指揮窗在全新 clone 冷跑，全部 exit 0：① `git diff --name-only origin/main...origin/feat/core-ch01` 每一行都在上面的檔案清單內；② PR 以 merge commit 併進 `main`、分支保留，annotated tag `core-ep01` 打在那個 merge commit 上並推到 origin（本 repo 之後還有別的前端系列，所以 tag 帶 `core-` 前綴）；③ tag 的乾淨 checkout 上 `pnpm install --frozen-lockfile`、`pnpm check:generated`（新增：產生的型別跟契約快照不一致就非零，並接進 `pnpm verify`）、`pnpm verify` 都 exit 0，E2E 對 `go-shop` 的 `main`，含 axe 零違規，以及商品、購物車、結帳三頁的截圖比對（`maxDiffPixelRatio` 不大於 0.01）；④ 用 `go-shop` 建的 `claimcheck.exe -strict docs/claims/core-ch01.json` exit 0，每條主張有 `claim_en`；主張要證明兩件事：手寫型別時契約改欄位名 typecheck 照樣過（錯的寫法），產生的型別時 typecheck 失敗且 `output_contains` 指到那個欄位名；手改產生檔時 `check:generated` 失敗；⑤ `pnpm record ch05` 仍 exit 0；⑥ 分支上 `git grep -nE "[A-Za-z]:[/\\\\](Users|w)[/\\\\]|AppData"` 沒有命中（看 git grep exit 1），沒有密鑰。第二段（ch01 的英文口播與中文 CC、配音、中文版、店面畫面）等第一段 accepted 後由指揮窗補指令；做完停下請作者看先行章。
- 完成的樣子：該系列每章都過「每章的驗收」，長片過長片的驗收；先行章作者看過說可以。
- 依賴：P0a,P0d,P0e2
- 先行章：ch01
- 執行者：第一段 `session:local_44be89fe-dced-44a7-8861-b0701e66a241（工作鍵 newhand31/shop-web:feat/core-ch01）`，sonnet，第二十個指揮窗 2026-12-07 派；ch02「設計 token」`session:local_f5a4b26b-a49f-499e-ab32-d491e3d60f2c（工作鍵 newhand31/shop-web:feat/core-ch02）`，sonnet，2026-12-10 派（驗收：分支 `feat/core-ch02` 的 PR，比照第一段 ①③④⑤⑥，主張檔 `core-ch02.json`，併後打 `core-ep02`）
- 點頭：2026-11-24
- 狀態：running
- 證據：**ch02 PR 已開（2026-12-16 `gh` 實查）**：`newhand31/shop-web#5` OPEN，head 4b6b9d8，還沒驗收。**P2 其餘三章已放行（2026-12-10）**：作者在本窗用選項答「照新決定放行」。不必等 ch01 影片；ch01 影片在組長片時產出。下面「等看過影片」那條作廢。其餘章等有空線才派。**作者 2026-12-09 在本窗用選項答「等看過影片」**：P2 其餘三章不放行；先做第二段（ch01 口播與影片），作者看過成片說可以才放行。下一步是寫第二段驗收指令。下面「轉達待確認」那條到此結案。**先行章放行：轉達待確認（2026-12-09）**：go-shop 指揮窗 `local_83169718` 轉達作者在該窗回「放行」（問題是要不要用 core-ep01 放行 P2 其餘章）。本窗還沒向作者確認，確認前不派其餘章。**P2 第一段 accepted（2026-12-08 第二十個指揮窗）**：乾淨 clone 驗 tag `core-ep01` 全過（verify all steps passed、test:scripts 26、`record ch05`、claimcheck 12 passed、claim_en 缺 0、本機路徑 0 命中）；執行窗認領 coord 實查已結。第二段的驗收指令還沒寫、還沒派。**P2 第一段已合併（2026-12-08）**：第 3 次複審 PASS（0 高、0 中、0 低，`checker-shop-web-core-ch01-r3.md`）；`newhand31/shop-web#4` MERGED，merge commit b5aa997（head 4d7e4ef）；annotated tag `core-ep01` 在 b5aa997。乾淨 clone 驗 tag 進行中，過了才算第一段 accepted。**P2 修正第 2 輪已推（2026-12-08）**：head 4d7e4ef，只改 README 與主張檔；全新複審已派。**426eeb5 冷跑全過（2026-12-08）**：verify E2E 12 過、test:scripts 26、claimcheck 12 passed、`record ch05` 過；資料庫埠改 25542，預設埠沒驗到。**P2 `fixing(2)`（2026-12-08）**：修正第 1 輪 head 426eeb5；第 2 輪複審 FAIL（0 高、1 中、2 低，結論檔 `checker-shop-web-core-ch01-r2.md`）：M3 W1-10 說「型別沒變的契約改動照樣通過」，只加註解類欄位仍會失敗。已送回執行窗，這是最後一輪。第一段 2026-12-07 派出；`newhand31/shop-web#4`（OPEN head 5645278，`gh pr view` 實查），2026-12-08 全新 clone 冷跑全過（子代理回報：verify E2E 12 過、`record ch05`、claimcheck 9 passed、本機路徑 0 命中）；全新 checker r1 FAIL（0 高、2 中、5 低，結論檔 `checker-shop-web-core-ch01-r1.md`）：M1 `check:generated` 對部分契約改動不失敗、主張說過頭；M2 截圖門檻抓不到部分樣式改動。已送回執行窗做修正第 1 輪。

### P3 React（Next.js）

- id：P3
- 目標：React（Next.js）8 章（一支長片）＋Short
- repo：shop-web
- 檔案：`shop-web` 的 `apps/next/**`、`packages/e2e/**`
- 驗收指令：每章照「每章的驗收」表的前端章欄；派工前由指揮窗補成可執行指令
- 完成的樣子：該系列每章都過「每章的驗收」，長片過長片的驗收；先行章作者看過說可以。
- 依賴：P2
- 先行章：ch01
- 執行者：未派
- 點頭：2026-11-24
- 狀態：planned
- 證據：還沒開始

### P4 Vue、Svelte、Angular

- id：P4
- 目標：Vue（Nuxt）、Svelte（SvelteKit）、Angular 各 8 章（各一支長片）＋Short
- repo：shop-web
- 檔案：`shop-web` 的 `apps/nuxt/**`、`apps/sveltekit/**`、`apps/angular/**`、`packages/e2e/**`
- 驗收指令：每章照「每章的驗收」表的前端章欄；派工前由指揮窗補成可執行指令
- 完成的樣子：該系列每章都過「每章的驗收」，長片過長片的驗收；先行章作者看過說可以。
- 依賴：P3
- 先行章：各自的 ch01
- 執行者：未派
- 點頭：2026-11-24
- 狀態：planned
- 證據：還沒開始

### P5 Rust 系列

- id：P5
- 目標：Rust 系列 13 章（一支長片）＋Short
- repo：rs-shop
- 檔案：`rs-shop` 整個 repo（待建，先建成私人的）
- 驗收指令：每章照「每章的驗收」表的後端章欄；派工前由指揮窗補成可執行指令
- 完成的樣子：該系列每章都過「每章的驗收」，長片過長片的驗收；先行章作者看過說可以。
- 依賴：P0a,P0c,P0e2
- 先行章：ch01
- 執行者：未派
- 點頭：2026-11-24
- 狀態：planned
- 證據：還沒開始

### P6 對照特輯

- id：P6
- 目標：對照特輯 4 支：超賣、付兩次、部署斷線各三種語言對照；換後端、前端不用改
- repo：go-shop-video
- 檔案：`go-shop-video` 的 `episodes/**`
- 驗收指令：產線的 `npm run verify` exit 0；派工前由指揮窗補細項
- 完成的樣子：該系列每章都過「每章的驗收」，長片過長片的驗收；先行章作者看過說可以。
- 依賴：P1,P4,P5
- 先行章：第 1 支
- 執行者：未派
- 點頭：2026-11-24
- 狀態：planned
- 證據：還沒開始

### P7 全端旗艦片

- id：P7
- 目標：全端旗艦片：Go＋Next.js 從頭做到尾的一支全端長片，其餘系列照舊。長度、排在哪、與 Go 系列和 React 系列重複的內容怎麼處理都還沒定，動工前先問作者
- repo：go-shop、shop-web、go-shop-video
- 檔案：動工前跟作者談定範圍後再填
- 驗收指令：動工前跟作者談定範圍後再填
- 完成的樣子：該系列每章都過「每章的驗收」，長片過長片的驗收；先行章作者看過說可以。
- 依賴：P0b,P3
- 先行章：動工前問作者
- 執行者：未派
- 點頭：
- 狀態：planned
- 證據：還沒開始

## 其他紀錄

- P0b 產線分支留下的問題（不擋合併，還沒排進任何片）：**公開發佈前必清**：產線的分鏡（ch05、short05 與其他約 30 個，main 上原本就有）的 `repo` 欄寫死本機絕對路徑、含使用者名稱，要改成環境變數或 gitignored 設定。low：沒設 EP 時各腳本預設 `ep01`，`CHAPTER_IDS=<fixture>` 仍能讓 gate 放行而跑正式 ep01（gate 應看 `EP||"ep01"`，`CHAPTER_IDS` 只給 longfilm）；verify.mjs 的 env 清理仍只用原始碼比對測；align 對 `fakeTimingsMode` 的呼叫沒有測試；clip 比段落長時靜默截斷；`scenes.tsx` 的 `code!.clip!` 在 code.json 過期時丟不明 TypeError；`mergeHeard` 沒有反例測試；`docs/visual-style-check.md` 寫縮圖 3840x2160，但 Root.tsx 是 1920x1080；產線 README 對 `ALLOW_FAKE_TIMINGS` 的說明已過時（現在只有 fixture 章節適用）；ch05 分鏡 s17b「同一刻寫入」說法過頭、s30 說主張只有中文（其實有 `claim_en`）。

- 產線 repo 的未追蹤資料夾 `episodes/measure01/` 已查：是另一個專案留下的試轉檔，沒有別的窗在做，本計畫不動它。
- P0d 留下的低等問題（不擋合併，還沒排進任何片）：同一筆訂單開兩個付款分頁可能付兩次，系統只記帳、不示警（`internal/repository/payments.go`），建議寫 warn log 並在契約註明；故意弄壞驗證 6b 在「第二次開始付款回 409」就紅了，沒有單獨證明三條新的入帳檢查有用；訂單編號到 10 位數時交易編號會超過綠界的 20 字元上限，程式沒擋；契約允許交易編號 `T` 後面有大寫字母，`go-shop` 只收小寫；`docs/scripts/ep07.md`（中英）還寫著重複付款「沒處理」；tag 名 `ep14-pay-and-orders` 不在 `CLAUDE.md` 列的 tag 清單裡。
- P0e2 留下的低等問題（不擋合併，還沒排進任何片）：`shop-web` 的 `ecpay-safety.test.mjs` 測 `startBackend` 的環境是讀原始碼字串，重構可能繞過，改成匯出 spawn 選項再測比較穩；`storefront.spec.ts`「each browser has its own cart」自己開 context，不在攔截 fixture 內，目前只逛本機頁面、沒有實際風險。
- 畫面與縮圖的風格還沒查證。P0a 不改畫面設計，留到 P0b 的先行章之前查（已排進 P0b 先行章那一段）。

## 開工順序

1. P0a 與 P0c 同時開始（不同 repo）。
2. P0a 或 P0c 的線一空出來 → P0e1。P0c 完成 → P0d。P0a 與 P0e1 都完成 → P0b（先行章 ch05 只用到購物車；付款那幾章的店面畫面等 P0e2）。P0d 與 P0e1 都完成 → P0e2。
3. 之後依 P1、P2、P3、P4、P5、P6、P7 的順序補進空出的線。P7 動工前先問作者。

## 風險

- 同一個風格問題被複製到每一章：由先行章擋。
- 同一個事故在別的語言沒有對應概念（例：Rust 沒有隱式 interface）：事故不變，概念換成該語言原生的。
- 截圖比對誤判：各框架字型渲染有細微差異，門檻在 P2 定。
- Kokoro 念錯程式名詞：每章配音後用 whisper 轉回文字，與原稿比對。
- 另一個窗宣告過 `docs/plans/2026-11-17-trial-v1.md`：本計畫只在 P0g 改它第 7 行的本機路徑（2026-12-04 實查已沒有其他窗認領），其餘不動。
