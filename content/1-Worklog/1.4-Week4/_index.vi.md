---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Khởi tạo Amazon RDS (PostgreSQL hoặc MySQL) đặt trong Private Subnet (Multi-AZ) và kết nối thử từ máy chủ EC2.
* Tạo bảng NoSQL trên Amazon DynamoDB với Partition Key và Sort Key.
* Lưu mật khẩu database và biến môi trường an toàn bằng SSM Parameter Store hoặc Secrets Manager thay vì ghi thẳng vào code.
* Nắm rõ tiêu chí lựa chọn giữa RDS và DynamoDB cho từng loại dự án.
* Viết tổng hợp cách quản lý biến môi trường không hardcode cho ứng dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon RDS & Cô lập trong Private Subnet: <br>&emsp; + Lợi ích khi dùng RDS thay vì tự cài database trên EC2 (AWS lo cài đặt, backup, vá lỗi) <br>&emsp; + Vì sao database luôn phải nằm trong Private Subnet (`PubliclyAccessible = No`) <br>&emsp; + Khác biệt giữa Multi-AZ (dự phòng khi sập AZ) và Read Replicas (tăng sức đọc) <br> - **Thực hành:** <br>&emsp; + Tạo DB Subnet Group gồm 2 Private Subnets trong VPC <br>&emsp; + Tạo `DB-SG` chỉ mở cổng `5432`/`3306` cho Security Group của EC2 <br>&emsp; + Khởi tạo thử một database Amazon RDS (PostgreSQL/MySQL) trong Private Subnet | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu Kết nối từ EC2 tới RDS & Backup cơ bản: <br>&emsp; + Cách dùng `psql`/`mysql` client trên Private EC2 (qua SSM) để kết nối tới RDS endpoint <br>&emsp; + Automated Backups và Manual Snapshot trong RDS <br>&emsp; + Cách kiểm tra lỗi thường gặp khi EC2 không kết nối được RDS (sai Security Group hoặc Subnet) <br> - **Thực hành:** <br>&emsp; + Mở phiên SSM vào EC2 và cài đặt công cụ dòng lệnh kết nối database <br>&emsp; + Kết nối thành công tới RDS, tạo thử bảng và chèn vài dòng dữ liệu mẫu <br>&emsp; + Tạo thử một Manual Snapshot để hiểu cách sao lưu của RDS | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Amazon DynamoDB (NoSQL): <br>&emsp; + Mô hình dữ liệu Key-Value / Document khác gì với bảng quan hệ SQL <br>&emsp; + Thiết kế khóa chính gồm Partition Key (`PK`) và Sort Key (`SK`) <br>&emsp; + Sự khác nhau giữa `Query` (tìm nhanh theo khóa) và `Scan` (quét cả bảng tốn kém), chế độ On-Demand vs. Provisioned <br> - **Thực hành:** <br>&emsp; + Tạo bảng DynamoDB (`Orders`) với Partition Key là `CustomerId` và Sort Key là `OrderId` <br>&emsp; + Thêm dữ liệu mẫu trên Console và bằng lệnh `aws dynamodb put-item` <br>&emsp; + Truy vấn đơn hàng của một khách hàng bằng lệnh `aws dynamodb query` | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Secrets Manager & SSM Parameter Store: <br>&emsp; + Rủi ro khi lưu mật khẩu database trực tiếp trong file `.env` hoặc đẩy nhầm lên GitHub <br>&emsp; + SSM Parameter Store (phù hợp lưu cấu hình chung và tham số mã hóa `SecureString`) <br>&emsp; + AWS Secrets Manager (chuyên lưu tài khoản/mật khẩu database, hỗ trợ tự động đổi mật khẩu) <br> - **Thực hành:** <br>&emsp; + Lưu các biến cấu hình thông thường (DB host, DB name) lên SSM Parameter Store <br>&emsp; + Lưu username và password của RDS vào AWS Secrets Manager <br>&emsp; + Gắn quyền IAM Role cho EC2 đọc mật khẩu qua lệnh `aws secretsmanager get-secret-value` | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - So sánh RDS vs. DynamoDB & Dọn dẹp lab Tuần 4: <br>&emsp; + Tổng hợp tiêu chí chọn RDS (cần `JOIN`, dữ liệu chặt chẽ, giao dịch ACID) vs. DynamoDB (tốc độ cao, linh hoạt, hợp Serverless) <br>&emsp; + Ghi chú cách ứng dụng đọc mật khẩu lúc chạy thay vì hardcode <br>&emsp; + Xóa RDS và các secret thử nghiệm tránh tính phí ngoài ý muốn <br> - **Thực hành:** <br>&emsp; + Viết tổng kết Tuần 4 về tiêu chí chọn RDS vs. DynamoDB và cách quản lý biến môi trường an toàn <br>&emsp; + Xóa secret, xóa tham số SSM và xóa bảng DynamoDB thử nghiệm <br>&emsp; + Xóa database RDS (bỏ qua tạo final snapshot) và xóa DB Subnet Group | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 4:

* **Amazon RDS trong Private Subnet:**
  * Biết cách triển khai và bảo vệ cơ sở dữ liệu quan hệ:
    * Tạo DB Subnet Group nằm trong Private Subnets và tắt truy cập công cộng (`PubliclyAccessible = No`)
    * Chỉ cho phép EC2 kết nối vào cổng `5432`/`3306` qua Security Group
    * Kết nối thành công từ EC2 bằng SSM, chạy thử câu lệnh SQL và phân biệt được Multi-AZ (dự phòng lỗi) với Read Replicas (tăng tốc đọc)

* **Làm quen Amazon DynamoDB:**
  * Thực hành thiết kế và thao tác dữ liệu NoSQL:
    * Tạo bảng với khóa kết hợp (`Partition Key` + `Sort Key`)
    * Thêm và tìm kiếm dữ liệu bằng Console và AWS CLI (`put-item`, `query`), hiểu lý do nên dùng `Query` thay cho `Scan`

* **Quản lý mật khẩu & biến môi trường không hardcode:**
  * Loại bỏ thói quen lưu mật khẩu trực tiếp trong code:
    * Dùng **SSM Parameter Store** lưu biến cấu hình và **AWS Secrets Manager** lưu mật khẩu database
    * Lấy thông tin đăng nhập tự động thông qua IAM Role của máy chủ EC2

* **Tiêu chí lựa chọn giữa RDS và DynamoDB:**
  * Nắm được nguyên tắc chọn nhanh cho dự án:
    * Chọn **RDS** khi dữ liệu có nhiều bảng liên kết, cần `JOIN` phức tạp và giao dịch chặt chẽ
    * Chọn **DynamoDB** khi cần truy xuất cực nhanh theo khóa, cấu trúc dữ liệu linh hoạt hoặc đi kèm kiến trúc Serverless

* **Điểm chính rút ra:**
  * Hiểu rõ database phải luôn được giấu trong Private Subnet và không được mở công khai
  * Biết cách làm việc cơ bản với cả SQL (RDS) lẫn NoSQL (DynamoDB) trên AWS
  * Hình thành thói quen dùng Secrets Manager / Parameter Store thay vì ghi mật khẩu vào file `.env`
  * Sẵn sàng kết nối lớp dữ liệu này với Serverless Lambda và API Gateway ở Tuần 5
