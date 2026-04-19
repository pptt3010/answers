Câu A1 (5đ) — HTTP & Browser
I. 
Khi bạn gõ https://shopee.vn vào trình duyệt và nhấn Enter, hãy liệt kê đúng thứ tự ít nhất 5 bước xảy ra (từ DNS lookup đến render).

1. Người dùng nhập URL và nhấn Enter trên trình duyệt.
2. Trình duyệt gửi request từ laptop → qua router WiFi → nhà mạng → internet → đến server.
3. Server nhận request và xử lý yêu cầu của người dùng.
4. Server gửi response (HTML, CSS, JavaScript) về lại trình duyệt.
5. Trình duyệt nhận dữ liệu và thực hiện rendering:
   - Parse HTML
   - Parse CSS
   - Execute JavaScript
6. Trình duyệt hiển thị giao diện website cho người dùng.

Nguồn:
- file: 01_introduction_html_universe.md
- phần:
  + "🎬 Cuộc Hành Trình 0.3 Giây Xuyên Đại Dương"
  + "1.1. Kiến trúc Client-Server"
  + "1.3. Browser Rendering"
II.
Trong DevTools của Chrome, tab Network cho thấy thông tin gì? Hãy mở một trang web bất kỳ, chụp screenshot tab Network và đánh dấu (vẽ mũi tên/khoanh tròn) vào:
Status Code của request đầu tiên
Tổng thời gian load trang
Một request trả về file CSS
<img width="715" height="923" alt="image" src="https://github.com/user-attachments/assets/456904df-1b4b-48b3-a922-3550a7349548" />


Câu A2 (5đ) — Semantic HTML
Đọc chương 04, trả lời: Tại sao trang web dưới đây bị Google đánh giá SEO thấp? Liệt kê ít nhất 4 lỗi semantic và sửa lại.

<div class="header">
    <div class="logo">ShopTLU</div>
    <div class="menu">
        <div><a href="/">Trang chủ</a></div>
        <div><a href="/products">Sản phẩm</a></div>
    </div>
</div>
<div class="main">
    <div class="product">
        <div class="title">iPhone 16 Pro</div>
        <div class="price">25.990.000đ</div>
        <div class="image"><img src="iphone.jpg"></div>
    </div>
</div>
<div class="footer">© 2026 ShopTLU</div>
1. Sử dụng <div class="header"> thay vì thẻ <header>
2. Menu điều hướng không dùng thẻ <nav>
3. Ảnh không có thuộc tính alt
4. Footer dùng <div> thay vì <footer>

Câu A3 (5đ) — Block vs Inline
Không chạy code, hãy vẽ tay (hoặc mô tả bằng text art) kết quả hiển thị của đoạn HTML sau. Giải thích tại sao.

<div>Hộp 1</div>
<span>Text A</span>
<span>Text B</span>
<div>Hộp 2</div>
<span>Text C</span>
<strong>Text D</strong>
<div>Hộp 3</div>
Lời giải
1. "Hộp 1" (div) → chiếm 1 dòng riêng, do là thẻ block inline
2. "Text A", "Text B" (span) → hiển thị cùng 1 dòng, do là thẻ dạng block
3. "Hộp 2" (div) → xuống dòng riêng, do 2 thẻ dạng inline
4. "Text C", "Text D" (span + strong) → cùng 1 dòng
5. "Hộp 3" (div) → xuống dòng riêng

Hiển thị tương đương:

Hộp 1
Text A Text B
Hộp 2
Text C Text D
Hộp 3

Câu A4 (5đ) — Table
Đọc chương 05. Giải thích sự khác nhau giữa <thead>, <tbody>, <tfoot>. Tại sao KHÔNG NÊN dùng table để tạo layout trang web? (Ghi rõ ít nhất 3 lý do)

<thead>: Chứa phần tiêu đề
<tbody>: Chứa dữ liệu chính của bảng
<tfoot>: Chứa phần kết của bảng

KHÔNG NÊN dùng table để tạo layout trang web vì:
1. Sai về semantic
2. Sai mục đích sử dụng
3. Làm code khó hiểu





