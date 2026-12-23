# ADR 0003: RabbitMQ cho sự kiện nghiệp vụ

**Trạng thái:** Đề xuất

## Bối cảnh
Đề cương khuyến nghị RabbitMQ hoặc Kafka. Lưu lượng nhỏ, không cần replay dài hạn.

## Quyết định
Dùng RabbitMQ: nhẹ hơn, vận hành đơn giản, hỗ trợ sẵn retry và dead-letter.

## Hệ quả
Nếu sau này cần lưu và phát lại event, đánh giá lại Kafka hoặc RabbitMQ Streams.
