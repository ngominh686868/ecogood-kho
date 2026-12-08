# ECOGOOD · Bảng điều khiển kho và công nợ

Trang web nhập tồn kho, chuyển kho VN → PH, invoice và thu tiền. Mọi số liệu ghi thẳng vào Google Sheet **"ECOGOOD - Tồn kho, Invoice và Thu tiền (Dashboard)"**.

Trang này không chứa dữ liệu, link hay mã PIN. Link Apps Script và PIN nhập ở trang Cài đặt và chỉ lưu trên trình duyệt của từng máy, nên để repo ở chế độ công khai (public) vẫn an toàn.

---

## Cài đặt một lần (khoảng 10 phút)

### Bước 1. Gắn Apps Script vào Google Sheet
1. Mở Google Sheet ECOGOOD Dashboard.
2. Menu **Tiện ích mở rộng › Apps Script**.
3. Xóa đoạn mã mẫu, dán toàn bộ nội dung file `Code.gs`.
4. Ở dòng `const PIN = '2468';` đổi thành mã PIN của anh (4 đến 8 số).
5. Bấm biểu tượng lưu (đĩa mềm).
6. Chọn hàm `kiemTraKetNoi` ở thanh trên cùng, bấm **Chạy**. Google sẽ hỏi quyền: chọn tài khoản › Nâng cao › Đi tới dự án › Cho phép. Mở Nhật ký thực thi, thấy dòng "Kết nối OK" là được.

### Bước 2. Triển khai ứng dụng web
1. Bấm **Triển khai › Tùy chọn triển khai mới**.
2. Bánh răng cạnh "Chọn loại" › **Ứng dụng web**.
3. Thực thi với tư cách: **Tôi**. Người có quyền truy cập: **Bất kỳ ai**.
4. Bấm Triển khai, sao chép **URL ứng dụng web** (dạng `https://script.google.com/macros/s/.../exec`).

"Bất kỳ ai" nghĩa là ai có link đều gọi được, nhưng không có đúng PIN thì không đọc hay ghi được gì.

### Bước 3. Đưa trang lên GitHub Pages
1. Vào github.com, bấm **New repository**, đặt tên ví dụ `ecogood-kho`, chọn **Public**, bấm Create.
2. Bấm **uploading an existing file**, kéo thả `index.html` (và `README.md` này), bấm Commit changes.
3. Vào **Settings › Pages**. Ở "Branch" chọn `main` và thư mục `/ (root)`, bấm Save.
4. Đợi 1 đến 2 phút, trang có địa chỉ: `https://<tên-github>.github.io/ecogood-kho/`

### Bước 4. Kết nối
1. Mở trang trên, vào **Cài đặt**.
2. Dán URL ứng dụng web ở Bước 2 và mã PIN, bấm **Kết nối**.
3. Làm lại bước này một lần trên mỗi máy hoặc điện thoại muốn dùng.

---

## Dùng hằng ngày

| Việc | Vào trang |
|---|---|
| Kiểm kê lần đầu: nhập số tồn VN, PH, đang đi của từng mã (không có hàng thì nhập 0) | Kiểm kê đầu kỳ |
| Nhập mua, khách trả hàng, xuất mẫu, xuất dùng booth, hủy hỏng, điều chỉnh kiểm kê | Nhập / Xuất kho |
| Gửi hàng sang Philippines, nhận hàng, đóng chuyến | Chuyển kho |
| Tạo invoice, ghi số đã giao, đổi trạng thái | Invoice |
| Ghi tiền khách trả | Thu tiền |
| Đặt mức tồn tối thiểu, thêm sản phẩm mới | Cài đặt |

Khi sửa `Code.gs` sau này: **Triển khai › Quản lý các lần triển khai › Chỉnh sửa (bút chì) › Phiên bản: Phiên bản mới › Triển khai**. Làm vậy thì URL giữ nguyên.

## Khi gặp lỗi
- **"Sai mã PIN"**: PIN ở Cài đặt khác PIN trong `Code.gs`.
- **"Apps Script không trả về dữ liệu"**: lúc triển khai chưa chọn "Bất kỳ ai", hoặc dán nhầm link (phải kết thúc bằng `/exec`).
- **Số trên trang chưa đổi sau khi sửa tay trong Sheet**: bấm **Tải lại** ở góc phải.
