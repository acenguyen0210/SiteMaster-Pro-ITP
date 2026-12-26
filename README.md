# SiteMaster Pro — Bộ Công Cụ QA/QC & Quản Lý Dự Án Solar PV

**Phiên bản mới nhất:** `v3.6.2`  
**Trang tải bản phát hành (Releases):** [https://github.com/acenguyen0210/SiteMaster-Pro-ITP/releases](https://github.com/acenguyen0210/SiteMaster-Pro-ITP/releases)

### Thay đổi nổi bật ở v3.6.2
- **Cơ chế tự động giãn dòng chống chồng chữ trên Nhật Ký Thi Công (`AutoFitDiaryRow` / `AutoFitAllDiaryRows`):** Tự đo chiều cao văn bản chuẩn pixel cho cả ô gộp (`MergeCells`) không phá khung, tự động giãn dòng ngay khi nhập/sửa ô, khi tải ngày cũ, tạo ngày mới, đồng bộ dự án, cập nhật `TONG_HOP` và trước khi xuất PDF; đồng thời tinh chỉnh độ rộng cột & chiều cao dòng mẫu `Template_NhatKyThiCong.xlsm`.
- **Ẩn / bỏ hoàn toàn TVGS khi cài đặt dự án không có TVGS:** Tự động loại bỏ nhãn **TVGS / Tư vấn** trên tiêu đề Mục 8 (`A71`), dòng ý kiến (`A73`), tiêu đề chữ ký (`A74`) của Nhật Ký Thi Công, tự ẩn khối chữ ký TVGS trên bìa Word khi xuất sổ PDF, sửa lỗi tự bật lại `UseCustomer` khi nạp dự án không TVGS, và đồng bộ xóa dòng Khách hàng/TVGS trên toàn bộ 6 biểu mẫu thí nghiệm (`CONCRE`, `TORVS`, `LOATR`, `ELTOR`, `INSRT`, `PVINV`).

---

## Giới thiệu
**SiteMaster Pro** là bộ Excel Add-in tích hợp trên **1 Tab duy nhất `SITEMASTER PRO`**, hỗ trợ tự động hóa quy trình lập hồ sơ nghiệm thu ITP Solar PV C&I, Nhật ký thi công, Quản lý văn bản (QLVB) và bộ tiện ích bảng tính kỹ thuật:

- **Quản lý dự án & Biểu mẫu chuẩn:** Khởi tạo nhanh mẫu ITP Solar PV, QLVB, Nhật ký thi công và đồng bộ CSDL dự án (`SiteMaster_Projects.json`).
- **Nghiệm thu & Xuất PDF hàng loạt:** Điều hướng hạng mục ITP, chèn ảnh phụ lục tự động dàn trang A4, xuất PDF chuẩn khổ A4 không cắt chữ ký.
- **Quản lý văn bản & Tiện ích bảng tính:** Tích hợp QLVB, MyExcel Mini và các công cụ hỗ trợ kỹ sư trực tiếp trong Excel.
- **Tự động cập nhật & 1-Click qua GitHub Releases:** Tự động kiểm tra bản mới mỗi ngày 1 lần khi mở Excel (có nút bật/tắt trong menu **Cập Nhật**) và nâng cấp an toàn mà không mất dữ liệu dự án hay bản quyền.
- **Tài liệu Hướng dẫn HTML tương tác (100% offline):** Tích hợp sẵn tệp `HUONG_DAN_SU_DUNG_SITEMASTER_PRO.html` (sơ đồ quy trình, bản đồ 9 nhóm Ribbon, FAQ, tìm kiếm nhanh) và mở trực tiếp bằng nút **`Hướng Dẫn`** trên tab `SITEMASTER PRO`.

---

## Hướng dẫn cài đặt lần đầu
### Cách 1: Cài đặt tự động bằng bộ cài `.exe` (Khuyến nghị)
1. Truy cập mục **[Releases](https://github.com/acenguyen0210/SiteMaster-Pro-ITP/releases)** và tải tệp **`SiteMaster_Pro_Setup_v3.6.2.exe`**.
2. Nhấp đúp tệp `.exe` (nếu Windows SmartScreen cảnh báo, chọn **More info → Run anyway**).
3. Đọc và tích chọn **Tôi đồng ý với các điều khoản bản quyền**, sau đó nhấn **Cài đặt Ngay**. Bộ cài tự động nạp Add-in, mở quyền Macro (Trusted Locations) và bảo toàn CSDL dự án + bản quyền hiện có.

### Cách 2: Cài đặt thủ công bằng tệp `.zip`
1. Tải tệp **`SiteMaster_Update_v3.6.2.zip`** tại mục **[Releases](https://github.com/acenguyen0210/SiteMaster-Pro-ITP/releases)** và giải nén.
2. Nhấn `Windows + R`, dán đường dẫn `%APPDATA%\Microsoft\AddIns` rồi nhấn `Enter`.
3. Chép toàn bộ các tệp đã giải nén (`SiteMaster.xlam`, `QLVB_MiniTool.xlam`, các tệp `Template_*`, `SiteMaster_Projects.json`) vào thư mục vừa mở.
4. Mở **Microsoft Excel** → **File** → **Options** → **Add-ins** → mục Manage chọn **Excel Add-ins** → **Go...** → tích chọn **`SiteMaster`** và **`QLVB_MiniTool`** → **OK**.

---

## Hướng dẫn cập nhật phiên bản mới (Từ bản `v3.3.0` trở lên)
1. Mở Excel, chuyển sang tab **`SITEMASTER PRO`**.
2. Ở nhóm **Tiện Ích Kỹ Sư** (phía bên phải), bấm nút **`Cập Nhật`**.
3. Nếu có bản phát hành mới trên GitHub Releases, hệ thống sẽ hiển thị thông tin phiên bản mới và hỏi xác nhận.
4. Chọn **Yes** — công cụ sẽ tự động tải gói cập nhật, tạm đóng Excel, nâng cấp Add-in + biểu mẫu (giữ nguyên 100% `SiteMaster_Projects.json` và bản quyền) rồi tự mở lại Excel.

---

## Hỗ trợ kỹ thuật & Bản quyền
- **Tác giả:** Kỹ sư Nguyễn Đức Thắng
- **Hotline / Zalo:** 0962.228.783
- **Email:** ducthang.nguyen0210@gmail.com
