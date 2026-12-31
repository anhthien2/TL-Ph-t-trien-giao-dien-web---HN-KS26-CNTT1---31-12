# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 13
- **Họ tên:** Trần Đức Thiện
- **Lớp:** CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b360b3b-32d0-83ec-a482-41f364bca502

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file xuyenviet/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |	Dòng 3–4: width: 100%; height: 300px; |Ở mọi kích thước, ảnh có thể bị kéo giãn, méo tỷ lệ do chiều cao cố định. | Dùng max-width: 100%; height: auto;|
| 2 |Dòng 8 và 22: flex-direction: row; và flex-direction: column;Dòng 8 và 22: flex-direction: row; và flex-direction: column; |Ở 390px, header nằm ngang thay vì xếp dọc. Từ 768px, header lại xếp dọc thay vì nằm ngang. Footer cũng chưa chuyển sang hàng ngang tại 768px. | Header mặc định dùng column, từ 768px dùng row. Footer chuyển sang row từ 768px.|
| 3 | Dòng 26–27: .card { flex-basis: 50%; }| chuyển sang hàng ngang tại 768px.	Header mặc định dùng column, từ 768px dùng row. Footer chuyển sang row từ 768px.
3	Dòng 26–27: .card { flex-basis: 50%; }	Không tác động đúng đến thẻ phim vì HTML sử dụng class .movie-card. Đồng thời chưa có quy tắc 3 thẻ mỗi hàng từ 1024px.|Đổi thành .movie-card, đặt flex-basis: 48% từ 768px và 30% từ 1024px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 366px | Có |
| 768px | 1 | | 744px | có |
| 1280px | 1 | 1176px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch đáng kể so với yêu cầu Mục 4.7. Các thẻ tour hiển thị 1 thẻ mỗi hàng ở 390px và 2 thẻ mỗi hàng từ 768px; ảnh co giãn theo khung chứa, Header và Footer thay đổi bố cục đúng breakpoint. Trang không xuất hiện cuộn ngang.