# Website ôn tập Quản trị học đại cương - Đề 3

## Dữ liệu
- 50 câu trắc nghiệm, từ Câu 5 đến Câu 54, trích từ PDF người dùng cung cấp.
- Đáp án được đối chiếu giữa lựa chọn được đánh dấu ngay trong câu hỏi và bảng tra nhanh đáp án cuối tài liệu.
- Phần giải thích do ChatGPT biên soạn để hỗ trợ học; không phải nguyên văn trong PDF.

## Chạy trên máy tính
1. Giải nén toàn bộ thư mục.
2. Mở thư mục bằng VS Code.
3. Cài extension Live Server (nếu chưa có).
4. Nhấn chuột phải `index.html` -> Open with Live Server.

Không nên mở `index.html` bằng cách nhấp đúp vì trình duyệt có thể chặn việc đọc `questions.json`.

## Đưa lên GitHub Pages
1. Tạo một repository GitHub Public.
2. Upload tất cả file bên trong thư mục này lên thư mục gốc của repository (đặc biệt `index.html`, `app.js`, `style.css`, `questions.json`, `manifest.json`, `sw.js`).
3. Vào Settings -> Pages.
4. Build and deployment: Source = Deploy from a branch; Branch = `main`; Folder = `/ (root)`; Save.
5. Chờ GitHub Pages deploy rồi mở đường dẫn được hiển thị.
6. Trên điện thoại, mở đường dẫn bằng trình duyệt. Có thể Add to Home Screen.

## Chức năng
- Luyện tập: trộn thứ tự câu và phương án; chọn xong hiện đúng/sai, đáp án đúng và giải thích.
- Thi thử: 50 câu, 53 phút; kết quả được lưu vào lịch sử tiến độ trên thiết bị.
- Ôn câu sai, ngân hàng câu hỏi có tìm kiếm.
- Tự lưu phiên luyện tập: câu hiện tại, câu đã trả lời, thứ tự câu và thứ tự đáp án. Khi quay lại có thể tiếp tục.
- Lưu bằng localStorage trên từng trình duyệt/thiết bị; dữ liệu không tự đồng bộ giữa điện thoại và máy tính.
- Service worker hỗ trợ cache để dùng lại khi đã truy cập online lần đầu.

## Ghi chú
- Đề PDF đánh số từ Câu 5 đến Câu 54 (50 câu). Website giữ nguyên số câu gốc.
- Thời gian thi thử 53 phút được đặt theo cấu hình của website; tài liệu PDF không nêu thời gian thi.
