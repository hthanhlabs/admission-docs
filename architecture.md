# Kiến trúc

## Tổng quan

```mermaid
flowchart LR
  C[Client / Postman] --> N[Nginx] --> G[API Gateway]
  G --> Auth[auth] & Prog[program] & Appl[applicant] & App[application] & Doc[document] & Rev[review]
  App <--> MQ[(RabbitMQ)]
  Doc <--> MQ
  Rev <--> MQ
  MQ --> Noti[notification]
```

Hạ tầng hỗ trợ: config-server, eureka-server, PostgreSQL, Redis, Prometheus, Grafana, Fluent Bit, Elasticsearch, Kibana.

## Nguyên tắc

- Mỗi service sở hữu database riêng, không đọc database của service khác.
- Chỉ Nginx mở port ra Internet.
- REST khi cần trả lời ngay; sự kiện cho phần còn lại.
- `application-service` là nơi duy nhất đổi trạng thái hồ sơ.
- Mỗi service tự xác thực JWT và kiểm tra quyền sở hữu dữ liệu.

## Vòng đời hồ sơ

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> SUBMITTED: thí sinh nộp
  SUBMITTED --> NEEDS_SUPPLEMENT: thiếu giấy tờ
  NEEDS_SUPPLEMENT --> SUBMITTED: nộp bổ sung
  SUBMITTED --> UNDER_REVIEW: đủ giấy tờ
  UNDER_REVIEW --> ACCEPTED
  UNDER_REVIEW --> REJECTED
```

Kết quả chỉ hiển thị cho thí sinh sau khi được công bố.

## Rủi ro và cách xử lý (dự kiến)

| Rủi ro | Cách xử lý |
|---|---|
| Nộp hồ sơ lặp | Unique constraint theo thí sinh, chương trình, đợt tuyển |
| Chuyển trạng thái sai | State machine trong `application-service`, kèm lịch sử |
| Vượt chỉ tiêu | Cập nhật có điều kiện; mỗi hồ sơ chỉ giữ một chỗ |
| Mất hoặc trùng event | Outbox, bảng `processed_event`, dead-letter queue |
| Truy cập trái phép | Role `APPLICANT`, `REVIEWER`, `ADMIN` và kiểm tra quyền sở hữu |

## TODO

- [ ] Xác nhận thuật toán ký JWT của `auth-service`.
- [ ] Chốt cấu hình VPS.
