### Strictness (Mức độ nghiêm ngặt trong kiểm tra kiểu)

Những người sử dụng TypeScript tiếp cận type-checker với các mục tiêu khác nhau. Một số mong muốn một trải nghiệm **linh hoạt, opt-in**, chỉ dùng type-checking cho một phần chương trình nhưng vẫn tận dụng được tooling tốt. Đây chính là trải nghiệm mặc định của TypeScript:

* type là tùy chọn,
* cơ chế inference thiên về các kiểu “nới lỏng” nhất,
* không kiểm tra chặt chẽ các giá trị có khả năng là `null` hoặc `undefined`.

Tương tự như việc `tsc` vẫn phát sinh JavaScript ngay cả khi có lỗi, các mặc định này được thiết kế để **không cản trở luồng làm việc**. Khi migrate một codebase JavaScript hiện có sang TypeScript, đây thường là một bước khởi đầu hợp lý.

Ngược lại, nhiều người dùng lại muốn TypeScript **xác thực nhiều nhất có thể ngay từ đầu**. Vì lý do đó, TypeScript cung cấp các thiết lập **strictness**. Các thiết lập này biến static type-checking từ một công tắc nhị phân (có hoặc không) thành một dạng **núm điều chỉnh**. Núm này càng vặn lên cao, TypeScript sẽ càng kiểm tra nhiều hơn. Điều này có thể đòi hỏi thêm công sức ban đầu, nhưng nhìn chung sẽ mang lại lợi ích lâu dài:

* kiểm tra toàn diện hơn,
* tooling chính xác hơn,
* giảm lỗi trong quá trình phát triển.

Vì vậy, đối với một codebase mới, nên **bật strictness ngay từ đầu**.

TypeScript cung cấp nhiều flag strictness khác nhau có thể bật hoặc tắt độc lập. Flag `strict` trên CLI, hoặc cấu hình `"strict": true` trong `tsconfig.json`, sẽ bật tất cả các kiểm tra này cùng lúc. Tuy nhiên, ta vẫn có thể tắt từng flag riêng lẻ nếu cần. Hai flag quan trọng nhất cần nắm là `noImplicitAny` và `strictNullChecks`.

---

### `noImplicitAny`

Như đã đề cập trước đó, trong một số trường hợp TypeScript không thể suy luận type và sẽ fallback về kiểu “dễ dãi” nhất: `any`. Điều này không quá tệ, bởi vì `any` về bản chất tương đương với trải nghiệm JavaScript thuần.

Tuy nhiên, việc sử dụng `any` thường làm mất đi ý nghĩa cốt lõi của TypeScript. Chương trình càng được gắn type đầy đủ thì:

* mức độ validation càng cao,
* tooling càng chính xác,
* khả năng phát sinh bug trong lúc viết code càng thấp.

Khi bật flag `noImplicitAny`, TypeScript sẽ **báo lỗi** đối với mọi biến mà type của nó bị suy luận ngầm là `any`.
![alt text](./imgs/image1.png)

---

### `strictNullChecks`

Theo mặc định, các giá trị như `null` và `undefined` có thể được gán cho bất kỳ type nào. Điều này giúp viết code nhanh hơn trong một số tình huống, nhưng việc quên xử lý `null` hoặc `undefined` lại là nguồn gốc của vô số lỗi nghiêm trọng — thậm chí có người gọi đây là “sai lầm trị giá hàng tỷ đô la”.

Flag `strictNullChecks` buộc việc xử lý `null` và `undefined` phải **tường minh**. Nhờ đó, ta không còn phải lo lắng liệu mình có bỏ sót trường hợp `null` hoặc `undefined` hay không, và chương trình trở nên an toàn hơn về mặt logic.
![alt text](./imgs/image2.png)
