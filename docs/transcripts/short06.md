# Three paid orders, one monitor (short06) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep06`
- Claims list: `docs/claims/ch06.json` (run `make claims` to check each one)
- Length: 00:39
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` Three customers paid for the same monitor. The warehouse has only one.
  - 三位客人付錢買同一台螢幕。倉庫只有一台。
- `00:04` The old checkout read the stock, decided, and wrote a number back. Many buyers read a stock of 1 at the same moment. [C6-3]
  - 舊的結帳寫法先讀庫存、判斷，再寫回一個數字。很多買家同時讀到庫存是 1。
- `00:12` The fix is FOR UPDATE. It locks the selected row until the transaction ends. Other transactions that want that row have to wait. [C6-5, X6-2]
  - 修法是 FOR UPDATE。它把查到的那一列鎖到交易結束。別的交易要同一列，就要等待。
- `00:20` In Go, the code itself calls Begin and Commit. It defers Rollback. No annotation does it for you. [C6-4, X6-1]
  - 在 Go，由程式自己呼叫 Begin 和 Commit。它用 defer 呼叫 Rollback。沒有註解幫你做。
- `00:27` A test sends 20 buyers after 1 monitor. Exactly 1 buyer succeeds, and 19 are told it is sold out. [C6-7]
  - 測試讓 20 個買家搶 1 台螢幕。剛好 1 個成功，19 個得到缺貨。
- `00:35` The full story is in chapter 6 of the long video.
  - 完整的故事，在長片的第 6 章。

## Claims quoted in this transcript

- **C6-3**  舊寫法 `naiveOrders` 只存在於測試檔。它在交易裡用一般的 `SELECT stock` 讀庫存（測試檔的註解寫明：即使在交易裡，一般的 `SELECT` 也不上鎖），在 Go 裡判斷，再用 `UPDATE products SET stock = $2` 把讀到的數字減去數量後寫回。測試 `TestOversell_WithoutALockMoreThanTheStockIsSold` 讓 20 個買家搶 1 台螢幕，賣出的數量超過 1，測試通過，代表超賣被重現。
- **C6-4**  `Orders.Place` 自己寫交易邊界：先呼叫 `Begin`，緊接著用 `defer` 呼叫 `Rollback` 並忽略它的回傳值，最後呼叫 `Commit`。
- **C6-5**  修法的鎖是一條 SQL：`LockProduct` 查詢結尾是 `FOR UPDATE`。`Place` 在交易裡先呼叫 `LockProduct`，再用讀到的庫存和數量比較，最後才呼叫 `DecreaseStock` 扣庫存。扣庫存的 SQL 是 `stock = stock - $2`。
- **C6-7**  同樣 20 個買家搶 1 台螢幕，改走真的 `repository.Orders` 之後（測試包了 `slowBegin`，讓每個交易在每次呼叫 `Exec` 前暫停 50 毫秒；`slowTx` 只覆寫 `Exec`，`QueryRow` 不暫停），剛好 1 個買家成功、19 個得到缺貨，資料表裡有 1 張訂單、庫存是 0。測試 `TestOversell_WithForUpdateExactlyTheStockIsSold` 證明。把查詢裡的 `FOR UPDATE` 拿掉，這個測試就失敗，輸出含 `products_stock_check`：資料表的 `CHECK` 擋住負庫存，但有買家收到的是資料庫錯誤，不是缺貨。
- **X6-1** (reference, not machine-checked)  C# 的 `TransactionScope` 在程式裡建立交易範圍，呼叫 `Complete` 才會提交。Spring 的 `@Transactional` 註解讓框架在方法前後開始與提交交易。Go 的標準函式庫沒有這兩種機制，交易由程式自己呼叫 `Begin`、`Commit`、`Rollback`。
- **X6-2** (reference, not machine-checked)  PostgreSQL 的 `SELECT ... FOR UPDATE` 會鎖住查到的列，直到交易結束；別的交易要更新或鎖同一列時要等待。
