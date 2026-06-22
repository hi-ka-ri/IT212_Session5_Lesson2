# Nội dung Prompt sau khi tối ưu

Hãy đóng vai trò là một Solution Architect và Senior Java Developer có kinh nghiệm thiết kế hệ thống phân tán quy mô lớn.

## Bối cảnh

Tôi đang xây dựng một Notification Service bằng Spring Boot để gửi Email và SMS cho khoảng 1.000.000 người dùng khi có chương trình khuyến mãi.

Nếu gửi đồng bộ (Synchronous) ngay trong luồng xử lý API, hệ thống có nguy cơ:

* Timeout request.
* Nghẽn Thread Pool.
* Giảm hiệu năng toàn hệ thống.
* Tăng tỷ lệ lỗi khi tải cao.

Tôi muốn thiết kế kiến trúc gửi thông báo bất đồng bộ (Asynchronous Processing).

## Yêu cầu

### Multiple Options

Hãy đề xuất ít nhất 3 phương án kiến trúc khác nhau, ví dụ:

1. Spring Boot @Async + Thread Pool.
2. Message Queue (RabbitMQ hoặc ActiveMQ).
3. Apache Kafka + Consumer Group.

Có thể đề xuất thêm các phương án khác nếu phù hợp.

### Trade-offs Analysis

Lập bảng so sánh chi tiết giữa các phương án theo các tiêu chí:

* Độ phức tạp triển khai.
* Khả năng mở rộng (Scalability).
* Độ tin cậy (Reliability).
* Khả năng Retry.
* Khả năng xử lý 1 triệu thông báo.
* Chi phí vận hành.
* Độ phù hợp với hệ thống doanh nghiệp.

### What-if Scenario Analysis

Phân tích các tình huống giả định sau:

1. Nếu lượng người nhận tăng từ 1 triệu lên 10 triệu người.
2. Nếu RabbitMQ bị ngừng hoạt động 15 phút.
3. Nếu Email Provider trả về lỗi 429 (Rate Limit Exceeded).
4. Nếu một Consumer bị crash khi đang xử lý dữ liệu.
5. Nếu hệ thống cần gửi thông báo theo thời gian thực dưới 5 giây.

Đối với mỗi tình huống:

* Phân tích rủi ro.
* Tác động tới hệ thống.
* Đề xuất giải pháp khắc phục.

## Ràng buộc

* Sử dụng Java 17 và Spring Boot 3.
* Ưu tiên kiến trúc Microservices.
* Hệ thống phải chịu tải tối thiểu 1 triệu thông báo.
* Không viết code ngay.
* Phân tích kiến trúc trước.
* Sau khi kết luận mới đề xuất mã nguồn minh họa nếu cần.

## Định dạng đầu ra

1. Mô tả từng phương án.
2. Bảng Trade-offs so sánh.
3. Phân tích What-if Scenarios.
4. Đề xuất phương án tối ưu nhất và giải thích lý do.
5. Sơ đồ kiến trúc dạng văn bản hoặc mã nguồn minh họa.
