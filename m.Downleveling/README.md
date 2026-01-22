### Downleveling (Hạ level theo chuẩn ECMAScript khi biên dịch)

Một khác biệt nữa so với ví dụ trước là template string của chúng ta đã được chuyển đổi từ:

```ts
`Hello ${person}, today is ${date.toDateString()}!`;
```

thành:

```js
"Hello ".concat(person, ", today is ").concat(date.toDateString(), "!");
```

Vì sao lại có sự thay đổi này?

Template string là một tính năng được giới thiệu trong một phiên bản của ECMAScript có tên là **ECMAScript 2015** (còn được gọi là ECMAScript 6, ES2015, ES6…). TypeScript có khả năng **viết lại (rewrite)** code từ các phiên bản ECMAScript mới hơn xuống các phiên bản cũ hơn như ECMAScript 3 hoặc ECMAScript 5 (ES5).

Quá trình chuyển đổi từ một phiên bản ECMAScript “mới hơn” hoặc “cao hơn” xuống một phiên bản “cũ hơn” hoặc “thấp hơn” này được gọi là **downleveling**.

Theo mặc định, TypeScript nhắm tới **ES5**, một phiên bản ECMAScript rất cũ. Tuy nhiên, ta hoàn toàn có thể chọn một target mới hơn bằng cách sử dụng compiler option `target`.

Ví dụ, khi chạy:

```bash
tsc --target es2015 hello.ts
```

TypeScript sẽ nhắm tới ECMAScript 2015, nghĩa là code đầu ra giả định sẽ chạy được trên các môi trường hỗ trợ ES2015. Kết quả biên dịch sẽ như sau:

![alt text](image.png)

Trong trường hợp này, template string được giữ nguyên, vì ES2015 đã hỗ trợ cú pháp này.

Mặc dù target mặc định là ES5, phần lớn các trình duyệt hiện đại hiện nay đều hỗ trợ ES2015. Do đó, trong thực tế, đa số lập trình viên có thể an toàn cấu hình target là **ES2015 hoặc cao hơn**, trừ khi ứng dụng cần tương thích với các trình duyệt hoặc runtime rất cũ.
