## 1. Hành vi của giá trị trong JavaScript

Trong JavaScript, **mỗi giá trị** đều có một tập hợp các **behavior** (hành vi) có thể quan sát được thông qua việc thực hiện các **operation** (phép toán) khác nhau lên giá trị đó.

Khái niệm này có vẻ trừu tượng, nhưng có thể minh họa nhanh bằng ví dụ sau, với một biến có tên là `message`:

```js
// Truy cập property 'toLowerCase'
// trên 'message' rồi gọi nó
message.toLowerCase();

// Gọi trực tiếp 'message'
message();
```

## 2. Phân tích hai operation trên

Nếu phân rã hai dòng code trên:

1. **Dòng thứ nhất**:
   - Truy cập property có tên `toLowerCase`
   - Sau đó gọi property đó như một function

2. **Dòng thứ hai**:
   - Thử gọi trực tiếp `message` như một function

Vấn đề:
**Nếu chúng ta không biết giá trị thực sự của `message` là gì**, thì không thể khẳng định chắc chắn điều gì sẽ xảy ra khi chạy hai dòng code này.

## 3. Các câu hỏi mà JavaScript không trả lời trước khi chạy

Khi chưa biết giá trị của `message`, ta không thể trả lời trước các câu hỏi sau:

- `message` có callable hay không?
- `message` có property tên là `toLowerCase` hay không?
- Nếu có `toLowerCase`, thì property đó có callable hay không?
- Nếu cả hai đều callable, chúng trả về giá trị gì?

Trong JavaScript thuần, **những câu trả lời này thường chỉ tồn tại trong đầu lập trình viên**, và hệ thống runtime không xác minh trước cho ta.

## 4. Trường hợp cụ thể: `message` là string

Giả sử `message` được khai báo như sau:

```js
const message = "Hello World!";
```

### 4.1. Gọi `message.toLowerCase()`

Điều này hoạt động hợp lệ, vì:

- string primitive có method `toLowerCase`
- method này là callable
- kết quả trả về là một string mới ở dạng chữ thường

### 4.2. Gọi `message()`

Dòng này sẽ **ném exception**:

```
TypeError: message is not a function
```

Nguyên nhân:
Giá trị `"Hello World!"` **không có behavior callable**, nên không thể được gọi như một function.

## 5. Vai trò của type trong runtime JavaScript

Khi JavaScript runtime quyết định phải làm gì với một operation, nó dựa vào **type của giá trị** — tức là tập hợp các behavior và capability mà giá trị đó có.

Thông báo lỗi `TypeError` thực chất đang nói rằng:

> Giá trị thuộc type string không hỗ trợ operation call như function.

## 6. Giới hạn của việc kiểm tra type tại runtime

Đối với một số primitive như:

- string
- number

ta có thể xác định type tại runtime bằng `typeof`.

Tuy nhiên, đối với các cấu trúc phức tạp hơn, JavaScript **không cung cấp cơ chế runtime đầy đủ** để mô tả behavior mong đợi.

Ví dụ:

```js
function fn(x) {
  return x.flip();
}
```

Quan sát bằng mắt thường, ta có thể suy ra:

- `x` phải là một object
- object đó phải có property `flip`
- `flip` phải là callable

Tuy nhiên:

- JavaScript runtime **không có cách nào** để xác nhận các ràng buộc này trước khi chạy
- Cách duy nhất để biết `fn` có hoạt động hay không là **gọi nó và chờ xem điều gì xảy ra**

## 7. Dynamic typing và hệ quả

Cách tiếp cận này chính là **dynamic typing**:

- Không có dự đoán trước
- Không có kiểm tra behavior trước khi chạy
- Mọi lỗi chỉ xuất hiện khi code thực sự được execute

Điều này dẫn đến:

- Khó dự đoán hành vi của code khi đang viết
- Khó đảm bảo tính đúng đắn khi codebase lớn
- Phụ thuộc nhiều vào test và kinh nghiệm cá nhân

## 8. Khái niệm type theo góc nhìn trừu tượng

Nhìn theo cách này, **type** có thể được hiểu là:

> Một mô tả về tập hợp các giá trị có thể truyền vào một function mà không gây crash.

JavaScript **chỉ xác định điều này tại runtime**.

## 9. Static type system – hướng tiếp cận thay thế

Giải pháp thay thế là sử dụng **static type system**:

- Phân tích code **trước khi chạy**
- Dự đoán behavior
- Phát hiện lỗi gọi sai function, sai property, sai capability
- Giảm đáng kể runtime error

Đây chính là nền tảng triết lý của **TypeScript**:

> Không thay đổi cách JavaScript chạy, nhưng mô tả trước những gì code _được phép_ làm.
