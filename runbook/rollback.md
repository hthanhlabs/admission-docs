# Rollback

> TODO: sẽ tự động hóa trong pipeline CD.

```bash
cd /opt/admission/<service>
IMAGE_TAG=sha-<commit-tốt-gần-nhất> docker compose up -d --wait
```

Sau đó cập nhật `IMAGE_TAG` trong `.env` để lần khởi động sau không quay lại bản lỗi.

Rollback image **không** hoàn tác migration database, vì vậy migration phải tương thích ngược.
