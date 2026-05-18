## TDD là gì?

Test-Driven Development, hay TDD, là cách viết phần mềm mà trong đó bạn phải viết test _trước_ rồi mới viết code thật. Nghe có vẻ ngược đời, nhưng thật ra nó rất có lý.

Chu trình của TDD gồm ba bước: **Red – Green – Refactor**.

---

## Red – Green – Refactor

**Red** là bước đầu tiên — bạn viết một cái test mà chắc chắn sẽ fail, vì chưa có code để chạy. Ví dụ:

```js
describe("createTicket", () => {
    test("should create ticket successfully", () => {
        const result = createTicket("Bug login");
        expect(result.title).toBe("Bug login");
    });
});
```

Test này sẽ báo lỗi ngay vì `createTicket` chưa tồn tại. đúng như kỳ vọng.

**Green** là viết đoạn code tối thiểu nhất có thể để cái test đó pass:

```js
function createTicket(title) {
    return { title };
}
```

**Refactor** mới là lúc mình làm cho code tốt hơn — thêm validation, xử lý edge case, làm sạch logic:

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

Một số lợi ích thực tế:

- Phát hiện lỗi sớm, trước khi nó lan ra chỗ khác
- Khi refactor không sợ làm hỏng chức năng cũ
- Code có xu hướng được chia nhỏ, rõ ràng hơn vì phải viết test được

Nhược điểm thì cũng có: mất thời gian hơn lúc bắt đầu, khó áp dụng với UI hoặc hệ thống phức tạp, và nếu viết test không tốt thì đôi khi test pass nhưng code vẫn sai logic.

## TDD với code do AI tạo ra

AI có thể tạo code trông rất ổn nhưng thiếu xử lý lỗi. Ví dụ điển hình:

```js
function divide(a, b) {
    return a / b;
}
```

Code này chạy được, nhưng nếu `b = 0` thì trả về `Infinity` thay vì báo lỗi. Nếu chỉ nhìn qua rồi copy paste thì dễ bỏ sót.

Viết test sẽ bắt được vấn đề này:

```js
test("should throw when dividing by zero", () => {
    expect(() => divide(10, 0)).toThrow();
});
```

Test fail => biết rằng cần sửa => refactor lại:

```js
function divide(a, b) {
    if (b === 0) throw new Error("Cannot divide by zero");
    return a / b;
}
```

Đây là lý do testing quan trọng khi làm việc với AI: không phải vì AI sai, mà vì AI không biết _context cụ thể_ của dự án đang làm. Test giúp kiểm soát được điều đó.

---

## Các cấp độ kiểm thử

Có ba cấp độ chính em cần biết:

**Unit test** là cấp cơ bản nhất — kiểm tra một function hoặc một class hoạt động đúng không. Ví dụ như kiểm tra hàm `sum(2, 3)` có trả về `5` không.

**Integration test** kiểm tra nhiều thành phần phối hợp với nhau. Chẳng hạn như một API kết nối với database, hoặc một CLI command ghi dữ liệu xuống file JSON thành công.

**End-to-End (E2E) test** thì mô phỏng toàn bộ hành trình của người dùng: đăng nhập → tạo ticket → cập nhật → đăng xuất. Mục tiêu là đảm bảo hệ thống chạy đúng từ đầu đến cuối, giống như người dùng thật đang dùng.

---

---

## Kiểm thử CLI thực tế

**Command hợp lệ** là nhóm dễ nhất, kiểm tra luồng bình thường:

```bash
ticket create "Bug login"
# Expected: ticket được tạo, có id và title
```

Viết test cho trường hợp này để đảm bảo chức năng cơ bản hoạt động trước khi test các thứ phức tạp hơn.

**Input không hợp lệ** — đây là nhóm mà AI thường bỏ sót khi generate code:

```bash
ticket create ""
# Expected: hiển thị lỗi, không tạo ticket
```

Test tương ứng:

```js
test("should reject empty title", () => {
    expect(() => createTicket("")).toThrow("Title is required");
});

test("should reject whitespace-only title", () => {
    expect(() => createTicket("   ")).toThrow("Title is required");
});
```

Nếu không có test này, rất dễ để lọt qua ticket với title là chuỗi rỗng hoặc toàn dấu cách.

**File storage** — nhóm này em thấy quan trọng nhất vì liên quan đến dữ liệu:

```js
function loadTickets() {
    try {
        const data = fs.readFileSync("tickets.json", "utf8");
        return JSON.parse(data);
    } catch (error) {
        return [];
    }
}
```

Có hai trường hợp cần test riêng: file chưa tồn tại và file bị hỏng format JSON. Nếu không xử lý, chương trình sẽ crash ngay khi người dùng mới cài lần đầu hoặc khi file bị corrupt vì lý do nào đó.

```js
test("should return empty array if file not found", () => {
    // mock fs để giả lập file không tồn tại
    expect(loadTickets()).toEqual([]);
});

test("should return empty array if JSON is invalid", () => {
    // mock fs trả về chuỗi không phải JSON hợp lệ
    expect(loadTickets()).toEqual([]);
});
```

Ba nhóm này cover được phần lớn những gì có thể sai trong một CLI tool đơn giản.

---

## Kết

Sau khi nghiên cứu về TDD, điều em rút ra không hẳn là "phải luôn luôn viết test trước". Mà là: _biết cách kiểm tra code là kỹ năng quan trọng_, dù code đó do em tự viết hay do AI sinh ra.

Dùng AI mà không kiểm tra thì cũng như nhờ người khác làm bài tập hộ — kết quả có thể đúng, có thể sai, nhưng em không biết tại sao. TDD là một cách để em thực sự hiểu và kiểm soát những gì em đang build.
