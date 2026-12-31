# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:** Trần Mạnh Hoa
- **Lớp:** CNTT1
- **Link repository:** https://github.com/accountstool/HN-KS26-CNTT1_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/e84523a6-55db-417a-9a24-5f930481aaa1

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 3–4) | Ở mọi bề rộng: ảnh luôn cao 300px nên không giữ tỉ lệ. Ví dụ ở 390px, ảnh trong thẻ rộng khoảng 139px nhưng cao 300px, bị kéo dài theo chiều dọc; ở 1280px, banner bị ép dẹt (cao 300px thay vì khoảng 392px). Ngoài ra `width: 100%` còn phóng to ảnh nhỏ hơn khung chứa. | `img { max-width: 100%; height: auto; }` |
| 2 | `.card { flex-basis: 25%; }` trong `@media (min-width: 1024px)` (dòng 14) | Từ 1024px: 4 × 25% = 100%, cộng thêm 3 khoảng `gap` 1rem (48px) thì vượt quá khung chứa, nên thẻ thứ 4 rớt xuống hàng dưới. Mỗi hàng chỉ có 3 thẻ và thừa khoảng trống bên phải. Lỗi này đang bị lỗi 3 che, sửa xong lỗi 3 sẽ thấy. | `flex-basis: 23%;` (4 × 23% = 92%, còn chỗ cho 3 khoảng `gap`) |
| 3 | `@media (min-width: 1024px)` (dòng 12) đặt trước `@media (min-width: 768px)` (dòng 18) | Từ 1024px: cả hai truy vấn đều đúng, độ ưu tiên bằng nhau nên quy tắc viết sau thắng. `flex-basis: 31%` ghi đè giá trị của 1024px, nên máy tính vẫn hiện 3 thẻ mỗi hàng thay vì 4. | Đặt khối `@media (min-width: 768px)` trước, khối `@media (min-width: 1024px)` sau |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 2 | 139 | Không |
| 768px | 3 | 219 | Không |
| 1280px | 4 | 270.8 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
