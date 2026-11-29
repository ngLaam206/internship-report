---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Kiểm tra Billing Dashboard và xóa toàn bộ tài nguyên thực hành/dự án (EC2, NAT Gateway, RDS, ALB, ECS, S3, CloudFront, WAF) để tránh phát sinh phí.
* Viết **Blog #3 (`3.3-Blog3`)** chia sẻ bài học thực tế từ dự án và lộ trình ôn thi chứng chỉ **AWS Solutions Architect – Associate (SAA-C03)**.
* Hoàn thiện mục tự đánh giá `content/6-Self-evaluation/` và chia sẻ góp ý `content/7-Feedback/`.
* Kiểm tra và xuất bản hoàn chỉnh trang web báo cáo Hugo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra Billing Dashboard & Xóa toàn bộ tài nguyên AWS: <br>&emsp; + Xem lại AWS Billing Dashboard và mức sử dụng Free Tier trên các Region <br>&emsp; + Nhớ các dịch vụ dễ quên gây tốn tiền: NAT Gateway, Elastic IP, RDS, ALB, CloudFront <br>&emsp; + Xóa tài nguyên đúng thứ tự phụ thuộc để không bị lỗi <br> - **Thực hành:** <br>&emsp; + Tắt/xóa CloudFront, WAF Web ACL, chỉnh ECS Service về `0`, xóa ALB và Target Groups <br>&emsp; + Xóa RDS (bỏ qua final snapshot), bảng DynamoDB, secret trong Secrets Manager và làm rỗng/xóa S3 buckets <br>&emsp; + Xóa NAT Gateway, giải phóng Elastic IP, chạy `aws cloudformation delete-stack` và kiểm tra không còn tài nguyên chạy ngầm | 30/11/2026 | 30/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Viết Blog #3 (`3.3-Blog3`) — Bài học dự án & Lộ trình SAA-C03: <br>&emsp; + Nhìn lại những lỗi hay gặp và bài học nhớ đời suốt 10 tuần (quên ephemeral port NACL, quên tắt NAT, dùng SSM thay port `22`) <br>&emsp; + Tìm hiểu 4 phần chính của đề thi AWS SAA-C03 (Bảo mật, Chịu lỗi, Hiệu năng, Tối ưu chi phí) <br>&emsp; + Lên kế hoạch ôn thi SAA-C03 trong 6 tuần phù hợp cho người mới <br> - **Thực hành:** <br>&emsp; + Đối chiếu những bài lab đã làm ở Tuần 1–9 vào 4 phần kiến thức của SAA-C03 <br>&emsp; + Viết **Blog #3 (`3.3-Blog3`)** song ngữ Anh – Việt <br>&emsp; + Kiểm tra cả 3 bài blog hiển thị đầy đủ trong mục `3-BlogsPosted` | 01/12/2026 | 01/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Hoàn thiện `6-Self-evaluation` & `7-Feedback`: <br>&emsp; + Tự nhìn nhận khách quan những gì đã làm được và những điểm cần cố gắng thêm sau 10 tuần <br>&emsp; + Viết góp ý chân thành về môi trường học tập, mentor và chương trình FCAJ <br>&emsp; + Xóa sạch các chữ mẫu còn sót lại trong template <br> - **Thực hành:** <br>&emsp; + Hoàn thiện `content/6-Self-evaluation/_index.md` và `_index.vi.md` <br>&emsp; + Hoàn thiện `content/7-Feedback/_index.md` và `_index.vi.md` trả lời đầy đủ các câu hỏi <br>&emsp; + Kiểm tra lại email tác giả trong `config.toml` và thông tin cá nhân ở trang chủ | 02/12/2026 | 02/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Kiểm tra toàn bộ trang web Hugo: <br>&emsp; + Rà soát từ mục `1-Worklog` đến `7-Feedback` ở cả tiếng Anh và tiếng Việt <br>&emsp; + Đảm bảo bảng biểu, sơ đồ Mermaid, link và ảnh chụp hiển thị bình thường <br>&emsp; + Sửa các lỗi chính tả hoặc định dạng Markdown còn sót <br> - **Thực hành:** <br>&emsp; + Chạy `hugo server` và bấm xem thử từng trang trong cả 7 mục báo cáo <br>&emsp; + Chuyển qua lại giữa bản Tiếng Anh (`/`) và Tiếng Việt (`/vi/`) để kiểm tra đồng bộ <br>&emsp; + Sửa lại các chỗ trình bày chưa đẹp | 03/12/2026 | 03/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Xuất bản trang web Hugo & Kiểm tra Billing lần cuối: <br>&emsp; + Build file tĩnh bằng `hugo --gc` và xuất bản báo cáo <br>&emsp; + Kiểm tra AWS Billing Dashboard lần cuối cùng trước khi kết thúc thực tập <br>&emsp; + Hoàn tất toàn bộ báo cáo 10 tuần <br> - **Thực hành:** <br>&emsp; + Chạy `hugo --gc` và đẩy mã nguồn hoàn chỉnh lên GitHub <br>&emsp; + Xem lại Billing Dashboard xác nhận không có dịch vụ nào còn chạy ngầm tính tiền <br>&emsp; + Hoàn tất 100% nội dung báo cáo và blog cá nhân | 04/12/2026 | 04/12/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 10:

* **Dọn dẹp sạch tài nguyên & Kiểm tra Billing:**
  * Thu hồi toàn bộ tài nguyên thực hành và dự án đúng thứ tự:
    * Xóa xong CloudFront, WAF, ECS Fargate, ALB, RDS, DynamoDB, Secrets Manager, S3, NAT Gateway, Elastic IP và CloudFormation stack
    * Kiểm tra Billing Dashboard trên các Region xác nhận không còn dịch vụ tính phí ngầm

* **Hoàn thiện Blog #3 (`3.3-Blog3`):**
  * Xuất bản bài blog tổng kết bài học thực tế suốt 10 tuần cùng lộ trình ôn thi **SAA-C03** dễ áp dụng cho sinh viên/người mới

* **Hoàn tất Báo cáo & Xuất bản Hugo (`6-Self-evaluation`, `7-Feedback`):**
  * Điền đầy đủ phần tự đánh giá và góp ý chân thành, không còn nội dung mẫu dư thừa
  * Kiểm tra hiển thị cả tiếng Anh và tiếng Việt cho toàn bộ 7 mục và xuất bản trang web Hugo

* **Điểm chính rút ra:**
  * Đi trọn vẹn hành trình từ lúc mới làm quen AWS (Tuần 1) đến khi tự tay dựng dự án, cài CI/CD và dọn dẹp sạch tài nguyên (Tuần 10)
  * Hình thành thói quen luôn kiểm tra Billing Dashboard và xóa tài nguyên theo thứ tự sau mỗi bài lab
  * Có được bộ báo cáo cá nhân hoàn chỉnh (Worklog 10 tuần, Proposal, 3 Blogs, Workshop) và kế hoạch rõ ràng để ôn thi **SAA-C03**
