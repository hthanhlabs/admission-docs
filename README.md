# Hệ thống quản lý tuyển sinh

Đồ án DevOps: hệ thống microservices tiếp nhận hồ sơ, kiểm tra giấy tờ, xét tuyển và công bố kết quả (dữ liệu giả lập).

## Mục lục

| Tài liệu | Nội dung |
|---|---|
| [architecture.md](architecture.md) | Kiến trúc, ranh giới dữ liệu, luồng nghiệp vụ |
| [service-catalog.md](service-catalog.md) | Service, port, database, trạng thái |
| [api-conventions.md](api-conventions.md) | Quy ước REST API |
| [events.md](events.md) | Sự kiện bất đồng bộ |
| [git-workflow.md](git-workflow.md) | Branch, commit, Pull Request |
| [adr/](adr/) | Các quyết định kiến trúc và lý do |
| [runbook/](runbook/) | Deploy và rollback |

## Repo trong organization `hthanhlabs`

`.github`, `admission-docs`, `infrastructure`, `config-repo`, `config-server`, `eureka-server`, `api-gateway`, `auth-service`, `program-service`, `applicant-service`, `application-service`, `document-service`, `review-service`, `notification-service`.

## Quy tắc chung

Không commit mật khẩu, token, private key hoặc dữ liệu cá nhân thật. Repo là public.
