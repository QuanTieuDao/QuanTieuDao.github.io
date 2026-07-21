---
title: "Worklog Tuần 11"
date: 2026-06-29
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu Tuần 11:

* Triển khai các dịch vụ bảo mật cho dự án Secure AI-Driven Document Platform.
* Bảo vệ ứng dụng bằng AWS WAF và mã hóa dữ liệu bằng AWS KMS.
* Thiết lập ghi log và giám sát tuân thủ bằng AWS CloudTrail và AWS Config.

### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ---------------- | ----------------------------------------- |
| 1 | - Cấu hình AWS WAF phía trước Amazon CloudFront <br>&emsp; + Thiết lập luật chống SQL Injection <br>&emsp; + Thiết lập luật chống Cross-Site Scripting (XSS) <br>&emsp; + Cấu hình giới hạn tốc độ truy cập (Rate Limiting) | 29/06/2026 | 29/06/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 2 | - Cấu hình AWS Key Management Service (KMS) <br> - Thực hành: <br>&emsp; + Tạo khóa KMS <br>&emsp; + Bật mã hóa cho Amazon S3 <br>&emsp; + Bật mã hóa cho Amazon DynamoDB | 30/06/2026 | 30/06/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Cấu hình AWS CloudTrail <br> - Thực hành: <br>&emsp; + Ghi nhận các hoạt động API trên AWS <br>&emsp; + Lưu trữ nhật ký kiểm toán <br>&emsp; + Kiểm tra hoạt động của người dùng và dịch vụ | 01/07/2026 | 01/07/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Cấu hình AWS Config <br> - Thực hành: <br>&emsp; + Tạo các quy tắc tuân thủ <br>&emsp; + Kiểm tra S3 Bucket không Public <br>&emsp; + Kiểm tra trạng thái mã hóa tài nguyên | 02/07/2026 | 02/07/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Thực hành: <br>&emsp; + Kiểm thử các luật AWS WAF <br>&emsp; + Kiểm tra mã hóa và nhật ký hệ thống <br>&emsp; + Đánh giá trạng thái tuân thủ của hệ thống | 03/07/2026 | 03/07/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 11:

* Cấu hình thành công AWS WAF phía trước Amazon CloudFront.

* Triển khai các luật AWS WAF gồm:
  * Chống SQL Injection.
  * Chống Cross-Site Scripting (XSS).
  * Giới hạn tốc độ truy cập (Rate Limiting).

* Tạo và cấu hình thành công AWS KMS Key.

* Bật mã hóa cho Amazon S3 và Amazon DynamoDB.

* Thiết lập AWS CloudTrail để ghi nhận các hoạt động API phục vụ kiểm tra và kiểm toán.

* Cấu hình AWS Config để giám sát trạng thái tuân thủ của các tài nguyên AWS.

* Kiểm tra S3 Bucket không ở chế độ Public và xác minh các tài nguyên đều được mã hóa.

* Hoàn thành kiểm thử và đánh giá cấu hình bảo mật của hệ thống.

* Nâng cao kỹ năng triển khai các dịch vụ bảo mật, ghi log và giám sát tuân thủ trên AWS.

* ...