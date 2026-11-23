# Website Ban Công Tác Mặt Trận Ấp Tân An

**Gói hiện tại:** V5 ULTRA SUPER (website tĩnh/PWA, có các công cụ quản trị chạy cục bộ).  
**Mục tiêu nâng cấp tiếp theo:** V6 kết nối Firebase để có xác thực OTP, phân quyền máy chủ, duyệt bài nhiều cấp và đồng bộ thời gian thực.

> **Quan trọng:** Gói này chưa phải hệ thống quản trị production. Đăng nhập/vai trò trong giao diện V5 chỉ là mô phỏng cục bộ; dữ liệu LocalStorage không phải kho dữ liệu an toàn. Ô cấu hình Firebase trong giao diện không tự tạo kết nối Firebase. Không dùng bản demo để lưu hồ sơ cá nhân nhạy cảm hoặc vận hành quy trình chính thức.

## 1. Cấu trúc thư mục

```text
.
├── index.html
├── manifest.webmanifest
├── sw.js
├── icon-192.png
├── icon-512.png
├── firestore.rules
├── storage.rules
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## 2. Chạy thử trên máy

Có thể mở `index.html` trực tiếp để xem giao diện. Để kiểm tra PWA/service worker, chạy qua máy chủ localhost hoặc HTTPS; service worker không hoạt động đầy đủ khi mở bằng `file://`.

Ví dụ với Python:

```bash
python -m http.server 8080
```

Sau đó mở `http://localhost:8080`.

## 3. Đưa website lên GitHub Pages

1. Tạo repository GitHub và tải toàn bộ nội dung thư mục này lên nhánh `main`.
2. Vào **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
3. Đảm bảo workflow `.github/workflows/deploy.yml` đã có trong repository.
4. Push commit lên `main`, hoặc chạy workflow thủ công tại **Actions → Deploy to GitHub Pages → Run workflow**.
5. Sau khi workflow thành công, mở URL GitHub Pages được hiển thị trong phần **Settings → Pages**.

Workflow triển khai website tĩnh; nó không triển khai Cloud Functions, Firebase Rules hay cấu hình Firebase Hosting.

## 4. Chuẩn bị Firebase cho phiên bản V6

Để hiện thực hóa các chức năng thật, cần tạo Firebase project thuộc đơn vị và cấu hình tối thiểu:

- **Firebase Authentication:** bật phương thức đăng nhập phù hợp. Nếu dùng SMS OTP, cấu hình quốc gia được phép, hạn mức, chống lạm dụng và tên miền được ủy quyền. Có thể cần reCAPTCHA và xác minh số điện thoại.
- **Cloud Firestore:** lưu bài viết, trạng thái duyệt, hồ sơ hoạt động, lịch công tác, phản ánh, thông báo và nhật ký.
- **Cloud Storage:** lưu ảnh/video/tài liệu; giới hạn loại tệp, kích thước và quyền truy cập.
- **Cloud Functions hoặc máy chủ tin cậy:** thực thi cấp quyền, quy trình duyệt nhiều cấp, gửi thông báo và tác vụ sao lưu. Không tin role do trình duyệt gửi lên.
- **Firebase App Check:** giảm truy cập trái phép từ ứng dụng không hợp lệ.
- **Backup:** lập lịch xuất Firestore/Storage và kiểm tra định kỳ khả năng khôi phục.

### Nguyên tắc bảo mật bắt buộc

- Không đưa service account private key, mật khẩu, token quản trị hoặc bí mật máy chủ vào `index.html`, GitHub repository hay biến môi trường build phía client.
- Firebase web config không phải mật khẩu, nhưng vẫn phải khóa quyền bằng Security Rules, App Check và giới hạn API key theo dịch vụ/tên miền khi phù hợp.
- Cấp role bằng Firebase Admin SDK/Custom Claims ở môi trường tin cậy; người dùng không được tự nâng quyền.
- Mỗi cấp duyệt phải được kiểm tra tại máy chủ/Cloud Functions, ghi người duyệt, thời điểm, quyết định và lý do.
- Chỉ công khai thông báo đã được duyệt; không công khai phản ánh hoặc hồ sơ có dữ liệu cá nhân.
- Kiểm thử Rules bằng Firebase Emulator trước khi triển khai production.

Các file `firestore.rules` và `storage.rules` đi kèm là **mẫu khởi đầu**, cần rà soát theo schema và chính sách thực tế trước khi deploy. Không coi chúng là chứng nhận bảo mật.

## 5. Các chức năng V6 cần hoàn thiện phía máy chủ

| Chức năng | Thành phần đề xuất |
|---|---|
| Tài khoản quản trị + OTP | Firebase Authentication, MFA/phone OTP và chính sách tài khoản |
| Quản lý tài khoản/phân quyền | Custom Claims, Admin SDK, Cloud Functions |
| Duyệt bài nhiều cấp | Firestore workflow + kiểm tra quyền phía máy chủ + audit log |
| Đồng bộ thời gian thực | Firestore listeners với Security Rules |
| Thông báo người dân | FCM/Web Push, chỉ gửi nội dung được duyệt |
| Hồ sơ hoạt động | Firestore + Storage, phân quyền theo hồ sơ |
| Dashboard nâng cao | Aggregation/summary được tính ở backend |
| Sao lưu tự động | Scheduled Cloud Functions/Cloud Scheduler và chính sách retention |
| Tối ưu hiệu năng | Tối ưu ảnh, lazy loading, cache, phân trang và đo Core Web Vitals |

## 6. Triển khai Firebase (khi đã có cấu hình V6)

Sau khi có `firebase.json`, cấu hình project và các Cloud Functions đã được kiểm thử, có thể triển khai bằng Firebase CLI từ môi trường quản trị tin cậy:

```bash
npm install -g firebase-tools
firebase login
firebase use <YOUR_FIREBASE_PROJECT_ID>
firebase deploy
```

Không chạy lệnh deploy với project ID chưa xác minh. Không đưa thông tin đăng nhập hoặc service account vào commit.

## 7. Kiểm tra trước khi vận hành chính thức

- [ ] Xác thực OTP và khôi phục tài khoản đã được kiểm thử.
- [ ] Role được cấp phía máy chủ; thử nghiệm truy cập trái phép đều bị từ chối.
- [ ] Các cấp duyệt có kiểm soát xung đột và lưu audit log.
- [ ] Firestore/Storage Rules được kiểm thử bằng Emulator.
- [ ] Dữ liệu cá nhân được phân loại, giới hạn truy cập và có thời hạn lưu trữ.
- [ ] Sao lưu tự động và khôi phục thử thành công.
- [ ] HTTPS, tên miền, App Check, cảnh báo chi phí và giám sát lỗi đã cấu hình.
- [ ] Có quy trình quản lý sự cố và thu hồi tài khoản quản trị.

---

**Năm cấu hình:** 2026  
**Ghi chú:** GitHub Pages chỉ phục vụ website tĩnh. Các chức năng xác thực thật, OTP, dữ liệu realtime, thông báo, phân quyền và backup cần backend Firebase được cấu hình và kiểm thử riêng.
