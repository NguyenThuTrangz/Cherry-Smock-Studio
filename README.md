# Cherry Smock Studio

App tạo ảnh đăng bài theo nhận diện **Cherry Smock Factory**: tải ảnh lên, chọn mẫu (hoặc bấm 🎲), chỉnh, **thay vải giữ nếp gấp**, rồi tải ảnh về. Dấu Cherry Smock luôn có trên ảnh. Mọi xử lý chạy ngay trên máy: không AI, không gửi ảnh đi đâu.

Link web: https://nguyenthutrangz.github.io/Cherry-Smock-Studio/ (sau khi bật GitHub Pages). Một file duy nhất: `dist/Cherry-Studio.html`, mở bằng Chrome, Edge hay Safari, không cần cài.

Lõi xử lý ảnh dùng chung với KE Studio (gốc từ tab Ảnh của Vietlink-App). Nhận diện (logo, màu, chữ, bố cục, câu chữ) là của Cherry Smock, ghi nguồn ở [BRAND.md](BRAND.md).

## Dùng

1. **Chọn ảnh**: JPG, PNG hoặc HEIC, tối đa 12 ảnh.
2. **Chọn mẫu**:
   - **✨ Khám phá** (vô tận): 27 bố cục × hình cắt ảnh × 12 kiểu chữ × 12 hoạ tiết × 16 bảng màu × 5 font, theo 9 mùa (Hằng ngày, Valentine, St. Patrick, Easter, Rửa tội, Mother's Day, Mùa hè, Halloween, Giáng sinh). Có hoạ tiết quả cherry.
   - **Kiểu Cherry**: bản phác 2D (để trọn, huy hiệu góc), ma-nơ-canh (chữ ký mờ), người mẫu, bảng thiết kế (2 ô mẫu vải), cặp "DESIGN 01", khung chữ trắng, vỏ sò, nền rắc cherry.
   - Các nhóm mẫu cố định khác.
3. **Chỉnh**: chữ, cắt/xoay/lật, **🧵 Thay vải**, che mặt bé, kiểu dấu (huy hiệu / chữ ký mờ / chữ ký nhỏ), số WhatsApp (mỗi người tự nhập, app nhớ và giữ khi đổi mẫu), màu và ánh sáng.
4. **Tải ảnh này**: JPG 1920 px.

## Thay vải giữ nếp gấp

Dùng để ra ảnh minh hoạ một mẫu vải / màu mới trên **chính bộ đồ có sẵn** (ma-nơ-canh, em bé, ảnh bày phẳng), giống lớp phủ green screen.

1. Trong trình chỉnh, bấm **🧵 Thay vải (giữ nếp gấp)**.
2. **Chọn vùng bộ đồ**:
   - **Đũa thần**: bấm lên vải cũ, có thể bấm nhiều chỗ.
   - **Cọ**: tô thêm hoặc bớt vùng.
   - **Độ nhạy**: vải nhạt trên nền trắng thì để thấp (5–10).
   - Bỏ khỏi vùng chọn những chỗ muốn giữ: mảng smock, cổ, nơ, da, ma-nơ-canh.
3. **Chọn vải mới**: ảnh mẫu vải phẳng, chụp thẳng (hoặc lấy từ một ảnh đã tải lên), hoặc chọn một màu. Chỉnh cỡ, góc xoay và vị trí hoạ tiết.
4. **Chỉnh độ giữ nếp**: độ đậm nếp, độ cong hoạ tiết theo nếp, độ bóng. Xong bấm **Áp dụng vào ảnh**. Ảnh mới thay vào danh sách ảnh; nút *Trả về ảnh gốc* hoàn tác.

Cách hoạt động: nếp gấp, bóng đổ, chỗ lồi lõm lấy thẳng từ ảnh gốc (tỉ lệ độ sáng từng điểm so với trung bình vùng), nhân lên vải mới, và hoạ tiết bị đẩy lệch theo độ dốc sáng tối nên uốn theo nếp. Vải gốc nhạt (trắng, hồng phấn) có nếp rất nhẹ thì app tự khuếch đại.

Giới hạn: **không đổi được dáng bộ đồ**. Cổ, tay, độ dài, vị trí đường smock giữ như ảnh gốc. Đổi sang một thiết kế khác hẳn cần công cụ AI (chưa làm). Ảnh thay vải là **ảnh minh hoạ**, phải kiểm trước khi đăng.

## Sửa và đóng gói

```bash
py build.py
```

Lệnh này ghép `src/index.html`, `src/studio.js`, `src/gen.js`, `src/fabric.js`, logo và biểu tượng thành `dist/Cherry-Studio.html` và `index.html` (bản cho GitHub Pages), chỉ dùng Python có sẵn.

| Tệp | Vai trò |
|---|---|
| `BRAND.md` | Logo, màu, font, bố cục, câu chữ của Cherry Smock và nguồn |
| `src/studio.js` | Xử lý ảnh, mẫu cố định (gồm Kiểu Cherry), dấu Cherry Smock, giao diện |
| `src/gen.js` | Bộ sinh mẫu theo mùa |
| `src/fabric.js` | Thay vải giữ nếp gấp (đũa thần, cọ, phủ vải) |
| `assets/` | Logo, biểu tượng app |

## Phím tắt

Bấm **⌨ Phím tắt** trong trình chỉnh (hoặc F1, `?`) để xem bảng đầy đủ. Trên Mac dùng ⌘ thay cho Ctrl.

| Phím | Việc |
|---|---|
| Ctrl+Z / Ctrl+Y (Ctrl+Shift+Z) | Hoàn tác / làm lại (đổi mẫu, chữ, màu, cắt ảnh, thay vải…) |
| Ctrl+S | Tải ngay ảnh đang chỉnh (JPG 1920 px) |
| Ctrl+C | Chép ảnh đang chỉnh, dán thẳng vào Zalo, Messenger, Word |
| Ctrl+X | Cắt ảnh gốc đang chọn khỏi danh sách (đã chép sẵn) |
| Ctrl+V | Dán ảnh vừa chép / ảnh chụp màn hình vào danh sách |
| Ctrl+O | Chọn ảnh từ máy |
| Mũi tên, + / − | Dời ảnh (Shift: nhanh), phóng to / thu nhỏ |
| R · Delete · Esc | Mẫu ngẫu nhiên · bỏ miếng che mặt cuối · quay lại / đóng |
| Trong Thay vải | Ctrl+Z/Y vùng chọn, Ctrl+A chọn hết, W đũa thần, B cọ, Ctrl+V dán ảnh vải, Ctrl+Enter áp dụng, Esc huỷ |

Đang gõ trong ô chữ thì Ctrl+Z/X/C/V là của ô chữ.
