# 09. Quản lý Thời gian thực (Realtime) (Dành cho người không chuyên)

**Chức năng:**
- Cập nhật trạng thái thiết bị và sự kiện trong nhà ngay lập tức, không cần tải lại trang.

**Cách hoạt động:**
- Khi có thay đổi (ví dụ: bật/tắt thiết bị), mọi thiết bị và ứng dụng liên quan đều nhận được thông báo ngay.
- Sử dụng công nghệ WebSocket để truyền dữ liệu nhanh chóng giữa các thiết bị và ứng dụng.

**Lợi ích:**
- Đảm bảo mọi người trong nhà đều biết trạng thái mới nhất của thiết bị.
- Tăng trải nghiệm sử dụng, không bị trễ thông tin.

**Ví dụ thực tế:**
- Khi một người bật đèn phòng khách, điện thoại của các thành viên khác cũng hiển thị trạng thái đèn đã bật ngay lập tức.