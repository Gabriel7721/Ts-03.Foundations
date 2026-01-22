### Explicit Types (Khai báo kiểu tường minh)

Cho đến thời điểm này, ta vẫn chưa nói rõ cho TypeScript biết `person` và `date` là gì. Hãy chỉnh sửa code để khai báo rõ ràng rằng `person` là một `string`, và `date` phải là một `Date` object. Đồng thời, ta sẽ sử dụng method `toDateString()` trên `date`.

```ts
function greet(person: string, date: Date) {
  console.log(`Hello ${person}, today is ${date.toDateString()}!`);
}
```

Điều đã thực hiện ở đây là thêm **type annotation** cho `person` và `date` nhằm mô tả các kiểu giá trị mà function `greet` có thể được gọi cùng. Có thể đọc chữ ký này như sau:
“`greet` nhận vào một `person` có type là `string`, và một `date` có type là `Date`”.

Với thông tin này, TypeScript có thể phát hiện các trường hợp khác mà `greet` bị gọi sai. Ví dụ:

```ts
function greet(person: string, date: Date) {
  console.log(`Hello ${person}, today is ${date.toDateString()}!`);
}

greet("Maddison", Date());
```

TypeScript sẽ báo lỗi:

```
Argument of type 'string' is not assignable to parameter of type 'Date'.
```

Thoạt nhìn có thể gây ngạc nhiên: tại sao argument thứ hai lại sai?

Thực tế, trong JavaScript, việc gọi `Date()` (không dùng `new`) sẽ trả về một `string`. Ngược lại, khi khởi tạo bằng `new Date()`, ta mới nhận được một `Date` object đúng như mong đợi.

Do đó, ta có thể sửa lỗi này rất nhanh:

```ts
function greet(person: string, date: Date) {
  console.log(`Hello ${person}, today is ${date.toDateString()}!`);
}

greet("Maddison", new Date());
```

Cần lưu ý rằng, không phải lúc nào ta cũng cần viết type annotation một cách tường minh. Trong nhiều trường hợp, TypeScript có thể **infer** (tự suy luận) type cho ta ngay cả khi không khai báo.

```ts
let msg = "hello there!";
```

TypeScript sẽ suy luận tương đương với:

```ts
let msg: string;
```

Mặc dù không hề chỉ rõ `msg` có type là `string`, TypeScript vẫn xác định chính xác. Đây là một tính năng quan trọng, và nguyên tắc chung là **không nên thêm annotation nếu type system đã suy luận ra cùng một type**, vì điều đó chỉ làm code dài hơn mà không tăng thêm giá trị kỹ thuật.

**Lưu ý:** Phần “message bubble” xuất hiện trong ví dụ code trước chính là nội dung mà editor sẽ hiển thị khi ta hover chuột lên một identifier.
