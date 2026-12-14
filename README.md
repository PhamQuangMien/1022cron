# 1022 TIMC (Android)

Ứng dụng hiện trường nội bộ dành cho cán bộ xử lý phản ánh kiến nghị theo địa bàn.

**Tải bản 0.2.2:**
[PAKN-HienTruong-0.2.2.apk](https://github.com/PhamQuangMien/1022cron/releases/download/android-v0.2.2/PAKN-HienTruong-0.2.2.apk)

Link luôn trỏ bản mới nhất (tên tệp ổn định):
[PAKN-HienTruong.apk](https://github.com/PhamQuangMien/1022cron/releases/latest/download/PAKN-HienTruong.apk)

Yêu cầu Android 8.0 trở lên. Đăng nhập bằng tài khoản do quản trị viên cấp.

> **Lưu ý nâng cấp:** bản 0.2.x dùng khoá ký mới. Nếu đang cài bản 0.1.8, hãy
> gửi hết cập nhật đang chờ rồi gỡ app cũ trước khi cài 0.2.2. Bản 0.2.0/0.2.1
> cài đè được 0.2.2.

## Tính năng

- Danh sách phản ánh theo địa bàn và lĩnh vực được phân công; sắp xếp DESC/ASC.
- Mỗi thẻ là một form đầy đủ: vị trí, người phản ánh/SĐT, nội dung, ý kiến giám
  sát và thông tin xử lý; chưa có dữ liệu thì ghi “Chưa có nội dung.”
- Cập nhật hiện trường, đính kèm ảnh có dấu ngày giờ/vị trí, hoàn tất xử lý.
- Hàng đợi ngoại tuyến: mất mạng vẫn lưu, tự gửi lại khi có kết nối.
- Giao diện theo bộ màu mobile navy–blue–aqua–ice–mint–amber.

## Quyền riêng tư

Đây là **phần mềm nội bộ** của đơn vị, không chia sẻ cho bên ngoài. Dữ liệu phản
ánh và ảnh chỉ gửi tới API nội bộ `1022.22web.org`. Token phiên được mã hoá bằng
Android Keystore; app không lưu mật khẩu và tắt Android backup. Mã nguồn và khoá
ký không được công bố.
