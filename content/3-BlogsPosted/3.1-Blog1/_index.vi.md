---
title: "Blog 1 - VPC Gateway Endpoint cho S3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Bảo mật kết nối từ VPC đến Amazon S3 bằng VPC Gateway Endpoint

## 1. Vấn đề người mới thường gặp khi dùng Private Subnet
Lúc mới đặt một máy chủ EC2 vào **Private Subnet** và gõ thử `aws s3 ls`, mình từng nghĩ nó sẽ tự chạy được ngay vì cả EC2 lẫn S3 đều nằm trên AWS. Nhưng thực tế endpoint mặc định của S3 nằm bên ngoài VPC — nên nếu không cấu hình thêm, Private EC2 bắt buộc phải đi vòng qua **NAT Gateway** và **Internet Gateway** mới tới được S3!

Cách đi vòng này có 2 điểm bất tiện rõ rệt:
1. **Bảo mật:** Lưu lượng nội bộ phải đi ra qua NAT Gateway thay vì giữ hoàn toàn bên trong mạng riêng.
2. **Chi phí:** NAT Gateway vừa tính tiền theo giờ vừa tính **phí theo từng GB dữ liệu** đi qua, rất tốn nếu bạn thường xuyên sao lưu hoặc tải file từ S3.

---

## 2. VPC Gateway Endpoint giải quyết thế nào (với giá $0)?
Làm theo bài hướng dẫn tại [Workshop Truy cập S3 từ VPC](../../vi/5-workshop/5.3-s3-vpc/), khi tạo **VPC Gateway Endpoint** (`com.amazonaws.<region>.s3`), bạn mở ra một đường đi tắt riêng tư thẳng tới S3:
- **Miễn phí 100%:** AWS không thu phí giờ hay phí theo GB cho Gateway Endpoint của S3 và DynamoDB.
- **Không cần Internet / NAT Gateway:** Dữ liệu đi thẳng từ Private Route Table tới S3 trên mạng nội bộ của AWS.
- **Tự động thêm Route:** Chỉ cần chọn Private Route Table, AWS tự thêm dòng định tuyến Prefix List (`pl-xxxxxx -> vpce-xxxxxx`).

---

## 3. Tóm tắt các bước thực hành nhanh

### Bước 1: Tạo S3 Gateway Endpoint
1. Vào **VPC Console -> Endpoints -> Create endpoint**.
2. Chọn **AWS services**, tìm `com.amazonaws.<region>.s3` với **Type = Gateway**.
3. Chọn đúng VPC của bạn và tick vào **Private Subnet Route Tables** (`Private-RT`).

### Bước 2: Khóa thêm trên S3 Bucket Policy (nếu muốn)
Nếu muốn chắc chắn S3 bucket chỉ nhận yêu cầu đi qua đúng VPC Endpoint (`vpce-...`) của mình, bạn có thể thêm điều kiện `aws:SourceVpce` vào Bucket Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OnlyAllowFromMyVPCEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-private-lab-bucket",
        "arn:aws:s3:::my-private-lab-bucket/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-0123456789abcdef0"
        }
      }
    }
  ]
}
```

### Bước 3: Kiểm tra lại từ Private EC2
1. Truy cập vào Private EC2 bằng **SSM Session Manager** (không cần mở port `22`).
2. Kiểm tra Private Route Table thấy có dòng `pl-xxxxxx` trỏ về `vpce-...`.
3. Chạy thử `aws s3 ls` và `aws s3 cp test.txt s3://my-private-lab-bucket/` — chạy thành công mượt mà kể cả khi tắt NAT Gateway!

---

## 4. Kết luận
Với người mới học AWS, gắn **S3 Gateway Endpoint** vào Private Route Table là một thói quen cực kỳ đáng làm: thao tác chỉ mất 2 phút, hoàn toàn miễn phí, bảo mật hơn và tránh tốn tiền băng thông NAT Gateway. (Ngoài ra, nếu cần truy cập S3 từ mạng On-premises qua VPN, bạn có thể xem tiếp phần **Interface Endpoint** ở [mục 5.4 của Workshop](../../vi/5-workshop/5.4-s3-onprem/)!)
