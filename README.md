# YTB Tools

[Tải bản mới nhất — ZIP](https://github.com/hieu2705/ytb-tools/releases/latest/download/YTB-Tools.zip) · [Trang phát hành](https://github.com/hieu2705/ytb-tools/releases/latest)

## Máy đã có tool

1. Tải ZIP và giải nén vào một thư mục mới.
2. Đóng tool cũ, chạy **Update-Windows.bat** trong bản vừa giải nén.
3. Chọn thư mục tool cũ, bấm cập nhật, rồi mở lại shortcut cũ.

Bộ cập nhật sao lưu mã cũ, giữ cấu hình, cookie và video đã tải. Nếu báo thiếu môi trường, chạy Install-Windows.bat trong thư mục đã cập nhật.

## Từ bản 2.7 này trở đi

Mở menu tool → **Cập nhật bản mới từ GitHub**, hoặc chạy **Update-Online-Windows.bat**. Bộ cập nhật lấy release mới nhất, kiểm tra SHA-256 rồi áp dụng khi có phiên bản mới. Chủ kho phải đăng release mới thì máy khách mới nhận được bản mới.

Link web chỉ tải file; lần đầu người dùng phải mở file cập nhật trên máy.

## Cài mới

Cài Python 3.10+ có tkinter, giải nén ZIP, chạy Install-Windows.bat, sau đó Open-Windows.bat. Bộ cài cần Internet để lấy các phụ thuộc. macOS có script riêng nhưng chưa kiểm thử trên máy Mac thật.

## Tính năng và giới hạn

- Chế độ chỉ dán link, PO Token tự động; cookie là tùy chọn.
- 1080p, 720p, 480p, 360p và MP3; MP4 H.264/AAC, thumbnail JPG, bỏ qua video đã có.
- PO Token không đảm bảo vượt yêu cầu xác minh của YouTube; không cam kết mọi link hoặc mọi mạng tải được không đăng nhập.
- Gói phát hành không chứa cookie, token, cấu hình cá nhân hay môi trường của người phát hành.
