# Hướng dẫn xây dựng GitHub profile

Repository này chứa nội dung giới thiệu cá nhân trong `README.md`. Đây là Markdown thuần, nên không cần cài dependency hay chạy lệnh build.

## Chỉnh sửa và xem trước

1. Mở `README.md` và cập nhật giới thiệu, công nghệ, dự án và liên kết.
2. Dùng chức năng Markdown Preview trong VS Code (`Ctrl+Shift+V` hoặc `Cmd+Shift+V` trên macOS), hoặc xem trực tiếp trên GitHub sau khi push.
3. Kiểm tra các liên kết và hình badge trước khi xuất bản.

## Đưa nội dung lên GitHub

```bash
git add README.md BUILD_PROFILE.md
git commit -m "Add GitHub profile README and setup guide"
git push -u origin main
```

Để `README.md` xuất hiện ngay trên trang cá nhân `github.com/NhatTran2608`, GitHub yêu cầu một repository **public** có tên chính xác `NhatTran2608` trong tài khoản `NhatTran2608`, với `README.md` ở thư mục gốc. Repository `me` chỉ hiển thị README trên trang của chính repository đó. Có thể sao chép nội dung `README.md` sang repository profile khi muốn hiển thị trên trang cá nhân.
