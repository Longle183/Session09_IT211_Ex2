# Phân tích phân loại Log Levels

- INFO:
    - Dùng cho các hành động xử lý thành công bình thường của hệ thống.
    - Ví dụ: Áp dụng mã giảm giá thành công cho người dùng.

- WARN:
    - Dùng cho các lỗi nghiệp vụ do người dùng hoặc dữ liệu đầu vào gây ra.
    - Hệ thống vẫn hoạt động bình thường, không bị crash.
    - Ví dụ: Người dùng nhập mã hết hạn hoặc mã không hợp lệ.

- ERROR:
    - Dùng cho lỗi nghiêm trọng của hệ thống.
    - Thường liên quan tới Database, API, NullPointerException, mất kết nối...
    - Cần Dev kiểm tra và sửa gấp.