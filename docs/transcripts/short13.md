# The error that is not nil (short13) transcript

<!-- GENERATED from the video storyboard. Do not edit by hand; change the storyboard and regenerate. -->

- Code: tag `ep13-pitfalls`
- Claims list: `docs/claims/ch13.json` (run `make claims` to check each one)
- Length: 00:36
- Each line is one segment: start time in the video first, claim ids last. The Chinese line under it is the sentence-by-sentence translation.

- `00:00` A function finds the product and returns no error. The caller still takes the error branch.
  - 函式找到了商品，沒有回傳錯誤。呼叫端卻還是走進錯誤的分支。
- `00:05` The function returns a variable named err. It is a nil pointer to NotFoundError. An interface holding that pointer is not nil. [C13-2, C13-3]
  - 函式回傳名叫 err 的變數。它是指向 NotFoundError 的 nil 指標。裝著這個指標的 interface 不是 nil。
- `00:14` An interface has a type and a value. It is nil only when both are empty. [C13-3, X13-1]
  - interface 有型別和值。兩者都沒有，它才是 nil。
- `00:19` The fix is to write return nil on the success path. The test passes: findFixed 1 returns a true nil. [C13-2, C13-3]
  - 修法是在成功的路徑寫 return nil。測試通過：findFixed 1 回傳真正的 nil。
- `00:26` The command go vet stays silent here. So the defense is a rule, not a tool. [C13-5]
  - go vet 在這裡沒有警告。所以防守靠規則，不靠工具。
- `00:31` The full story is in chapter 13 of the long video.
  - 完整的故事，在長片的第 13 章。

## Claims quoted in this transcript

- **C13-2**  `findBuggy` 宣告 `var err *NotFoundError`，沒找到商品時才指定值，最後一律 `return err`，所以商品 1 會回傳一個裝著 nil 指標的 `error`。`findFixed` 在沒有錯誤時寫 `return nil`。
- **C13-3**  測試 `TestNilPointerInsideAnErrorIsNotNil` 證明：`findBuggy(1)` 回傳的 `error` 不是 nil，裡面裝的是 nil 的 `*NotFoundError`；`findFixed(1)` 回傳真正的 nil。
- **C13-5**  `go vet ./internal/pitfalls` 對這個套件沒有任何警告，結束碼是 0，包含 `findBuggy` 的那個坑。
- **X13-1** (reference, not machine-checked)  Go 官方資料：interface 值是（型別，值）一對，裝著 nil 指標的 interface 不是 nil（Go FAQ）。Go 1.22 起，`for` 迴圈每一圈建立新的變數；是否採用新規則，由 `go.mod` 的 `go` 版本決定，也可以用 `//go:build` 行逐檔控制（Go 1.22 發行說明）。
