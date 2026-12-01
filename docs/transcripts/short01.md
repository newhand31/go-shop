# The boss says we open tomorrow (short01) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep01`
- Claims list: `docs/claims/ch01.json` (run `make claims` to check each one)
- Length: 00:41
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` The night before the sale, the boss asks if the API is ready.
  - 開賣前一天晚上，老闆問 API 好了沒。
- `00:04` The starting code has a healthz endpoint. It has no products endpoint. It has no service and no repository. [C1-1]
  - 起點的程式有 healthz 端點。它沒有 products 端點。也沒有 service 和 repository。
- `00:11` The fix is three layers. They are handler, service, and repository. Main wires them together by hand, with no DI container. [C1-3, C1-4]
  - 修法是三層。它們是 handler、service、repository。由 main 手動接線，沒有 DI 容器。
- `00:20` The wiring is three calls. They run from the repository to the service to the handler. Drop one argument, and the build fails at once. [C1-4, C1-5]
  - 接線只有三個呼叫。順序：repository、service、handler。少傳一個參數，編譯馬上失敗。
- `00:29` TestRoutes passes with 6 cases. The products endpoint returns three products, and the log records every request. [C1-10, C1-11, C1-8]
  - TestRoutes 的 6 個情境全部通過。products 端點回傳三件商品，日誌記錄每個請求。
- `00:37` The full story is in chapter 1 of the long video.
  - 完整的故事，在長片的第 1 章。

## Claims quoted in this transcript

- **C1-1**  起點是這個 repo 的第一個 commit，它只有一個 `/healthz` 端點：`cmd/api/main.go` 有 `/healthz`，沒有 `/products`；沒有 `internal/service/product.go`、`internal/repository/product.go`，也沒有 `RequestLog`。
- **C1-3**  三層的分工寫在各套件的說明註解：`handler` 是 HTTP 層，`service` 放業務邏輯，`repository` 是資料存取層。依賴方向是 `handler` 到 `service` 到 `repository`：`handler` 只 import `service`；`service` 只 import `repository`；`repository` 不 import `service` 或 `handler`；`service` 不 import `handler`；`handler` 不 import `repository`。
- **C1-4**  `cmd/api/main.go` 的 `main` 用三行手寫的呼叫接線：`repository.NewMemoryProducts()`、`service.NewProductService(repo)`、`handler.New(svc, logger)`。埠號讀環境變數 `PORT`，沒設就用 `8080`。`go.mod` 只有 `chi` 一個依賴，沒有 DI 容器套件，也沒有資料庫或 Redis 的套件。
- **C1-5**  把 `cmd/api/main.go` 裡 `service.NewProductService(repo)` 的參數拿掉，`go build ./cmd/api` 失敗，錯誤訊息含 `not enough arguments in call to service.NewProductService`。
- **C1-8**  `RequestLog` 的型別是 `func(http.Handler) http.Handler`。它先記下開始時間，再呼叫 `next.ServeHTTP`，最後用 `slog` 記錄 `method`、`path`、`status`、`duration_ms` 四個欄位。狀態碼來自 `statusRecorder`：它包住 `ResponseWriter`，`WriteHeader` 先記下狀態碼再交給原本的 `ResponseWriter`。
- **C1-10**  `TestRoutes` 是 table-driven 測試，表裡有 6 個情境：`/healthz` 回 200、`/products` 有資料、`/products` 空清單回 `[]`、service 出錯回 500、不存在的路徑回 404、`POST /products` 回 405。測試用 `httptest` 直接呼叫 router，沒有啟動伺服器。`go test ./...` 全部通過。
- **C1-11**  `repository.NewMemoryProducts` 內建 3 件商品：機械式鍵盤 2490 元、人體工學滑鼠 1290 元、27 吋螢幕 5990 元。`GET /products` 回傳的 JSON 每件商品有 `id`、`name`、`price_twd` 三個欄位。
