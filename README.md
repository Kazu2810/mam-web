# Măm! — Website đặt đồ ăn nhanh (HTML & CSS thuần, chạy offline)

Đồ án môn **Thiết kế web cơ bản** của nhóm 4 sinh viên (**Hưng, Đức, Hiệu, Dũng**). Mở [index.html](index.html) bằng trình duyệt là chạy ngay, không cần cài đặt hay kết nối mạng.

Tài liệu này là **bản đồ code** tổ chức đúng theo **4 vai trò thành viên**, giúp cả nhóm tra cứu nhanh và giải thích mạch lạc khi vấn đáp.

---

## 1. Cấu trúc thư mục theo 4 vai trò thành viên

Tổng cộng **97 trang HTML** (96 trang nội dung + `tong-hop-trang.html`), **6 file CSS**, **5 file font `Be Vietnam Pro`**, **114 ảnh/SVG** — 100% tên thư mục & tệp không dấu ASCII, chạy offline và GitHub Pages mượt mà:

```text
Phat trien/
├── index.html                        Trang chủ khách (Hưng — đặt ở gốc để mở web ngay)
├── tong-hop-trang.html               Mục lục tra cứu toàn bộ 96 trang nội dung (Đức ghép)
├── README.md                         Bản đồ code, kịch bản demo & câu hỏi vấn đáp (file này)
│
├── trang-chu-dang-nhap (Hung)/       [Hưng — 13 trang + index.html = 14 trang]
│   ├── trang-chu-thanh-vien.html     Trang chủ đã đăng nhập Nguyễn Minh Anh
│   ├── tim-kiem.html                 Tìm kiếm & lọc 2 chiều danh mục × quán
│   ├── yeu-thich.html                Danh sách món ăn yêu thích (bỏ tim & trạng thái trống thuần CSS)
│   ├── tro-chuyen.html               Hộp trò chuyện hỗ trợ (+ tro-chuyen-don-hang.html)
│   ├── dang-nhap.html                Đăng nhập (có liên kết Quên mật khẩu)
│   ├── dang-ky.html                  Đăng ký tài khoản
│   ├── quen-mat-khau.html            Khôi phục mật khẩu thuần CSS
│   ├── gioi-thieu.html               Giới thiệu dịch vụ Măm!
│   ├── bang-mau-giao-dien.html       Bảng mẫu màu sắc, nút bấm & kiểu chữ (Design System)
│   └── xoa-the-*.html                3 hộp xác nhận xóa thẻ (Visa 4242, MC 8036, Visa 9012)
│
├── mon-va-gio-hang (Duc)/            [Đức — 44 trang]
│   ├── chi-tiet/                     35 trang chi tiết món đặt theo tên món thật (đủ 32 món)
│   ├── gio-hang*.html                5 trạng thái giỏ hàng độc lập
│   ├── xac-nhan-don.html             Xác nhận đơn hàng (cộng/trừ SL & mã giảm giá trực tiếp)
│   ├── khuyen-mai.html               Khuyến mãi & mã giảm giá
│   ├── kho-voucher.html              Kho Voucher của tôi (6 tab lọc + hộp điều kiện)
│   └── mam-xu.html                   Măm! Xu (điểm danh 7 ngày, đổi xu, lọc lịch sử)
│
├── tai-khoan (Hieu)/                 [Hiệu — 17 trang]
│   ├── thong-tin-tai-khoan.html      Hồ sơ Nguyễn Minh Anh
│   ├── chon-dia-chi*.html            Chọn địa chỉ giao hàng
│   ├── them-dia-chi*.html            Thêm địa chỉ mới (gợi ý & khóa ngoài khu vực)
│   ├── so-dia-chi*.html              Sổ địa chỉ & các trạng thái thêm/xóa
│   ├── xoa-dia-chi-*.html            Xác nhận xóa địa chỉ Nhà riêng / Công ty
│   ├── xac-nhan-chua-co-dia-chi.html Xác nhận đơn (khách chưa chọn địa chỉ)
│   ├── dang-nhap-khi-dat.html        Đăng nhập nhanh trong lúc đặt hàng
│   ├── them-the.html                 Thêm thẻ thanh toán
│   └── cai-dat.html                  Cài đặt tài khoản (#mat-khau, #xoa-tai-khoan)
│
├── don-va-thanh-toan (Dung)/         [Dũng — 21 trang]
│   ├── dat-hang-thanh-cong.html      Đặt hàng thành công (luồng chuẩn)
│   ├── theo-doi-don.html             Theo dõi đơn hàng (luồng chuẩn)
│   ├── tra-cuu-don.html              Tra cứu đơn hàng theo mã (#MAM0826, #MAM0825, #MAM0824)
│   ├── xac-nhan-khach*.html          Xác nhận đơn khách (Nhà riêng / Công ty)
│   ├── thanh-cong-khach*.html        Đặt hàng thành công khách (Nhà riêng / Công ty)
│   ├── don-hang-cua-toi.html         Danh sách 3 đơn mẫu (+ don-hang-thanh-vien.html)
│   ├── chi-tiet-don*.html            Chi tiết & theo dõi đơn hàng
│   ├── xac-nhan-thanh-vien*.html     Xác nhận đơn thành viên (Nhà riêng / Công ty)
│   ├── thanh-cong-thanh-vien*.html   Đặt hàng thành công thành viên
│   └── thanh-toan*.html              Phương thức thanh toán & 5 biến thể thẻ
│
├── css/                              6 file CSS (khớp 1-1 với 4 vai trò)
│   ├── phong-chu.css                 @font-face Be Vietnam Pro offline (5 trọng số, font-display: swap)
│   ├── chung.css                     Dùng chung toàn web (Header dính, nút giỏ hàng, popup #gio & #dia-chi, skip-link, focus-visible)
│   ├── trang-chu-dang-nhap (Hung).css  [Hưng]  Trang chủ, giỏ đa món, dải Măm! Xu, tìm kiếm, món yêu thích, đăng nhập, giới thiệu, bảng mẫu
│   ├── mon-va-gio-hang (Duc).css       [Đức]   Chi tiết món, giỏ hàng, xác nhận đơn, khuyến mãi, Kho Voucher, Măm! Xu
│   ├── tai-khoan (Hieu).css            [Hiệu]  Hồ sơ, sổ địa chỉ, đăng nhập khi đặt, thêm thẻ, cài đặt
│   └── don-va-thanh-toan (Dung).css    [Dũng]  Xác nhận đơn, đặt thành công, danh sách/theo dõi/tra cứu đơn, thanh toán
│
├── images/                           114 ảnh & icon SVG (dung-chung/, mon-an/, tai-khoan/, dat-hang/)
└── fonts/                            5 file BeVietnamPro-*.ttf chạy offline + OFL.txt
```

---

## 2. Bảng phân công 4 thành viên

| Thành viên | Vai trò & thư mục | Frame số & mở rộng | Số file HTML | File CSS riêng |
|---|---|---|:---:|---|
| **Hưng** | `trang-chu-dang-nhap (Hung)/` *(+ `index.html`)* | `01–02, 05, 15–16, 33–35` + Món yêu thích, Quên MK, Giới thiệu, Bảng mẫu | **14** | `css/trang-chu-dang-nhap (Hung).css` *(+ `chung.css`, `phong-chu.css`)* |
| **Đức** | `mon-va-gio-hang (Duc)/` *(+ `tong-hop-trang.html`)* | `03–04, 06–11, 37–39` | **44** *(+1)* | `css/mon-va-gio-hang (Duc).css` |
| **Hiệu** | `tai-khoan (Hieu)/` *(+ Menu 17 Header B)* | `17–24, 32, 36` | **17** | `css/tai-khoan (Hieu).css` |
| **Dũng** | `don-va-thanh-toan (Dung)/` | `12–13, 25–31` + Tra cứu đơn | **21** | `css/don-va-thanh-toan (Dung).css` |

---

## 3. Quy ước kỹ thuật

- **100% HTML & CSS thuần offline:** Không JavaScript, không thư viện/CDN ngoài, không `style=` inline, không `!important`.
- **Mỗi trang nội dung nạp đúng 2 file CSS:** `css/chung.css` trước, file CSS đúng vai trò thành viên sau *(riêng `tong-hop-trang.html` chỉ nạp `css/chung.css`)*.
- **Đặt tên class tiếng Việt không dấu rõ nghĩa:** `.khung`, `.dau-trang`, `.an-di`, `.trang-chu-*`, `.mon-*`, `.gio-*`, `.xac-nhan-*`, `.khuyen-mai-*`, `.voucher-*`, `.xu-*`, `.tai-khoan-*`, `.dia-chi-*`, `.cai-dat-*`, `.don-hang-*`, `.thanh-toan-*`.
- **Tương tác thuần CSS:** `radio`/`checkbox` + `:checked ~`, CSS `counter-increment` (giỏ đa món 1–5 phần), `<details>/<summary>`, `:target` + neo cố định (popup giỏ hàng `#gio-*` & chọn địa chỉ `#dia-chi`).
- **Bố cục trang Tìm kiếm** — Trong `css/trang-chu-dang-nhap (Hung).css`, ở độ rộng từ 960 px trở xuống, `.trang-chu-tim .trang-chu-bo-cuc` dùng `grid-template-columns: minmax(0, 1fr)` để hàng nút chọn quán không đẩy lưới ra ngoài khung. Trên Chromium 161, cột lưới vừa khung 336 px ở màn hình 360 px và 366 px ở màn hình 390 px.
- **Trợ năng (Accessibility) & đầu trang dính:** Thanh đầu trang giữ cố định khi cuộn trên máy tính (`position: sticky; top: 0`), liên kết bỏ qua đầu trang (`.bo-qua`), viền `:focus-visible` rõ nét khi dùng bàn phím `Tab`.

---

## 4. Kịch bản bấm thử demo (12 luồng trực tiếp trên trình duyệt)

1. **Giỏ hàng đa món thuần CSS:** Ở `index.html`, bấm nút `+` trên nhiều món khác nhau → số trên nút **Giỏ hàng** tự cộng → mở giỏ hàng để tăng/giảm `1–5` phần từng món hoặc bấm **Xóa**, tổng tiền tự tính bằng `CSS counter-increment`.
2. **Popup chọn địa chỉ dùng chung (`#dia-chi`):** Bấm `Giao đến 96A Trần Phú, Hà Đông` trên thanh đầu trang → mở hộp nổi chọn `Nhà riêng (15.000đ)`, `Công ty (25.000đ)` hoặc `+ Thêm địa chỉ mới`.
3. **Lọc 2 chiều danh mục × thương hiệu:** Mở `trang-chu-dang-nhap (Hung)/tim-kiem.html`, chọn đồng thời danh mục bên trái và quán phía trên → lưới 32 món và bộ đếm số lượng đổi tức thì; bấm **Xóa bộ lọc** để khôi phục.
4. **Chi tiết 32 món ăn:** Bấm vào bất kỳ món nào để xem trang chi tiết riêng trong `mon-va-gio-hang (Duc)/chi-tiet/` kèm chọn số lượng và popup giỏ hàng.
5. **Cộng/trừ số lượng & mã giảm giá khi đặt hàng:** Vào `mon-va-gio-hang (Duc)/xac-nhan-don.html` hoặc `don-va-thanh-toan (Dung)/xac-nhan-thanh-vien.html`, bấm `− / +` (1↔2 phần) và chọn mã `MAM10`, `FREESHIP`, `COMBO20` → Tạm tính, Phí giao hàng, Giảm giá và Tổng cộng tự cập nhật.
6. **Điểm danh Măm! Xu & Kho Voucher:** Từ dải **Măm! Xu • Điểm danh** trên trang chủ → `mon-va-gio-hang (Duc)/mam-xu.html` (bấm điểm danh, đổi xu lấy voucher, lọc lịch sử xu) và `kho-voucher.html` (lọc 6 nhóm voucher).
7. **Đăng nhập, Đăng ký & Quên mật khẩu:** Vào `trang-chu-dang-nhap (Hung)/dang-nhap.html` (thử nút hiện/ẩn mật khẩu, bấm **Quên mật khẩu?** → `quen-mat-khau.html` để nhận thông báo xác nhận).
8. **Sổ địa chỉ & kiểm tra ngoài khu vực:** Vào `tai-khoan (Hieu)/so-dia-chi.html` (đổi địa chỉ mặc định bằng radio thuần CSS) và `them-dia-chi.html` (chọn Hải Phòng để thấy trạng thái khóa nút lưu ngoài phạm vi giao).
9. **Quản lý thẻ & thanh toán:** Vào `don-va-thanh-toan (Dung)/thanh-toan.html`, đổi phương thức mặc định, thêm thẻ ở `tai-khoan (Hieu)/them-the.html` hoặc xóa thẻ qua 3 hộp xác nhận `xoa-the-*.html`.
10. **Đánh giá 1–5 sao, theo dõi & tra cứu đơn:** Vào `don-va-thanh-toan (Dung)/don-hang-cua-toi.html` (bấm **Đánh giá** mở hộp sao thuần CSS), `chi-tiet-don.html` (tiến trình 4 bước) và `tra-cuu-don.html` (chuyển qua lại 3 mã `#MAM0826`, `#MAM0825`, `#MAM0824`).
11. **Món ăn yêu thích & Giới thiệu:** Mở **Món yêu thích** từ menu tài khoản thả xuống (**Minh Anh ▾ → Món yêu thích**) hoặc cột trái `tim-kiem.html` (bỏ hết 4 món tự hiện trạng thái trống); mở **Giới thiệu về Măm! →** ở cuối trang chủ (`trang-chu-dang-nhap (Hung)/gioi-thieu.html`).
12. **Trang nội bộ cho dev/vấn đáp (không gắn trên giao diện khách hàng):** `tong-hop-trang.html` (mục lục đủ 97 trang) và `trang-chu-dang-nhap (Hung)/bang-mau-giao-dien.html`.

---

## 5. Câu hỏi vấn đáp giảng viên thường hỏi

- **Hỏi: Không dùng JavaScript thì làm sao giỏ hàng tự đếm số món và cộng tổng tiền?**
  *Đáp:* Mỗi món có 6 nút `input[type="radio"]` (số lượng `0` đến `5`) đặt làm phần tử anh em phía trên header và popup giỏ. Khi người dùng bấm `<label>` trên thẻ món hoặc nút `− / +`, CSS dùng `counter-increment` trên các radio đang `:checked` để cộng dồn `gio-dem` (số lượng) và `gio-tien` (tổng tiền theo đơn vị nghìn đồng) rồi hiển thị qua `::after { content: counter(...) }`.
- **Hỏi: Trang xác nhận đơn tính giảm giá (`MAM10`, `FREESHIP`, `COMBO20`) bằng cách nào?**
  *Đáp:* Kết hợp 2 nhóm radio thuần CSS (nhóm số lượng `1`/`2` và nhóm mã giảm giá `0`/`1`/`2`/`3`), sử dụng tổ hợp chọn anh em `:checked ~ :checked ~` để hiển thị đúng dòng giá trị tương ứng mà không cần 1 dòng JavaScript nào.
- **Hỏi: Vì sao tách 6 file CSS và mỗi trang chỉ nạp đúng 2 file?**
  *Đáp:* `phong-chu.css` (nạp qua `@import` trong `chung.css`) và `chung.css` quản lý toàn bộ phần dùng chung (reset, header dính, nút, popup `#gio-*` & `#dia-chi`, lưới chuẩn), còn 4 file CSS gắn tên 4 thành viên (`Hung`, `Duc`, `Hieu`, `Dung`) tách biệt tuyệt đối phạm vi CSS bằng tiền tố class riêng nên ghép nhóm không bao giờ xung đột style.
- **Hỏi: Làm sao đảm bảo web mở offline 100% ở mọi máy không có mạng?**
  *Đáp:* Toàn bộ 5 tệp font `Be Vietnam Pro` được tải cục bộ vào thư mục `fonts/`, 114 ảnh/icon SVG nằm trong `images/`, mọi liên kết đều là đường dẫn tương đối không dấu ASCII, không nhúng CDN, Google Fonts hay đường dẫn `http(s)://`.
- **Hỏi: Khi đặt `position: sticky` cho đầu trang, vì sao dùng `overflow-x: clip` thay cho `overflow-x: hidden` trên `html, body`?**
  *Đáp:* Theo đặc tả CSS, `overflow-x: hidden` trên phần tử cha tạo scroll container mới khiến `position: sticky` không thể dính khi cuộn trang. `overflow-x: clip` vẫn chặn tràn ngang sạch sẽ nhưng giữ nguyên khả năng dính của đầu trang.
