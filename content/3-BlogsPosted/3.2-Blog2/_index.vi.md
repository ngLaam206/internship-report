---
title: "Blog 2 - Serverless & Tối ưu Chi phí"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Kiến trúc Serverless và Tối ưu Chi phí Hạ tầng Đám mây trên AWS

## 1. Vì sao người mới dễ bị trừ tiền oan trên AWS?
Khi mới học AWS, rất nhiều bạn để một máy EC2, một database RDS hoặc một NAT Gateway chạy suốt 24/7 chỉ để phục vụ bài test chạy vài tiếng mỗi tuần — đến cuối tháng nhìn hóa đơn mới giật mình.

Qua Tuần 5–7 trong kỳ thực tập, khi tiếp cận mô hình **Serverless** (`API Gateway + Lambda + SQS + DynamoDB`), mình nhận ra có thể xây dựng API và luồng xử lý ngầm hoàn chỉnh mà chi phí lúc không có người dùng gần như bằng `$0`.

---

## 2. So sánh nhanh EC2 chạy 24/7 và Serverless

| Tiêu chí | EC2 chạy liên tục | Serverless (`API Gateway + Lambda + SQS + DynamoDB`) |
| --- | --- | --- |
| **Lúc không có người dùng** | Vẫn tính tiền theo giờ cho EC2 + ổ đĩa | **$0,00** (chỉ tính tiền khi có request chạy) |
| **Khi lượng truy cập tăng vọt** | Phải chờ Auto Scaling bật máy mới (mất vài phút) | Tự động mở rộng; hàng đợi SQS giữ đơn an toàn |
| **Công sức bảo trì máy chủ** | Phải tự cập nhật Linux, vá lỗi bảo mật | AWS tự lo toàn bộ phần hạ tầng bên dưới |

---

## 3. Năm thói quen tiết kiệm tiền AWS dễ áp dụng cho người mới

1. **Đặt AWS Budgets ($1–$5) ngay từ ngày đầu:** Luôn tạo cảnh báo gửi email ở các mốc nhỏ (`$1`, `$3`, `$5`) để phát hiện ngay nếu lỡ quên tắt dịch vụ.
2. **Dùng SQS Long Polling (`WaitTimeSeconds = 20`):** Tránh để hệ thống hỏi đi hỏi lại hàng đợi rỗng làm tốn lượt gọi API.
3. **Tạo S3 / DynamoDB Gateway Endpoint miễn phí:** Giúp EC2 trong Private Subnet gọi S3/DynamoDB trực tiếp mà không tốn phí truyền dữ liệu qua NAT Gateway.
4. **Đặt S3 Lifecycle & giới hạn lưu giữ CloudWatch Logs:** Tự động chuyển file cũ sang gói S3 rẻ hơn sau 30–90 ngày và đặt thời hạn tự xóa log CloudWatch (14 hoặc 30 ngày) thay vì giữ mãi mãi.
5. **Xóa NAT Gateway & Elastic IP dư ngay sau khi học xong:** NAT Gateway và Elastic IP không sử dụng vẫn tính phí theo từng giờ nếu bạn để quên.

---

## 4. Kết luận
Học AWS không nhất thiết phải tốn nhiều tiền. Chỉ cần ưu tiên kiến trúc Serverless khi phù hợp và giữ kỷ luật đặt Budget, dùng Gateway Endpoint và dọn tài nguyên sau mỗi bài lab, sinh viên hoàn toàn có thể thực hành chuyên sâu với chi phí gần như bằng `$0`.
