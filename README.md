# 1022 HIMC (Android)

Ứng dụng hiện trường nội bộ dành cho cán bộ xử lý phản ánh kiến nghị theo địa bàn.

**Tải bản 0.4.1:**
[PAKN-HienTruong-0.4.1.apk](https://github.com/PhamQuangMien/1022cron/releases/download/android-v0.4.1/PAKN-HienTruong-0.4.1.apk)

Link luôn trỏ bản mới nhất (tên tệp ổn định):
[PAKN-HienTruong.apk](https://github.com/PhamQuangMien/1022cron/releases/latest/download/PAKN-HienTruong.apk)

Yêu cầu Android 8.0 trở lên. Đăng nhập bằng tài khoản do quản trị viên cấp.

> **Lưu ý nâng cấp:** bản 0.3.0/0.3.1 cài đè được 0.4.1. Nếu đang dùng bản 0.1.8,
> hãy gửi hết cập nhật đang chờ rồi gỡ app cũ trước khi cài.

## Tính năng

- **Ghi nhớ đăng nhập** là tuỳ chọn ở màn đăng nhập. Khi bật, token được mã hoá
  bằng Android Keystore; ứng dụng không lưu mật khẩu. Bỏ tick hoặc đăng xuất sẽ
  xoá token đã lưu.
- Trang đăng nhập có mục **Cập nhật ứng dụng**: kiểm tra và tải bản mới trực
  tiếp từ GitHub, không cần kết nối máy chủ dữ liệu. Bộ cài dùng
  `PackageInstaller`, đã sửa lỗi treo ở bước “Đang cài đặt”.
- Trang chủ có thống kê Chờ xử lý / Đã hoàn tất / Chờ gửi; mục “Phản ánh cần
  được xử lý gấp” lấy phản ánh chưa có nội dung xử lý, **cũ nhất trước**.
- Danh sách phản ánh **mới nhất trước**; phản ánh đã xử lý được làm mờ, gắn nhãn
  và xếp xuống cuối. Phản ánh **đã hoàn tất** dùng một tông **xám chìm** cho toàn
  bộ nội dung.
- Bỏ sắp xếp DESC/ASC và bộ lọc trạng thái; lọc thời gian Mọi lúc / Hôm nay /
  3 ngày / 5 ngày / 7 ngày.
- **Chạm trực tiếp vào thẻ** để cập nhật: tài khoản hiện trường mở form xử lý,
  tài khoản giám sát/admin mở hộp thoại **Ý kiến của giám sát** đã được làm lại.
- Hàng đợi ngoại tuyến: mất mạng vẫn lưu, tự gửi lại khi có kết nối.
- Giao diện theo bộ màu navy–blue–aqua–ice–mint–amber.

## Quyền riêng tư

Đây là phần mềm nội bộ của đơn vị. Không lưu mật khẩu; token chỉ được lưu khi
người dùng chọn Ghi nhớ đăng nhập và được mã hoá bằng Android Keystore. Android
backup bị tắt cho ứng dụng này.

## Phạm vi kho

Kho này chỉ phát hành APK đã ký qua GitHub Releases và tệp `update.json`.
Mã nguồn và khoá ký không được công bố tại đây.
