# MTTQ Ấp Tân An — ULTRA MEGA V3 (2026)

## Tệp chính
- `index_ultra_mega_v3_2026.html`: website HTML một tệp, kế thừa giao diện và tính năng V1/V2, bổ sung không gian quản trị V3.

## Tính năng V3 hiện có
- Bảng điều khiển thống kê bài viết, lịch hoạt động, danh mục và bài viết đã lưu.
- Quản lý bài viết tại trình duyệt: thêm, sửa, xóa.
- Quản lý lịch hoạt động: thêm và xóa.
- Báo cáo số lượng bài viết theo danh mục.
- Xuất danh sách bài viết dạng CSV.
- Lưu địa chỉ API HTTPS để chuẩn bị kết nối backend.
- Giữ lại tìm kiếm, lọc, giao diện sáng/tối, lưu tin, sao lưu/khôi phục JSON từ V1/V2.

## Quan trọng: trạng thái trực tuyến
Bản V3 hiện là **front-end chạy cục bộ**, chưa phải hệ thống đa người dùng trực tuyến. Các thay đổi bài viết/lịch đang lưu trong `localStorage` của trình duyệt. Trường địa chỉ API chỉ lưu cấu hình; chưa gọi API hoặc đồng bộ dữ liệu.

Để vận hành trực tuyến thật, cần triển khai backend riêng:
1. API HTTPS (ví dụ Node.js/Express, hoặc dịch vụ backend được tổ chức phê duyệt).
2. Cơ sở dữ liệu (ví dụ PostgreSQL hoặc Firestore).
3. Xác thực quản trị viên, phân quyền theo vai trò và kiểm tra quyền ở máy chủ.
4. Lưu trữ ảnh/video có kiểm soát quyền.
5. Nhật ký hoạt động, giới hạn tần suất, chống CSRF/XSS, kiểm tra đầu vào.
6. Sao lưu tự động, quy trình khôi phục và giám sát.

**Không dùng khóa quản trị viết cứng trong HTML để bảo vệ dữ liệu thật.** Mọi bí mật phải đặt phía máy chủ/biến môi trường. Không đưa thông tin cá nhân nhạy cảm của người dân vào bản demo cục bộ.

## Triển khai GitHub Pages
1. Đổi tên tệp thành `index.html` trong bản phát hành hoặc đặt tệp này làm trang chủ.
2. Đưa tệp vào repository GitHub.
3. Mở **Settings → Pages**, chọn nhánh và thư mục phát hành.
4. Lưu và chờ GitHub Pages triển khai.
5. Nếu cần dữ liệu trực tuyến, triển khai backend riêng và cấu hình CORS, HTTPS, xác thực trước khi kết nối.

## Dữ liệu cũ
Bài viết cũ được đọc từ khóa LocalStorage `mttq_tanan_articles`. Trước khi thay đổi thiết bị hoặc trình duyệt, hãy dùng chức năng sao lưu JSON của V2 để lưu bản dự phòng.
