# 1022 TIMC (Android)

Ứng dụng hiện trường dành cho cán bộ xử lý phản ánh kiến nghị theo địa bàn.

**Tải bản 0.2.1:**
[PAKN-HienTruong-0.2.1.apk](https://github.com/PhamQuangMien/1022cron/releases/download/android-v0.2.1/PAKN-HienTruong-0.2.1.apk)

Link luôn trỏ bản mới nhất (tên tệp ổn định):
[PAKN-HienTruong.apk](https://github.com/PhamQuangMien/1022cron/releases/latest/download/PAKN-HienTruong.apk)

Yêu cầu Android 8.0 trở lên. Đăng nhập bằng tài khoản do quản trị viên cấp.

> **Lưu ý nâng cấp:** bản 0.2.x dùng khoá ký mới. Nếu đang cài bản 0.1.8, hãy
> gửi hết cập nhật đang chờ rồi gỡ app cũ trước khi cài 0.2.1. Bản 0.2.0 cài đè
> được 0.2.1.

## Tính năng

- Danh sách phản ánh theo địa bàn và lĩnh vực được phân công; sắp xếp DESC/ASC.
- Xem vị trí, người phản ánh/SĐT, nội dung, yêu cầu của giám sát.
- Cập nhật hiện trường, đính kèm ảnh có dấu ngày giờ/vị trí, hoàn tất xử lý.
- Hàng đợi ngoại tuyến: mất mạng vẫn lưu, tự gửi lại khi có kết nối.
- Tự kiểm tra bản mới trên GitHub Releases; xác minh SHA-256 và chữ ký APK
  trước khi cài.

## Cập nhật

Ứng dụng đọc release công khai mới nhất và tải asset ổn định
`PAKN-HienTruong.apk`. Mỗi release đính kèm cả tệp theo phiên bản để người dùng
tải trực tiếp và tệp ổn định cho AppUpdater.

## Quyền riêng tư

Dữ liệu phản ánh và ảnh chỉ gửi tới API nội bộ `1022.22web.org`. Token phiên
được mã hoá bằng Android Keystore; app không lưu mật khẩu và tắt Android backup.

## Phạm vi repository

Repository này chỉ công bố README và `update.json`; APK nằm trong GitHub
Releases. Mã nguồn, keystore, mật khẩu ký và tài liệu nội bộ không được công bố.
