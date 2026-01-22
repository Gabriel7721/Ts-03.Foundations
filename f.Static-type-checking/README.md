## Static type-checking

Hãy quay lại lỗi `TypeError` đã xuất hiện trước đó khi ta cố gắng **gọi một string như một function**. Trong thực tế phát triển phần mềm, hầu hết lập trình viên đều không mong muốn gặp **runtime error**; những lỗi này được xem là **bug**. Khi viết code mới, mục tiêu luôn là **tránh đưa thêm bug vào hệ thống**.

## 1. Vấn đề của việc phát hiện lỗi tại runtime

Trong một số trường hợp lý tưởng, ta có thể:

- Thêm một ít code
- Lưu file
- Chạy lại chương trình
- Ngay lập tức nhìn thấy error

Khi đó, việc cô lập nguyên nhân lỗi khá dễ dàng.

Tuy nhiên, trên thực tế, điều này **không phải lúc nào cũng xảy ra**:

- Feature mới có thể **chưa được test đầy đủ**
- Code path gây lỗi có thể **không bao giờ được execute trong quá trình test**
- Lỗi chỉ xuất hiện sau khi:
  - Đã refactor
  - Đã thêm nhiều module, function, và logic mới

- Khi lỗi xuất hiện, ta buộc phải **lần ngược lại qua một lượng lớn code** để tìm nguyên nhân

Điều này làm tăng:

- Chi phí debug
- Rủi ro phát sinh lỗi dây chuyền
- Độ phức tạp trong bảo trì hệ thống

## 2. Mong muốn lý tưởng: phát hiện lỗi trước khi chạy code

Trong kịch bản lý tưởng, ta mong muốn có một công cụ:

- Phân tích code **trước khi chương trình chạy**
- Chỉ ra những lỗi tiềm ẩn
- Cảnh báo khi code có khả năng crash tại runtime

Đây chính là vai trò của **static type-checker**, tiêu biểu là **TypeScript**.

## 3. Static type system làm gì?

**Static type system** mô tả:

- Shape của giá trị
- Behavior mà giá trị đó hỗ trợ
- Những operation nào là hợp lệ khi chương trình chạy

TypeScript sử dụng các mô tả này để:

- Phân tích code một cách tĩnh (static analysis)
- Phát hiện những operation không hợp lệ
- Cảnh báo khi code “đi chệch hướng” so với behavior được mô tả

## 4. Ví dụ cụ thể

```ts
const message = "hello!";

message();
```

Trong JavaScript thuần, đoạn code này chỉ gây lỗi **khi chạy**.

Trong TypeScript, **lỗi được phát hiện ngay tại thời điểm type-checking**:

![alt text](image-1.png)

Ý nghĩa của thông báo:

- `message` có type là `String`
- `String` **không có call signature**
- Do đó, không thể được gọi như một function

## 5. Lợi ích cốt lõi của static type-checking

Static type-checking giúp:

- Phát hiện lỗi **trước khi runtime**
- Giảm thiểu runtime error
- Tăng độ tin cậy của code
- Giúp lập trình viên hiểu rõ hơn behavior của giá trị
- Hỗ trợ refactor an toàn hơn trong codebase lớn

Quan trọng nhất, TypeScript **không thay đổi cách JavaScript chạy**, mà chỉ:

> Mô tả trước những behavior hợp lệ để ngăn lỗi xảy ra ngay từ khi đang viết code.

## 6. Vậy

- JavaScript: phát hiện lỗi bằng cách chạy code
- TypeScript: dự đoán lỗi bằng static analysis
- Static type-checking kiểm tra code trước thời điểm runtime
