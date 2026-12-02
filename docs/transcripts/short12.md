# A deploy cuts a checkout in half (short12) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep12`
- Claims list: `docs/claims/ch12.json` (run `make claims` to check each one)
- Length: 00:44
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` A customer presses Pay during a deploy. The page turns white. The deploy tool says success.
  - 部署的時候，客人按下付款。畫面變成白的。部署工具卻說成功。
- `00:06` At tag ep11, the program listens only for Ctrl+C, not for SIGTERM. A cancel calls srv.Close, which cuts the connection at once. [C12-1]
  - tag ep11 只監聽 Ctrl+C，不監聽 SIGTERM。收到取消就呼叫 srv.Close，立刻切斷連線。
- `00:17` The fix is srv.Shutdown. The server drains, and running requests finish before Serve returns. [C12-2]
  - 修法是 srv.Shutdown。伺服器排空，進行中的請求做完，Serve 才回傳。
- `00:24` The background goroutines stop after that. The function serveThenStop calls Serve first, then Stop. [C12-6]
  - 背景 goroutine 排在後面才停。serveThenStop 先呼叫 Serve，再呼叫 Stop。
- `00:30` The proof is a test. It runs the same calls as main. After the signal, both the running buyer and the queued buyer get 201. [C12-6]
  - 證明是一個測試。它執行和 main 相同的呼叫。訊號來了，正在購買的客人和排隊的客人都收到 201。
- `00:39` The full story is in chapter 12 of the long video.
  - 完整的故事，在長片的第 12 章。

## Claims quoted in this transcript

- **C12-1**  tag `ep11` 的 `cmd/api/main.go` 只監聽 `os.Interrupt`，不監聽 `SIGTERM`；收到取消之後直接 `return srv.Close()`。tag `ep12` 的 `cmd/api/main.go` 同時監聽 `os.Interrupt` 與 `syscall.SIGTERM`。
- **C12-2**  `lifecycle.Serve` 收到取消之後呼叫 `srv.Shutdown`，並且等 `Serve` 回傳才結束。測試 `TestServeLetsAnInFlightRequestFinishBeforeReturning` 證明：取消之後，進行中的請求照樣收到完整回應，`Serve` 回傳 `nil`。把 `srv.Shutdown` 換成 `srv.Close`，這個測試就失敗。
- **C12-6**  `serveThenStop` 只有兩個動作，順序是先 `lifecycle.Serve`，再 `workers.Stop`；`run` 呼叫的就是 `serveThenStop`。測試 `TestStopSignalLetsQueuedBuyersFinish`：一個 worker、客人 A 卡在資料庫、客人 B 在佇列，訊號來了之後兩位都收到 201。把這兩行對調，這個測試就失敗。
