# Nobody can find the cause at midnight (short11) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep11`
- Claims list: `docs/claims/ch11.json` (run `make claims` to check each one)
- Length: 00:39
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` At two in the morning, support says checkout is slow. We open the log, and the log cannot say why.
  - 凌晨兩點，客服說結帳很慢。我們打開 log，log 說不出原因。
- `00:06` The request log has four fields and no request id. We cannot tell which lines belong to one request. [C11-1]
  - 請求紀錄只有四個欄位，沒有請求編號。看不出哪幾行屬於同一個請求。
- `00:13` The fix starts with a span for every request. The log handler reads the span from the context. [C11-3, C11-5]
  - 修法從每個請求開一個 span 開始。log handler 從 context 讀 span。
- `00:19` It adds the trace id to every request log line. Now one trace id finds every line of one request. [C11-5]
  - 它把 trace id 加進每個請求的每一行 log。現在用一個 trace id，就找得到同一個請求的每一行。
- `00:26` The metric label is the route pattern, not the raw path. A raw path with each product id would be a new series every time. [C11-8]
  - 指標的標籤用路由樣式，不用原始路徑。每個商品編號的原始路徑，都會變成一條新的序列。
- `00:35` The full story is in chapter 11 of the long video.
  - 完整的故事，在長片的第 11 章。

## Claims quoted in this transcript

- **C11-1**  tag `ep10` 的程式碼還沒有 `telemetry` 套件，也沒有 `observe.go`；整個 `*.go` 裡沒有 `trace_id` 這個字，也沒有任何 `go.opentelemetry.io` 的 import。`ep10` 的 log 用沒有 ctx 的 `logger.Info("request", ...)` 寫出請求紀錄，只有 `method`、`path`、`status`、`duration_ms` 四個欄位，logger 是純 JSON handler。這些都是這一章新增的。
- **C11-3**  `cmd/api/main.go` 用 `otelhttp.NewHandler` 包住整個商店，名稱是 `shop`，所以每個請求在其他中介層之前先開一個 span。`GET /metrics` 掛在同一個 `http.ServeMux` 上、商店旁邊，不經過限流器和 session：限流器與 session 只接在商店的 handler 上，`mux` 建立之後的程式碼不再出現它們。
- **C11-5**  `telemetry.NewLogHandler` 回傳的 `slog.Handler` 包住內層 handler。ctx 裡有有效的 span 時，它在每筆紀錄加上 `trace_id` 與 `span_id` 兩個欄位。`WithAttrs` 與 `WithGroup` 也回傳包過的 `logHandler`，所以 `logger.With` 與 `WithGroup` 之後 trace id 還在。把 `WithAttrs` 改成直接回傳內層 handler，測試 `TestLogHandler/survives_logger.With` 就失敗。
- **C11-8**  `Instrument` 用 chi 比對到的路由樣式（例如 `/products/{id}`）當 `route` 標籤，不用原始路徑，而且在 `next.ServeHTTP` 跑完之後才讀。沒有路由認領的請求，以及 `Mount` 產生的 `/*`，標籤都是 `unmatched`。測試 `TestMetricsExposeTheRoutePatternNotThePath` 打 `/products/1`、`/products/2` 各一次和一次不存在的路徑：`/products/{id}` 的次數是 2，`unmatched` 的 404 次數是 1，`/metrics` 輸出裡沒有原始路徑。
