# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường                     | Giá trị                                                                   |
| -------------------------- | ------------------------------------------------------------------------- |
| Họ tên và MSSV             | Ho Anh Tu - 2A202603811                                                   |
| Cloud và cách triển khai   | AWS · CLI (`./aws/lab.sh deploy v1`)                                      |
| Tên lab và Region          | `day16-2a202603811` / `ap-southeast-2`                                    |
| Release, provider và model | `v1` / `openai` / `gpt-4.1-mini`                                          |
| Image digest               | `sha256:2830e8c836d0668caa24478a3f34917e0c8302d2a2ee8335b82172d1920e1e8b` |

## Deploy và kiểm chứng API

Xác nhận từ `./aws/lab.sh deploy v1`:

```text
Deployed v1 (sha256:2830e8c836d0668caa24478a3f34917e0c8302d2a2ee8335b82172d1920e1e8b). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả kiểm chứng API:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "8d297e33130d4820b88a4cf633a01f0e", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính: \n- ECR dùng để lưu trữ ảnh (image) của chatbot.\n- ECS đảm nhiệm việc lên lịch chạy dịch vụ chatbot.\n- Fargate cung cấp tài nguyên tính toán để chạy chatbot.\n- CloudWatch nhận và quản lý các log từ chatbot."}
```

## Đối chiếu log

Log CloudWatch khớp `request_id` của `DAY16_SMOKE`:

```text
2026-12-02T03:00:44.881000+00:00 ecs/chatbot/18965f29277d4529a3380a1683d60bab INFO:     chat_ok request_id=8d297e33130d4820b88a4cf633a01f0e version=v1 latency_ms=5636 tool_calls=1
```

`request_id` = `8d297e33130d4820b88a4cf633a01f0e`; release = `v1`; `tool_calls` = `1`; `latency_ms` = `5636`.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `lab-admin` (`arn:aws:iam::456966189889:user/lab-admin`) thực hiện deploy CloudFormation và tương tác với ECR, ECS, Secrets Manager.
- **Danh tính runtime:** CloudFormation tạo ECS Task Execution Role để kéo image từ ECR, ghi log lên CloudWatch và đọc secret. Template này không cấu hình Task Role riêng cho ứng dụng.
- **Đường request:** Client gửi HTTP qua Internet đến public IP của ECS Fargate task; Security Group chỉ cho phép `STUDENT_CIDR` truy cập cổng 8080. Container chạy Uvicorn/FastAPI trên cổng 8080. Cấu hình này không có Load Balancer.
- **Vị trí và cách nhận key:** API key nằm trong AWS Secrets Manager tại `arn:aws:secretsmanager:ap-southeast-2:456966189889:secret:day16/day16-2a202603811/llm-api-key/openai-QaY2QW`. ECS Task Execution Role đọc secret và ECS đưa giá trị vào biến môi trường `LLM_API_KEY` của container khi task khởi động. Báo cáo không chứa giá trị key.

## Dọn tài nguyên

Sau khi lưu đủ bằng chứng, chạy với cùng lab `day16-2a202603811` và Region `ap-southeast-2`:

```bash
./aws/lab.sh destroy
aws secretsmanager delete-secret --region ap-southeast-2 --secret-id arn:aws:secretsmanager:ap-southeast-2:456966189889:secret:day16/day16-2a202603811/llm-api-key/openai-QaY2QW
```

- Kết quả `./aws/lab.sh destroy`: `cleanup_ok lab=day16-2a202603811`
- Kết quả xóa secret: `{  
 "ARN": "arn:aws:secretsmanager:",
"Name": "day16/day16-2a202603811/llm-api-key/openai",
"DeletionDate": "2027-01-01T10:24:49.906000+07:00"
}.`

## Phần tự chọn hoặc lỗi còn gặp

1. **Đường dẫn Git Bash trên Windows:** `aws.exe` không đọc được POSIX `file:///tmp/...` khi nhận đường dẫn tệp qua `file://`. Đã chuyển đường dẫn bằng `cygpath` trước khi gọi AWS CLI; lệnh đọc secret từ tệp chạy được.
2. **Chính sách AWS Organizations:** SCP chặn tạo tài nguyên ở `ap-southeast-1`. Đã chuyển sang Region được dùng cho lượt chạy này là `ap-southeast-2`.
3. **Xác thực OpenAI:** Key cũ trong Secrets Manager gây lỗi `OpenAIAuthenticationError` và HTTP 502 cho `/chat`. Đã kiểm tra key sạch với OpenAI, cập nhật Secrets Manager và dùng `--force-new-deployment` để ECS task khởi động lại, nạp key mới. Kết quả `DAY16_SMOKE` và log `chat_ok` ở trên xác nhận request thành công.
