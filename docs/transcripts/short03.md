# The API's error format is inconsistent (short03) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep03`
- Claims list: `docs/claims/ch03.json` (run `make claims` to check each one)
- Length: 00:41
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` When our API fails, the front end gets one line of text. Other times it gets nothing.
  - 我們的 API 出錯的時候，前端收到一行文字。有時什麼都收不到。
- `00:05` The cause is that errors leave from different places. Our handler calls http.Error. The router's default answers are plain text, or have no content type. [C3-1, C3-2]
  - 原因是錯誤從不同的地方送出。我們的 handler 呼叫 http.Error。路由器的預設回應是純文字，或沒有內容類型。
- `00:16` The fix is one exit. Handler errors go through writeError. The router's 404 and 405 answer in JSON too. [C3-9]
  - 修法是只有一個出口。handler 的錯誤都走 writeError。路由器的 404 和 405 也回 JSON。
- `00:26` The function errors.Is checks for the sentinel error. If the product is missing, the answer is 404. [C3-7]
  - errors.Is 檢查哨兵錯誤。找不到商品，就回 404。
- `00:33` One test checks that eight kinds of failure share one shape. [C3-10]
  - 一個測試檢查八種出錯情況，形狀都相同。
- `00:37` The full story is in chapter 3 of the long video.
  - 完整的故事，在長片的第 3 章。

## Claims quoted in this transcript

- **C3-1**  tag `ep02` 的程式碼只有 `/healthz` 與 `/products` 兩條路由，沒有 API 契約檔 `api/openapi.yaml`。`internal/handler/handler.go` 出錯時呼叫 `http.Error` 回純文字，也沒有替換路由器預設的 404 與 405 回應。
- **C3-2**  路由器與生成程式碼的預設回應不是 JSON。在 tag `ep03` 把替換用的函式拿掉，`TestErrorResponsesShareOneShape` 就失敗：沒有自訂的 404 時，`Content-Type` 是 `text/plain; charset=utf-8`；沒有自訂的 405 時，`Content-Type` 是空的；沒有 `ErrorHandlerFunc` 時，路徑參數格式錯誤的回應也是 `text/plain; charset=utf-8`。
- **C3-7**  `internal/handler/errors.go` 的 `writeError` 是 handler 錯誤與生成程式碼參數錯誤的出口；路由器的 404 與 405 不走這裡，由 `notFound` 與 `methodNotAllowed` 直接呼叫 `writeJSON`。它用 `errors.Is` 檢查 `ErrProductNotFound`，回 404 與 `product_not_found`；用 `errors.As` 取出 `*service.ValidationError` 與生成程式碼的三種參數錯誤，回 400 與 `invalid_request`，並把欄位名稱放進 `field`。測試 `TestErrorResponsesShareOneShape` 的 `id` 不是數字與 `id` 不是正數兩列，檢查狀態碼 400、`code` 是 `invalid_request`、`field` 是 `id`。把 `errors.Is` 換成 `==` 比較後，`TestErrorResponsesShareOneShape` 失敗，訊息是 `status = 500, want 404`。
- **C3-9**  tag `ep03` 的 `internal/handler` 套件沒有任何 `http.Error` 呼叫。`ListProducts` 與 `GetProduct` 出錯時都呼叫 `writeError`。路由器的 404 與 405 換成 `notFound` 與 `methodNotAllowed`，兩者回傳 `http.HandlerFunc`，寫出的 body 是 `api.Error` 的 JSON，並直接呼叫 `writeJSON`。生成程式碼的 `ErrorHandlerFunc` 也呼叫 `writeError`。
- **C3-10**  測試 `TestErrorResponsesShareOneShape` 有 8 列，每列是一種出錯情況：商品不存在、包了兩層的商品不存在、id 不是數字、id 不是正數、列表出錯、單筆出錯、路由不存在、方法不對。每一列都檢查 `Content-Type` 是 JSON、body 能解成沒有多餘欄位的 `api.Error`、`code` 符合預期、`field` 符合預期，`message` 不是空的也不含 `postgres`；方法不對那一列另外檢查 `Allow` 標頭是 `GET`。這個測試通過。
