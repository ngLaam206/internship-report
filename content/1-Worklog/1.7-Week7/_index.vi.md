---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Hiểu 6 trụ cột của AWS Well-Architected Framework ở mức thực tế và áp dụng vào thiết kế dự án cuối khóa.
* Biết sử dụng AWS Pricing Calculator để ước tính chi phí vận hành dự án.
* Hoàn thiện toàn bộ nội dung song ngữ cho mục `content/2-Proposal/`.
* Viết xong **Blog #2 (`3.2-Blog2`)** về chủ đề Serverless hoặc tối ưu chi phí hạ tầng đám mây cho người mới.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu 6 trụ cột AWS Well-Architected Framework (Phần 1): <br>&emsp; + Operational Excellence (tự động hóa cài đặt, viết tài liệu rõ ràng) <br>&emsp; + Security (IAM Least Privilege, Private Subnet, Secrets Manager, WAF) <br>&emsp; + Reliability (triển khai 2 AZ, tách rời bằng SQS, backup RDS) <br> - **Thực hành:** <br>&emsp; + Chốt đề tài cuối khóa: ứng dụng Web & Xử lý Đơn hàng tổng hợp kiến thức Tuần 1–6 <br>&emsp; + Liệt kê các dịch vụ AWS sẽ dùng cho frontend, backend, hàng đợi, database và giám sát <br>&emsp; + Phác thảo sơ đồ kiến trúc tổng quan cho bản Proposal | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu 6 trụ cột AWS Well-Architected Framework (Phần 2): <br>&emsp; + Performance Efficiency (cache CloudFront, chọn cấu hình máy chủ/Lambda vừa đủ) <br>&emsp; + Cost Optimization (Serverless trả theo lượt dùng, S3 Gateway Endpoint, tắt tài nguyên thừa) <br>&emsp; + Sustainability (không để máy ảo chạy lãng phí 24/7 khi không có người dùng) <br> - **Thực hành:** <br>&emsp; + Đối chiếu đủ 6 trụ cột vào thiết kế dự án cuối khóa <br>&emsp; + Viết rõ vấn đề cần giải quyết, giải pháp đề xuất và lợi ích mang lại <br>&emsp; + Liệt kê các rủi ro dễ gặp (như quên tắt NAT Gateway/RDS) và cách phòng tránh | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Ước tính chi phí với AWS Pricing Calculator: <br>&emsp; + Cách tra cứu giá NAT Gateway, ALB, ECS Fargate, Lambda, RDS, S3 và CloudFront <br>&emsp; + Phân biệt chi phí chạy liên tục 24/7 với chi phí chạy demo học tập theo giờ <br>&emsp; + Nhận biết dịch vụ nào tốn nhiều tiền nhất (thường là NAT Gateway và RDS Multi-AZ) <br> - **Thực hành:** <br>&emsp; + Nhập cấu hình các dịch vụ của dự án vào AWS Pricing Calculator <br>&emsp; + Lập bảng so sánh chi phí giữa chế độ demo học tập và ước tính chạy production nhẹ <br>&emsp; + Đưa bảng dự toán vào phần ngân sách của Proposal | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Hoàn thiện tài liệu `2-Proposal`: <br>&emsp; + Sắp xếp bố cục rõ ràng: Tóm tắt, Vấn đề/Giải pháp, Kiến trúc, 6 trụ cột, Lộ trình, Ngân sách, Rủi ro <br>&emsp; + Đồng bộ nội dung cả bản tiếng Anh và tiếng Việt <br>&emsp; + Chèn sơ đồ Mermaid để kiến trúc hiển thị trực quan ngay trên Hugo <br> - **Thực hành:** <br>&emsp; + Viết mới hoàn chỉnh `content/2-Proposal/_index.md` và `_index.vi.md` <br>&emsp; + Thay thế hoàn toàn nội dung mẫu cũ (`IoT Weather Platform`) bằng dự án của mình <br>&emsp; + Kiểm tra trên Hugo xem bảng biểu và sơ đồ hiển thị đẹp, không lỗi | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Viết Blog #2 (`3.2-Blog2`) về Serverless & Tiết kiệm chi phí: <br>&emsp; + Giải thích vì sao Serverless (`API Gateway + Lambda + SQS + DynamoDB`) tiết kiệm cho đồ án sinh viên/startup <br>&emsp; + Tổng hợp 5 mẹo tiết kiệm tiền AWS dễ áp dụng nhất từ Tuần 1–6 (Budgets, SQS Long Polling, Gateway Endpoint, S3 Lifecycle, Log Retention) <br>&emsp; + Viết mạch lạc, dễ hiểu cho người mới bắt đầu <br> - **Thực hành:** <br>&emsp; + Viết và hoàn thiện **Blog #2 (`3.2-Blog2`)**: *"Kiến trúc Serverless và Tối ưu Chi phí Hạ tầng Đám mây trên AWS"* (EN & VI) <br>&emsp; + Đọc soát lại cả `2-Proposal` và `3.2-Blog2` <br>&emsp; + Cập nhật liên kết trên trang mục lục `3-BlogsPosted` | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 7:

* **Áp dụng 6 trụ cột AWS Well-Architected Framework:**
  * Biết cách dùng 6 trụ cột như một danh sách kiểm tra khi thiết kế hệ thống:
    * Kiểm tra đủ Bảo mật (Private Subnet, OAC, WAF, Secrets Manager), Độ tin cậy (2 AZ, hàng đợi SQS), Hiệu năng (CloudFront) và Tối ưu chi phí (Serverless + Gateway Endpoint + Budgets)
    * Biết giải thích *lý do* chọn từng dịch vụ thay vì ghép đại các dịch vụ lại với nhau

* **Ước tính chi phí với AWS Pricing Calculator:**
  * Lập được bảng dự toán ngân sách thực tế trước khi bắt tay vào dựng hệ thống:
    * So sánh mức phí chạy production cả tháng với mức phí thực hành sinh viên (giữ dưới `$2`–`$5` nhờ Free Tier và tắt tài nguyên sau khi test)
    * Nhận diện được NAT Gateway và RDS là hai mục dễ tốn tiền nhất nếu quên tắt

* **Hoàn thiện `2-Proposal` & Blog #2 (`3.2-Blog2`):**
  * Thay thế hoàn toàn bài Proposal mẫu cũ bằng bản đề xuất dự án thật của mình tại `content/2-Proposal/` (EN & VI)
  * Hoàn thiện **Blog #2 (`3.2-Blog2`)** chia sẻ về Serverless và kinh nghiệm tối ưu chi phí AWS cho người mới

* **Điểm chính rút ra:**
  * Hiểu tầm quan trọng của bước thiết kế và tính tiền trước khi bấm tạo tài nguyên
  * Quen sử dụng AWS Pricing Calculator để không bị bất ngờ khi xem hóa đơn cuối tháng
  * Hoàn thành đúng tiến độ hai mục lớn là `2-Proposal` và `3.2-Blog2`
  * Sẵn sàng học Docker, ECS Fargate và Infrastructure as Code ở Tuần 8 để triển khai dự án
