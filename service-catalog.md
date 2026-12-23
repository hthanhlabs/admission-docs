# Danh mục service

| Service | Port | Database | Trách nhiệm | Trạng thái |
|---|---|---|---|---|
| config-server | 8888 | - | Cấu hình tập trung | Đã có |
| eureka-server | 8761 | - | Service discovery | Đã có |
| api-gateway | 8080 | - | Định tuyến | Đã có |
| auth-service | 9000 | `auth_db` | Tài khoản, đăng nhập, JWT | Đã có |
| program-service | 8081 | `program_db` | Ngành, đợt tuyển, chỉ tiêu | Chưa làm |
| applicant-service | 8082 | `applicant_db` | Thông tin thí sinh (không lưu mật khẩu) | Chưa làm |
| application-service | 8083 | `application_db` | Hồ sơ và trạng thái | Chưa làm |
| document-service | 8084 | `document_db` | Danh mục giấy tờ, kết quả kiểm tra | Chưa làm |
| review-service | 8085 | `review_db` | Đánh giá, quyết định | Chưa làm |
| notification-service | 8086 | `notification_db` | Gửi thông báo giả lập | Chưa làm |

Thứ tự triển khai: program, applicant, application, RabbitMQ, document, review, notification.
