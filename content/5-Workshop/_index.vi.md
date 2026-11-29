---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Đảm bảo truy cập Hybrid an toàn đến S3 bằng cách sử dụng VPC Endpoint

#### Tổng quan

**AWS PrivateLink** cung cấp kết nối riêng tư đến các dịch vụ AWS từ VPC hoặc hạ tầng tại chỗ (on-premises) mà không làm lộ lưu lượng truy cập ra ngoài Public Internet.

Trong bài workshop thực hành từng bước này (kết hợp trực tiếp với [Blog #1 - Bảo mật kết nối VPC đến Amazon S3](../3-blogsposted/3.1-blog1/)), bạn sẽ học cách tạo, cấu hình và kiểm chứng hai loại VPC Endpoint truy cập Amazon S3 an toàn:

+ **Gateway Endpoint** – Điều hướng lưu lượng từ Private Subnet đến Amazon S3 hoặc DynamoDB hoàn toàn qua mạng nội bộ AWS bằng bảng định tuyến (Route Tables) với chi phí `$0`.
+ **Interface Endpoint (AWS PrivateLink)** – Cấp phát ENI mang địa chỉ IP riêng ngay trong VPC, giúp cả workload trong VPC lẫn hệ thống on-premises (qua VPN/Transit Gateway) phân giải DNS và truy cập S3 riêng tư.

#### Nội dung

1. [Tổng quan về workshop](5.1-workshop-overview/)
2. [Chuẩn bị](5.2-prerequiste/)
3. [Truy cập đến S3 từ VPC](5.3-s3-vpc/)
4. [Truy cập đến S3 từ TTDL On-premises](5.4-s3-onprem/)
5. [VPC Endpoint Policies (làm thêm)](5.5-policy/)
6. [Dọn dẹp tài nguyên](5.6-cleanup/)
