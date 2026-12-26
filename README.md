# Từ vựng IELTS Reading

Trang học 535 từ và cụm từ: 387 từ trích từ 5 bài đọc IELTS, cùng 148 cụm từ cho 2 chủ đề Writing Task 2 (Quảng cáo, Mạng xã hội). Chia theo 13 chủ đề và theo từng bài đọc.

- IPA, nghĩa tiếng Việt, câu đầy đủ trong bài và từ đồng nghĩa trong bộ từ
- 7 chế độ: danh sách từ, flashcard (Nhớ/Chưa nhớ), trộn dạng bài, trắc nghiệm, điền nghĩa Việt, điền từ Anh, nghe và gõ
- Ôn tập ngắt quãng (“Ôn hôm nay”), tự đánh dấu đã thuộc sau 3 lần đúng liên tiếp, mục tiêu mỗi ngày và chuỗi ngày học
- Sao lưu và khôi phục tiến độ bằng file hoặc mã, giao diện sáng/tối
- Cài được lên màn hình chính như một app và dùng khi không có mạng (PWA)

Trang là web tĩnh, không cần build:

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ giao diện, dữ liệu từ vựng và logic |
| `manifest.webmanifest`, `icons/` | Thông tin để cài như app |
| `sw.js` | Lưu bộ nhớ đệm để mở được khi không có mạng |

Deploy lên Vercel bằng cách import repo này (Framework Preset: **Other**, không cần Build Command).
