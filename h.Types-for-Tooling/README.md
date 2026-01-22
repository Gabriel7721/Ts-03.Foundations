## Types for Tooling

TypeScript không chỉ phát hiện **bug sau khi code đã được viết**, mà còn giúp **ngăn chặn việc tạo ra bug ngay từ đầu**.

Điều này đến từ việc **type-checker** nắm giữ thông tin chính xác về:

- Shape của value
- Property nào tồn tại trên variable
- Property nào là callable
- Những operation nào là hợp lệ tại mỗi vị trí trong code

Khi đã có những thông tin này, type-checker không chỉ dùng để kiểm tra lỗi, mà còn có thể **chủ động hỗ trợ người viết code**.

## 1. Type-checker và khả năng gợi ý

Khi type-checker biết:

- Một variable có type gì
- Những property nào thuộc về type đó

Nó có thể **đề xuất (suggest)** các property hợp lệ mà lập trình viên có thể muốn sử dụng.

Điều này biến type system từ một cơ chế “kiểm tra” thành một **công cụ hỗ trợ soạn thảo code**.

## 2. Tooling trong trình soạn thảo (editor tooling)

TypeScript có thể được tích hợp trực tiếp vào editor để:

- Hiển thị error message **ngay khi đang gõ**
- Gợi ý property và method hợp lệ
- Hạn chế typo và gọi sai API

Ví dụ:

```ts
import express from "express";
const app = express();

app.get("/", function (req, res) {
  res.sen;
});

app.listen(3000);
```

Tại thời điểm gõ `res.sen`, editor có thể hiển thị danh sách gợi ý:

- `send`
- `sendDate`
- `sendfile`
- `sendFile`
- `sendStatus`

Những gợi ý này **không phải magic**, mà đến trực tiếp từ:

- Type definition của `res`
- Thông tin do type-checker cung cấp
  ![alt text](image.png)

## 3. Tooling không chỉ là autocomplete

TypeScript coi tooling là một phần **cốt lõi**, không phải tính năng phụ. Ngoài code completion và error checking, editor hỗ trợ TypeScript còn có thể cung cấp:

### 3.1. Quick fixes

- Đề xuất sửa lỗi tự động
- Thêm import bị thiếu
- Sửa typo trong property hoặc type
- Áp dụng thay đổi chỉ bằng một thao tác

### 3.2. Refactorings

- Đổi tên variable, function, method một cách an toàn
- Di chuyển code giữa file hoặc module
- Tái cấu trúc code mà không phá vỡ type correctness

Tất cả đều dựa trên thông tin từ type system, không phải tìm kiếm text đơn thuần.

### 3.3. Navigation và code intelligence

Editor có thể:

- Jump to definition
- Find all references
- Theo dõi luồng sử dụng của variable
- Hiểu mối quan hệ giữa type, function, module

Những khả năng này chỉ khả thi khi editor **hiểu code ở mức ngữ nghĩa**, không chỉ cú pháp.

## 4. Nền tảng chung: core type-checker

Toàn bộ hệ sinh thái tooling của TypeScript đều được xây dựng trên **core type-checker**:

- Không phụ thuộc editor cụ thể
- Hoạt động cross-platform
- Được tiêu chuẩn hóa

Do đó:

> Hầu như mọi editor phổ biến đều có thể tích hợp TypeScript với chất lượng cao.

## 5. Ý nghĩa thực tiễn

TypeScript biến type system thành:

- Cơ chế bảo vệ correctness
- Công cụ hướng dẫn lập trình viên
- Hệ thống documentation sống
- Nền tảng cho IDE-level intelligence

Nói cách khác:

> TypeScript không chỉ giúp code đúng hơn, mà còn giúp **viết code nhanh hơn, rõ ràng hơn, và an toàn hơn**.
