# The confirmation email was never sent (short08) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep08`
- Claims list: `docs/claims/ch08.json` (run `make claims` to check each one)
- Length: 00:40
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` Thirty-seven customers placed an order. None of them got a confirmation email.
  - 三十七位客人下了單。沒有一個人收到確認信。
- `00:05` The cause is two writes. The order is saved in the database, and then the email service is told. Nothing guarantees that both succeed.
  - 原因是兩次寫入。訂單先存進資料庫，再通知寄信服務。沒有任何東西保證兩次都成功。
- `00:14` The fix writes the email request as an outbox row. It goes in the same transaction as the order. They commit together or roll back together. [C8-2, C8-4]
  - 修法是把寄信的請求，寫成 outbox 的一列。它和訂單在同一個交易裡。它們一起提交，或一起回滾。
- `00:23` A background worker sends each row. A failed send is retried, and the retries have a limit. Integration tests prove both. [C8-11, C8-12]
  - 背景 worker 負責寄出每一列。寄失敗會重試，而且重試有上限。整合測試證明這兩件事。
- `00:31` Whoever starts the worker also stops it. It uses a context and a channel. [C8-9]
  - 啟動 worker 的人，也要停掉它。用 context 和 channel。
- `00:36` The full story is in chapter 8 of the long video.
  - 完整的故事，在長片的第 8 章。

## Claims quoted in this transcript

- **C8-2**  `Orders.Place` 在同一個交易裡，用同一個 `q`，先寫訂單與訂單明細，再呼叫 `q.InsertOutbox` 寫一列 outbox，最後才 `tx.Commit`。`orders.go` 沒有寄信的呼叫：裡面沒有 `smtp`、`Mailer`、`SendOrderConfirmation` 或 `.Send...(` 這類字，也沒有 import 任何 `net/` 套件或 `service` 套件。測試 `TestOutbox_PlaceWritesOneRowWithTheOrder` 證明下一張單，outbox 剛好多一列，主題是 `order_confirmation`。
- **C8-4**  交易的 `Commit` 一定失敗時，下一張單之後，`outbox` 與 `orders` 都是 0 列，商品庫存回到原本的 10。測試 `TestOutbox_RolledBackOrderLeavesNoOutboxRow` 證明。
- **C8-9**  `cmd/api/main.go` 用 `go func()` 啟動 worker，goroutine 結束前執行 `defer close(workerDone)`。`run` 函式在 `defer pool.Close()` 之後，用 `defer` 先呼叫 `stopWorker()`、再等 `<-workerDone`。`defer` 後進先出，所以這段先於 `pool.Close()` 執行：worker 在連線池關閉之前結束。
- **C8-11**  寄信器前兩次失敗、第三次成功時，worker 會重試：寄信器被呼叫 3 次，`attempts` 是 3，`last_error` 被清掉，`sent_at` 有值。測試結束前先 `cancel()` 並等 `done`，確認 worker 真的停了才讀最後狀態。再跑一輪，寄信器沒有被呼叫第 4 次。測試 `TestOutbox_FailedSendIsRetriedUntilItWorks` 證明。
- **C8-12**  預設最多嘗試 8 次，每次掃描最多 20 列，每 2 秒掃一次。寄信器永遠失敗、`MaxAttempts` 設成 3 時，跑 6 輪，寄信器只被呼叫 3 次，那一列沒有寄出，`last_error` 是 `smtp down`。測試 `TestOutbox_GivesUpAfterMaxAttemptsAndKeepsTheError` 證明。
