# BÀI TẬP 2: THIẾT KẾ REST API HỆ THỐNG MƯỢN SÁCH

## I. Mục tiêu

Thiết kế các endpoint RESTful cho chức năng quản lý Sách (Book) và Thẻ mượn (Loan).

* **Mỗi sách gồm:** `id`, `title`, `author`, `year`, `quantity`.
* **Mỗi thẻ mượn gồm:** `id`, `bookId`, `borrowerName`, `borrowDate`, `returnDate`.

---

## II. Bảng thiết kế REST API

| Chức năng                                                 | Method     | URL                | Query params / Body (nếu có)                         | Status thành công  | Status lỗi (ví dụ)                  |
|:----------------------------------------------------------|:-----------|:-------------------|:-----------------------------------------------------|:-------------------|:------------------------------------|
| Lấy danh sách sách (có phân trang & lọc theo tác giả)     | **GET**    | `/books`           | *Query:* `?page=1&limit=10&author=...`               | **200 OK**         | **400** (Sai tham số)               |
| Lấy thông tin chi tiết một cuốn sách                      | **GET**    | `/books/:id`       | *Không có*                                           | **200 OK**         | **404** (Sách không tồn tại)        |
| Thêm sách mới                                             | **POST**   | `/books`           | *Body:* `{ "title", "author", "year", "quantity" }`  | **201 Created**    | **400** (Thiếu trường bắt buộc)     |
| Cập nhật toàn bộ thông tin sách                           | **PUT**    | `/books/:id`       | *Body:* `{ "title", "author", "year", "quantity" }`  | **200 OK**         | **404** (Sách không tồn tại)        |
| Cập nhật số lượng sách (chỉ 1 trường)                     | **PATCH**  | `/books/:id`       | *Body:* `{ "quantity" }`                             | **200 OK**         | **400** (Số lượng không hợp lệ)     |
| Xóa sách                                                  | **DELETE** | `/books/:id`       | *Không có*                                           | **204 No Content** | **404** (Sách không tồn tại)        |
| Lấy danh sách thẻ mượn của một sách cụ thể (sub-resource) | **GET**    | `/books/:id/loans` | *Query:* `?page=1&limit=10` (tùy chọn)               | **200 OK**         | **404** (Sách không tồn tại)        |
| Tạo thẻ mượn mới (Mượn sách)                              | **POST**   | `/loans`           | *Body:* `{ "bookId", "borrowerName", "borrowDate" }` | **201 Created**    | **400** (Sách đã hết / Lỗi dữ liệu) |
| Trả sách (Cập nhật ngày trả thực tế)                      | **PATCH**  | `/loans/:id`       | *Body:* `{ "returnDate" }`                           | **200 OK**         | **404** (Không tìm thấy thẻ mượn)   |

---

## III. Giải thích một số Endpoint thiết kế

1. **Cập nhật số lượng sách (`PATCH /books/:id`):** Vì yêu cầu chỉ cập nhật duy nhất trường `quantity` nên ta sử dụng
   phương thức `PATCH` thay vì `PUT` để tối ưu hóa hiệu năng và đúng ngữ nghĩa sửa đổi một phần dữ liệu.
2. **Lấy thẻ mượn của một sách (`GET /books/:id/loans`):** Đây là thiết kế dạng **sub-resource** (tài nguyên con). Vì
   thẻ mượn lúc này phụ thuộc chặt chẽ vào ID của cuốn sách đó, giúp URL tường minh và có tính cấu trúc tốt hơn.
3. **Trả sách (`PATCH /loans/:id`):** Bản chất của việc trả sách là cập nhật giá trị cho trường `returnDate` từ `null`
   thành ngày hiện tại, do đó sử dụng `PATCH` lên chính thẻ mượn đó là lựa chọn chuẩn xác nhất.