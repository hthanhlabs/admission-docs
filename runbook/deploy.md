# Deploy

> TODO: pipeline CD chưa được xây dựng. Đây là quy trình dự kiến.

1. Merge PR vào `main`.
2. CI build, test, quét Trivy, push `ghcr.io/hthanhlabs/<service>:sha-<commit>`.
3. Job deploy SSH vào VPS, thư mục `/opt/admission/<service>/`.
4. `IMAGE_TAG=sha-<commit> docker compose up -d --wait`
5. Smoke test qua Nginx. Nếu lỗi, xem [rollback.md](rollback.md).

Chuẩn bị VPS một lần: `docker network create microservices-network`.
