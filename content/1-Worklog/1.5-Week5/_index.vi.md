---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Tự xây dựng API không máy chủ (Serverless) bằng AWS Lambda và Amazon API Gateway mà không cần bật EC2.
* Hiểu các thông số cơ bản của Lambda: Execution Role, Memory, Timeout và cách xem log trên CloudWatch.
* Biết cách tách rời thành phần hệ thống (Decoupling) bằng hàng đợi Amazon SQS và thông báo Amazon SNS.
* Thiết kế và chạy thử luồng xử lý bất đồng bộ: nhận đơn hàng qua API -> đẩy vào SQS -> Worker Lambda xử lý và gửi thông báo SNS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS Lambda cơ bản: <br>&emsp; + Serverless là gì (không cần quản lý server, chỉ trả tiền lúc hàm chạy) <br>&emsp; + Execution Role, bộ nhớ RAM, Timeout (tối đa 15 phút) và khái niệm Cold Start <br>&emsp; + Cách viết một hàm xử lý sự kiện đơn giản bằng Python/Node.js <br> - **Thực hành:** <br>&emsp; + Tạo IAM Role cho phép Lambda ghi log và truy cập DynamoDB/SQS <br>&emsp; + Tạo hàm Lambda đầu tiên (`hello-order-fn`) trên AWS Console <br>&emsp; + Chạy thử sự kiện mẫu (Test Event) và xem kết quả trong CloudWatch Logs | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu Amazon API Gateway: <br>&emsp; + Vai trò "cửa ngõ" của API Gateway chuyển HTTP request thành lệnh gọi Lambda <br>&emsp; + Phân biệt HTTP API (đơn giản, rẻ) và REST API (nhiều tính năng hơn) <br>&emsp; + Lambda Proxy Integration và bật CORS để frontend gọi được API <br> - **Thực hành:** <br>&emsp; + Tạo API Gateway mở đường dẫn `POST /orders` và `GET /orders` nối vào Lambda <br>&emsp; + Deploy API ra stage `dev` và bật CORS <br>&emsp; + Dùng `curl` hoặc Postman gửi thử dữ liệu JSON lên API | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu tách rời hệ thống (Decoupling) với Amazon SQS & SNS: <br>&emsp; + Vì sao xử lý nối đuôi đồng bộ dễ bị nghẽn khi có nhiều người đặt hàng cùng lúc <br>&emsp; + Cách Amazon SQS làm hàng đợi trung gian (Standard vs. FIFO, Visibility Timeout, Dead-Letter Queue) <br>&emsp; + Cách Amazon SNS gửi email hoặc đẩy thông báo tới nhiều đích cùng lúc <br> - **Thực hành:** <br>&emsp; + Tạo hàng đợi `orders-queue` kèm hàng đợi dự phòng `orders-dlq` chứa tin nhắn lỗi <br>&emsp; + Tạo SNS Topic và đăng ký nhận email thông báo <br>&emsp; + Sửa Lambda `POST /orders` để đẩy dữ liệu đơn hàng vào SQS thay vì xử lý trực tiếp | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Ghép nối luồng xử lý bất đồng bộ hoàn chỉnh: <br>&emsp; + Gắn SQS làm Trigger tự động gọi Worker Lambda thứ hai <br>&emsp; + Lợi ích khi API trả về ngay mã `202 Accepted` giúp người dùng không phải chờ lâu <br>&emsp; + Cách tin nhắn lỗi tự chuyển sang DLQ sau vài lần thử lại không thành công <br> - **Thực hành:** <br>&emsp; + Tạo Worker Lambda đọc tin từ `orders-queue`, lưu đơn hàng vào DynamoDB và gửi email qua SNS <br>&emsp; + Bắn thử nhiều request đặt hàng liên tiếp, kiểm tra dữ liệu vào DynamoDB và nhận email báo thành công <br>&emsp; + Thử gửi một tin nhắn sai định dạng để quan sát nó chuyển vào `orders-dlq` | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Vẽ sơ đồ luồng bất đồng bộ & Dọn dẹp Tuần 5: <br>&emsp; + Vẽ lại luồng hoàn chỉnh (`User -> API Gateway -> Lambda -> SQS -> Worker Lambda -> DynamoDB / SNS`) <br>&emsp; + Tóm tắt lý do tách rời hệ thống giúp ứng dụng ổn định hơn <br>&emsp; + Dọn dẹp các tài nguyên thử nghiệm của tuần <br> - **Thực hành:** <br>&emsp; + Viết tài liệu giải thích luồng xử lý đơn hàng bất đồng bộ vào Worklog Tuần 5 <br>&emsp; + Kiểm tra lại log trên CloudWatch của cả 2 hàm Lambda <br>&emsp; + Xóa API Gateway, 2 hàm Lambda, SQS queues, SNS topic và bảng DynamoDB thử nghiệm | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 5:

* **Xây dựng API không máy chủ (Lambda + API Gateway):**
  * Biết cách chạy backend mà không cần bật EC2:
    * Tự tạo hàm Lambda, chỉnh bộ nhớ/Timeout và xem log sửa lỗi trên CloudWatch Logs
    * Kết nối Amazon API Gateway (`POST /orders`, `GET /orders`) và gọi thử thành công bằng `curl`/Postman

* **Tách rời hệ thống với Amazon SQS & SNS:**
  * Hiểu công dụng của hàng đợi và thông báo trong hệ thống phân tán:
    * Dùng **Amazon SQS** (`orders-queue` + `orders-dlq`) giữ đơn hàng lại để xử lý từ từ, tránh sập database khi tải tăng đột biến
    * Dùng **Amazon SNS** gửi email tự động sau khi xử lý xong

* **Hoàn thiện luồng xử lý bất đồng bộ:**
  * Chạy thử nghiệm thành công quy trình hoàn chỉnh:
    * `Client -> API Gateway -> Lambda tiếp nhận (phản hồi nhanh) -> Hàng đợi SQS -> Worker Lambda -> DynamoDB + SNS`
    * Thấy tận mắt tin nhắn lỗi tự rơi vào Dead-Letter Queue (`orders-dlq`) để kiểm tra lại mà không bị mất dữ liệu

* **Điểm chính rút ra:**
  * Thấy được sự tiện lợi và tiết kiệm của Serverless: không có người gọi API thì không mất tiền compute
  * Hiểu rõ khác biệt giữa xử lý đồng bộ (chờ làm xong hết mới trả lời) và bất đồng bộ (nhận việc vào hàng đợi rồi trả lời ngay)
  * Quen tay hơn với việc đọc log CloudWatch khi hàm Lambda gặp lỗi JSON hoặc thiếu quyền IAM
  * Sẵn sàng học cách tối ưu lớp biên (Route 53, CloudFront, WAF) và giám sát hệ thống (CloudWatch, CloudTrail) ở Tuần 6
