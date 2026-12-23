# ADR 0001: Mỗi service một repository

**Trạng thái:** Chấp nhận

## Bối cảnh
Đề cương cho phép monorepo hoặc multi-repo. Các service hiện đã tách repo.

## Quyết định
Multi-repo trong organization `hthanhlabs`; mỗi repo có Dockerfile, Compose và pipeline riêng.

## Hệ quả
- Được: build, deploy, rollback độc lập.
- Mất: phải giữ quy ước đồng nhất; `depends_on` không nối được giữa các Compose project, service phải tự retry.
- Giảm trùng lặp bằng reusable workflow trong repo `.github`.
