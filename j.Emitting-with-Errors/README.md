### Phát sinh mã JavaScript khi có lỗi (Emitting with Errors)

Một điểm có thể chưa được chú ý trong ví dụ trước là file `hello.js` đã được thay đổi một lần nữa. Nếu mở file này, ta sẽ thấy nội dung của nó về cơ bản vẫn giống với file đầu vào ban đầu. Điều này có thể gây ngạc nhiên, bởi vì `tsc` đã báo lỗi đối với đoạn code, nhưng đây chính là một trong những giá trị cốt lõi của TypeScript: trong nhiều trường hợp, lập trình viên hiểu rõ hơn TypeScript.

Nhắc lại ý đã đề cập trước đó, việc type-checking sẽ giới hạn các dạng chương trình có thể chạy được, và do đó luôn tồn tại sự đánh đổi về việc type-checker chấp nhận những gì. Phần lớn thời gian, điều này là hợp lý, nhưng vẫn có những tình huống mà các kiểm tra này trở thành rào cản.

Ví dụ, hãy tưởng tượng quá trình migrate một codebase JavaScript sang TypeScript và xuất hiện các type-checking errors. Cuối cùng, ta sẽ chỉnh sửa lại code để phù hợp với type-checker, nhưng thực tế là code JavaScript ban đầu đã chạy đúng. Vậy tại sao việc chuyển sang TypeScript lại phải ngăn cản ta tiếp tục chạy chương trình đó?

Vì lý do này, TypeScript được thiết kế để không cản trở luồng làm việc của lập trình viên. Tuy nhiên, theo thời gian, có thể ta muốn phòng thủ chặt chẽ hơn trước các sai sót và yêu cầu TypeScript hoạt động nghiêm ngặt hơn. Trong trường hợp đó, có thể sử dụng compiler option `noEmitOnError`.

Hãy thử chỉnh sửa file `hello.ts` và chạy `tsc` với option này:

```
tsc --noEmitOnError hello.ts
```

hoặc thêm property này vào `tsconfig.json`
![alt text](image.png)

Kết quả là `hello.js` sẽ không còn được cập nhật nếu tồn tại lỗi type-checking.
