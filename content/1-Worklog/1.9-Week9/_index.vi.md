---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Dựng hoàn chỉnh hệ thống thực tế từ bản Proposal ở Tuần 7 trên tài khoản AWS của mình.
* Thiết lập CI/CD cơ bản qua GitHub Actions để tự động cập nhật khi đẩy code mới.
* Vẽ sơ đồ kiến trúc, chụp ảnh kiểm chứng từng bước trong lúc chạy thử toàn hệ thống.
* Hoàn thiện và rà soát tài liệu hướng dẫn từng bước bài lab **Truy cập S3 an toàn qua VPC Endpoints** trong thư mục `content/5-Workshop/` (sửa lỗi link/ảnh mẫu) song song với lưu minh chứng triển khai dự án để người đọc có thể tự làm lại được.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Triển khai tầng Mạng & Cơ sở dữ liệu từ Proposal: <br>&emsp; + Chạy template CloudFormation Tuần 8 để tạo VPC 2 AZ, Subnets, IGW và S3 Gateway Endpoint <br>&emsp; + Khởi tạo RDS / DynamoDB trong vùng riêng tư và lưu mật khẩu vào Secrets Manager <br>&emsp; + Kiểm tra kỹ các luật Security Group giữa tầng App và Database <br> - **Thực hành:** <br>&emsp; + Chạy `aws cloudformation deploy` dựng phần hạ tầng mạng nền tảng <br>&emsp; + Tạo database và secret cho dự án trong Secrets Manager <br>&emsp; + Kiểm tra kết nối database nội bộ từ trong VPC thành công | 23/11/2026 | 23/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Triển khai tầng Ứng dụng, Hàng đợi & Lớp biên: <br>&emsp; + Chạy backend container trên ECS Fargate sau ALB và luồng bất đồng bộ `API Gateway -> Lambda -> SQS -> SNS` <br>&emsp; + Đưa frontend tĩnh lên Private S3 sau CloudFront OAC + AWS WAF <br>&emsp; + Kiểm thử toàn bộ các chức năng từ đầu đến cuối <br> - **Thực hành:** <br>&emsp; + Đưa container backend lên ECS Fargate và test các API chính <br>&emsp; + Tải file frontend lên S3 và nối qua CloudFront + OAC + WAF <br>&emsp; + Gửi thử yêu cầu xử lý từ trình duyệt, kiểm tra CloudWatch Logs và email SNS | 24/11/2026 | 24/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Thiết lập CI/CD cơ bản với GitHub Actions: <br>&emsp; + Cách file workflow (`.github/workflows/deploy.yml`) tự động chạy mỗi khi `git push` <br>&emsp; + Cấu hình quyền cho GitHub Actions kết nối tới AWS an toàn (dùng IAM Role / Secrets) <br>&emsp; + Tự động đồng bộ S3 + xóa cache CloudFront hoặc build ECR + cập nhật ECS <br> - **Thực hành:** <br>&emsp; + Tạo file `.github/workflows/deploy.yml` trong repository dự án <br>&emsp; + Cấu hình quyền triển khai cho GitHub Actions <br>&emsp; + Thử sửa một chi tiết nhỏ, push code lên `main` và xem GitHub Actions tự deploy thành công | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Hoàn thiện tài liệu Workshop S3 VPC Endpoints vào `5-Workshop`: <br>&emsp; + Rà soát bố cục `content/5-Workshop/` (`5.1` Tổng quan, `5.2` Chuẩn bị, `5.3` Truy cập từ VPC, `5.4` Từ On-premises, `5.5` Policies, `5.6` Dọn dẹp) <br>&emsp; + Sửa các lỗi link/ảnh có sẵn trong template và liên kết `5-Workshop` với Blog #1 cùng phần bảo mật S3 của dự án <br>&emsp; + Kiểm tra đồng bộ cả bản tiếng Anh và tiếng Việt <br> - **Thực hành:** <br>&emsp; + Chỉnh lại `content/5-Workshop/_index.md` và `_index.vi.md` (xóa cảnh báo mẫu) <br>&emsp; + Kiểm tra toàn bộ các mục `5.1`–`5.6` và ảnh trong `static/images/5-Workshop/` hiển thị đầy đủ <br>&emsp; + Đối chiếu kỹ các bước dọn dẹp trong `5.6-Cleanup` | 26/11/2026 | 26/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Kiểm thử nghiệm thu dự án & Lưu minh chứng: <br>&emsp; + Đối chiếu hệ thống đang chạy với các mục tiêu đã viết trong `2-Proposal` <br>&emsp; + Kiểm tra CloudWatch, WAF và tình hình chi phí trên Billing Dashboard <br>&emsp; + Liệt kê danh sách các tài nguyên đang bật để dọn sạch ở Tuần 10 <br> - **Thực hành:** <br>&emsp; + Chạy kiểm thử toàn bộ luồng frontend, API backend và hàng đợi SQS/SNS <br>&emsp; + Lưu lại sơ đồ kiến trúc và ảnh chụp kết quả chạy thực tế <br>&emsp; + Ghi chép hoàn tất Worklog Tuần 9 | 27/11/2026 | 27/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 9:

* **Triển khai hoàn chỉnh hệ thống từ Proposal:**
  * Đưa toàn bộ kiến trúc đã lên kế hoạch ở Tuần 7 vào chạy thực tế:
    * Dựng VPC 2 AZ qua CloudFormation, RDS/DynamoDB + Secrets Manager, ECS Fargate + ALB, luồng `Lambda + SQS + SNS` và CloudFront + OAC + WAF
    * Kiểm chứng mọi thành phần kết nối mượt mà và ghi log đầy đủ về CloudWatch

* **Thiết lập CI/CD cơ bản qua GitHub Actions:**
  * Giảm hẳn thao tác build/upload thủ công lặp lại:
    * Tạo workflow `.github/workflows/deploy.yml` tự động chạy mỗi khi push code mới lên nhánh `main`

* **Hoàn thiện tài liệu `5-Workshop`:**
  * Chuẩn hóa bộ hướng dẫn từng bước tại `content/5-Workshop/` (`5.1` đến `5.6`) kèm sơ đồ, ảnh chụp và bước dọn dẹp để người đọc dễ dàng tự làm lại bài lab

* **Điểm chính rút ra:**
  * Cảm nhận rõ sự kết nối khi toàn bộ các dịch vụ AWS học suốt 8 tuần ghép lại thành một hệ thống chạy thật
  * Thấy được GitHub Actions CI/CD giúp tiết kiệm rất nhiều thời gian và tránh sai sót so với deploy bằng tay
  * Học được cách trình bày tài liệu hướng dẫn từng bước sao cho người khác đọc là làm theo được ngay
  * Sẵn sàng kiểm tra Billing, dọn dẹp sạch toàn bộ tài nguyên, viết Blog #3 và hoàn thiện báo cáo ở Tuần 10
