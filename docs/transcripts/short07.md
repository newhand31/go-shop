# Paid twice (short07) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep07`
- Claims list: `docs/claims/ch07.json` (run `make claims` to check each one)
- Length: 00:35
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` A customer pays once. Our revenue sheet shows two payments.
  - 客人只付了一次錢。我們的營收表卻有兩筆。
- `00:04` ECPay resends a callback when our reply is not 1|OK. So the same payment can arrive twice. [C7-7]
  - 我們的回應如果不是 1|OK，綠界就會重送回呼。所以同一筆付款可能送來兩次。
- `00:11` The fix is one rule in the database. The trade_no column is UNIQUE. The insert says ON CONFLICT DO NOTHING. [C7-5]
  - 修法是資料庫的一條規則。trade_no 欄位是 UNIQUE。新增時寫 ON CONFLICT DO NOTHING。
- `00:18` A duplicate callback affects 0 rows. This is not an error. [C7-5]
  - 重複的回呼影響 0 列。這不是錯誤。
- `00:23` We send one signed callback from 10 goroutines at once. All 10 get 1|OK. The payments table has 1 row. [C7-10]
  - 我們用 10 個 goroutine，同時送出同一份回呼。10 個都收到 1|OK。payments 表只有 1 列。
- `00:31` The full story is in chapter 7 of the long video.
  - 完整的故事，在長片的第 7 章。

## Claims quoted in this transcript

- **C7-5**  `payments` 表的 `trade_no` 欄位宣告 `UNIQUE`。`InsertPayment` 的 SQL 用 `ON CONFLICT (trade_no) DO NOTHING`，所以重複的 `trade_no` 影響 0 列，不是錯誤。`Record` 在影響 0 列時回傳 `false, nil`。`db/queries/payments.sql` 裡沒有 `SELECT`，也就是沒有先查再寫。遷移檔的註解說明：同一個回呼重送時，`trade_no` 相同。`trade_no` 來自綠界回呼的 `TradeNo` 欄位；`ecpay.go` 的註解說明 `TradeNo` 是綠界的交易編號，每筆付款唯一、重送時相同；回呼沒有 `TradeNo` 就被拒絕。
- **C7-7**  回呼路由對綠界的回應有四種：處理成功回 200 與 `1|OK`；請求內容讀不成表單（例如超過 16 KB 的上限）回 400 與 `0|bad form`；簽章、格式、金額或訂單不對（`ErrInvalidCallback`、`ErrPaymentMismatch`）回 400 與 `0|rejected`；其他錯誤（例如資料庫掛了）回 500 與 `0|error`，不回 `1|OK`。路由程式裡只有這四個 `reply` 呼叫。測試 `TestECPayCallbackRoute` 涵蓋成功、簽章或金額不對、其他錯誤這三類並通過；測試 `TestECPayCallbackRoute_OversizedBodyIsRejected` 證明超過上限的請求回 400。程式註解說明：綠界收到不是 `1|OK` 的回應就會重送。
- **C7-10**  整合測試用真的 PostgreSQL，走完整的 handler、service、repository。`TestPayments_ResentCallbackIsRecordedOnce` 把同一份簽好章的回呼用 10 個 goroutine 同時送出：10 個都收到 200 與 `1|OK`，`payments` 表 1 列，訂單標成已付。`TestPayments_DifferentTradeNoIsNotADuplicate` 證明不同的 `trade_no` 記成 2 列。`TestPayments_UniqueKeyIsEnforcedByTheDatabase` 繞過 service 直接寫入同一個 `trade_no` 兩次，第二次被資料庫以 SQLSTATE 23505 拒絕。
