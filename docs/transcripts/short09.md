# The stock is held by an unpaid order (short09) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep09`
- Claims list: `docs/claims/ch09.json` (run `make claims` to check each one)
- Length: 00:41
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` A customer wants the last monitor. The shop says there is not enough stock. But nobody paid for it.
  - 客人想買最後一台螢幕。商店說庫存不足。但是沒有人為它付過錢。
- `00:06` An order took the last unit and was never paid. The code at tag ep08 cannot give stock back. [C9-1, C9-2]
  - 有一張訂單買走最後 1 件，卻沒有付款。tag ep08 的程式碼不能把庫存還回去。
- `00:13` We release orders that stay unpaid too long. The stock goes back in the same transaction. [C9-5]
  - 我們釋放太久沒付款的訂單。庫存在同一個交易裡還回去。
- `00:19` A time.Ticker runs the release on a schedule. Run returns when ctx is cancelled. [C9-7]
  - time.Ticker 定時執行這個釋放。ctx 被取消，Run 就回來。
- `00:25` Each round gets a deadline from context.WithTimeout. A stuck round is cancelled. [C9-9]
  - 每一輪用 context.WithTimeout 設期限。卡住的一輪會被取消。
- `00:31` Tests prove it. An old unpaid order is released. A paid order is left alone. [C9-10, C9-11]
  - 測試證明了這一點。舊的、沒付款的訂單被釋放。已付款的訂單不動。
- `00:37` The full story is in chapter 9 of the long video.
  - 完整的故事，在長片的第 9 章。

## Claims quoted in this transcript

- **C9-1**  tag `ep08` 的程式碼沒有把庫存加回去的寫法：沒有 `internal/service/expiry.go`，沒有 `internal/repository/expiry.go`；在 `db`、`internal`、`cmd` 的非測試檔裡，找不到 `stock +`、`IncreaseStock`、`restock` 這類字，也就是沒有加回庫存的 SQL 或函式。`expiry.go` 兩個檔與 `IncreaseStock` 是 tag `ep09` 新增的。
- **C9-2**  種子資料裡「27 吋螢幕」是商品編號 3，庫存 1 件。一張下單後沒有付款的訂單，已經從庫存扣掉那 1 件，螢幕庫存變 0；訂單的 `paid_at` 欄位只有付款時才會被寫入：非測試的 SQL 與 Go 程式裡，只有 `payments.sql` 的 `UPDATE` 寫 `paid_at`（`dbgen` 裡有它產生的同一句），下單用的 `InsertOrder` 只寫 `total_twd`。測試 `TestExpiry_UnpaidOrderIsReleasedAndStockComesBack` 的開頭先確認這個狀態。
- **C9-5**  `Expiry.ReleaseOne` 在同一個交易裡依序做四件事：取出一張逾期訂單、讀它的品項、把每個品項的數量用 `IncreaseStock` 加回庫存、用 `MarkOrderExpired` 把 `expired_at` 設成現在，最後才 `Commit`。每次呼叫只處理一張訂單。
- **C9-7**  `ExpiryJanitor.Run` 用 `time.NewTicker` 建立計時器，並 `defer ticker.Stop()`；每一圈先呼叫 `Sweep`，再用 `select` 等 `ctx.Done()` 或 `ticker.C`，`ctx` 被取消就 `return`。測試 `TestExpiryJanitor_RunStopsWhenContextIsCancelled` 證明 `cancel` 之後 `Run` 會回來。
- **C9-9**  `Sweep` 每一輪用 `context.WithTimeout` 給自己一個期限（預設 30 秒），`defer cancel()`，並把這個帶期限的 `context` 傳給 `ReleaseOne`。錯誤分三種：錯誤是 `context.DeadlineExceeded` 而外層 `ctx` 沒被取消，記警告並結束這一輪；其他錯誤，外層 `ctx` 沒被取消時記錯誤並結束這一輪；找不到逾期訂單就結束這一輪。測試 `TestExpiryJanitor_SweepIsCancelledWhenTheRoundTimesOut` 把期限設成 20 毫秒，卡住的 store 在期限到時被取消，看到 `DeadlineExceeded`，`Sweep` 回傳 0。
- **C9-10**  逾期未付款的訂單會被釋放。測試下一張單買商品 1 的 2 件與最後 1 件螢幕，把時鐘撥快 1 小時後掃一輪：回傳釋放 1 張，商品 1 庫存回到 10，螢幕庫存回到 1，訂單的 `expired_at` 有值。再掃一輪釋放 0 張，商品 1 庫存仍是 10。測試 `TestExpiry_UnpaidOrderIsReleasedAndStockComesBack` 證明。
- **C9-11**  已付款的訂單不會被釋放：用 `Record` 記一筆付款後把時鐘撥快 1 小時，掃一輪釋放 0 張，商品 1 庫存維持 8。剛下單、還沒付款的訂單用真的時鐘掃，也釋放 0 張。測試 `TestExpiry_PaidOrderIsLeftAlone` 與 `TestExpiry_RecentUnpaidOrderIsLeftAlone` 證明。
