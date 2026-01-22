## Non-exception Failures

Cho đến thời điểm này, ta chủ yếu bàn về **runtime error** — những trường hợp mà JavaScript runtime phát hiện một operation là vô nghĩa và **ném exception**. Những hành vi này tồn tại bởi vì **ECMAScript specification** đã định nghĩa rõ ràng cách ngôn ngữ phải phản ứng khi gặp tình huống không hợp lệ.

Ví dụ, đặc tả ECMAScript quy định rằng:

- Gọi một giá trị **không callable** phải gây ra error

Điều này nghe có vẻ “hiển nhiên”. Tuy nhiên, không phải mọi hành vi bất ngờ đều dẫn đến exception.

## 1. Truy cập property không tồn tại: không phải exception

Hãy xét ví dụ sau:

```js
const user = {
  name: "Daniel",
  age: 26,
};

user.location; // returns undefined
```

Trong trường hợp này:

- `location` **không tồn tại** trên object `user`
- JavaScript **không ném error**
- Thay vào đó, runtime trả về giá trị `undefined`

Đây là một ví dụ điển hình của **non-exception failure**:

- Code hợp lệ theo JavaScript
- Không crash
- Nhưng rất dễ là **bug logic**

## 2. Quyết định của static type system

Một **static type system** buộc phải đưa ra quyết định:

> Những đoạn code nào nên bị xem là error, ngay cả khi chúng là JavaScript hợp lệ và không gây exception tại runtime?

TypeScript chọn cách **chủ động cảnh báo** trong các tình huống có khả năng là bug.

Ví dụ sau trong TypeScript sẽ bị báo lỗi:

```ts
const user = {
  name: "Daniel",
  age: 26,
};

user.location;
```

TypeScript đưa ra thông báo:

```
Property 'location' does not exist on type '{ name: string; age: number; }'.
```

Ý nghĩa:

- Shape của `user` **không có property `location`**
- Việc truy cập property này rất có thể là lỗi
- TypeScript chọn cách **ngăn chặn sớm**

## 3. Trade-off có chủ đích

Việc này đôi khi tạo ra **giới hạn biểu đạt** so với JavaScript thuần:

- Một số pattern hợp lệ trong JavaScript bị TypeScript cảnh báo
- Lập trình viên phải viết code rõ ràng và có chủ ý hơn

Tuy nhiên, mục tiêu cốt lõi là:

> Phát hiện **legitimate bugs** trong chương trình.

Và trên thực tế, TypeScript phát hiện được **rất nhiều bug thực sự**.

## 4. Ví dụ các non-exception bugs mà TypeScript bắt được

### 4.1. Typo trong method name

```ts
const announcement = "Hello World!";

// Rất khó phát hiện bằng mắt thường
announcement.toLocaleLowercase();
announcement.toLocalLowerCase();

// Có lẽ intended code là
announcement.toLocaleLowerCase();
```

- JavaScript runtime: chỉ fail khi chạy
- TypeScript: báo lỗi ngay do method không tồn tại trên type `string`

### 4.2. Function chưa được gọi (uncalled function)

```ts
function flipCoin() {
  // Intended: Math.random()
  return Math.random < 0.5;
}
```

TypeScript báo lỗi:

```
Operator '<' cannot be applied to types '() => number' and 'number'.
```

Nguyên nhân:

- `Math.random` là function
- Thiếu dấu `()`
- So sánh function với number là vô nghĩa

JavaScript thuần sẽ không cảnh báo cho đến khi code chạy sai logic.

### 4.3. Lỗi logic cơ bản và unreachable code

```ts
const value = Math.random() < 0.5 ? "a" : "b";

if (value !== "a") {
  // ...
} else if (value === "b") {
  // unreachable
}
```

TypeScript cảnh báo:

```
This comparison appears to be unintentional because the types '"a"' and '"b"' have no overlap.
```

Phân tích:

- Nhánh `else if` **không bao giờ có thể xảy ra**. Điều kiện value !== "a" tương đương với value === "b" trong phạm vi hệ giá trị này. Nghĩa là nếu value === "b" thì nó sẽ vào if, không bao giờ đến else if.
- Đây là lỗi logic, không phải lỗi cú pháp
- JavaScript runtime không phát hiện
- TypeScript phát hiện bằng phân tích type

## 5. Bản chất của non-exception failures

Non-exception failures là những lỗi:

- Không gây crash
- Không ném exception
- Nhưng làm chương trình **hoạt động sai**

TypeScript mở rộng khái niệm “error” từ:

- Runtime crash
  sang:
- Behavior sai
- Logic không nhất quán
- Intent không rõ ràng

## 6. Kết luận

- JavaScript cho phép nhiều hành vi mơ hồ và silent failure
- TypeScript **chủ động nghi ngờ** những hành vi đó
- Mục tiêu không phải là hạn chế, mà là:
  - Bảo vệ correctness
  - Phát hiện bug sớm
  - Tăng độ tin cậy của hệ thống
