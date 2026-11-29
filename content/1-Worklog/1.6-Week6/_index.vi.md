---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Biết cách cấu hình tên miền và bản ghi DNS cơ bản với Amazon Route 53.
* Tăng tốc tải trang và bảo vệ ứng dụng web bằng Amazon CloudFront (CDN) kết hợp AWS WAF.
* Thu thập log và đặt cảnh báo ngưỡng đơn giản với Amazon CloudWatch.
* Theo dõi lịch sử các thao tác trên tài khoản AWS bằng AWS CloudTrail.
* Vẽ và trình bày được kiến trúc lớp biên (Edge Architecture) giúp web vừa nhanh vừa an toàn hơn.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon Route 53 (DNS): <br>&emsp; + Cách DNS trỏ tên miền về các dịch vụ AWS <br>&emsp; + Hosted Zone, bản ghi `A` / `CNAME` và lý do nên dùng bản ghi `Alias` cho S3/CloudFront/ALB <br>&emsp; + Làm quen các chính sách định tuyến (Simple, Weighted, Failover) <br> - **Thực hành:** <br>&emsp; + Tạo thử một Private Hosted Zone gắn với VPC của mình <br>&emsp; + Thêm bản ghi DNS mẫu và kiểm tra phân giải tên miền bằng lệnh `nslookup` / `dig` <br>&emsp; + Xem cách hoạt động của Route 53 Health Check kiểm tra sống/chết endpoint | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu Amazon CloudFront (CDN): <br>&emsp; + Cách Edge Location lưu cache giúp người dùng ở xa tải trang nhanh hơn <br>&emsp; + Kết nối CloudFront tới S3 bucket riêng tư bằng Origin Access Control (OAC) <br>&emsp; + Tự động chuyển HTTP sang HTTPS và xóa cache (Invalidation) khi sửa file web <br> - **Thực hành:** <br>&emsp; + Tải trang web tĩnh mẫu lên một S3 bucket riêng tư (`Block Public Access` đang bật) <br>&emsp; + Tạo CloudFront Distribution dùng OAC trỏ về S3 và cập nhật Bucket Policy tương ứng <br>&emsp; + Mở link CloudFront trên trình duyệt thấy chạy HTTPS bình thường trong khi link S3 trực tiếp bị chặn | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu AWS WAF (Tường lửa ứng dụng web): <br>&emsp; + Vì sao có CDN hay Load Balancer rồi vẫn cần thêm WAF để lọc request độc hại <br>&emsp; + Dùng các bộ luật có sẵn (AWS Managed Rules chống lỗi phổ biến, SQLi) và giới hạn tần suất (Rate Limit) <br>&emsp; + Tổng quan AWS Shield Standard tự động hỗ trợ chống DDoS cơ bản <br> - **Thực hành:** <br>&emsp; + Tạo AWS WAF Web ACL gắn bộ luật Managed Core & SQLi cùng một luật Rate Limit <br>&emsp; + Gắn Web ACL vào CloudFront Distribution vừa tạo <br>&emsp; + Thử chèn chuỗi SQLi giả trên thanh địa chỉ URL và kiểm chứng WAF chặn trả về lỗi `403 Forbidden` | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Amazon CloudWatch & AWS CloudTrail: <br>&emsp; + Phân biệt CloudWatch (theo dõi hiệu năng, log ứng dụng, cảnh báo) và CloudTrail (ghi lại ai đã làm gì trên AWS) <br>&emsp; + Xem log trong CloudWatch Log Groups và tạo cảnh báo gửi email qua SNS <br>&emsp; + Tra cứu lịch sử thao tác trong CloudTrail Event History <br> - **Thực hành:** <br>&emsp; + Tạo một CloudWatch Dashboard đơn giản theo dõi lượng request CloudFront và số lần WAF chặn <br>&emsp; + Đặt CloudWatch Alarm gửi email nếu phát hiện lỗi `5xx` tăng cao <br>&emsp; + Mở CloudTrail Event History để kiểm tra lại ai vừa tạo hoặc sửa WAF/S3 trong ngày | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tổng hợp Edge Architecture & Dọn dẹp lab Tuần 6: <br>&emsp; + Ghép Route 53, CloudFront, AWS WAF, CloudWatch và CloudTrail vào cùng một sơ đồ <br>&emsp; + Tóm tắt cách caching + WAF + giám sát phối hợp với nhau ở lớp biên <br>&emsp; + Xóa sạch CloudFront, WAF và Route 53 thử nghiệm <br> - **Thực hành:** <br>&emsp; + Vẽ sơ đồ Edge Architecture (`User -> Route 53 -> CloudFront + WAF -> Private S3 / ALB`) <br>&emsp; + Viết ghi chú Tuần 6 giải thích đơn giản vai trò từng dịch vụ <br>&emsp; + Tắt và xóa CloudFront distribution, WAF Web ACL, Route 53 zone thử nghiệm và S3 bucket | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 6:

* **DNS & Phân phối nội dung toàn cầu (Route 53 + CloudFront):**
  * Hiểu cách điều hướng tên miền và tăng tốc web:
    * Làm quen Route 53 Hosted Zones, bản ghi Alias và các kiểu định tuyến cơ bản
    * Đưa được web tĩnh trên S3 riêng tư ra ngoài qua **CloudFront + OAC** chạy HTTPS mà không cần mở public S3 bucket

* **Bảo vệ lớp biên với AWS WAF:**
  * Lắp thêm lớp tường lửa lọc request trước khi vào hệ thống:
    * Tạo WAF Web ACL dùng bộ luật có sẵn của AWS (chống tấn công phổ biến, SQLi) và giới hạn tần suất truy cập
    * Thử nghiệm gửi chuỗi tấn công giả trên URL và thấy WAF tự động chặn ngay bằng mã `403`

* **Giám sát & Kiểm tra lịch sử (CloudWatch + CloudTrail):**
  * Phân biệt rõ chức năng của hai dịch vụ quan trọng:
    * **CloudWatch** dùng để xem chỉ số máy chủ/ứng dụng, đọc log và báo động khi có lỗi (`5xx`, CPU cao)
    * **CloudTrail** dùng để kiểm tra nhật ký xem tài khoản nào đã gọi lệnh tạo/xóa tài nguyên lúc nào

* **Tài liệu Kiến trúc Lớp biên (Edge Architecture):**
  * Hoàn thiện sơ đồ tổng hợp Route 53, CloudFront, WAF, CloudWatch và CloudTrail giúp tăng tốc độ tải trang và bảo vệ ứng dụng web từ vòng ngoài

* **Điểm chính rút ra:**
  * Biết cách kết hợp Private S3 + CloudFront OAC thay vì mở S3 công khai trực tiếp
  * Không còn nhầm lẫn giữa CloudWatch (giám sát hệ thống) và CloudTrail (theo dõi lịch sử thao tác tài khoản)
  * Nhớ quy trình tắt (Disable) rồi mới xóa (Delete) CloudFront để dọn tài nguyên sạch sẽ
  * Sẵn sàng áp dụng kiến thức đã học để lên bản Proposal dự án cuối khóa ở Tuần 7
