---
title: "Blog 3 - Bài học Dự án & Lộ trình SAA-C03"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Bài học Thực tế từ Dự án & Lộ trình Ôn thi AWS Solutions Architect – Associate (SAA-C03)

## 1. Năm bài học thực tế từ hành trình 10 tuần cho người mới
Nhìn lại 10 tuần từ lúc mới làm quen AWS đến khi hoàn thiện dự án cuối khóa, đây là những kinh nghiệm thực tế nhất mà mình rút ra được:

1. **Dùng SSM Session Manager thay cho mở port `22`:** Ban đầu hơi bỡ ngỡ, nhưng khi biết gắn `AmazonSSMManagedInstanceCore` vào IAM Role của EC2 thì việc kết nối không cần file `.pem` và không mở cổng SSH gọn và an toàn hơn hẳn.
2. **Đừng quên Ephemeral Ports (`1024-65535`) khi tự viết Network ACL:** Lỗi kinh điển nhất của người mới là mở port `80` chiều vào nhưng quên mở dải cổng trả về ở chiều ra trên NACL.
3. **Không lưu mật khẩu trong code/GitHub:** Đưa mật khẩu RDS vào **Secrets Manager** hoặc **Parameter Store** giúp tránh lộ thông tin khi đẩy code lên Git.
4. **Dùng hàng đợi SQS để giảm tải cho Database:** Cho API đẩy đơn hàng vào SQS rồi để Lambda xử lý sau giúp API phản hồi nhanh hơn và tránh nghẽn database.
5. **Luôn kiểm tra Billing Dashboard sau mỗi bài lab:** Viết IaC (`delete-stack`) giúp xóa tài nguyên rất nhanh, nhưng vẫn nên vào Billing kiểm tra lần cuối xem có sót NAT Gateway hay RDS không.

---

## 2. Kết nối 10 tuần thực hành với đề thi AWS SAA-C03
Đề thi **AWS Certified Solutions Architect – Associate (SAA-C03)** gồm 4 phần chính, gần như khớp toàn bộ với những gì mình đã thực hành từ Tuần 1 đến Tuần 10:

| Phần thi SAA-C03 | Tỷ trọng | Kiến thức đã làm trong Tuần 1–10 |
| --- | --- | --- |
| **1. Secure Architectures** | **30%** | Root MFA, IAM JSON Policy & Role (T1); SG vs. NACL (T2); SSM & S3 Gateway Endpoint (T3); Secrets Manager (T4); CloudFront OAC + WAF + CloudTrail (T6). |
| **2. Resilient Architectures** | **26%** | VPC 2 AZ (T2); ALB + ASG Multi-AZ & S3 Versioning (T3); RDS Multi-AZ & Backup (T4); SQS + DLQ + SNS (T5); Route 53 (T6). |
| **3. High-Performing Architectures** | **24%** | Phân biệt EBS vs. S3 (T3); RDS vs. DynamoDB PK/SK (T4); Lambda + API Gateway (T5); CloudFront CDN (T6); Docker + ECS Fargate (T8). |
| **4. Cost-Optimized Architectures** | **20%** | AWS Budgets `$1–$5` (T1); S3 Gateway Endpoint & Lifecycle Rules (T3); Serverless & DynamoDB On-Demand (T4–T5); Pricing Calculator & dọn dẹp Tuần 10 (T7, T10). |

---

## 3. Lộ trình ôn thi SAA-C03 trong 6 tuần cho người mới
- **Tuần 1–2:** Ôn chắc phần mạng và bảo mật nền tảng (IAM, VPC, IGW/NAT, SG vs. NACL, VPC Endpoints, RDS Multi-AZ).
- **Tuần 3–4:** Ôn phần Serverless, Storage và Container (các gói S3, SQS/SNS, CloudFront OAC, WAF, ECS Fargate).
- **Tuần 5–6:** Làm các bộ đề thi thử 65 câu bấm giờ thật (AWS Skill Builder / Tutorials Dojo), đọc kỹ phần giải thích vì sao phương án kia sai rồi tự tin đi thi.

---

## 4. Lời kết
Cách học chứng chỉ AWS hiệu quả nhất không phải là học thuộc lòng slide, mà là tự tay dựng lab, gặp lỗi Security Group hay IAM rồi tự tìm cách sửa, và tự tay chạy hoàn chỉnh một dự án nhỏ từ đầu đến cuối.
