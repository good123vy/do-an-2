# English Center Management System

Frontend quản lý trung tâm Anh ngữ bằng tiếng Việt, dùng Tabler UI, Bootstrap 5, Chart.js và JavaScript thuần. Giao diện responsive cho desktop và điện thoại.

## Chạy website

**Cách nhanh:** mở `index.html` trong trình duyệt (cần có kết nối Internet để tải Tabler, Bootstrap, biểu tượng và biểu đồ từ CDN).

**Khuyến nghị:** mở thư mục bằng VS Code, chạy Live Server; hoặc dùng terminal tại thư mục dự án:

```bash
python -m http.server 8000
```

Sau đó mở <http://localhost:8000>.

## Trang chức năng

Dashboard, học viên, giáo viên, khóa học, lớp học, phòng học, lịch học, đăng ký học, học phí, điểm danh, kết quả học tập, báo cáo và tài khoản.

Các bảng có tìm kiếm, lọc, phân trang, xem chi tiết, thêm, sửa và xóa xác nhận. Dữ liệu demo được lưu vào `localStorage` của trình duyệt và vẫn giữ sau khi tải lại trang. Đây là frontend demo; chưa có backend, xác thực thực tế hoặc đồng bộ dữ liệu giữa các thiết bị.

## Lưu ý

- Nút xuất dữ liệu trong các trang quản lý tải CSV có mã hóa UTF-8.
- Dữ liệu mẫu có thể được xóa khỏi trình duyệt bằng cách xóa dữ liệu trang web/localStorage.
- Để kết nối backend và phân quyền đăng nhập thật, cần bổ sung API và cơ sở dữ liệu ở giai đoạn tiếp theo.
