# Sự kiện (bản nháp)

| Event | Producer | Consumer |
|---|---|---|
| `application.submitted` | application | document |
| `documents.verified` | document | application, review |
| `documents.incomplete` | document | application, notification |
| `review.decided` | review | application |
| `result.published` | application | notification |

## Cấu trúc message

```json
{
  "eventId": "uuid",
  "eventType": "application.submitted",
  "occurredAt": "2026-01-01T00:00:00Z",
  "correlationId": "7f3c2a9e",
  "data": { "applicationId": "uuid" }
}
```

## Quy tắc

- Producer ghi event vào bảng outbox cùng transaction với dữ liệu nghiệp vụ.
- Consumer lưu `eventId` vào `processed_event` để bỏ qua message trùng.
- Retry có giới hạn, sau đó chuyển vào dead-letter queue.
- Không đưa thông tin nhạy cảm vào payload.
