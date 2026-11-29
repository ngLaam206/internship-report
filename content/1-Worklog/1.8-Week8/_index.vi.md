---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Đóng gói một ứng dụng backend mẫu thành Docker Image và đẩy lên Amazon ECR.
* Chạy ứng dụng container trên Amazon ECS (chế độ AWS Fargate) trong Private Subnet phía sau Application Load Balancer.
* Làm quen với Infrastructure as Code (AWS CloudFormation hoặc Terraform) để dựng và xóa hạ tầng bằng code thay vì bấm tay.
* Ghi chép lại quy trình triển khai container serverless và lưu file template IaC mẫu chuẩn bị cho Tuần 9.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Docker cơ bản & Amazon ECR: <br>&emsp; + Vì sao dùng Docker giúp tránh lỗi "chạy được trên máy mình nhưng lên server bị lỗi" <br>&emsp; + Cách viết một file `Dockerfile` đơn giản và chạy thử trên máy cá nhân <br>&emsp; + Vai trò của Amazon ECR dùng để lưu trữ Docker Image riêng tư trên AWS <br> - **Thực hành:** <br>&emsp; + Viết `Dockerfile` đơn giản cho một backend API có route `/health` <br>&emsp; + Build và chạy thử trên máy bằng lệnh `docker build` và `docker run` <br>&emsp; + Tạo Private ECR repository, đăng nhập qua AWS CLI và đẩy image lên bằng `docker push` | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu Amazon ECS & AWS Fargate: <br>&emsp; + Các khái niệm cốt lõi: Cluster, Task Definition, Service và Task <br>&emsp; + Vì sao AWS Fargate dễ dùng cho người mới hơn ECS trên EC2 (không cần tự quản lý hay vá lỗi máy chủ EC2) <br>&emsp; + Phân biệt Task Execution Role (kéo image ECR + ghi log) và Task Role (quyền cho code bên trong chạy) <br> - **Thực hành:** <br>&emsp; + Tạo ECS Cluster và đăng ký một Fargate Task Definition (`0.25 vCPU`, `0.5 GB`) <br>&emsp; + Bật cấu hình CloudWatch Logs trong Task Definition để xem được log của container <br>&emsp; + Tạo sẵn ALB và Target Group kiểu IP để nối vào Fargate | 17/11/2026 | 17/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Chạy ECS Fargate sau Application Load Balancer: <br>&emsp; + Đặt ECS Service trong Private Subnets trong khi ALB nằm ở Public Subnets <br>&emsp; + Cách ECS tự kiểm tra health check và tự khởi động lại container nếu bị crash <br>&emsp; + Cách cập nhật mượt khi đẩy phiên bản image mới lên ECR <br> - **Thực hành:** <br>&emsp; + Chạy ECS Fargate Service (`Desired = 2`) gắn vào Target Group của ALB <br>&emsp; + Mở đường dẫn ALB trên trình duyệt kiểm tra API trong container phản hồi bình thường <br>&emsp; + Xem log container trên CloudWatch Logs và thử cập nhật lên bản image `v2` | 18/11/2026 | 18/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Làm quen Infrastructure as Code (CloudFormation / Terraform): <br>&emsp; + Vì sao tạo tay 15+ dịch vụ trên Console vừa lâu, vừa dễ sai và rất dễ sót khi xóa <br>&emsp; + Cấu trúc cơ bản của một file CloudFormation YAML (`Parameters`, `Resources`, `Outputs`) <br>&emsp; + Tổng quan quy trình Terraform (`init`, `plan`, `apply`, `destroy`) <br> - **Thực hành:** <br>&emsp; + Viết thử một file CloudFormation YAML mẫu tạo VPC, 2 Public + 2 Private Subnets, IGW và Security Group <br>&emsp; + Kiểm tra và chạy file template bằng lệnh `aws cloudformation deploy` <br>&emsp; + Thử nghiệm xóa toàn bộ hạ tầng vừa tạo chỉ bằng một lệnh `aws cloudformation delete-stack` | 19/11/2026 | 19/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Ghi chép quy trình & Dọn dẹp lab Tuần 8: <br>&emsp; + Hệ thống lại các bước từ `Dockerfile -> ECR -> ECS Fargate -> ALB` <br>&emsp; + Lưu lại file CloudFormation YAML mẫu để dùng cho dự án Tuần 9 <br>&emsp; + Dọn dẹp ALB, ECS và ECR thử nghiệm <br> - **Thực hành:** <br>&emsp; + Viết tổng kết Tuần 8 kèm quy trình triển khai container serverless và template IaC mẫu <br>&emsp; + Chỉnh ECS Desired về `0`, xóa ECS Service, Cluster, ALB và ảnh trên ECR <br>&emsp; + Kiểm tra CloudFormation stack đã xóa sạch (`DELETE_COMPLETE`) | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 8:

* **Docker & Amazon ECR:**
  * Tự đóng gói và lưu trữ được ứng dụng dưới dạng container:
    * Viết `Dockerfile`, chạy thử thành công trên máy cá nhân và đẩy các phiên bản (`v1`, `v2`) lên kho riêng tư **Amazon ECR**

* **Chạy Container trên AWS Fargate:**
  * Triển khai container mà không cần tự cài đặt máy chủ EC2:
    * Tạo ECS Cluster, Task Definition và Fargate Service chạy trong Private Subnet phía sau ALB công khai
    * Biết tách Task Execution Role (kéo ECR + ghi log) khỏi Task Role của ứng dụng và đọc được log trên CloudWatch

* **Làm quen IaC (CloudFormation / Terraform):**
  * Dựng và xóa hạ tầng mạng tự động bằng file code:
    * Viết được file CloudFormation YAML mẫu tạo VPC, Subnet, IGW và Security Group
    * Thấy rõ sự tiện lợi khi xóa sạch toàn bộ tài nguyên bằng một lệnh `aws cloudformation delete-stack`

* **Điểm chính rút ra:**
  * Nhận thấy AWS Fargate rất phù hợp cho người mới muốn chạy Docker trên cloud mà không phải lo quản trị máy chủ Linux
  * Hiểu được giá trị lớn nhất của IaC đối với thực tập sinh: dễ dựng lại giống hệt nhau và dọn dẹp cực nhanh sau khi test
  * Sẵn sàng dựng trọn vẹn hệ thống từ Proposal, cài CI/CD GitHub Actions và đóng gói tài liệu Workshop ở Tuần 9
