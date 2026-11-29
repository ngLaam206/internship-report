---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Khởi tạo máy chủ Amazon EC2, kết nối an toàn qua Systems Manager Session Manager (không mở port `22`) và tạo AMI.
* Triển khai Application Load Balancer (ALB) kết hợp Auto Scaling Group (ASG).
* Thực hành Amazon S3 (Bucket Policy, Versioning, Lifecycle Rules, Static Website) và phân biệt rõ với EBS.
* Làm theo bài lab mẫu `5-Workshop` để kết nối từ Private Subnet tới Amazon S3 bằng VPC Gateway Endpoint.
* Hoàn thiện **Blog #1 (`3.1-Blog1`)** với chủ đề: *"Bảo mật kết nối từ VPC đến Amazon S3 bằng VPC Gateway Endpoint"*.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon EC2, AMI & Session Manager: <br>&emsp; + Kiến thức EC2 cơ bản: Instance Type (`t2.micro`/`t3.micro`), AMI, Key Pair và User Data <br>&emsp; + Vì sao dùng SSM Session Manager an toàn hơn cách mở port `22` SSH ra ngoài <br>&emsp; + Cách đóng gói một EC2 đang chạy thành Custom AMI để dùng lại <br> - **Thực hành:** <br>&emsp; + Tạo IAM Role cho EC2 gắn sẵn quyền `AmazonSSMManagedInstanceCore` <br>&emsp; + Tạo EC2 Amazon Linux trong Private Subnet, không mở port `22`, cài sẵn Nginx bằng User Data <br>&emsp; + Kết nối vào terminal EC2 qua SSM Session Manager và tạo thử một Custom AMI | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu Application Load Balancer (ALB) & Auto Scaling Group (ASG): <br>&emsp; + Cách ALB chia đều lưu lượng web cho nhiều EC2 đặt ở các AZ khác nhau <br>&emsp; + Target Group và Health Check giúp tự bỏ qua máy chủ bị lỗi <br>&emsp; + Cách ASG tự tăng/thay thế EC2 dựa trên Launch Template <br> - **Thực hành:** <br>&emsp; + Tạo Launch Template từ AMI vừa tạo ở ngày hôm trước <br>&emsp; + Tạo ALB ở Public Subnets điều hướng HTTP về Target Group <br>&emsp; + Tạo ASG (`Min=2, Max=3`) chạy trong Private Subnets và thử tắt 1 máy để xem ASG tự tạo máy mới | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Amazon S3 so với Amazon EBS: <br>&emsp; + EBS (ổ cứng ảo gắn trực tiếp vào 1 máy EC2) vs. S3 (kho lưu trữ file truy cập qua HTTP/API) <br>&emsp; + Bucket Policy, Versioning (khôi phục file lỡ xóa) và Lifecycle Rules (chuyển file cũ sang gói rẻ hơn) <br>&emsp; + Hosting một trang web tĩnh đơn giản trên S3 <br> - **Thực hành:** <br>&emsp; + Tạo S3 bucket, bật Versioning và đặt Lifecycle Rule chuyển file sau 30 ngày <br>&emsp; + Tải lên một file `index.html` test thử Static Website Hosting, sau đó bật khóa Block Public Access lại <br>&emsp; + So sánh thao tác gắn ổ EBS trên EC2 với thao tác tải file qua `aws s3 cp` | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu VPC Gateway Endpoint kết nối S3 (bám sát bài lab `5-Workshop`): <br>&emsp; + Chuyện gì xảy ra khi Private EC2 gọi S3 mà chưa có Endpoint (phải đi qua NAT Gateway/Internet) <br>&emsp; + Cách Gateway Endpoint miễn phí chèn thêm đường đi nội bộ vào Private Route Table <br>&emsp; + Giới hạn quyền bằng Bucket Policy (`aws:SourceVpce`) để chỉ đúng VPC Endpoint mới truy cập được <br> - **Thực hành:** <br>&emsp; + Đọc và thực hành theo hướng dẫn tạo S3 Gateway Endpoint trong mục `5-Workshop` <br>&emsp; + Gắn Gateway Endpoint vào `Private-RT` và xem dòng route `pl-xxxxxx` mới thêm <br>&emsp; + Vào Private EC2 qua SSM và thử `aws s3 ls` thành công mà không cần NAT Gateway | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Viết Blog #1 (`3.1-Blog1`) & Dọn dẹp tài nguyên Tuần 3: <br>&emsp; + Hệ thống lại các bước lab Gateway Endpoint ngày thứ 5 thành một bài blog dễ đọc <br>&emsp; + Giải thích rõ lợi ích về cả bảo mật lẫn tiết kiệm phí NAT Gateway <br>&emsp; + Quy trình dọn dẹp sạch EC2, ALB, ASG, AMI và S3 bucket thử nghiệm <br> - **Thực hành:** <br>&emsp; + Viết và hoàn thiện **Blog #1 (`3.1-Blog1`)**: *"Bảo mật kết nối từ VPC đến Amazon S3 bằng VPC Gateway Endpoint"* (EN & VI) <br>&emsp; + Kiểm tra lại các đoạn JSON mẫu và link tham chiếu tới `5-Workshop` trong bài viết <br>&emsp; + Đưa ASG về `0`, xóa ALB, ASG, Endpoint, hủy đăng ký AMI/Snapshot và xóa S3 bucket test | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 3:

* **EC2, SSM Session Manager & Tạo Custom AMI:**
  * Thực hành tạo và quản lý máy chủ ảo an toàn:
    * Kết nối được vào EC2 trong Private Subnet qua **SSM Session Manager** mà không cần mở cổng `22` hay giữ file `.pem`
    * Dùng User Data cài sẵn Nginx khi máy vừa khởi động và lưu lại thành Custom AMI

* **ALB & Auto Scaling Group (ASG):**
  * Hiểu cách cân bằng tải và tự phục hồi:
    * Đặt ALB ở Public Subnets chia tải xuống các EC2 nằm an toàn trong Private Subnets
    * Tạo ASG (`Min=2, Max=3`) và chứng kiến hệ thống tự khởi tạo máy mới thay thế khi tắt thử một EC2

* **Amazon S3 vs. Amazon EBS:**
  * Thành thạo các tính năng phổ biến của S3:
    * Bật Bucket Versioning, cấu hình Lifecycle Rules, Bucket Policy và thử nghiệm Static Website Hosting
    * Phân biệt được khi nào dùng **EBS** (ổ cứng cài hệ điều hành cho 1 EC2) và khi nào dùng **S3** (lưu ảnh, backup, log và file web tĩnh)

* **VPC Gateway Endpoint & Hoàn thiện Blog #1 (`3.1-Blog1`):**
  * Thực hành bám sát bài lab mẫu `5-Workshop`:
    * Tạo S3 Gateway Endpoint và kiểm chứng Private EC2 vẫn chạy `aws s3 ls` bình thường mà không cần NAT Gateway
  * Hoàn thiện **Blog #1 (`3.1-Blog1`)**:
    * Viết xong bài blog chia sẻ cách bảo mật kết nối từ VPC đến Amazon S3 bằng VPC Gateway Endpoint

* **Điểm chính rút ra:**
  * Hoàn thành Giai đoạn 1 (IAM, VPC, EC2, ALB/ASG, S3) với đầy đủ trải nghiệm thực tế
  * Thấy rõ việc dùng SSM Session Manager và S3 Gateway Endpoint vừa giúp hệ thống an toàn hơn vừa tránh tốn phí thừa
  * Có bài blog kỹ thuật đầu tiên (`3.1-Blog1`) đúc kết từ chính bài lab mình vừa làm
  * Sẵn sàng bước sang Giai đoạn 2 để học về Cơ sở dữ liệu (RDS & DynamoDB) ở Tuần 4
