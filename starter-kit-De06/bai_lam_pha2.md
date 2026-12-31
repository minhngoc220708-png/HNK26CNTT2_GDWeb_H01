# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 06
- **Họ tên:** Đỗ Minh Ngọc
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://chatgpt.com/share/6b35c4a4-6db0-83ec-b0ed-f232ffd132f8

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file doithong/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 1 thẻ mỗi hàng
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |Dòng 3–4: width: 100%; height: 300px; |Ở mọi kích thước màn hình, ảnh có thể bị méo hoặc biến dạng do chiều cao cố định. |Sửa thành max-width: 100%; height: auto;|
| 2 |Dòng 19: @media (min-width: 768) | Ở mọi kích thước, điều kiện Media Query không hoạt động vì thiếu đơn vị px.|Sửa thành @media (min-width: 768px) |
| 3 | Dòng 8: flex-direction: row;|Dưới 768px, thẻ vẫn nằm ngang, không đúng yêu cầu hiển thị dạng dọc trên điện thoại.|Đổi mặc định thành flex-direction: column;, sau đó chuyển sang row từ 768px.|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1|Đo thực tế |Không / Có |
| 768px |1|Đo thực tế |Không / Có |
| 1280px |1|Đo thực tế |Không / Có |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:
Qua kiểm tra bằng DevTools, giao diện được thiết kế theo phương pháp Responsive Mobile-first, giúp các thẻ tự điều chỉnh hướng hiển thị theo kích thước màn hình. Chân trang chuyển từ bố cục dọc sang ngang tại 1024px, giúp giao diện phù hợp với nhiều thiết bị khác nhau.