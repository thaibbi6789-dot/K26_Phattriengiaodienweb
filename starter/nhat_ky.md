| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" (`<h2>Câu hỏi thường gặp</h2>`) | Giữ | Đúng cấp mục lớn, cùng cấp với "Đăng ký" và không nhảy bậc tiêu đề | Kiểm tra cấu trúc dàn ý trang: `<h1>` -> `<h2>` -> `<h3>` hợp lệ |
| Các câu hỏi dùng `<h3>` kèm đoạn trả lời `<p>` | Giữ | Chỉ dùng thẻ tiêu đề và đoạn văn cơ bản của Session 01, không dùng CSS hay thẻ bố cục ngoài phạm vi | W3C Validator báo 0 lỗi và 0 cảnh báo; hiển thị rõ trên khung hình 390 px và 1280 px |
| Thuộc tính `style` định dạng màu chữ hoặc khung viền câu hỏi (nếu có) | Loại bỏ | Đề bài quy định không dùng CSS kể cả thuộc tính `style` | Đã kiểm tra mã nguồn không còn thuộc tính `style` |

Câu lệnh đã gửi cho AI:
Viết phần mã HTML cho mục lớn "Câu hỏi thường gặp" đặt sau mục "Đăng ký" và trước đường kẻ ngang cuối trang, gồm 3 câu hỏi, mỗi câu là một mục con kèm một đoạn trả lời, chỉ dùng kiến thức HTML cơ bản Session 01, không dùng CSS.
