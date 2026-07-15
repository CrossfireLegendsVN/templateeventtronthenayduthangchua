# Trốn Cỡ Này Đủ Thắng Chưa? 🎮

Mini-web tạo ảnh "thẻ nhân vật" vui cho sự kiện **Trốn Cỡ Này Đủ Thắng Chưa?** của **Crossfire: Legends**. Người chơi nhập tên/UID ingame, chọn (hoặc tải lên) ảnh đại diện, chọn đồ vật muốn "hóa thân" để trốn, viết bí quyết trốn + châm ngôn, sau đó bấm **Tạo ảnh** để xuất ra một tấm ảnh PNG có thể tải về hoặc chia sẻ thẳng lên nhóm Facebook.

Toàn bộ trang là **1 file HTML tĩnh, không cần server/backend** — chạy hoàn toàn trên trình duyệt (dùng [html2canvas](https://html2canvas.hertzen.com/) để chụp thẻ nhân vật thành ảnh), nên rất hợp để host miễn phí bằng GitHub Pages.

## Tính năng

- Nhập tên & UID ingame (giới hạn ký tự, validate trước khi tạo ảnh)
- Chọn ảnh đại diện: tải ảnh lên (kéo/zoom/crop) hoặc chọn từ bộ avatar dựng sẵn (nam/nữ)
- Chọn 1 trong nhiều đồ vật để "hóa thân trốn"
- Viết bí quyết trốn (tối đa 100 ký tự) và châm ngôn (chọn mẫu có sẵn hoặc tự nhập)
- Xem trước thẻ nhân vật theo thời gian thực
- Xuất ảnh PNG chất lượng cao (html2canvas), hỗ trợ tải về trên cả máy tính và điện thoại (Web Share API trên mobile)
- Nút chia sẻ thẳng tới nhóm Facebook

## Chạy thử ở máy local

Không cần cài đặt gì, chỉ cần mở trực tiếp file:

```bash
open index.html   # macOS
# hoặc
start index.html  # Windows
```

Hoặc chạy một server tĩnh đơn giản (khuyến khích, để tránh vài trình duyệt chặn `file://`):

```bash
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

## Deploy lên GitHub Pages

1. Tạo repo mới trên GitHub, đẩy (push) file `index.html` này lên nhánh `main`.
2. Vào **Settings → Pages** của repo.
3. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**.
4. Chọn **Branch: main**, thư mục **/ (root)**, rồi bấm **Save**.
5. Sau khoảng 1–2 phút, trang sẽ có địa chỉ dạng:
   `https://<ten-tai-khoan>.github.io/<ten-repo>/`

## Cấu trúc repo

```
.
├── index.html   # Toàn bộ trang (HTML + CSS + JS trong 1 file)
└── README.md
```

## Công nghệ sử dụng

- HTML/CSS/JavaScript thuần (vanilla), không cần build step
- [html2canvas](https://html2canvas.hertzen.com/) (tải qua CDN) để xuất thẻ nhân vật ra ảnh PNG
- Google Fonts: *Baloo 2*, *Be Vietnam Pro*

## Ghi chú

- Trang không lưu trữ dữ liệu người dùng lên server nào — mọi thao tác (ảnh tải lên, ảnh xuất ra) đều xử lý ngay trên trình duyệt của người chơi.
- Vì phụ thuộc CDN font Google và html2canvas, cần có kết nối internet khi sử dụng.
