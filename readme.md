# Báo Cáo Nghiên Cứu TDD (Test-Driven Development)

## Giới thiệu

Tài liệu này tổng hợp quá trình nghiên cứu về Test-Driven Development (TDD), các cấp độ kiểm thử và cách kiểm thử giúp xác thực mã nguồn được tạo bởi AI.

---

# TDD là gì?

Test-Driven Development (TDD) là phương pháp phát triển phần mềm trong đó lập trình viên sẽ viết test trước khi viết code xử lý.

TDD hoạt động theo chu trình:

1. Red
2. Green
3. Refactor

Mục tiêu của TDD:

- Giảm lỗi
- Tăng chất lượng code
- Giúp code dễ bảo trì
- Hỗ trợ phát hiện edge cases sớm

---

# Red - Green - Refactor

## 1. Red

Viết test thất bại trước.

Ví dụ:

```js
describe("createTicket", () => {
    test("should create ticket successfully", () => {
        const result = createTicket("Bug login");

        expect(result.title).toBe("Bug login");
    });
});
```

Lúc này test sẽ fail vì function `createTicket` chưa tồn tại.

---

## 2. Green

Viết đoạn code tối thiểu để test pass.

```js
function createTicket(title) {
    return {
        title,
    };
}
```

Sau khi chạy lại test sẽ pass.

---

## 3. Refactor

Cải thiện code nhưng vẫn đảm bảo test pass.

```js
function createTicket(title) {
    if (!title || !title.trim()) {
        throw new Error("Title is required");
    }

    return {
        id: Date.now(),
        title: title.trim(),
    };
}
```

---

# Ưu điểm của TDD

- Giúp phát hiện lỗi sớm
- Giảm bug khi refactor
- Tăng chất lượng code
- Giúp code dễ bảo trì hơn
- Khuyến khích chia nhỏ logic
- Hữu ích khi kiểm tra code được tạo bởi AI

# Nhược điểm của TDD

- Mất nhiều thời gian lúc đầu
- Khó với người mới học
- Viết test cho hệ thống phức tạp có thể khó
- Quá nhiều test có thể làm chậm quá trình phát triển

---

# Các cấp độ kiểm thử

## 1. Unit Test

Kiểm thử một phần nhỏ của chương trình như function hoặc class.

Ví dụ:

- Kiểm tra validate email
- Kiểm tra tạo ticket

Ví dụ test:

```js
describe("sum", () => {
    test("should add two numbers", () => {
        expect(sum(2, 3)).toBe(5);
    });
});
```

---

## 2. Integration Test

Kiểm tra nhiều thành phần hoạt động cùng nhau.

Ví dụ:

- API kết nối database
- CLI command ghi dữ liệu vào file JSON

Ví dụ:

- Người dùng tạo ticket
- Ticket được lưu vào file thành công

---

## 3. End-to-End Test (E2E)

Kiểm tra toàn bộ luồng hoạt động của người dùng.

Ví dụ:

1. Đăng nhập
2. Tạo ticket
3. Cập nhật ticket
4. Đăng xuất

Mục tiêu:

- Kiểm tra toàn bộ hệ thống hoạt động đúng như người dùng sử dụng thực tế.

---

# Ví dụ kiểm thử CLI

## Kiểm tra command hợp lệ

```bash
ticket create "Bug login"
```

Expected:

- Ticket được tạo thành công

---

## Kiểm tra dữ liệu không hợp lệ

```bash
ticket create ""
```

Expected:

- Hiển thị lỗi validation
- Không cho tạo ticket rỗng

---

## Kiểm tra file lưu trữ

Các trường hợp cần test:

- `tickets.json` không tồn tại
- File JSON bị lỗi format

Expected:

- Có xử lý lỗi phù hợp
- Chương trình không bị crash

Ví dụ:

```js
const fs = require("fs");

function loadTickets() {
    try {
        const data = fs.readFileSync("tickets.json", "utf8");
        return JSON.parse(data);
    } catch (error) {
        return [];
    }
}
```

---

# AI Validation

AI có thể:

- Tạo API không tồn tại
- Thiếu validation
- Thiếu xử lý lỗi
- Đưa ra logic chưa chính xác

Ví dụ AI tạo code:

```js
function divide(a, b) {
    return a / b;
}
```

Code trên chưa xử lý trường hợp chia cho 0.

Test:

```js
describe("divide", () => {
    test("should divide correctly", () => {
        expect(divide(10, 2)).toBe(5);
    });

    test("should throw when dividing by zero", () => {
        expect(() => divide(10, 0)).toThrow();
    });
});
```

Sau đó refactor lại:

```js
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}
```

Kiểm thử giúp lập trình viên xác thực code được tạo bởi AI thay vì tin tưởng hoàn toàn.

---

# Ví dụ Workflow Sử Dụng AI

## Cách dùng AI chưa tốt

```txt
AI tạo code
→ Copy paste trực tiếp
→ Không kiểm tra
→ Dễ xuất hiện bug hoặc hallucination
```

---

## Cách dùng AI tốt hơn

```txt
1. Hỏi AI giải thích TDD
2. Xin ví dụ đơn giản
3. Đọc và hiểu code
4. Tự thêm validation
5. Viết test để kiểm tra
6. Nhờ AI review lại
```

---

# Điều Em Học Được

Sau khi nghiên cứu, tôi nhận ra AI nên được xem là công cụ hỗ trợ thay vì thay thế hoàn toàn lập trình viên.

Critical thinking và testing giúp:

- Kiểm tra tính chính xác của code AI tạo ra
- Giảm lỗi và hallucination
- Hiểu rõ hơn về logic của chương trình

TDD cũng giúp lập trình viên suy nghĩ về yêu cầu và edge cases trước khi triển khai code.

Thông qua bài nghiên cứu này, tôi hiểu rằng việc sử dụng AI hiệu quả không phải là copy-paste toàn bộ kết quả, mà là biết đặt câu hỏi, kiểm tra, xác thực và cải thiện kết quả do AI tạo ra.
