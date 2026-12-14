# 1022 TIMC (Android)

Ứng dụng hiện trường dành cho cán bộ xử lý phản ánh kiến nghị theo địa bàn.

**Tải bản mới nhất:**
[PAKN-HienTruong.apk](https://github.com/PhamQuangMien/1022cron/releases/latest/download/PAKN-HienTruong.apk)

Yêu cầu Android 8.0 trở lên. Đăng nhập bằng tài khoản do quản trị viên cấp.

> **Lưu ý nâng cấp:** bản 0.2.0 dùng khoá ký mới. Nếu đang cài bản 0.1.8, hãy
> gỡ app cũ trước khi cài 0.2.0. Nháp và cập nhật chưa gửi trên máy có thể mất,
> nên gửi hết hàng đợi trước khi gỡ.

## Tính năng

- Danh sách phản ánh theo địa bàn và lĩnh vực được phân công.
- Xem vị trí, người phản ánh/SĐT, nội dung, yêu cầu của giám sát.
- Cập nhật hiện trường, đính kèm ảnh có dấu ngày giờ/vị trí, hoàn tất xử lý.
- Hàng đợi ngoại tuyến: mất mạng vẫn lưu, tự gửi lại khi có kết nối.
- Tự kiểm tra bản mới trên GitHub Releases; xác minh SHA-256 và chữ ký APK
  trước khi cài.

## Cập nhật

Ứng dụng đọc release công khai mới nhất và tải đúng tệp `PAKN-HienTruong.apk`.
Nếu chưa bật “Cài đặt từ nguồn không xác định”, app mở trang cài đặt tương ứng.

## Quyền riêng tư

Dữ liệu phản ánh và ảnh chỉ gửi tới API nội bộ `1022.22web.org`. Token phiên
được mã hoá bằng Android Keystore; app không lưu mật khẩu và tắt Android backup.

## Phạm vi repository

Repository này chỉ công bố README và `update.json`; APK nằm trong GitHub
Releases. Mã nguồn, keystore, mật khẩu ký và tài liệu nội bộ không được công bố.
