---
title: "Worklog Tuần 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Làm quen với các khái niệm cơ bản trên AWS (Region, Availability Zone) và các nhóm dịch vụ chính.
* Tạo tài khoản AWS Free Tier an toàn, bật MFA cho tài khoản Root và đặt cảnh báo chi phí AWS Budgets ($1–$5).
* Thực hành IAM cơ bản: tạo User, Group, viết Policy (JSON) và tạo IAM Role theo nguyên tắc đặc quyền tối thiểu (Least Privilege).
* Cài đặt và cấu hình AWS CLI trên máy tính cá nhân.
* Viết hướng dẫn thiết lập môi trường AWS an toàn kèm sơ đồ phân quyền IAM dễ hiểu cho người mới.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Làm quen với mentor và các thành viên nhóm FCAJ, đọc nội quy thực tập <br> - Tìm hiểu AWS cơ bản: <br>&emsp; + Điện toán đám mây là gì, khái niệm Region và Availability Zone (AZ) <br>&emsp; + Mô hình Shared Responsibility (AWS lo phần nào, mình tự lo phần nào) <br>&emsp; + Vì sao không nên dùng tài khoản Root hằng ngày <br> - **Thực hành:** <br>&emsp; + Đăng ký tài khoản AWS Free Tier <br>&emsp; + Bật xác thực 2 lớp (MFA) bằng app điện thoại cho tài khoản Root <br>&emsp; + Mở quyền xem Billing cho IAM user và tạo tài khoản Admin riêng để dùng | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu quản lý chi phí trên AWS: <br>&emsp; + Giới hạn Free Tier (dịch vụ nào miễn phí 12 tháng, dịch vụ nào miễn phí mãi) <br>&emsp; + Cách AWS Budgets gửi cảnh báo trước khi bị trừ tiền ngoài ý muốn <br>&emsp; + Làm quen giao diện Billing Dashboard và Billing Alerts <br> - **Thực hành:** <br>&emsp; + Tạo AWS Budget giới hạn `$5`/tháng với các mốc email cảnh báo ở `$1`, `$3` và `$5` <br>&emsp; + Bật Free Tier Usage Alerts trong mục Billing Preferences <br>&emsp; + Kiểm tra và xác nhận email nhận cảnh báo từ AWS | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu dịch vụ IAM (Quản lý danh tính & phân quyền): <br>&emsp; + Phân biệt IAM User, Group, Policy và Role <br>&emsp; + Cấu trúc cơ bản của một file JSON Policy (`Effect`, `Action`, `Resource`) <br>&emsp; + Nguyên tắc Least Privilege (chỉ cấp đúng quyền cần dùng, không cấp thừa) <br> - **Thực hành:** <br>&emsp; + Tạo nhóm `Developers` và `ReadOnly`, thêm user thử nghiệm vào từng nhóm <br>&emsp; + Thử viết một JSON Policy đơn giản chỉ cho phép đọc S3 <br>&emsp; + Tạo một IAM Role mẫu cho phép EC2 đọc S3 mà không cần lưu Access Key | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu AWS CLI cơ bản: <br>&emsp; + Lợi ích khi dùng dòng lệnh AWS CLI song song với giao diện web Console <br>&emsp; + Ý nghĩa của Access Key, Secret Key và Region mặc định <br>&emsp; + Các câu lệnh xem thông tin tài khoản và dịch vụ cơ bản <br> - **Thực hành:** <br>&emsp; + Cài AWS CLI v2 lên máy Windows và chạy lệnh `aws configure` <br>&emsp; + Chạy `aws sts get-caller-identity` để kiểm tra đang đăng nhập bằng tài khoản nào <br>&emsp; + Thử liệt kê danh sách user và Region qua lệnh `aws iam list-users`, `aws ec2 describe-regions` | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Ôn tập Tuần 1 & Viết tài liệu cho người mới: <br>&emsp; + Tổng hợp lại các bước bảo mật tài khoản, đặt Budget, phân quyền IAM và cài CLI <br>&emsp; + Sắp xếp lại thành các bước dễ hiểu nhất cho người mới bắt đầu <br>&emsp; + Phác thảo sơ đồ phân quyền giữa User -> Group -> Policy và Service -> Role <br> - **Thực hành:** <br>&emsp; + Vẽ sơ đồ phân quyền IAM đơn giản, dễ nhìn <br>&emsp; + Viết bài hướng dẫn thiết lập môi trường AWS an toàn cho người mới <br>&emsp; + Kiểm tra lại Billing Dashboard đảm bảo chi phí hiện tại là `$0.00` | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 1:

* **Làm quen AWS & Bảo mật tài khoản ban đầu:**
  * Nắm được các khái niệm nền tảng:
    * Region (như Singapore `ap-southeast-1`) và các Availability Zone độc lập bên trong một Region
    * Shared Responsibility Model: AWS bảo vệ hạ tầng vật lý, còn người dùng tự chịu trách nhiệm bảo vệ tài khoản và cấu hình dịch vụ
  * Thiết lập tài khoản AWS Free Tier an toàn:
    * Đã bật MFA cho tài khoản Root và cất riêng, chỉ dùng tài khoản IAM Admin cho việc học hằng ngày

* **Quản lý chi phí với AWS Budgets ($1–$5):**
  * Tạo được lớp bảo vệ tài chính để yên tâm thực hành:
    * Thiết lập AWS Budget gửi email nhắc ngay khi chi phí chạm mốc `$1`, `$3` hoặc `$5`
    * Bật cảnh báo Free Tier Usage Alerts để biết khi nào sắp dùng hết hạn mức miễn phí

* **Thực hành IAM & JSON Policy:**
  * Biết cách phân quyền gọn gàng theo đúng nguyên tắc:
    * Gom User vào các Group (`Developers`, `ReadOnly`) thay vì gắn từng quyền lẻ cho mỗi tài khoản
    * Đọc hiểu và tự viết được file JSON Policy cơ bản (`Effect`, `Action`, `Resource`) theo nguyên tắc Least Privilege
    * Hiểu vì sao dùng IAM Role cho dịch vụ AWS an toàn hơn việc lưu cứng Access Key

* **Cài đặt AWS CLI & Tài liệu Tuần 1:**
  * Thao tác được các lệnh cơ bản trên máy cá nhân:
    * Cấu hình xong AWS CLI v2 bằng `aws configure` và kiểm tra danh tính qua `aws sts get-caller-identity`
    * Chạy thử các lệnh liệt kê như `aws ec2 describe-regions` và `aws iam list-users`
  * Hoàn thành đầu ra Tuần 1:
    * Viết xong hướng dẫn thiết lập môi trường AWS an toàn kèm sơ đồ phân quyền IAM cho người mới

* **Điểm chính rút ra:**
  * Hiểu rằng việc đầu tiên khi mới dùng AWS là khóa an toàn tài khoản (MFA + IAM) và đặt cảnh báo tiền (Budgets) trước khi bật bất kỳ server nào
  * Làm quen được với cả giao diện web Console lẫn dòng lệnh AWS CLI
  * Phân biệt rõ vai trò của User, Group, Policy và Role trong IAM
  * Sẵn sàng học cách tự thiết kế mạng riêng ảo trên AWS với Amazon VPC ở Tuần 2
