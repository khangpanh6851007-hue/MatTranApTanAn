# Mặt Trận Tổ Quốc Ấp Tân An - Tân Thành Bình

Website thông tin điện tử của Ban Công Tác Mặt Trận Ấp Tân An, Xã Tân Thành Bình, Tỉnh Vĩnh Long.

## Nội dung

- Trang chủ, giới thiệu, tin tức và liên hệ.
- Quản lý, tìm kiếm, lọc và lưu bài viết.
- Sao lưu và khôi phục dữ liệu bài viết trên trình duyệt.
- Khu vực quản trị và các tiện ích cộng đồng ở chế độ cục bộ.
- Gói 100 bài viết dự thảo theo lịch từ **30/11/2026 đến 31/12/2027**. Nội dung cần được kiểm tra và phê duyệt trước khi công bố chính thức.

## Triển khai GitHub Pages

1. Đưa `index.html` vào thư mục gốc của repository. Dùng file website đã cập nhật làm `index.html`.
2. Đưa workflow `deploy.yml` vào đúng đường dẫn `.github/workflows/deploy.yml`.
3. Push các thay đổi lên nhánh `main`.
4. Trong GitHub, mở **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai nếu được yêu cầu.
5. Mỗi lần push lên `main`, workflow sẽ tự động triển khai website lên GitHub Pages.

## Lưu ý vận hành và bảo mật

Phiên bản HTML hiện tại lưu một số dữ liệu bằng LocalStorage trên trình duyệt đang sử dụng; dữ liệu này không tự đồng bộ giữa người dùng hoặc thiết bị. Workflow chỉ triển khai website tĩnh, không tạo máy chủ, cơ sở dữ liệu hay xác thực quản trị. Không đưa khóa bí mật hoặc dữ liệu cá nhân nhạy cảm vào mã nguồn công khai. Muốn vận hành nhiều người dùng cần bổ sung backend, xác thực và quy tắc phân quyền phía máy chủ.
