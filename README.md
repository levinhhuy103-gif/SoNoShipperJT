# Sổ Nợ Shipper J&T

Ứng dụng Android quản lý khoản nợ/COD, ghi nhận thu tiền, hoàn tiền, tìm kiếm, báo cáo và sao lưu dữ liệu.

## Build APK trên GitHub
1. Tạo repository GitHub mới hoặc dùng repository hiện tại.
2. Giải nén ZIP này và tải **toàn bộ nội dung bên trong** lên thư mục gốc repository (giữ nguyên cấu trúc thư mục).
3. Mở tab **Actions**. Workflow `Build Android APK` tự chạy sau khi push; có thể chọn **Run workflow** để chạy thủ công.
4. Khi chạy thành công, mở lần chạy đó và tải artifact `SoNoShipperJT-debug`.
5. Giải nén artifact để lấy `app-debug.apk`, sau đó cài trên Android.

## Lưu ý dữ liệu
- Dữ liệu lưu cục bộ trên điện thoại bằng WebView local storage.
- Nên dùng chức năng Sao lưu định kỳ và lưu file JSON ở nơi an toàn.
- Gỡ ứng dụng hoặc xóa dữ liệu ứng dụng có thể làm mất dữ liệu chưa sao lưu.
- APK debug dùng để cài thử; đây chưa phải bản phát hành ký số để đưa lên Google Play.
