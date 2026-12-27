# cef-build

Dựng [CEF](https://github.com/chromiumembedded/cef) từ mã nguồn, có bộ giải mã H.264 và AAC mà bản chính thức bỏ đi. Khác biệt duy nhất về tính năng là hai cờ `proprietary_codecs=true ffmpeg_branding=Chrome`.

- Mã nguồn lấy thẳng từ CEF và Chromium, không vá thêm gì.
- Phiên bản nằm trong tệp `CEF_VERSION`.
- Chạy trên máy của GitHub: Actions → Build CEF → Run workflow. Mất khoảng một ngày, chia thành nhiều chặng dưới 6 giờ.
- Dựng được cho Windows (`windows64`) và Linux (`linux64`), chọn ở ô `platform`.
- Kết quả là tệp tạm `cef-<platform>`, tự hết hạn sau 1 ngày, kèm SHA-256 và các cờ đã dùng.
- Nếu một lượt bị dở, chạy lại với `resume_run` và `resume_part` để làm tiếp.

H.264 và AAC có bằng sáng chế ở nhiều nước. Kho này phục vụ mục đích cá nhân và không phát hành bản dựng.

Các script được chỉnh từ [BoCEFwPC](https://github.com/KodeinKoders/BoCEFwPC) và những dự án ghi trong `LICENSE` (MIT).
