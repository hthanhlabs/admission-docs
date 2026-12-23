# ADR 0002: Database riêng cho từng service

**Trạng thái:** Chấp nhận

## Quyết định
Một PostgreSQL instance, mỗi service một database và một role owner. Schema do Flyway của service quản lý.

## Hệ quả
- Được: ranh giới dữ liệu rõ, tốn ít tài nguyên hơn nhiều instance.
- Mất: instance là điểm lỗi chung; không join được giữa các service.
- Mở rộng sau: tách role migrate và role chạy ứng dụng.
