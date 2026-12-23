# Quy ước REST API

## URL

`/api/{resource-số-nhiều}`, chữ thường, dùng dấu gạch ngang. Ví dụ: `GET /api/programs/{id}`.

Hành động nghiệp vụ: `POST /api/applications/{id}/submit`.

## HTTP status

| Mã | Khi nào |
|---|---|
| 200 / 201 / 204 | Thành công / đã tạo / không có nội dung |
| 400 | Dữ liệu không hợp lệ |
| 401 / 403 | Chưa đăng nhập / không đủ quyền |
| 404 | Không tìm thấy |
| 409 | Trùng dữ liệu hoặc chuyển trạng thái sai |
| 500 | Lỗi hệ thống, không trả stack trace |

## Format lỗi

Dùng Problem Details (RFC 9457), có sẵn qua `ProblemDetail` của Spring.

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "Application already submitted",
  "instance": "/api/applications/123/submit",
  "correlationId": "7f3c2a9e"
}
```

## Phân trang

`?page=0&size=20&sort=createdAt,desc`, giới hạn `size` tối đa 100.

## Header

`X-Correlation-Id`: gateway tạo nếu request chưa có, mọi service ghi vào log và truyền tiếp (cả qua header của message).

## DTO

Không trả entity trực tiếp. Validate input bằng Bean Validation.
