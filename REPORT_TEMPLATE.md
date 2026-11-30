# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Vu Hai Tuan - 2A202603689 |
| Cloud và cách triển khai | AWS: cloudformation |
| Tên lab và Region | day16-2a202603689, us-east-1 |
| Release, provider và model | v1, gemini, gemini-3.6-flash |
| Image digest | sha256:0fed902631e7464ca415ac48fab4897d1865cc9e8cc6f7bd2b2f83c2b7ce4b6c |

## Deploy và kiểm chứng API

Dán dòng xác nhận deploy và kết quả `DAY16_SMOKE` từ lượt chạy cloud.

```text
Deployed v1 (sha256:0fed902631e7464ca415ac48fab4897d1865cc9e8cc6f7bd2b2f83c2b7ce4b6c). Run aws/lab.sh endpoint to get the task URL.
```

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.6-flash", "provider": "gemini", "request_id": "61e97ac3a61240858b3df98433789efb", "reply": "Theo ghi chú Day 16, quy trình triển khai chatbot trên cloud (AWS / GCP) bao gồm các bước chính sau:\n\n1. **Lưu trữ Container Image:**\n   - **AWS:** Sử dụng **ECR** (Elastic Container Registry).\n   - **GCP:** Sử dụng **Artifact Registry**.\n\n2. **Khởi chạy & Cấp phát tài nguyên (Compute & Service):**\n   - **AWS:** **ECS** quản lý dịch vụ và **Fargate** cấp phát tài nguyên tính toán.\n   - **GCP:** **Cloud Run** phục vụ và vận hành container.\n\n3. **Cấu hình Quản lý Bí mật (Secrets):**\n   - Cung cấp thông tin xác thực (credentials) khi container bắt đầu chạy.\n   - Không lưu giá trị secrets trong container image hoặc trong logs ứng dụng.\n\n4. **Theo dõi & Ghi Log (Logging):**\n   - **AWS:** Gửi log về **CloudWatch**.\n   - **GCP:** Gửi log về **Cloud Logging**."}
```

## Đối chiếu log

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.

```text
2026-11-30T10:42:55.382000+00:00 ecs/chatbot/5f97b23fc4114e45be4734ab63909be1 INFO:     chat_ok request_id=61e97ac3a61240858b3df98433789efb version=v1 latency_ms=7718 tool_calls=3
```

- **Release:** `v1`
- **Tool calls:** `3`
- **Request ID:** `61e97ac3a61240858b3df98433789efb` (khớp chính xác với output của smoke test)

## Danh tính, đường request và secret

- **Người deploy:** Tài khoản IAM/SSO thông qua AWS CLI (`aws sts get-caller-identity`).
- **Runtime identity:** ECS Task Execution Role được CloudFormation khởi tạo với quyền kéo image từ ECR, đẩy logs về CloudWatch và đọc secret từ Secrets Manager theo ARN xác định. Container không cần ECS task role vì chỉ gọi outbound HTTPS tới API provider.
- **Đường request:** Client gửi HTTP request tới cổng `8080` của Public IPv4 gắn trên ENI của Fargate Task. Network được giới hạn bởi Security Group chỉ cho phép dải IP `$STUDENT_CIDR` truy cập.
- **Quản lý Secret:** ECS Agent đọc secret từ AWS Secrets Manager theo ARN (`day16/day16-2a202603689/llm-api-key/gemini`) và inject trực tiếp thành biến môi trường `LLM_API_KEY` khi container khởi động, không lưu hardcode trong code hay image.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất. Với AWS, thêm kết quả xóa secret bạn đã tạo.

*(Chạy các lệnh bên dưới khi hoàn tất và dán output vào đây)*
tuanjunior@ha1tuan:~/VinUni/lab/Day16-Track2-VuHaiTuan-Assignment$ ./aws/lab.sh destroy
cleanup_ok lab=day16-2a202603689

## Phần tự chọn hoặc lỗi còn gặp

- Quá trình deploy ban đầu gặp lỗi `Invalid LAB_NAME.` do quy ước tên stack chỉ cho phép chữ cái viết thường và số (đã xử lý bằng cách chuyển chữ hoa sang thường `day16-2a202603689`).
- Lần verify đầu tiên gặp `URLError` do container Fargate cần thêm thời gian để hoàn tất health check và định tuyến mạng ổn định. Lần verify tiếp theo thành công 100%.
