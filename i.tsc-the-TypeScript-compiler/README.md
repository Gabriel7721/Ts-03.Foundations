# **1. `tsc` có hai vai trò: type-checker và JavaScript emitter**

Thực tế rằng `tsc` vừa:

1. **kiểm tra kiểu (type-checking)**
2. **chuyển đổi `.ts` thành `.js` (emit)**

và **hai chuyện này độc lập với nhau**.

Nếu không có lỗi type-check thì `tsc` sẽ emit JS.
Nếu có lỗi type-check thì tùy cấu hình:

- mặc định: vẫn emit JS
- nếu `"noEmitOnError": true` thì không emit JS

# 2. Khi chạy `tsc hello.ts` và “không thấy gì xảy ra”

Điều này chính là behavior mặc định:

- không có thông báo nghĩa là **không có lỗi**
- nhưng có kết quả build trong file `.js`

Đây là điểm nhiều người mới tưởng rằng “TypeScript không làm gì”, nhưng thật ra `tsc` đã:

✓ phân tích AST
✓ kiểm tra type
✓ xác định không lỗi
✓ emit file `.js`

# **3. Trường hợp có lỗi type-check**

Trong ví dụ:

```ts
function greet(person, date) {
  console.log(`Hello ${person}, today is ${date}!`);
}

greet("Brendan");
```

TypeScript hiểu kiểu parameter mặc định là `any`, nhưng **rule phần số lượng argument** vẫn áp dụng, nên báo:

> Expected 2 arguments, but got 1.

Điểm thú vị ở đây: **ta chưa khai kiểu (`: string`, `: Date`, …)** nhưng TS vẫn phát hiện lỗi logic.

Nói cách khác, **TypeScript không cần annotation để kiểm tra nhiều loại lỗi** — các loại inference sau vẫn chạy:

- kiểm tra số lượng arguments
- kiểm tra tính khả năng gọi function (callability)
- kiểm tra tên thuộc tính
- kiểm tra syntax
- kiểm tra flow control

Đây là lý do TypeScript còn được dùng như một **JavaScript analyzer**, không chỉ system type tĩnh.

# **4. Behavior của `tsc` khi có lỗi**

Mặc định:

- TypeScript vẫn emit `.js` ngay cả khi có lỗi type

Ví dụ:

```sh
tsc hello.ts
```

sẽ tạo `hello.js`, trừ khi ta bật:

```json
{
  "compilerOptions": {
    "noEmitOnError": true
  }
}
```

Nếu ta bật option đó và chạy lại:

```sh
tsc
```

Thì sẽ có lỗi và **không có file JS được tạo**

# **5. `tsc` theo kiểu project vs theo kiểu single-file**

ta có kiểu:

```sh
tsc hello.ts
```

Nhưng trong thực tế production ta dùng:

```sh
tsc
```

và cấu hình được quản lý trong `tsconfig.json`.

`tsconfig.json` mở ra các tính năng quan trọng:

- target output (ES2020, ES5…)
- resolution (Node16, bundler…)
- strict mode
- JSX
- module emit (ESM vs CJS)
- incremental build
- composite project (monorepo mode)

Trong môi trường lớn, không ai build từng file.

# **6. `tsc --noEmit` — dùng TypeScript như linter/validator**

Nhiều team dùng TS chỉ để kiểm tra type, không build:

```sh
tsc --noEmit
```

hoặc trong CI/CD để enforce type correctness.

Ví dụ Webpack/Vite/Rollup esbuild sẽ bundle, còn TypeScript chỉ type-check.

# **7. Kết luận**

1. TypeScript có compiler riêng (`tsc`)
2. TypeScript có thể type-check ngay cả với mã JS thuần
3. Khi không có lỗi nó sẽ kết quả `.ts` chuyển đổi thành `.js` được emit
