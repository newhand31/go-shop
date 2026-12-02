# Someone is hammering the API (short04) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep04`
- Claims list: `docs/claims/ch04.json` (run `make claims` to check each one)
- Length: 00:40
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` One IP sends 1000 requests to the product list in one second.
  - 同一個 IP，一秒對商品列表送出 1000 個請求。
- `00:04` The cause is simple. At tag ep03, there is no rate limiting. The API handles as many requests as one IP sends. [C4-2]
  - 原因很簡單。tag ep03 沒有限流。同一個 IP 送多少請求，API 就處理多少。
- `00:14` The fix is a rate limiter, written as a middleware. It is a token bucket. When the bucket is empty, the reply is 429 with a Retry-After header. [C4-4, C4-6]
  - 修法是一個限流器，寫成 middleware。它是 token bucket。桶子空了，就回 429，並帶 Retry-After 標頭。
- `00:25` A middleware is only a function. It takes a handler and returns a handler. [C4-3]
  - middleware 只是一個函式。它收一個 handler，回傳一個 handler。
- `00:30` A test sends 1000 requests from one IP. The passed requests never exceed the limit. [C4-1]
  - 測試從同一個 IP 送 1000 個請求。通過的請求數沒有超過上限。
- `00:36` The full story is in chapter 4 of the long video.
  - 完整的故事，在長片的第 4 章。

## Claims quoted in this transcript

- **C4-1**  同一個 IP 對 `/products` 連續送 1000 個請求：限流器的桶子容量是 10、每秒補 5 個。通過的請求數不超過「容量加這段時間補的數量」，至少有容量那麼多，其餘回 429，而且每個 429 都帶 `Retry-After`。測試 `TestFloodFromOneIPIsMostlyRejected` 起真的 HTTP server，走真的 TCP 驗證。
- **C4-2**  tag `ep03` 的程式碼沒有限流，也沒有 session：`internal/handler/middleware.go`、`internal/platform/ratelimit/ratelimit.go`、`internal/platform/session/memory.go` 都不存在。這三個原始碼檔是這一章新增的。
- **C4-3**  `Recover`、`RateLimit`、`Session` 三個 middleware 的型別都是 `func(http.Handler) http.Handler`：收一個 handler，回傳一個 handler。`handler.New` 用 chi 的 `r.Use` 串起來，順序是 `RequestLog`、`Recover`，然後是呼叫端傳入的 middleware。測試 `TestChainOrder` 證明請求依序進去、回應依相反順序出來：`first in, second in, second out, first out`。
- **C4-4**  `RateLimit` 在限流器回報用完額度時，回 429 與 `api.Error`（code 是 `rate_limited`），加上 `Retry-After` 標頭，然後 `return`，不呼叫 `next`。`Retry-After` 的秒數無條件進位，最少是 1 秒。測試 `TestRateLimit` 的案例 `blocked`（0.3 秒進位成 1）與 `retry-after rounds up`（2.1 秒進位成 3）都通過。
- **C4-6**  限流器是 token bucket：每個 key 一個桶子，桶子有容量上限；每次經過的時間乘以補充速率，補進令牌，但不超過容量；每次請求拿走 1 個令牌。`cmd/api/main.go` 設定每個 IP 每秒補 10 個、容量 20。測試 `TestAllow` 的 4 個案例都通過。
