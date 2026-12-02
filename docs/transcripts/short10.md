# A sale takes the database down (short10) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep10`
- Claims list: `docs/claims/ch10.json` (run `make claims` to check each one)
- Length: 00:38
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` A sale starts, and the database connections fill up. Every checkout times out.
  - 搶購開始，資料庫連線就滿了。每一筆結帳都逾時。
- `00:05` The cause is simple. Every checkout request calls the database directly. There is no reservation and no queue. [C10-13]
  - 原因很簡單。每個結帳請求都直接呼叫資料庫。沒有預扣，也沒有排隊。
- `00:12` First fix. A Redis counter reserves the stock. Buyers who lose never reach the database. [C10-2, C10-3]
  - 第一個修法。用 Redis 計數器預扣庫存。搶輸的人不會進資料庫。
- `00:18` Second fix. A channel with a capacity, and a select with a default. If the queue is full, the answer is ErrBusy. [C10-5]
  - 第二個修法。有容量的 channel，加上有 default 的 select。佇列滿了，答案就是 ErrBusy。
- `00:26` The test has 200 buyers at once. Some are rejected, and bought plus rejected is exactly 200. [C10-12]
  - 測試讓 200 個人同時買。有人被拒絕，成交加上被拒絕，剛好是 200。
- `00:34` The full story is in chapter 10 of the long video.
  - 完整的故事，在長片的第 10 章。

## Claims quoted in this transcript

- **C10-2**  Redis 預扣用一支 Lua 腳本：腳本裡先 `GET` 計數器，不夠就回傳 0，夠就 `DECRBY`，回傳 1；計數器不存在回傳 -1。`Reserve` 收到 -1 時回傳 `ErrSaleNotOpen`，收到 1 時才算預扣成功。Redis 一次執行一支腳本，檢查和扣除之間沒有別的指令。測試 `TestReservations_Integration_ReserveIsAtomic` 讓 50 個 client 搶 5 個單位，剛好 5 個成功。
- **C10-3**  Redis 計數器是閘門，不是真相：訂單成不成立由資料庫的 `Place` 決定。`Buy` 先呼叫 `Reserve`，賣完就回 `ErrOutOfStock`，不碰資料庫。資料庫失敗時，`Release` 用 `INCRBY` 把預扣的數量還回去。測試 `TestFlashSale_DatabaseFailureGivesTheUnitBack` 證明資料庫失敗後預扣有還回去。
- **C10-5**  `Buy` 把工作放進 channel 用的是 `select` 加 `default`：放得進去就放，放不進去就執行 `default`，還回預扣並回傳 `ErrBusy`。`internal/service/flashsale.go` 裡沒有單獨一行 `f.queue <- job`。
- **C10-12**  庫存 300、2 個 worker、5 個排隊位置、200 個人同時買：有人得到 `ErrBusy`，成交加上被拒絕剛好是 200，Redis 計數器剛好等於庫存減訂單數，被拒絕的人都把預扣還回去。測試 `TestFlashSale_Integration_FullQueueRejectsAndKeepsTheCounterHonest` 證明。
- **C10-13**  tag `ep09` 的 `Checkout` 直接呼叫 `s.store.Place` 寫入資料庫，沒有預扣，也沒有排隊：整個 `*.go` 裡沒有 `Reserve`，`internal/service/order.go` 裡沒有 `chan`。這一章才加上預扣與排隊。
