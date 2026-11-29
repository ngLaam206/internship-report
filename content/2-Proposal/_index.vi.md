---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Ứng dụng Web & Xử lý Đơn hàng trên AWS
## Dự án Thực tập Áp dụng 6 Trụ cột AWS Well-Architected Framework

### 1. Tóm tắt đề xuất
Bản đề xuất này trình bày kế hoạch xây dựng đồ án cuối khóa cho kỳ thực tập 10 tuần **Workforce Bootcamp - First Cloud AI Journey (FCAJ)**. Mục tiêu là tự tay dựng một **Ứng dụng Web & Xử lý Đơn hàng** trên AWS kết hợp các kiến thức từ Tuần 1–6 theo **6 trụ cột AWS Well-Architected Framework**: giao diện tĩnh trên **Private S3 + CloudFront + AWS WAF**, backend chạy **ECS Fargate / Lambda + API Gateway + SQS + SNS**, và cơ sở dữ liệu cô lập (**Amazon RDS + DynamoDB**) nằm trong **VPC 2 AZ**, quản lý bằng **IaC** và **GitHub Actions**.

---

### 2. Vấn đề & Giải pháp đề xuất

#### Hạn chế khi mới học và chỉ dựng trên 1 máy EC2
Khi mới bắt đầu làm web trên cloud, nhiều bạn thường cài cả frontend, backend lẫn database lên chung một máy chủ EC2 công khai, dẫn đến các vấn đề:
- **Rủi ro bảo mật:** Mở port SSH `22` hoặc port database ra ngoài internet, hoặc lưu mật khẩu DB ngay trong file `.env` trên GitHub.
- **Dễ nghẽn khi có nhiều request:** Nếu nhiều đơn hàng gửi tới cùng lúc, xử lý nối đuôi đồng bộ dễ làm treo API hoặc quá tải database.
- **Khó dựng lại & dễ sót chi phí:** Bấm tay toàn bộ trên AWS Console dễ nhầm cấu hình và dễ quên xóa tài nguyên lúc dọn dẹp.

#### Giải pháp trên AWS
- **Frontend nhanh & an toàn:** Lưu web tĩnh trên **Amazon S3** riêng tư, phân phối qua **Amazon CloudFront** (dùng OAC để khóa link S3 trực tiếp) và lọc truy cập bằng **AWS WAF** + **Route 53**.
- **Mạng VPC chuẩn 2 AZ:** Chia **2 Public Subnets** (đặt ALB) và **2 Private Subnets** (đặt backend & database), gắn thêm **S3 VPC Gateway Endpoint** để gọi S3 nội bộ không tốn phí NAT Gateway.
- **Backend Container + Serverless bất đồng bộ:** API chính chạy Docker trên **Amazon ECS (AWS Fargate)** sau **ALB**, còn luồng nhận đơn hàng chạy bất đồng bộ qua **API Gateway -> Lambda -> SQS -> Worker Lambda -> SNS**.
- **Database cô lập & không hardcode mật khẩu:** Lưu dữ liệu quan hệ trên **Amazon RDS** (Private Subnet), lưu trạng thái đơn nhanh trên **Amazon DynamoDB**, còn mật khẩu lấy từ **AWS Secrets Manager** / **SSM Parameter Store**.
- **Giám sát & Tự động hóa:** Theo dõi log/cảnh báo qua **CloudWatch + CloudTrail**, dựng hạ tầng bằng **CloudFormation** và tự động deploy qua **GitHub Actions**.

---

### 3. Kiến trúc giải pháp

{{< mermaid >}}
flowchart LR
    User["Người dùng"] --> R53["Amazon Route 53"]
    R53 --> CF["CloudFront + AWS WAF"]
    CF -- "OAC" --> S3["Private S3 Frontend"]
    CF --> ALB["Application Load Balancer"]
    CF --> APIGW["Amazon API Gateway"]

    subgraph VPC["Custom VPC 10.0.0.0/16 (2 AZs)"]
        ALB --> ECS["ECS Fargate (Private Subnets)"]
        ECS --> RDS["Amazon RDS (Private Subnets)"]
        ECS -. "Đường đi nội bộ" .-> VPCE["S3 Gateway Endpoint"]
        VPCE --> S3Data["Private S3 Bucket"]
    end

    APIGW --> L1["Ingest Lambda"]
    L1 --> SQS["Amazon SQS + DLQ"]
    SQS --> L2["Worker Lambda"]
    L2 --> DDB["Amazon DynamoDB"]
    L2 --> SNS["Amazon SNS Email"]
    ECS -. "IAM Role" .-> SM["Secrets Manager / SSM"]
    L2 -. "IAM Role" .-> SM
{{< /mermaid >}}

#### Áp dụng 6 trụ cột AWS Well-Architected Framework
1. **Operational Excellence (Vận hành hiệu quả):** Dùng file CloudFormation để dựng/xóa hạ tầng đồng nhất và GitHub Actions để tự động cập nhật khi push code.
2. **Security (Bảo mật):** Bật Root MFA, IAM Role vừa đủ quyền, Private Subnets, CloudFront OAC, AWS WAF, SSM Session Manager (không mở port `22`) và Secrets Manager.
3. **Reliability (Độ tin cậy):** Phân bổ tài nguyên trên 2 AZ, dùng hàng đợi SQS (+ DLQ) chống quá tải database và bật sao lưu cho RDS.
4. **Performance Efficiency (Hiệu năng):** Bật cache trên CloudFront giúp tải trang nhanh hơn và truy vấn khóa nhanh trên DynamoDB.
5. **Cost Optimization (Tối ưu chi phí):** Tận dụng Serverless trả theo lượt dùng (`Lambda`, `SQS`, `DynamoDB On-Demand`), S3 Gateway Endpoint miễn phí và cảnh báo AWS Budgets `$1–$5`.
6. **Sustainability (Bền vững):** Tài nguyên Serverless/Fargate tự thu gọn khi không có tải và dọn sạch ngay sau khi demo xong.

---

### 4. Kế hoạch triển khai (Tuần 7 – Tuần 10)
- **Tuần 7:** Áp dụng 6 trụ cột Well-Architected, tính chi phí trên AWS Pricing Calculator và hoàn thiện `2-Proposal` + Blog #2.
- **Tuần 8:** Đóng gói Docker đẩy lên ECR, chạy thử ECS Fargate sau ALB và chuẩn bị template CloudFormation/Terraform mẫu.
- **Tuần 9:** Dựng hoàn chỉnh hệ thống từ Proposal, cấu hình GitHub Actions CI/CD cơ bản và hoàn thiện hướng dẫn từng bước trong `5-Workshop`.
- **Tuần 10:** Kiểm tra Billing Dashboard, xóa toàn bộ tài nguyên thực hành, viết Blog #3 (`SAA-C03` & bài học dự án) và xuất bản trang web Hugo.

---

### 5. Ước tính chi phí (AWS Pricing Calculator)
Bảng so sánh giữa **Chế độ Demo Thực tập** (chạy thử nghiệm ngắn giờ rồi tắt) và **Ước tính chạy nhẹ cả tháng** (`ap-southeast-1`):

| Dịch vụ AWS | Mô tả ngắn gọn | Demo Thực tập (Mục tiêu) | Ước tính cả tháng |
| --- | --- | --- | --- |
| **VPC & NAT Gateway** | VPC 2 AZ, S3 Gateway Endpoint ($0); 1 NAT GW (`~4h` demo vs. `730h` tháng) | ~$0,25 | ~$33,00 |
| **ALB + ECS Fargate** | 1 ALB + 2 Fargate tasks nhỏ (`0.25 vCPU`, `0.5 GB`) | ~$0,40 | ~$24,50 |
| **API Gateway + Lambda + SQS + SNS** | Nằm trong hạn mức miễn phí Free Tier | $0,00 | ~$0,50 |
| **Amazon RDS** | `db.t3.micro` (`20 GB gp3`, có hỗ trợ Free Tier 12 tháng) | $0,00 | ~$28,00 |
| **DynamoDB + S3 + CloudFront** | Dữ liệu & băng thông nhỏ (<10 GB) | $0,00 | ~$1,50 |
| **AWS WAF + Secrets Manager + CloudWatch** | 1 Web ACL, 1 Secret, Logs/Alarms cơ bản | ~$0,60 | ~$7,50 |
| **Tổng ước tính** | **Có cảnh báo AWS Budgets ($1 / $3 / $5)** | **< $2,00 tổng kỳ** | **~$95,00 / tháng** |

---

### 6. Rủi ro thường gặp & Cách phòng tránh
- **Quên tắt NAT Gateway / RDS / ALB sau khi test:** Luôn bật cảnh báo AWS Budgets `$1–$5` và làm đúng danh sách dọn dẹp ở Tuần 10.
- **Đẩy nhầm mật khẩu lên GitHub:** Không dùng file `.env` chứa mật khẩu trong repo; lưu ở Secrets Manager / Parameter Store.
- **Quá tải database khi gửi nhiều request:** Đẩy đơn hàng qua SQS + DLQ thay vì ghi trực tiếp đồng bộ.

---

### 7. Kết quả mong đợi
- Tự tay triển khai chạy được một hệ thống hoàn chỉnh kết hợp các dịch vụ đã học từ Tuần 1 đến Tuần 9.
- Giữ tổng chi phí thực tập AWS Sandbox dưới `$5`.
- Hoàn thiện bộ tài liệu cá nhân rõ ràng (`2-Proposal`, `3-BlogsPosted`, `5-Workshop`) phục vụ tổng kết kỳ thực tập.
