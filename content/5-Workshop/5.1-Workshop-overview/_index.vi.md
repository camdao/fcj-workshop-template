---
title: "Giới thiệu"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## 1. Giới thiệu dự án

**NeonFoodMap** là nền tảng du lịch số tự động cho **Phố ẩm thực Vĩnh Khánh, Quận 4, TP.HCM**. Ứng dụng giúp du khách khám phá điểm ẩm thực và văn hóa qua bản đồ tương tác, thông tin POI, nội dung đa phương tiện và hướng dẫn âm thanh, truy cập qua vị trí hoặc mã QR.

**Repository:** [github.com/HaoWasabi/NeonFoodmap](https://github.com/HaoWasabi/NeonFoodmap)

**Người dùng:**
- **Du khách**: Tìm kiếm điểm đến và nghe hướng dẫn âm thanh
- **Đối tác kinh doanh**: Cập nhật thực đơn và khuyến mãi
- **Quản trị viên**: Quản lý nội dung, người dùng và vận hành

**Công nghệ:**
- Frontend: React SPA
- Backend: Django REST API
- Database: MySQL

## 2. Vấn đề & Giải pháp

### Thách thức hiện tại

**Vận hành kinh doanh:**
- **Thông tin phân tán**: Dữ liệu vị trí, thực đơn, hình ảnh và nội dung audio bị rải rác trên nhiều nền tảng và hệ thống, khó duy trì tính nhất quán và cung cấp trải nghiệm thống nhất
- **Chi phí vận hành cao**: Quản lý và cập nhật nội dung thủ công đòi hỏi nhiều thời gian và nguồn nhân lực
- **Khó mở rộng quy mô**: Hệ thống hiện tại khó xử lý lượng lớn du khách hiệu quả, đặc biệt trong mùa du lịch cao điểm
- **Trải nghiệm không đồng nhất**: Du khách nhận được chất lượng thông tin khác nhau tùy thuộc vào kênh truy cập

**Hạ tầng kỹ thuật:**
- **Lỗ hổng bảo mật**: Database bị lộ, credentials được hardcode và thiếu kiểm soát truy cập đúng cách tạo ra rủi ro bảo mật nghiêm trọng
- **Triển khai thủ công**: Quy trình triển khai thủ công tốn thời gian dẫn đến chu kỳ phát hành chậm và nguy cơ lỗi do con người cao hơn
- **Không có giám sát**: Thiếu logging, metrics và alerting phù hợp khiến việc phát hiện và giải quyết vấn đề trở nên khó khăn
- **Không rõ chi phí**: Không có cơ chế theo dõi chi phí hạ tầng rõ ràng hoặc ngăn ngừa vượt ngân sách

### Giải pháp triển khai

NeonFoodMap giải quyết các thách thức này thông qua kiến trúc cloud-native hiện đại:

**Nền tảng tập trung:**
- Nền tảng thống nhất duy nhất cho tất cả nội dung POI, media và hướng dẫn audio
- API và data model nhất quán cho mọi giao diện người dùng
- Quản lý nội dung được đơn giản hóa cho đối tác kinh doanh

**Hạ tầng AWS bảo mật:**
- Triển khai VPC Multi-AZ cho tính sẵn sàng cao và khả năng chịu lỗi
- Private subnet cho database và backend service
- IAM role và security group tuân thủ nguyên tắc least-privilege
- Mã hóa dữ liệu khi lưu trữ và truyền tải

**CI/CD tự động:**
- GitHub Actions workflow cho testing và deployment tự động
- Xác thực OIDC loại bỏ AWS credentials lâu dài
- Rolling update zero-downtime cho backend service
- Tự động invalidate CloudFront cache cho frontend update

**Giám sát toàn diện:**
- CloudWatch log và metrics cho tất cả component
- SNS email alert cho vấn đề nghiêm trọng và bất thường
- AWS Budgets và Cost Anomaly Detection cho quản trị tài chính
- Dashboard cho khả năng quan sát sức khỏe hệ thống realtime

## 3. Tổng quan kiến trúc

![Kiến trúc tổng thể nền tảng trên AWS](images/platform_architecture.jpg)

Hệ thống sử dụng một ECS Cluster gồm hai dịch vụ:

#### Backend Service

Triển khai:

- Django REST API
- Docker Container
- ECS Fargate

Backend chịu trách nhiệm:

- Authentication
- Business Logic
- Database Access
- Upload Media


#### Frontend Service

Triển khai:

- React Application
- Docker Container
- ECS Fargate

Frontend giao tiếp với Backend thông qua ALB.


#### Service Discovery

AWS Cloud Map được sử dụng để quản lý Service Discovery giữa các Container trong ECS Cluster.


#### Load Balancing

Application Load Balancer tiếp nhận HTTP Request/HTTPS Request, sau đó định tuyến đến Backend Service.


## Thành phần AWS sử dụng

| Dịch vụ                 | Mục đích                                                                                                                                                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IAM                     | Quản lý danh tính (Identity) và phân quyền truy cập tài nguyên AWS. Tạo User, Group, Role và Policy để kiểm soát người dùng hoặc dịch vụ nào được phép thực hiện các thao tác cụ thể theo nguyên tắc **Least Privilege**.                                        |
| STS                     | Cấp **Temporary Security Credentials** (Access Key, Secret Key, Session Token) có thời hạn ngắn cho người dùng hoặc ứng dụng. Được sử dụng trong GitHub Actions (OIDC), Assume Role và các kịch bản truy cập AWS an toàn mà không cần lưu khóa truy cập dài hạn. |
| VPC                     | Xây dựng mạng riêng ảo trên AWS, cho phép định nghĩa dải địa chỉ IP, bảng định tuyến, ACL và Security Group để cô lập và bảo vệ hạ tầng triển khai ứng dụng.                                                                                                     |
| Public / Private Subnet | Phân chia hạ tầng thành các vùng mạng có mức độ truy cập khác nhau. Public Subnet chứa các tài nguyên cần truy cập từ Internet (ALB, NAT Gateway), trong khi Private Subnet chứa các tài nguyên nội bộ (ECS, RDS) nhằm tăng cường bảo mật.                       |
| NAT Gateway             | Cho phép các tài nguyên trong Private Subnet truy cập Internet theo chiều ra (Outbound) để tải package, cập nhật hệ thống hoặc pull Docker Image mà không cho phép kết nối trực tiếp từ Internet vào.                                                            |
| Internet Gateway        | Kết nối VPC với Internet, cho phép các tài nguyên trong Public Subnet gửi và nhận lưu lượng mạng từ bên ngoài, phục vụ việc truy cập website và các dịch vụ công khai.                                                                                           |
| ECS Fargate             | Nền tảng chạy container không cần quản lý máy chủ. Tự động cung cấp hạ tầng, triển khai và mở rộng ứng dụng container dựa trên Docker, giúp giảm chi phí vận hành và quản trị.                                                                                   |
| ECR                     | Kho lưu trữ Docker Image riêng trên AWS. Lưu trữ, quản lý phiên bản và cung cấp Image cho ECS khi triển khai hoặc cập nhật ứng dụng thông qua quy trình CI/CD.                                                                                                   |
| RDS MySQL               | Dịch vụ cơ sở dữ liệu quan hệ được quản lý hoàn toàn. Lưu trữ dữ liệu ứng dụng, hỗ trợ sao lưu tự động, Multi-AZ, giám sát và khả năng mở rộng nhằm đảm bảo tính sẵn sàng và độ tin cậy của hệ thống.                                                            |
| S3                      | Dịch vụ lưu trữ đối tượng dùng để lưu trữ website tĩnh (React), hình ảnh, tệp người dùng, log hệ thống, file sao lưu và các tài nguyên tĩnh khác với độ bền và khả năng mở rộng cao.                                                                             |
| CloudFront              | Mạng phân phối nội dung (CDN) giúp phân phối nội dung từ S3 hoặc ALB thông qua các Edge Location trên toàn cầu, giảm độ trễ, tăng tốc độ tải và hỗ trợ HTTPS, cache cũng như bảo vệ ứng dụng.                                                                    |
| ALB                     | Cân bằng tải HTTP/HTTPS cho nhiều container hoặc máy chủ. Thực hiện định tuyến yêu cầu theo URL, Host Header hoặc Path đến các ECS Service tương ứng, đồng thời tích hợp Health Check và SSL/TLS.                                                                |
| CloudWatch              | Giám sát tài nguyên AWS và ứng dụng thông qua Metrics, Logs, Dashboard và Alarm. Thu thập log từ ECS, theo dõi hiệu năng hệ thống, phát hiện sự cố và hỗ trợ phân tích, khắc phục lỗi.                                                                           |
| SNS                     | Dịch vụ gửi thông báo theo mô hình Publish/Subscribe. Tự động gửi Email, SMS hoặc kích hoạt các dịch vụ khác khi CloudWatch Alarm hoặc các sự kiện AWS được kích hoạt.                                                                                           |
| Secrets Manager         | Lưu trữ và quản lý an toàn các thông tin nhạy cảm như mật khẩu cơ sở dữ liệu, API Key và Access Token. Hỗ trợ mã hóa bằng KMS, kiểm soát quyền truy cập và tự động xoay vòng (Secret Rotation) để tăng cường bảo mật.                                            |