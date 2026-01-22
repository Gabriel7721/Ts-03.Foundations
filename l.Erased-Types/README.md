### Erased Types (Kiểu bị loại bỏ khi biên dịch)

Hãy xem điều gì xảy ra khi ta biên dịch function `greet` ở trên bằng `tsc` để tạo ra JavaScript bằng lệnh:

```bash
tsc --strict index
```

![alt text](image-1.png)

Có hai điểm cần chú ý:

1. Các tham số `person` và `date` không còn bất kỳ type annotation nào.
2. “Template string” — chuỗi được viết bằng backticks (ký tự `) — đã được chuyển thành chuỗi thông thường với phép nối (`concat`).

Về điểm thứ hai sẽ được bàn sau; trước hết, tập trung vào điểm thứ nhất.

Type annotation **không phải** là một phần của JavaScript (chính xác hơn là ECMAScript). Do đó, không có trình duyệt hay runtime nào có thể chạy trực tiếp TypeScript mà không qua xử lý. Đây chính là lý do TypeScript cần đến compiler: nó phải có cơ chế để loại bỏ hoặc biến đổi mọi cú pháp đặc thù của TypeScript sao cho kết quả cuối cùng là JavaScript hợp lệ có thể chạy được.

Phần lớn các cấu trúc chỉ tồn tại trong TypeScript sẽ bị **erase** (loại bỏ) trong quá trình biên dịch. Trong trường hợp này, toàn bộ type annotation đã bị xóa hoàn toàn.

Cần ghi nhớ một nguyên tắc cốt lõi:

**Type annotation không bao giờ làm thay đổi hành vi runtime của chương trình.**

Chúng chỉ tồn tại ở thời điểm compile và phục vụ cho việc type-checking, tooling, và đảm bảo tính đúng đắn về mặt tĩnh của code, chứ không ảnh hưởng đến cách chương trình thực sự chạy.
