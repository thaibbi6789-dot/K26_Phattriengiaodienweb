# S04-B01 [Dễ] Bộ khung chuẩn cho trang đặt hàng Ba Lô Mây Trắng

- Mức độ: Dễ (EASY) · Thời gian dự kiến: 15 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: Session 01 Lesson 02 (bộ khung trang chuẩn)

Tệp phát: `S04_B01.zip`, giải nén rồi mở thư mục `S04_B01/bai_01` (link tải gắn trên LMS)

## 1. Bối cảnh

Ba Lô Mây Trắng là một cửa hàng nhỏ bán ba lô vải cho sinh viên. Đến nay khách đặt hàng qua tin nhắn: người quên ghi số điện thoại, người ghi số lượng "vài cái", nên ngày nào chủ cửa hàng cũng phải nhắn hỏi lại. Cửa hàng muốn một cổng đăng ký và đặt hàng trực tuyến, khách chủ yếu mở bằng điện thoại. Bài này là bước đầu tiên: một tệp `index.html` có bộ khung hợp lệ.

Cửa hàng, sản phẩm, người trong bài đều là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: bộ khung tối thiểu. Phần đầu trang chưa có thẻ nào, thẻ `html` còn thiếu một thuộc tính.
- `starter/noi_dung.txt`: chữ của trang. Dòng đầu ghi tên trang trên tab.
- `kiem_tra.py`: script tự kiểm. Thư mục `cong_cu` nằm cạnh thư mục `bai_01`, giữ nguyên.

## 3. Việc cần làm

1. Thư mục `starter` là thư mục dự án. Mở `starter/index.html`.
2. Hoàn thiện thẻ `html` và phần đầu trang theo quy ước của môn: khai báo ngôn ngữ tiếng Việt, bảng mã UTF-8 đứng đầu `head`, thẻ viewport, tên trang.
3. Tên trang trên tab ghi ở đầu tệp `noi_dung.txt`. Chép đúng từng chữ.
4. Mở trang bằng trình duyệt để xem tên trang trên tab.

Quy ước của môn: thụt lề 2 khoảng trắng; tên thẻ và thuộc tính viết thường; giá trị thuộc tính trong ngoặc kép. Không CSS, không JavaScript, không ARIA.

## 4. Kết quả mong đợi

- Trang còn trắng. Tab của trình duyệt hiện "Đặt hàng Ba Lô Mây Trắng".
- `python kiem_tra.py 1`: script báo mọi mục đạt. Dòng cuối của script nhắc "ảnh hiện"; trang này không có ảnh, bỏ qua ý đó.

## 5. Tự kiểm trước khi nộp

Cách chạy script:

1. VS Code: File, Open Folder, mở thư mục `bai_01`.
2. Menu Terminal, New Terminal.
3. Gõ `python kiem_tra.py 1` rồi Enter. Windows báo không có lệnh `python` thì thử `py kiem_tra.py 1`; macOS thử `python3 kiem_tra.py 1`.

Sửa tới khi mọi mục đạt. Sau đó gửi `index.html` tới trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload"): không lỗi, không cảnh báo.

Lỗi thường gặp:

- VS Code tự sinh bộ khung với `lang="en"` và tên trang "Document": đọc lại từng dòng của phần đầu trang.
- Dòng khai báo bảng mã không đứng đầu `head`: xem lại Session 01 Lesson 02.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S04_B01` (ví dụ `CNTT1_IT104_S04_B01`). Gốc kho là nội dung thư mục `starter` sau khi làm: `index.html`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
