---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu cách chia dải địa chỉ IP (CIDR block) cho mạng nội bộ trên AWS.
* Tự dựng một Amazon VPC chuẩn gồm 2 Public Subnets và 2 Private Subnets trải trên 2 Availability Zones (AZ).
* Biết cách cấu hình Internet Gateway (IGW), NAT Gateway và bảng định tuyến (Route Tables).
* Phân biệt và cấu hình cơ chế phòng thủ 2 lớp gồm Security Group và Network ACL.
* Giải thích được luồng đi gói tin từ Internet vào các Subnet cũng như sự khác nhau giữa SG và NACL.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến thức nền về VPC & CIDR: <br>&emsp; + VPC (Virtual Private Cloud) là gì trên AWS <br>&emsp; + Cách đọc ký hiệu CIDR cơ bản (ví dụ `10.0.0.0/16` cho VPC và `/24` cho từng subnet) <br>&emsp; + Vì sao nên chia subnet trên 2 Availability Zones khác nhau <br> - **Thực hành:** <br>&emsp; + Lên bảng quy hoạch IP: VPC `10.0.0.0/16`, 2 Public Subnets (`10.0.1.0/24`, `10.0.2.0/24`), 2 Private Subnets (`10.0.11.0/24`, `10.0.12.0/24`) <br>&emsp; + Tạo Custom VPC trên Console và bật tính năng DNS hostnames <br>&emsp; + Tạo đủ 4 subnet chia đều cho AZ-a và AZ-b | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu Internet Gateway, NAT Gateway & Route Tables: <br>&emsp; + Điều gì phân biệt Public Subnet và Private Subnet (bảng định tuyến có trỏ ra IGW hay không) <br>&emsp; + Cách NAT Gateway giúp máy chủ trong Private Subnet ra ngoài tải gói cập nhật mà người ngoài không truy cập thẳng vào được <br>&emsp; + Cách Route Table điều hướng lưu lượng mạng <br> - **Thực hành:** <br>&emsp; + Tạo và gắn Internet Gateway vào VPC <br>&emsp; + Tạo `Public-RT` trỏ `0.0.0.0/0` ra IGW và gắn cho 2 Public Subnets <br>&emsp; + Tạo NAT Gateway (kèm Elastic IP) đặt ở Public Subnet và nối `Private-RT` vào NAT Gateway | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu phòng thủ 2 lớp (Security Group vs. Network ACL): <br>&emsp; + Security Group (tường lửa *stateful* ở cấp EC2/instance, chỉ có luật Allow) <br>&emsp; + Network ACL (tường lửa *stateless* ở cấp subnet, có cả Allow và Deny theo số thứ tự) <br>&emsp; + Vì sao NACL bắt buộc phải mở thêm dải cổng phản hồi (`1024-65535`) cho chiều về <br> - **Thực hành:** <br>&emsp; + Tạo `Public-SG` (mở HTTP/HTTPS) và `Private-SG` (chỉ nhận kết nối từ `Public-SG`) <br>&emsp; + Tạo Custom Network ACL mở cổng web (`80`/`443`) và ephemeral ports (`1024-65535`) <br>&emsp; + Thử chặn một IP/port trên NACL để thấy gói tin bị chặn ngay trước khi tới Security Group | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Luồng đi gói tin & Lưu ý chi phí: <br>&emsp; + Lần theo đường đi Inbound: Internet -> IGW -> Public NACL -> Public Route Table -> Security Group -> EC2 <br>&emsp; + Lần theo đường đi Outbound từ Private: Private EC2 -> SG -> NACL -> Private Route Table -> NAT Gateway -> IGW <br>&emsp; + Lưu ý NAT Gateway vẫn tính phí theo giờ ngay cả khi không dùng <br> - **Thực hành:** <br>&emsp; + Kiểm tra lại VPC, Subnets và Route Tables bằng AWS CLI (`aws ec2 describe-subnets`, `describe-route-tables`) <br>&emsp; + Kiểm tra thông mạch giữa Public Subnet và Private Subnet <br>&emsp; + Xóa NAT Gateway thử nghiệm và giải phóng Elastic IP ngay sau khi test xong để không mất phí | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Ôn tập Tuần 2 & Viết giải thích luồng gói tin: <br>&emsp; + Tổng hợp bảng so sánh ngắn gọn giữa Security Group và Network ACL <br>&emsp; + Vẽ sơ đồ VPC 2 AZ thể hiện rõ hướng đi vào và đi ra của dữ liệu <br>&emsp; + Rà soát lại Console đảm bảo không quên tắt NAT Gateway <br> - **Thực hành:** <br>&emsp; + Vẽ sơ đồ VPC gồm 2 Public + 2 Private Subnets, IGW và NAT Gateway <br>&emsp; + Viết phần giải thích luồng đi gói tin và cơ chế phòng thủ 2 lớp vào báo cáo <br>&emsp; + Kiểm tra Billing Dashboard để chắc chắn không phát sinh chi phí bất thường | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 2:

* **Chia dải IP CIDR & Dựng VPC chuẩn 2 AZ:**
  * Hiểu cách quy hoạch dải IP gọn gàng cho mạng AWS:
    * Chia `10.0.0.0/16` thành 2 Public Subnets (`10.0.1.0/24`, `10.0.2.0/24`) và 2 Private Subnets (`10.0.11.0/24`, `10.0.12.0/24`)
    * Phân bổ đều trên 2 Availability Zones để tránh phụ thuộc vào một trung tâm dữ liệu duy nhất
    * Nắm được 5 địa chỉ IP AWS luôn giữ lại trong mỗi subnet (`.0`, `.1`, `.2`, `.3`, `.255`)

* **Định tuyến với IGW, NAT Gateway & Route Tables:**
  * Phân biệt rõ bản chất Public Subnet và Private Subnet:
    * Public Subnet có Route Table trỏ `0.0.0.0/0` ra Internet Gateway (IGW) để nhận truy cập từ ngoài
    * Private Subnet trỏ `0.0.0.0/0` qua NAT Gateway để máy chủ bên trong vẫn tải được phần mềm mà người ngoài không kết nối trực tiếp vào được
  * Giữ thói quen tiết kiệm chi phí khi học lab:
    * Luôn xóa NAT Gateway và giải phóng Elastic IP ngay sau khi hoàn thành bài test vì NAT Gateway tính tiền theo giờ

* **Phòng thủ 2 lớp (Security Group vs. Network ACL):**
  * Nắm rõ điểm khác biệt chính giữa hai lớp bảo vệ:
    * **Security Group** bảo vệ ở mức EC2/instance, có tính chất *stateful* (tự động cho chiều trả về) và chỉ cấu hình luật `Allow`
    * **Network ACL** bảo vệ ở cổng vào subnet, có tính chất *stateless* (phải mở cả chiều vào lẫn chiều ra gồm ephemeral ports `1024-65535`) và hỗ trợ luật `Deny` chặn IP xấu

* **Giải thích luồng đi gói tin & Vẽ sơ đồ:**
  * Trình bày được đường đi đầy đủ của gói tin từ Internet vào các Subnet:
    * Nắm thứ tự kiểm tra qua IGW -> NACL -> Route Table -> Security Group -> EC2
    * Đóng gói phần giải thích luồng gói tin và bảng so sánh SG vs. NACL dễ hiểu

* **Điểm chính rút ra:**
  * Tự tay dựng được một VPC chuẩn 2 AZ từ đầu thay vì dùng Default VPC có sẵn
  * Khi gặp lỗi không kết nối được, biết cách kiểm tra đủ 3 chỗ: Route Table, NACL và Security Group
  * Nhớ nguyên tắc luôn dọn NAT Gateway và Elastic IP dư sau mỗi buổi lab
  * Sẵn sàng đưa máy chủ EC2, bộ cân bằng tải ALB và kho lưu trữ S3 vào mạng VPC này ở Tuần 3
