# KẾT QUẢ PHIẾU BÀI TẬP 06 (TRACK A - BOOTSTRAP 5)

## PHẦN A — ĐỌC HIỂU

### Câu A1 — Grid System

| Kích thước | < 768px | 768px - 991px | ≥ 992px |
|------------|---------|---------------|---------|
| Số cột | 1 | 2 | 4 |
| Box layout | Xếp chồng dọc (4 hàng, mỗi hàng 1 box) | 2 box trên 1 hàng (2 hàng tổng cộng) | 4 box xếp ngang hàng nhau (1 hàng) |

* **Giải thích `col-md-6`:** Class này yêu cầu phần tử chiếm 6/12 phần của lưới (tương đương 50% chiều rộng) bắt đầu từ kích thước màn hình medium (≥ 768px).
* **Tại sao không cần viết `col-sm-12`:** Theo triết lý Mobile-First, class `col-12` đã áp dụng mặc định cho mọi kích thước màn hình từ nhỏ nhất (0px trở lên). Mức cấu hình này sẽ tự động kế thừa lên màn hình `sm` cho đến khi gặp breakpoint `md` (nơi `col-md-6` bắt đầu ghi đè lệnh).

### Câu A2 — Utilities & Components

1.  **Class `d-none d-md-block`:** * `d-none`: Ẩn phần tử (display: none) trên mọi kích thước màn hình (bắt đầu từ mobile).
    * `d-md-block`: Hiển thị lại phần tử dưới dạng block (display: block) khi màn hình đạt kích thước medium (≥ 768px). 
    * **Kết luận:** Phần tử này sẽ bị ẩn trên điện thoại và chỉ hiện ra trên tablet/desktop.

2.  **5 spacing utilities:**
    * `mt-3`: Margin Top mức 3 (khoảng 1rem ~ 16px).
    * `px-4`: Padding trục X (Left và Right) mức 4 (khoảng 1.5rem ~ 24px).
    * `mb-auto`: Margin Bottom auto, thường dùng trong flexbox để đẩy các phần tử khác xuống dưới cùng.
    * `pt-5`: Padding Top mức 5 (khoảng 3rem ~ 48px).
    * `mx-auto`: Margin trục X auto, dùng để căn giữa phần tử dạng block theo chiều ngang.

3.  **Khác biệt giữa các Container:**
    * `.container`: Cố định chiều rộng tối đa (max-width) và thay đổi nhảy bậc theo từng breakpoint, luôn căn giữa màn hình.
    * `.container-fluid`: Luôn luôn giãn đầy 100% chiều rộng màn hình ở mọi kích thước.
    * `.container-md`: Chiếm 100% chiều rộng ở màn hình cực nhỏ và nhỏ, chỉ bắt đầu có max-width cố định từ kích thước màn hình `md` (≥ 768px) trở lên.

---

## PHẦN C — PHÂN TÍCH

### Câu C1 — Tùy biến Bootstrap

1.  **Quy trình đổi màu `$primary`:**
    * Cần một trình biên dịch SASS (như node-sass, dart-sass, hoặc Live Sass Compiler).
    * Tạo một file SASS tùy chỉnh (ví dụ `custom.scss`).
    * Khai báo biến màu mới đè lên mặc định: `$primary: #E63946;`.
    * Import file SASS gốc của Bootstrap vào ngay sau dòng khai báo đó: `@import "node_modules/bootstrap/scss/bootstrap";`.
    * Biên dịch file `custom.scss` này ra thành file CSS cuối cùng để dùng.

2.  **Tại sao không nên override trực tiếp bằng CSS thuần:**
    Nếu bạn chỉ viết đè `.btn-primary { background: red; }`, bạn sẽ mất đi sức mạnh hệ sinh thái của Bootstrap. Các class tiện ích khác phụ thuộc vào biến primary (như chữ `.text-primary`, nền `.bg-primary`, nút viền `.btn-outline-primary`, v.v.) sẽ không tự động cập nhật màu mới. Việc thay đổi bằng biến SASS giúp Bootstrap tự động tính toán và đồng bộ màu trên toàn bộ framework.

### Câu C2 — So sánh Bootstrap vs CSS thuần

* **Số dòng CSS cần viết:** CSS thuần tốn hàng chục đến hàng trăm dòng code riêng biệt. Bootstrap tốn 0 dòng CSS (chỉ việc thêm các class vào thẻ HTML).
* **Thời gian phát triển:** Bootstrap nhanh hơn vượt trội nhờ các component có sẵn và grid system chuẩn chỉnh.
* **Khả năng tùy biến:** CSS thuần tùy biến cao nhất theo ý muốn. Bootstrap khó tùy biến cấu trúc sâu nếu không rành SASS, dễ bị hội chứng "trang web nào trông cũng giống nhau".
* **Khi nào NÊN dùng Bootstrap:** Khi làm MVP (Minimum Viable Product), trang admin dashboard, các dự án cần tốc độ code nhanh, không có thiết kế UI/UX quá đặc biệt.
* **Khi nào KHÔNG NÊN dùng Bootstrap:** Khi website có yêu cầu thiết kế pixel-perfect độc bản, hiệu ứng phức tạp, hoặc khi làm một landing page siêu nhỏ muốn tối ưu hóa triệt để dung lượng file tải về.