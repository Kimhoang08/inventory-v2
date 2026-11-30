# **SOFTWARE REQUIREMENTS SPECIFICATION (SRS)**
# **TÀI LIỆU ĐẶC TẢ YÊU CẦU KỸ THUẬT & PHÂN TÍCH NGHIỆP VỤ HỆ THỐNG KHO INVENTORY - VERSION 2.0**
### **Hệ thống Quản lý Phân phối Vé Điện tử B2B & Điều phối Dòng tiền Techera Portal**

---

# **1. ĐỐI TƯỢNG VÀ PHẠM VI SỬ DỤNG**

| Nhóm người dùng | Vai trò trong hệ thống | Phạm vi trách nhiệm & Phân quyền chức năng |
| :--- | :--- | :--- |
| **Ban Giám Đốc (Board of Directors / Owner)** | Quản trị điều hành tối cao | • Truy cập toàn quyền Dashboard Tổng quan và Báo cáo phân tích kinh doanh đa chiều (Doanh thu, Giá vốn, Lợi nhuận gộp, Tỷ suất lợi nhuận).<br>• Giám sát theo thời gian thực lưu lượng vé, hiệu quả của mạng lưới Đại lý, CTV, các kênh bán B2B/B2C/Nội bộ.<br>• Giám sát toàn trình tiến độ xử lý hoàn/hủy vé, biến động số dư ví, tình hình công nợ và các cảnh báo rủi ro tài chính trên toàn hệ thống. |
| **Phòng Kỹ Thuật (IT / System Admin)** | Quản trị hạ tầng & Tích hợp API | • Cấu hình kết nối API Đối tác Tập đoàn (Sun World, VinWonders, NovaDreams, TTC World...) và quản trị kho nội bộ Techera.<br>• Cấu hình tích hợp cổng ngân hàng Bank Hub (Webhook tiếp nhận biến động số dư, sinh mã VietQR động).<br>• Quản lý đồng bộ sản phẩm, bảng giá, Allotment tồn kho thời gian thực; quản trị tài khoản, phân quyền ma trận RBAC và giám sát Audit Logs hệ thống. |
| **Phòng Kinh Doanh (Sale / Sale Admin)** | Điều phối bán hàng & Thẩm định nghiệp vụ | • Quản lý danh mục Đại lý, phân bổ cấp bậc đối tác (Diamond, Gold, Silver, Bronze), chính sách hoa hồng và chiết khấu.<br>• Quản trị danh sách đơn hàng, tra cứu báo cáo xuất vé, điều phối giao dịch booking.<br>• Tiếp nhận yêu cầu Hoàn/Hủy vé từ Đại lý: Thẩm định điều kiện theo chính sách KDL, thực hiện lệnh hủy vé trên Portal Tập đoàn, nhập chi phí phạt KDL, xác định số tiền hoàn dự kiến và chuyển tiếp hồ sơ sang Kế toán.<br>• Theo dõi hạn mức công nợ và cảnh báo số dư của Đại lý phụ trách. |
| **Phòng Kế Toán (Accountant / Finance)** | Kiểm soát tài chính & Dòng tiền | • Kiểm soát toàn diện module Lịch sử dòng tiền: Cấu hình danh mục loại phiếu Thu/Chi (`Tên + Mã`), lập Phiếu Thu / Phiếu Chi động, cập nhật trạng thái hóa đơn điện tử VAT.<br>• Đối soát tự động và thủ công giao dịch Bank Hub, đối soát số lượng và doanh thu xuất vé với cổng soát vé của Tập đoàn.<br>• Phê duyệt cuối cùng hồ sơ Hoàn/Hủy vé: Đối chiếu tiền hoàn từ Tập đoàn về tài khoản Top-up, xác nhận số tiền hoàn thực tế cho Đại lý, chọn hình thức hoàn tiền (Ví B2B hoặc Hạn mức công nợ), đính kèm chứng từ ngân hàng.<br>• Quản trị hạn mức công nợ (Credit Line), giám sát ngưỡng an toàn nợ và thực hiện quy trình Reset công nợ định kỳ. |
| **Đại lý / Đối tác B2B (Agency / Travel Agent)** | Khách hàng doanh nghiệp sử dụng portal | • Khám phá danh mục Khu du lịch, tra cứu bảng giá niêm yết và giá vốn Net đại lý.<br>• Thực hiện Đặt vé chi tiết (chọn ngày, đối tượng vé, thuộc tính ẩm thực buffet, tùy chỉnh chiết khấu hoa hồng cho khách hàng).<br>• Quản lý Giỏ hàng B2B, Xác nhận đơn hàng và Thanh toán linh hoạt qua Ví điện tử, Hạn mức công nợ hoặc Bank Hub VietQR.<br>• Quản lý danh sách đơn hàng đã mua, tải mã vé điện tử E-ticket/QR cung cấp cho khách hàng, gửi yêu cầu Hoàn/Hủy vé khi có phát sinh. |

---

# **2. PHẠM VI DỰ ÁN**

## **2.1. Trong phạm vi hệ thống (In-Scope)**

Hệ thống được tổ chức đồng bộ và chuẩn hóa theo cấu trúc cây thư mục của thanh Menu điều hướng (Sidebar Navigation) bao gồm các nhóm tính năng cốt lõi và các tính năng mở rộng:

### **A. Nhóm tính năng cốt lõi (Core Features) — Liệt kê theo cấu trúc Thanh Menu**

#### **1. Menu Tổng quan**
* **Tổng quan**:
  * **Dashboard Tổng quan điều hành**: Hệ thống thẻ chỉ số tăng trưởng kinh doanh (KPI Cards), biểu đồ xu hướng doanh thu đa kênh và bảng xếp hạng Top đại lý theo doanh số.
  * **Báo cáo Phân tích chuyên sâu**: Đánh giá tỷ trọng doanh thu, chi phí, lợi nhuận gộp và sản lượng vé theo ma trận phụ thuộc đa tầng (Kênh bán, Loại hình, Nhân viên, Tập đoàn, Khu du lịch).
  * **Báo cáo Hiệu quả kinh doanh**: Báo cáo tài chính P&L, so sánh doanh thu, chi phí giá vốn Net, lợi nhuận thuần và tỷ suất sinh lời qua các kỳ kinh doanh.

#### **2. Menu Đơn hàng**
* **Đặt vé**:
  * **Khám phá KDL & Catalog sản phẩm**: Tìm kiếm KDL theo từ khóa, hashtag xu hướng, bộ lọc Tập đoàn gộp chuẩn hóa, bộ lọc Ngày sử dụng và Số lượng khách (Quick Pax Popover).
  * **Chi tiết đặt vé & Cấu hình chiết khấu**: Chọn Nhà cung cấp (Kho nội bộ Techera vs Đối tác KDL), chọn Ngày sử dụng với chính sách phụ thu lễ/cuối tuần, phân tầng 4 Tiers gói vé (Nhóm dịch vụ, Thị trường, Gói vé, Dining ẩm thực buffet & Khung giờ ăn), tùy chỉnh thanh trượt chiết khấu hoa hồng đại lý và cố định giá Net sàn.
  * **Quản lý Giỏ hàng B2B**: Quản lý danh sách vé chờ đặt, lưu trữ vĩnh viễn, bảo lưu mức chiết khấu, kiểm tra Allotment tồn kho và thanh toán gộp đa KDL.
  * **Xác nhận đơn hàng & Cổng thanh toán**: Form thông tin khách nhận vé, thông tin xuất hóa đơn VAT, lựa chọn phương thức thanh toán linh hoạt (Ví B2B, Hạn mức công nợ, Bank Hub VietQR, Thẻ quốc tế/nội địa).
  * **Vé điện tử E-ticket & Dịch vụ QR**: Hiển thị mã QR vé sử dụng tại cổng cáp treo/nhà hàng, mã vạch barcode, số seri vé, gửi vé qua Email/Zalo và in vé trực tiếp.
* **Danh sách đơn hàng**: Quản lý vòng đời đơn hàng (8 trạng thái), tra cứu đa tiêu chí, xem chi tiết vé con, nhật ký thanh toán ví, in phiếu thu và xuất dữ liệu Excel.
* **Hóa đơn**: Quản lý danh sách yêu cầu xuất hóa đơn điện tử VAT, tiếp nhận thông tin doanh nghiệp (Tên công ty, MST, địa chỉ), theo dõi thuế suất và lưu trữ file hóa đơn điện tử (PDF/XML).
* **CRM**: Quản lý Quan hệ Khách hàng, lưu trữ thông tin khách lẻ, khách đoàn, hướng dẫn viên du lịch (HDV), lịch sử mua vé, điểm tích lũy và ghi chú đặc biệt.
* **Lịch sử xuất vé**: Báo cáo chi tiết từng mã vé phát hành, thời gian quét mã tại cổng kiểm soát KDL (turnstile), đối soát chênh lệch dữ liệu giữa hệ thống và Tập đoàn.
* **Danh sách đơn lỗi**: Giám sát và điều phối xử lý các đơn hàng phát sinh sự cố kỹ thuật (lỗi kết nối API đối tác, lỗi gạch vé KDL, lỗi trừ ví không xuất được vé, đơn hàng vượt hạn mức tồn kho hoặc lỗi thanh toán ngân hàng).
* **Yêu cầu Hoàn/Hủy vé**: Quy trình kiểm soát và xử lý hoàn/hủy vé đa tầng liên phòng ban (Đại lý tạo yêu cầu ⟶ Phòng Kinh doanh thẩm định & hủy vé KDL ⟶ Phòng Kế toán đối soát Top-up & hoàn tiền vào Ví/Công nợ).

#### **3. Menu Quản lý đại lý**
* **Danh sách đại lý**: Quản lý hồ sơ đối tác B2B, xếp hạng cấp bậc đại lý (Kim Cương, Vàng, Bạc, Đồng), phân bổ hạn mức công nợ, cấu hình chính sách chiết khấu và trạng thái tài khoản.
* **Nhân viên**: Quản lý danh sách nhân sự phụ trách đại lý và nhân viên nội bộ, phân bổ phạm vi quản lý khách hàng và phân quyền thao tác nghiệp vụ theo phòng ban/chi nhánh.
* **Đại lý đa tầng (Multi-tier Agent)**: Quản lý mô hình mạng lưới đại lý đa cấp (Đại lý Tổng, Đại lý Cấp 1, Cấp 2, CTV), tự động hóa cơ chế trích xuất và phân chia hoa hồng theo tầng.

#### **4. Menu Ngân hàng & Ví**
* **Yêu cầu nạp số dư**: Quản lý danh sách và tiếp nhận các yêu cầu nạp tiền vào ví B2B từ Đại lý, đối soát chứng từ chuyển khoản và phê duyệt cộng số dư thủ công cho các lệnh nạp qua ngân hàng hoặc tiền mặt.
* **Loại thu chi**: Quản lý danh mục loại phiếu Thu/Chi của hệ thống, cơ chế tự động sinh mã định danh chuẩn theo công thức kết hợp `Tên + Mã` phục vụ hạch toán kế toán.
* **Sổ giao dịch**: Quản lý Lịch sử dòng tiền toàn diện, ghi nhận các giao dịch Thu - Chi thực tế và dự kiến, lập Phiếu Thu / Phiếu Chi động thông minh theo nghiệp vụ, cập nhật trạng thái hóa đơn.
* **Tài khoản ngân hàng**: Quản lý danh sách các tài khoản ngân hàng thụ hưởng của hệ thống (Vietcombank, MB Bank, Techcombank, VPBank, ACB...), trạng thái hoạt động và số dư thực tế.
* **Ngân hàng tự động**: Hệ thống nạp tiền ví B2B tự động thông qua quét mã VietQR động, đối soát tức thời và hạch toán tự động vào ví của Đại lý.
* **Webhook Bankhub**: Cấu hình Endpoint và nhật ký tiếp nhận Webhook biến động số dư ngân hàng theo thời gian thực, bóc tách cú pháp chuyển khoản chuẩn `TECHERA <MÃ_ĐẠI_LÝ>` để khớp lệnh cộng tiền ví trong 5 giây.
* **Quản lý Ví điện tử B2B & Giám sát Hạn mức Công nợ**: Theo dõi số dư ví khả dụng, số dư đóng băng, quản lý hạn mức công nợ (Credit Line), cơ chế giám sát và cảnh báo 3 ngưỡng an toàn nợ (Xanh, Vàng, Đỏ), quy trình Reset công nợ định kỳ.

#### **5. Menu Cấu hình**
* **Vai trò**: Quản trị danh mục các nhóm vai trò người dùng trong hệ thống (Ban Giám Đốc, IT Admin, Phòng Kinh Doanh, Phòng Kế Toán, Đại lý B2B, CTV).
* **Quyền truy cập**: Thiết lập ma trận phân quyền RBAC chi tiết (Xem, Tạo mới, Chỉnh sửa, Xóa, Phê duyệt, Xuất báo cáo) trên từng màn hình và từng trường dữ liệu.
* **Nhà cung cấp**: Quản lý danh mục các Tập đoàn KDL (Sun World, VinWonders, NovaDreams, TTC World...), cấu hình thông số kết nối API (Endpoint, Client ID, Secret, API Key), quản lý tài khoản quỹ nạp sẵn Top-up phía đối tác.
* **Tiến trình đồng bộ**: Giám sát và kích hoạt tiến trình đồng bộ dữ liệu tự động theo thời gian thực từ API Tập đoàn (danh mục vé, bảng giá niêm yết, giá Net đại lý, trạng thái đóng/mở cổng vé, allotment tồn kho).
* **Mặt vé**: Cấu hình mẫu hiển thị vé điện tử (Template E-ticket), thiết kế phôi vé, định dạng hiển thị mã QR/Barcode, thông tin pháp lý, điều kiện sử dụng và quy chuẩn in ấn vé.
* **Vé**: Quản lý danh mục loại vé đơn lẻ, vé cơ sở (Vé cáp treo, Vé buffet, Vé tham quan, Vé người lớn, Vé trẻ em, Vé cao tuổi), chính sách giá gốc và định mức giá vốn.
* **Gói & Thuộc tính**: Quản lý cấu hình Gói vé / Combo trọn gói (Single-SKU Bundle), định giá Combo ưu đãi, tỷ lệ chiết khấu trọn gói, cấu hình thuộc tính dịch vụ đi kèm (chọn nhà hàng buffet, khung giờ ăn, tuyến cáp treo).
* **Khu vực**: Quản lý danh mục Khu vực / Vùng miền địa lý (Miền Bắc, Miền Trung, Miền Nam), danh mục Khu du lịch trực thuộc (Site), cấu hình phân vùng thị trường khách (Địa phương, Toàn quốc, Quốc tế).

#### **6. Menu Hồ sơ & phiên làm việc**
* **Hồ sơ cá nhân**: Quản lý thông tin tài khoản người dùng, cập nhật thông tin liên hệ, đổi mật khẩu và kích hoạt xác thực 2 bước (2FA).
* **Phiên làm việc & Nhật ký hệ thống (Audit Logs)**: Giám sát danh sách các phiên đăng nhập hoạt động trên thiết bị, ghi vết vĩnh viễn toàn bộ lịch sử thao tác thêm/sửa/xóa/phê duyệt của người dùng kèm địa chỉ IP và dữ liệu trước/sau thay đổi.

---

### **B. Nhóm tính năng mở rộng (Extended Features)**
* **Website B2C**: Cấu hình giao diện cổng thông tin bán vé trực tuyến cho khách lẻ, quản lý banner quảng cáo, KDL nổi bật và thông tin liên hệ.
* **Affiliate & Referral (Tiếp thị liên kết CTV / KOL)**: Cấp mã giới thiệu riêng (Ref Code), liên kết chia sẻ sản phẩm, theo dõi sản lượng bán và tính toán chi trả hoa hồng tự động cho mạng lưới CTV/KOL.
* **Quản lý Voucher**: Quản trị các chương trình mã giảm giá khuyến mãi (giảm theo % kèm mức trần, giảm số tiền cố định, điều kiện giá trị đơn tối thiểu, giới hạn lượt dùng).

## **2.2. Ngoài phạm vi hệ thống (Out-of-Scope)**
* Hệ thống phần cứng cổng kiểm soát soát vé vật lý (ACM, Flap barrier, Turnstile) tại trực tiếp các khu du lịch.
* Lệnh tự động kích hoạt hủy vé trực tiếp qua API đối với các Tập đoàn chưa cung cấp Endpoint hủy vé mở (Sun World, VinWonders hiện tại yêu cầu thao tác hủy trên Portal đối tác kết hợp xác thực nhân sự).

---

# **3. TÍNH NĂNG HỆ THỐNG - ĐẶC TẢ CHI TIẾT TRƯỜNG DỮ LIỆU & QUY TẮC NGHIỆP VỤ**

---

## **3.1. PHÂN HỆ ĐẶT VÉ (BOOKING ENGINE)**

### **3.1.1. Màn hình Khám phá KDL (Trang chủ B2B - Catalog)**

**1. Mục đích**
Cung cấp cổng thông tin trực quan giúp Đại lý tra cứu, tìm kiếm nhanh các khu du lịch, công viên giải trí theo tập đoàn, địa phương, lọc theo ngày sử dụng và số lượng khách, hiển thị chính sách giá niêm yết và tỷ lệ hoa hồng đại lý.

**2. Thông tin dữ liệu đầu vào**

| Khối giao diện | Tên trường / Thành phần | Kiểu dữ liệu | Bắt buộc | Quy tắc hiển thị & Ràng buộc dữ liệu |
| :--- | :--- | :--- | :---: | :--- |
| **Thanh tìm kiếm** | Từ khóa tìm kiếm (Search Query) | String | Không | Nhập tên KDL, địa danh, tỉnh thành (VD: "Bà Nà Hills", "Phú Quốc"). Thiết kế dạng viên thuốc (`rounded-full`), viền cam thương hiệu `#F25C22`. Tự động lưu lịch sử tìm kiếm vào LocalStorage. |
| **Hashtag gợi ý** | Chip xu hướng (Trending Tags) | List Tag | Không | Các hashtag hot bấm tìm kiếm tức thì: `#BàNàHills`, `#VinWonders`, `#SunWorldFansipan`, `#CầuVàng`. |
| **Bộ lọc Tập đoàn** | Tập đoàn (Corporation) | Multi-select Dropdown / Checkbox | Không | Danh sách Tập đoàn: Sun World, VinWonders, NovaDreams, TTC World... Có quy tắc gộp các phân hệ trực thuộc (ví dụ Sun World và Sun World Bà Nà được chuẩn hóa thành 1 mục `Sun World`). |
| **Bộ lọc Ngày & Khách** | Ngày sử dụng (Usage Date) | Date Picker | Không | **Mặc định để trống**, không bắt buộc nhập. Nằm chung 1 dòng với Số lượng khách trên Desktop. |
| | Số lượng khách (Pax Count) | Number / Popover | Không | **Mặc định là 1 khách**. Popover bung nổi bên dưới (căn lề phải thẳng hàng Trigger Box), nền trắng, bo góc 16px, shadow-xl, chiều cao tối đa `max-height: 280px` có thanh cuộn dọc. Chia 4 đối tượng: Người lớn (Cao trên 1m4), Trẻ em (1m - 1m4), Người cao tuổi ($\ge 60$ tuổi), Em bé (Dưới 1m - Miễn phí). |
| **Sắp xếp xu hướng** | Tiêu chí sắp xếp (Sort By) | Select Box | Có | 4 giá trị mặc định: `Phổ biến nhất` (Default), `Mới nhất`, `Giá từ thấp đến cao`, `Giá từ cao đến thấp`. |

**3. Thẻ Khu du lịch (Card KDL Product Display)**
* *Ảnh đại diện (Thumbnail)*: Tỷ lệ 16:9, bo góc 16px, hiệu ứng zoom nhẹ khi hover.
* *Logo thương hiệu*: Đặt tại góc trên bên trái card (Logo Sun World, VinWonders...).
* *Tên Khu du lịch*: Chữ đậm `#0F172A`, font size 16px.
* *Địa điểm*: Tỉnh/Thành phố (Đà Nẵng, Phú Quốc, Nha Trang, Tây Ninh...).
* *Mức giá hiển thị*:
  * Giá từ (Giá Net đại lý): Số tiền đậm màu cam `#F25C22` (VD: `Từ 605.000 đ`).
  * Giá niêm yết: Số tiền gạch ngang màu xám `#94A3B8` (VD: `650.000 đ`).
* *Tỷ lệ hoa hồng / Chiết khấu*: Badge xanh ngọc hoặc cam nhạt (VD: `Hoa hồng tới 15%`).
* *Nút hành động*: Nút "Đặt vé ngay" chuyển hướng sang `booking.html?dest={destId}`.

---

### **3.1.2. Màn hình Chi tiết đặt vé (Booking Detail)**

**1. Mục đích**
Màn hình nghiệp vụ trung tâm cho phép Đại lý chọn Nhà cung cấp (Kho Techera vs Đối tác), chọn Ngày sử dụng với chính sách phụ thu linh hoạt, chọn Gói dịch vụ phân tầng, chọn Nhà hàng buffet & Khung giờ ăn, tùy chỉnh mức chiết khấu hoa hồng bán cho khách và kiểm soát dòng tiền đơn hàng.

**2. Thông tin dữ liệu đầu vào & Cấu trúc 4 Tiers Gói dịch vụ**

| Phân tầng (Tier) | Tên trường / Thành phần | Kiểu dữ liệu | Bắt buộc | Quy tắc hiển thị & Ràng buộc dữ liệu |
| :--- | :--- | :--- | :---: | :--- |
| **Nhà cung cấp** | Nhà cung cấp vé (Supplier) | Radio / Modal | Có | • `Kho nội bộ Techera`: Giá Net đại lý thấp hơn 2 - 4%, ưu tiên xuất vé tức thì từ kho dự trữ.<br>• `Đối tác KDL`: API kết nối trực tiếp cổng Tập đoàn. Nút đổi NCC hỗ trợ Modal/Drawer responsive. |
| **Ngày sử dụng** | Ngày sử dụng dịch vụ | Inline Calendar | Có | Lịch trực quan chọn ngày. Bấm vào tiêu đề tháng (VD: `Tháng 11/2026`) mở Popover bánh xe 2 cột (Month & Year picker) chọn nhanh tháng năm. |
| **Tier 1: Nhóm DV** | Nhóm dịch vụ (Service Group) | Tab Buttons | Có | 3 nhóm: `Vé vào cổng/Cáp treo (entrance)`, `Combo Cáp & Buffet (combo-buffet)`, `Chỉ Buffet ẩm thực (buffet-only)`. |
| **Tier 2: Thị trường** | Thị trường khách (Market Region) | Tab Buttons | Có | 3 phân vùng: `Địa phương (local)`, `Ngoại tỉnh/Toàn quốc (domestic)`, `Quốc tế (international/korea/china)`. |
| **Tier 3: Gói vé** | Danh sách gói vé khớp tùy chọn | Accordion Card | Có | Tiêu đề gói vé, tóm tắt điều kiện, số lượng allotment còn lại trong ngày. Nút `[Đổi]` cho phép chuyển đổi nhanh gói vé. |
| **Tier 4: Dining** | Nhà hàng buffet & Khung giờ | Radio Grid | Điều kiện | Bắt buộc khi gói vé thuộc nhóm ẩm thực (`combo-buffet` hoặc `buffet-only`):<br>• *Nhà hàng*: Four Seasons, Beer Plaza, Taiga, Arapang... (kèm chênh lệch giá nếu có).<br>• *Khung giờ ăn*: 11:00 - 12:30, 12:30 - 14:00, 14:00 - 15:30. Khung giờ hết chỗ (Capacity = 0) bị vô hiệu hóa (disabled). |

**3. Cấu hình Đối tượng vé & Thuật toán Chiết khấu hoa hồng đại lý**

Mỗi thẻ đối tượng vé (Người lớn, Trẻ em, Người cao tuổi) được thiết kế đồng nhất theo bố cục 3 hàng tinh gọn:

* **Hàng 1 — Đơn giá tóm tắt (Cố định không đổi)**:
  * Bên trái: Tên đối tượng vé (chữ đậm `#0F172A`) kèm điều kiện chiều cao/độ tuổi (màu cam).
  * Bên phải:
    $$\text{Thẻ hiển thị Giá Net (Cố định): } <\text{div class="text-xs font-bold text-[\#0F172A]"}> P_{\text{net}} \text{ đ} </\text{div}>$$
    Bên dưới là Giá niêm yết gạch ngang:
    $$\text{Hiển thị nếu } P_{\text{niêm yết}} > P_{\text{net}}: <\text{div class="text-[10px] text-[\#94A3B8] line-through"}> P_{\text{niêm yết}} \text{ đ} </\text{div}>$$
  * **Quy tắc bất biến (Invariable Rule)**: Thẻ giá tại Hàng 1 này **TUYỆT ĐỐI KHÔNG THAY ĐỔI** khi Đại lý kéo thanh trượt chiết khấu khách hàng. Giá Net và Giá niêm yết là thuộc tính gốc của vé tại ngày sử dụng.

* **Hàng 2 — Số lượng & Giá thực nhận / vé (Giá bán cho khách)**:
  * Bên trái: Bộ nút tăng giảm số lượng: Nút `[-]` (24x24px viền cam), ô số lượng (chữ đậm), nút `[+]` (24x24px nền cam đặc).
  * Bên phải:
    * Nhãn `GIÁ THỰC NHẬN / VÉ` đi kèm nút bấm tương tác `[Áp niêm yết]`: Thẻ `<button>` có `cursor-pointer`, hiệu ứng hover cam đậm. Cho phép click để reset riêng giá bán của từng dòng đối tượng về đúng $P_{\text{niêm yết}}$.
    * Ô nhập giá bán: Cho phép nhập tay giá bán thực tế thu của khách.

* **Hàng 3 — Mức giảm & Thành tiền**:
  * Bên trái: Badge trung tính hiển thị mức giảm trừ: `Giảm: {Tiền giảm} đ/vé`.
  * Bên phải: `Thành tiền: {Số lượng × Giá thực nhận} đ` (Số tiền màu cam đậm `#F25C19`).

* **Quy tắc Thuật toán Chiết khấu Khách hàng từ Hoa hồng Đại lý**:
  * Đại lý tùy chỉnh tỷ lệ chiết khấu $D\%$ ($0 \le D \le 100$, số nguyên).
  * Biên hoa hồng của Đại lý:
    $$\text{Margin} = P_{\text{niêm yết}} - P_{\text{net}}$$
  * Số tiền chiết khấu giảm cho khách hàng:
    $$\text{Tiền giảm} = \left\lfloor \frac{\text{Margin} \times D}{100 \times 1000} \right\rfloor \times 1000 \quad (\text{Làm tròn xuống bội số 1.000 đ})$$
  * Giá thực nhận / vé bán ra cho khách:
    $$P_{\text{thực nhận}} = P_{\text{niêm yết}} - \text{Tiền giảm}$$
  * Ràng buộc sàn chống bán phá giá / bán lỗ (Price Floor Validation):
    $$P_{\text{thực nhận}} \ge P_{\text{net}}$$
    *Nếu người dùng nhập tay giá thực nhận nhỏ hơn $P_{\text{net}}$, hệ thống lập tức hiển thị cảnh báo đỏ: "Không được thấp hơn giá Net sàn: ... đ" và vô hiệu hóa nút Tiếp tục thanh toán.*

* **Quy tắc Phụ thu theo Ngày sử dụng (Date Price Policy)**:
  * Ngày thường (Thứ 2 đến Thứ 6): Hệ số $\text{Multiplier} = 1.0$.
  * Ngày cuối tuần (Thứ 7, Chủ Nhật): Phụ thu $+8\%$ ($\text{Multiplier} = 1.08$).
  * Ngày Lễ Tết (20/11, 24/12, các ngày Lễ Quốc gia): Phụ thu $+15\%$ ($\text{Multiplier} = 1.15$).
  * Ngày cấm đặt / Bảo trì cáp treo: Cố định ngày 25 hàng tháng khóa đặt vé.

* **Các chức năng hành động**:
  * *Nút [Lưu đơn nháp]*: Lưu toàn bộ thông tin cấu hình vé vào CSDL với trạng thái `Đơn nháp (Draft)` và hiển thị ngay trên màn hình Danh sách đơn hàng.
  * *Nút [Thêm vào giỏ hàng]*: Thêm vé vào giỏ hàng kèm hiệu ứng bay nổi (Fly-to-cart animation), cập nhật badge số lượng giỏ hàng.
  * *Nút [TIẾP TỤC THANH TOÁN]*: Kiểm tra hợp lệ dữ liệu và chuyển trực tiếp sang màn hình Xác nhận đơn hàng.

---

### **3.1.3. Màn hình Giỏ hàng B2B (Cart Management)**

**1. Mục đích**
Quản lý danh sách các gói vé Đại lý đã lựa chọn, cho phép đặt cùng lúc nhiều khu du lịch, kiểm tra tồn kho allotment và thanh toán gộp.

**2. Danh sách trường dữ liệu & Quy tắc xử lý**
* *Bảo toàn dữ liệu*: Lưu trữ vĩnh viễn trong CSDL / LocalStorage, không bị mất khi tải lại trang (F5).
* *Bảo lưu mức chiết khấu*: Giữ nguyên tỷ lệ chiết khấu $D\%$ và đơn giá thực nhận đã tùy chỉnh từ trang chi tiết.
* *Checkbox chọn thanh toán*: Cho phép chọn tất cả (Select All) hoặc tích chọn từng mục để thanh toán riêng lẻ.
* *Chỉnh sửa số lượng*: Tăng giảm số lượng trực tiếp trong giỏ hàng, tự động kiểm tra giới hạn tồn kho (Stock limit).
* *Xóa mục*: Cho phép xóa từng mục vé hoặc làm trống giỏ hàng.
* *Tổng tiền giỏ hàng*:
  $$\text{Tổng thanh toán} = \sum_{i \in \text{Checked}} (\text{Số lượng}_i \times P_{\text{thực nhận}, i})$$

---

### **3.1.4. Màn hình Xác nhận đơn hàng & Thanh toán (Checkout & Payment)**

**1. Mục đích**
Màn hình xác nhận thông tin khách hàng nhận vé, thông tin xuất hóa đơn VAT, kiểm tra đối soát số dư ví / hạn mức công nợ và hoàn tất thanh toán.

**2. Bố cục giao diện & Bảng trường dữ liệu**

* **Chuẩn phong cách thiết kế Monochrome + Brand Accent**:
  * Nền tổng thể: `#F8FAFC`, card trắng `#FFFFFF`, viền xám mảnh `#E2E8F0`.
  * Điểm nhấn cam thương hiệu `#F25C22` chỉ áp dụng cho nút hành động chính, tổng tiền thanh toán và viền phương thức thanh toán đang chọn.
  * Bỏ toàn bộ icon trang trí rườm rà; các thông tin thị trường, nhà hàng, ngày dùng hiển thị dạng dòng trung tính ngăn cách bởi dấu chấm `•`.

| Cột hiển thị | Khối chức năng | Tên trường dữ liệu | Kiểu dữ liệu | Bắt buộc | Quy tắc kiểm tra tính hợp lệ (Validation) |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Cột trái** | **Thông tin khách hàng** | Họ và tên khách hàng | String | Có | Tối thiểu 2 từ, viết hoa chữ cái đầu. |
| | | Số điện thoại | String | Có | Đúng định dạng số điện thoại Việt Nam (10 chữ số, đầu 03, 05, 07, 08, 09). |
| | | Email nhận vé | Email | Có | Đúng định dạng email chuẩn RFC để nhận mã vé QR điện tử. |
| | | CCCD / Hộ chiếu | String | Điều kiện | Bắt buộc khi đặt vé thị trường Địa phương hoặc vé Người cao tuổi. |
| | | Ghi chú đơn hàng | Text | Không | Yêu cầu đặc biệt của khách hàng (chế độ ăn, xe lăn...). |
| | | Chọn khách quen CRM | Popover | Không | Cho phép click chọn nhanh khách hàng từ danh bạ CRM để tự động điền form. |
| | **Hóa đơn điện tử VAT** | Nhu cầu xuất hóa đơn | Switch | Có | Mặc định Tắt (Off). Khi bật On, mở khối nhập thông tin công ty. |
| | *(Khi bật xuất HĐ)* | Tên công ty / Doanh nghiệp | String | Có | Tên đầy đủ trên đăng ký kinh doanh. |
| | | Mã số thuế (MST) | String | Có | Chuỗi 10 hoặc 13 số hợp lệ theo chuẩn Tổng cục Thuế. |
| | | Địa chỉ doanh nghiệp | String | Có | Địa chỉ trụ sở chính đăng ký thuế. |
| | | Email nhận hóa đơn điện tử | Email | Có | Email phòng kế toán nhận file hóa đơn điện tử XML/PDF. |
| | **Chi tiết vé đặt mua** | Thông tin vé & dịch vụ | Display | - | Tên KDL, Tên gói vé, Dòng thông tin phụ: `{Thị trường} • {Nhà hàng} • {Khung giờ} • Ngày dùng: {dd/mm/yyyy}`. |
| | **Phương thức thanh toán**<br>*(Nằm ngay dưới Chi tiết vé)* | 1. Ví điện tử B2B (Techera Wallet) | Radio | - | Thanh toán tức thì bằng số dư ví nạp trước. Hệ thống kiểm tra: $\text{Số dư ví} \ge \text{Giá vốn Net đơn hàng}$. |
| | | 2. Hạn mức công nợ (Credit Line) | Radio | - | Ghi nợ vào tài khoản đại lý. Kiểm tra: $\text{Hạn mức khả dụng} \ge \text{Giá vốn Net}$. |
| | | 3. Cổng Bank Hub (VietQR tự động) | Radio | - | Hiển thị mã VietQR động có sẵn số tiền và mã đơn để quét thanh toán qua App Ngân hàng. |
| | | 4. Thẻ quốc tế / ATM nội địa | Radio | - | Chuyển tiếp cổng thanh toán bảo mật thẻ Visa/Mastercard/JCB. |
| **Cột phải** | **Tóm tắt thanh toán** | Tổng tiền bán khách | Currency | - | Tổng giá trị thực nhận thu từ khách hàng. |
| | | Giá vốn Net đại lý | Currency | - | Số tiền đại lý phải thanh toán cho Techera/Đối tác. |
| | | Lợi nhuận tạm tính | Currency | - | $\text{Lợi nhuận} = \text{Tổng tiền khách} - \text{Giá vốn Net}$. |
| | | Số tiền thanh toán cuối cùng | Currency | - | Hiển thị số to đậm màu `#0F172A`, điểm nhấn cam `#F25C22`. |
| | **Nút thanh toán** | [XÁC NHẬN & THANH TOÁN] | Button | - | Nút cam full-width. Khi bấm, hệ thống khóa màn hình, trừ tiền ví/công nợ, sinh mã đơn `ORD-YYMMDD-XXXX`, tạo mã vé QR và chuyển sang trang E-ticket. |

---

### **3.1.5. Màn hình Vé điện tử E-ticket & Dịch vụ QR (Customer QR)**

**1. Mục đích**
Hiển thị giao diện vé điện tử dành cho khách hàng sử dụng khi check-in tại cổng kiểm soát cáp treo và nhà hàng ẩm thực của KDL.

**2. Thông tin hiển thị & Tiện ích**
* *Header*: Tên Khu du lịch, Mã đơn hàng, Ngày sử dụng dịch vụ, Trạng thái đơn.
* *Thông tin khách hàng*: Tên người nhận vé, Số điện thoại.
* *Khối mã QR từng vé*: Mỗi vé tương ứng với một mã QR/Barcode riêng biệt kèm số seri duy nhất, loại đối tượng (Người lớn, Trẻ em, Cao tuổi) và thông tin dịch vụ đi kèm (Cáp treo khứ hồi, Buffet trưa Four Seasons...).
* *Trạng thái vé con*: `Chưa sử dụng`, `Đã qua cổng`, `Đã hủy`, `Chờ hoàn`.
* *Công cụ hành động*:
  * Tải ảnh vé QR (Download Image/PDF).
  * Gửi vé qua Email / Zalo cho khách hàng.
  * In vé trực tiếp ra khổ A4 / POS 80mm.

---

## **3.2. PHÂN HỆ QUẢN LÝ ĐƠN HÀNG & YÊU CẦU HOÀN/HỦY**

### **3.2.1. Quản lý Danh sách đơn hàng (Orders Management)**

**1. Mục đích**
Cung cấp công cụ quản lý toàn bộ vòng đời đơn hàng đặt vé phát sinh từ tất cả các kênh bán (Đại lý B2B, Website B2C, CTV Affiliate, Bán nội bộ).

**2. Bảng trường dữ liệu danh sách đơn hàng**

| Tên cột / Trường dữ liệu | Kiểu dữ liệu | Ý nghĩa & Quy tắc hiển thị |
| :--- | :--- | :--- |
| **Mã đơn hàng** | String (PK) | Mã chuẩn hệ thống: `ORD-YYMMDD-XXXX` (VD: `ORD-261120-8392`). Có nút copy nhanh. |
| **Thời gian tạo** | Datetime | Giờ, Ngày/Tháng/Năm tạo đơn hàng (VD: `14:32 20/11/2026`). |
| **Kênh bán / Nguồn** | Badge | `Đại lý B2B`, `Website B2C`, `CTV / KOL`, `Nội bộ (Sale/MA)`. |
| **Khách hàng** | String | Họ tên khách hàng kèm Số điện thoại và Email liên hệ. |
| **Khu du lịch & Vé** | String | Tên KDL, tên gói dịch vụ và tổng số lượng vé (VD: `Sun World Bà Nà Hills - Combo Cáp & Buffet (3 vé)`). |
| **Ngày sử dụng** | Date | Ngày khách hàng sử dụng vé tại KDL (`dd/mm/yyyy`). |
| **Tổng tiền thu khách** | Currency | Tổng số tiền thu của khách hàng theo giá thực nhận. |
| **Giá vốn Net** | Currency | Chi phí giá vốn đại lý thanh toán cho hệ thống. |
| **Lợi nhuận gộp** | Currency | Chênh lệch giữa Doanh thu thu khách và Giá vốn Net. |
| **Hình thức thanh toán** | Badge | `Ví điện tử`, `Hạn mức công nợ`, `Bank Hub VietQR`, `Thẻ tín dụng`. |
| **Trạng thái đơn hàng** | Badge | 8 trạng thái: `Đơn nháp`, `Chờ thanh toán`, `Đang xử lý`, `Đã xác nhận`, `Đã xuất vé`, `Hoàn thành`, `Đã hủy`, `Hoàn tiền`. |
| **Hành động** | Action Buttons | Xem chi tiết (Icon con mắt), Tải mã vé QR, Xuất vé ngay, Hủy đơn hàng, Tạo yêu cầu Hoàn/Hủy vé, Xuất hóa đơn. |

**3. Modal Chi tiết đơn hàng (Order Detail Modal)**
* Xem thông tin chi tiết từng vé con (Mã ticket ID, Mã vạch Barcode, Đối tượng, Đơn giá niêm yết, Đơn giá Net, Giá bán khách).
* Nhật ký dòng tiền và thanh toán của đơn hàng (Mã giao dịch ví, Thời gian trừ tiền, Người thực hiện).
* Thông tin xuất hóa đơn VAT đã đăng ký.

---

### **3.2.2. Quy trình Xử lý Yêu cầu Hoàn/Hủy vé Đa tầng (Refund Requests)**

**1. Mục đích**
Quản lý quy trình kiểm soát chặt chẽ việc hoàn/hủy vé giữa Đại lý, Phòng Kinh doanh, Phòng Kế toán và Tập đoàn đối tác KDL nhằm đảm bảo tính toàn vẹn tài chính, thu hồi mã vé và giảm thiểu rủi ro thất thoát.

**2. Quy trình 4 bước liên phòng ban**

```mermaid
sequenceDiagram
    autonumber
    actor AG as Đại lý / Kho MA
    actor SALE as Phòng Kinh Doanh (Sale Admin)
    actor CORP as Tập đoàn KDL (Sun / Vin)
    actor ACC as Phòng Kế Toán (Accountant)
    
    AG->>SALE: Tạo yêu cầu Hoàn/Hủy vé (Chọn vé, lý do, đính kèm chứng từ)
    Note over SALE: Trạng thái: Chờ Kinh doanh thẩm định
    SALE->>CORP: Kiểm tra điều kiện chính sách & Thực hiện lệnh hủy vé trên Portal KDL
    CORP-->>SALE: Xác nhận hủy thành công, cung cấp Mã hủy & Mức phạt KDL
    SALE->>SALE: Nhập phí phạt KDL, tính số tiền hoàn dự kiến
    SALE->>ACC: Chuyển tiếp hồ sơ sang Kế toán phê duyệt
    Note over ACC: Trạng thái: Chờ Kế toán đối soát & hoàn tiền
    ACC->>CORP: Đối soát số tiền hoàn từ Tập đoàn về tài khoản Top-up
    ACC->>ACC: Xác nhận giá hoàn thực tế, đính kèm Ủy nhiệm chi / Chứng từ
    ACC->>AG: Phê duyệt hoàn tất: Cộng tiền vào Ví B2B hoặc Hoàn hạn mức công nợ
    Note over AG: Trạng thái: Đã hoàn tiền (Refunded)
```

**3. Bảng trường dữ liệu Yêu cầu Hoàn/Hủy vé**

| Giai đoạn xử lý | Tên trường dữ liệu | Kiểu dữ liệu | Bắt buộc | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :---: | :--- |
| **Bước 1: Tạo yêu cầu** | Mã yêu cầu (Refund ID) | String (PK) | Tự động | Chuẩn: `RF-YYMMDD-XXXX` (VD: `RF-261120-1092`). |
| *(Đại lý thực hiện)* | Mã đơn hàng gốc | String (FK) | Có | Liên kết đơn hàng ở trạng thái `Đã xuất vé` hoặc `Đã thanh toán`. |
| | Danh sách vé cần hủy | Multi-select | Có | Chọn từng mã vé cụ thể trong đơn hàng cần hoàn/hủy. |
| | Số lượng vé hủy | Number | Có | Tối thiểu 1 vé, tối đa bằng tổng số vé hợp lệ chưa sử dụng của đơn. |
| | Lý do hoàn/hủy | Dropdown | Có | 5 lý do chuẩn: `Khách đổi lịch trình`, `Thời tiết xấu/Bão KDL đóng cửa`, `Sự cố kỹ thuật cáp treo`, `Khách ốm/Lý do y tế (kèm giấy)`, `Lỗi thao tác đặt nhầm`. |
| | Đơn giá hoàn đề xuất | Currency | Không | Mức giá Đại lý mong muốn được hoàn lại. |
| | Tài liệu minh chứng | File Upload | Điều kiện | Bắt buộc đối với lý do y tế hoặc sự cố KDL (Ảnh chụp xác nhận của KDL, giấy khám bệnh...). |
| **Bước 2: Kinh doanh duyệt** | Thao tác trên Portal KDL | Checkbox | Có | Xác nhận đã hoàn thành việc thao tác hủy vé vật lý trên Portal của Sun/Vin. |
| *(Sale Admin thực hiện)* | Mã xác nhận hủy Tập đoàn | String | Có | Mã tham chiếu lệnh hủy trên hệ thống đối tác. |
| | Phí phạt từ Tập đoàn | Currency | Có | Số tiền phạt KDL trừ lại (VD: $10\%$, $20\%$ hoặc số tiền cố định/vé). |
| | Số tiền hoàn dự kiến từ KDL | Currency | Tự động | $\text{Hoàn từ KDL} = \text{Giá Net vé} - \text{Phí phạt KDL}$. |
| | Số tiền hoàn dự kiến cho ĐL | Currency | Có | Số tiền tính toán trả lại cho Đại lý sau khi khấu trừ phí xử lý (nếu có). |
| | Trạng thái chuyển tiếp | Select | Có | `Duyệt & Chuyển Kế toán` hoặc `Từ chối yêu cầu` (bắt buộc nhập lý do từ chối). |
| **Bước 3: Kế toán duyệt** | Đối chiếu tiền hoàn Top-up | Checkbox | Có | Xác nhận Tập đoàn đã cộng tiền hoàn trả vào tài khoản kết nối Top-up. |
| *(Accountant thực hiện)* | Số tiền hoàn thực tế cho ĐL | Currency | Có | Số tiền chốt cuối cùng hoàn trả cho Đại lý. |
| | Hình thức hoàn trả | Select | Có | • `Hoàn vào Ví điện tử B2B`: Tự động cộng số dư ví khả dụng.<br>• `Hoàn hạn mức công nợ`: Giảm dư nợ hiện tại, tăng hạn mức khả dụng. |
| | Chứng từ hoàn tiền | File Upload | Có | Đính kèm file ảnh Ủy nhiệm chi hoặc biên lai chuyển khoản ngân hàng. |
| | Trạng thái phê duyệt | Select | Có | `Phê duyệt hoàn tất` hoặc `Trả hồ sơ yêu cầu bổ sung`. |

---

### **3.2.3. Quản lý Danh sách đơn lỗi (Error Orders Management)**

**1. Mục đích**
Theo dõi, giám sát và xử lý tập trung toàn bộ các đơn hàng phát sinh sự cố kỹ thuật hoặc nghiệp vụ trong quá trình đặt vé và thanh toán (lỗi kết nối API đối tác, lỗi gạch vé KDL, trừ tiền ví nhưng không xuất được vé, hết tồn kho Allotment...).

**2. Bảng trường dữ liệu Quản lý Đơn lỗi**

| Tên trường dữ liệu | Kiểu dữ liệu | Bắt buộc | Ý nghĩa & Quy tắc kiểm tra |
| :--- | :--- | :---: | :--- |
| **Mã đơn hàng lỗi** | String (PK) | Có | Mã đơn hệ thống: `ORD-YYMMDD-XXXX`. |
| **Thời gian phát sinh** | Datetime | Có | Giờ, ngày/tháng/năm xảy ra lỗi kỹ thuật. |
| **Đại lý đặt vé** | String | Có | Mã đại lý và Tên đại lý thực hiện giao dịch. |
| **Khu du lịch & Gói vé** | String | Có | Tên KDL, tên gói dịch vụ và số lượng vé trong đơn. |
| **Phân loại sự cố (Error Type)** | Badge | Có | • `Lỗi API Đối tác (API Timeout/Error)`: Đối tác KDL không phản hồi hoặc trả về mã lỗi.<br>• `Hết Allotment tồn kho`: Vé trong ngày đã bị KDL đóng bán hoặc hết công suất.<br>• `Lỗi gạch vé / Cấp mã QR`: Hệ thống đã trừ tiền nhưng không thể sinh mã QR vé.<br>• `Lỗi thanh toán ngân hàng`: Trừ tiền Bank Hub thất bại hoặc lệch số tiền. |
| **Số tiền ảnh hưởng** | Currency | Có | Giá vốn Net đã trừ ví hoặc số tiền khách đã chuyển khoản. |
| **Trạng thái xử lý** | Badge | Có | 4 trạng thái: `Chờ xử lý (Pending)`, `Đang khắc phục (In Progress)`, `Đã xuất bù vé (Resolved)`, `Đã hoàn tiền ngay (Refunded)`. |
| **Nhật ký lỗi (Error Log Trace)** | Text / JSON | Có | Mã phản hồi HTTP (VD: `500 Internal Error`, `ERR_ALLOTMENT_EXCEEDED`), mô tả chi tiết từ API đối tác. |
| **Người xử lý & Ghi chú** | String | Không | Nhân viên IT Admin hoặc Sale Admin phụ trách xử lý. |

**3. Quy tắc nghiệp vụ xử lý Đơn lỗi (Business Rules)**
* **BR-ERR-01 (Tự động hoàn ví khi hết vé)**: Trường hợp API đối tác phản hồi lỗi hết Allotment hoặc từ chối giữ chỗ sau khi hệ thống đã trừ tiền ví, hệ thống tự động kích hoạt lệnh hoàn trả $100\%$ giá vốn Net vào Ví điện tử B2B của Đại lý trong vòng 60 giây và cập nhật trạng thái đơn thành `Đã hoàn tiền`.
* **BR-ERR-02 (Cơ chế thử lại có kiểm soát - Retry Mechanism)**: Cung cấp nút hành động **[Thử lại (Retry)]** cho IT Admin thực hiện gọi lại API xuất vé đối tác (tối đa 3 lần theo thuật toán Exponential Backoff).
* **BR-ERR-03 (Bắn cảnh báo khẩn cấp)**: Khi phát sinh đơn lỗi nghiêm trọng (lỗi gạch vé hoặc lỗi trừ tiền sai), hệ thống lập tức gửi thông báo đẩy (Push Notification) đến tài khoản Admin và kênh cảnh báo nội bộ để nhân sự can thiệp trong vòng 5 phút.

---

## **3.3. PHÂN HỆ DÒNG TIỀN, THANH TOÁN & CÔNG NỢ**

### **3.3.1. Quản lý Lịch sử dòng tiền (Cashflow Management)**

**1. Mục đích**
Quản lý tập trung toàn bộ dòng tiền Thu - Chi của hệ thống Kho Tổng, phân loại nghiệp vụ, lập Phiếu Thu/Chi động và quản lý trạng thái xuất hóa đơn.

**2. Hệ thống Card chỉ số tổng quan**
1. *Tổng giao dịch*: Tổng số lượng giao dịch Thu/Chi phát sinh trong khoảng thời gian lọc.
2. *Tổng thu*: Tổng số tiền thực thu từ các giao dịch thành công.
3. *Tổng chi*: Tổng số tiền thực chi từ các giao dịch thành công.
4. *Dự kiến thu*: Tổng các khoản phải thu đang chờ thanh toán.
5. *Dự kiến chi*: Tổng các khoản phải chi (giá vốn nhập vé, hoa hồng CTV, hoàn tiền chờ duyệt).
6. *Tỷ lệ hóa đơn*: Tỷ lệ % hóa đơn đã xuất trên tổng đơn có yêu cầu xuất hóa đơn.

**3. Quản lý Danh mục Loại Phiếu Thu / Chi**

| Nhóm | Mã Thu/Chi | Tên loại phiếu | Mã định danh hệ thống (`Tên + Mã`) | Ý nghĩa nghiệp vụ |
| :--- | :--- | :--- | :--- | :--- |
| **Thu** | `TOPUP_AG` | Nạp tiền ví Đại lý | `Nạp tiền ví Đại lý TOPUP_AG` | Tiền Đại lý nạp vào ví B2B qua Bank Hub / chuyển khoản. |
| **Thu** | `REFUND_CORP` | Hoàn tiền từ Tập đoàn | `Hoàn tiền từ Tập đoàn REFUND_CORP` | Tập đoàn KDL hoàn tiền vé hủy về tài khoản kết nối. |
| **Thu** | `RETAIL_CUST` | Thu tiền Khách lẻ B2C | `Thu tiền Khách lẻ B2C RETAIL_CUST` | Khách lẻ thanh toán mua vé qua Website/App B2C. |
| **Thu** | `ADJUST_ADD` | Thu điều chỉnh tăng | `Thu điều chỉnh tăng ADJUST_ADD` | Thu bù chênh lệch vé, phạt vi phạm hợp đồng. |
| **Chi** | `TOPUP_CORP` | Nạp tiền đối tác Tập đoàn | `Nạp tiền đối tác Tập đoàn TOPUP_CORP` | Nạp tiền quỹ Top-up sang tài khoản Sun World / VinWonders. |
| **Chi** | `REFUND_AG` | Chi hoàn tiền Đại lý | `Chi hoàn tiền Đại lý REFUND_AG` | Hoàn tiền vé hủy về ví hoặc công nợ cho Đại lý. |
| **Chi** | `REFUND_CUST` | Chi hoàn tiền Khách lẻ | `Chi hoàn tiền Khách lẻ REFUND_CUST` | Hoàn tiền vé cho khách đặt qua kênh B2C. |
| **Chi** | `COMM_KOL` | Chi hoa hồng CTV/KOL | `Chi hoa hồng CTV/KOL COMM_KOL` | Trả hoa hồng tiếp thị liên kết định kỳ. |
| **Chi** | `EXP_VOUCHER` | Chi phí mã Voucher | `Chi phí mã Voucher EXP_VOUCHER` | Khấu trừ ngân sách khuyến mãi tài trợ đơn hàng. |

**4. Quy tắc Tạo Phiếu Thu / Chi động (Dynamic Fields Validation)**

Khi Kế toán nhấn **[Tạo phiếu]**, hệ thống hiển thị form nhập liệu động phụ thuộc vào Loại phiếu được chọn:
* *Nếu chọn `Nạp tiền đối tác (TOPUP_CORP)`*:
  * Bắt buộc chọn Tập đoàn KDL (Sun World, VinWonders, NovaDreams...). Nếu chọn VinWonders, hiển thị thêm Dropdown chọn Khu du lịch con.
  * **Ngày chứng từ (Document Date)**: Date Picker, tùy chọn ngày phát sinh chứng từ kế toán.
  * **Ngày sát hạch (Audit/Verification Date)**: Date Picker, tùy chọn ngày kiểm tra đối soát.
  * **Quy tắc ràng buộc logic (BR-CF-01)**:
    $$\text{Ngày sát hạch} > \text{Ngày chứng từ}$$
    *Nếu người dùng chọn Ngày sát hạch nhỏ hơn hoặc bằng Ngày chứng từ ($\le$), hệ thống lập tức hiển thị Pop-up cảnh báo đỏ và chặn lưu phiếu.*
* *Nếu chọn `Nạp tiền ví Đại lý (TOPUP_AG)`*: Bắt buộc chọn Đại lý thụ hưởng.
* *Nếu chọn `Chi hoa hồng CTV/KOL`*: Bắt buộc chọn Tên CTV/KOL trong danh bạ.
* *Trường Hình thức thanh toán*:
  * Chọn `Ví điện tử`: Tiền được tự động hạch toán cộng/trừ số dư ví ngay lập tức.
  * Chọn `Chuyển khoản`: Bắt buộc nhập Ngân hàng, Số tài khoản, Tên chủ tài khoản.
  * Chọn `Tiền mặt` hoặc `Thẻ tín dụng`.

---

### **3.3.2. Quản lý Ví điện tử B2B & Hạn mức Công nợ (Wallet & Credit Management)**

**1. Mục đích**
Quản lý số dư tiền gửi trước và cấp hạn mức công nợ linh hoạt cho Đại lý, kiểm soát rủi ro thanh khoản và tự động hóa quy trình reset công nợ.

**2. Các chỉ số tài chính của Đại lý**
* **Số dư ví khả dụng (Available Balance)**: Tiền thực nạp có sẵn để trừ thanh toán đơn hàng:
  $$\text{Số dư ví mới} = \text{Số dư ví cũ} + \text{Nạp tiền} - \text{Thanh toán vé} + \text{Hoàn vé}$$
* **Hạn mức công nợ được cấp (Credit Limit)**: Hạn mức tối đa Đại lý được phép mua vé nợ (VD: 50.000.000 đ).
* **Dư nợ hiện tại (Outstanding Debt)**: Tổng số tiền vé Đại lý đã mua bằng công nợ nhưng chưa thanh toán đối soát:
  $$\text{Dư nợ mới} = \text{Dư nợ cũ} + \text{Mua vé công nợ} - \text{Thanh toán trả nợ}$$
* **Hạn mức công nợ khả dụng (Available Credit)**:
  $$\text{Hạn mức khả dụng} = \text{Credit Limit} - \text{Dư nợ hiện tại}$$

**3. Cơ chế Giám sát & Cảnh báo Ngưỡng an toàn Công nợ (Credit Threshold Alert)**

$$\text{Tỷ lệ sử dụng công nợ (\%)} = \frac{\text{Dư nợ hiện tại}}{\text{Hạn mức công nợ (Credit Limit)}} \times 100\%$$

| Ngưỡng tỷ lệ | Mức độ cảnh báo | Màu sắc nhận diện | Hành động & Chế tài hệ thống |
| :---: | :---: | :---: | :--- |
| **Dưới 70%** | An toàn (Safe) | Xanh lá (`#10B981`) | Đại lý đặt vé bình thường, không có cảnh báo. |
| **70% - 89%** | Cảnh báo (Warning) | Vàng cam (`#F59E0B`) | Hiển thị thông báo nhắc nhở Đại lý sắp chạm hạn mức, đề nghị thanh toán bớt công nợ. |
| **Từ 90% trở lên** | Nguy hiểm (Critical) | Đỏ rực (`#EF4444`) | Bắn cảnh báo khẩn cấp đến phòng Kế toán và Đại lý. Nếu đạt $100\%$, hệ thống **TỰ ĐỘNG KHÓA** phương thức thanh toán bằng công nợ. |

**4. Quy trình Reset Công nợ (Debt Settlement & Reset)**
* Kế toán thực hiện định kỳ (chu kỳ 7 ngày, 15 ngày, 30 ngày) hoặc khi Đại lý chuyển khoản trả nợ.
* Kế toán vào màn hình Quản lý Công nợ ⟶ Nhấn nút **[Reset công nợ]** ⟶ Nhập số tiền Đại lý thanh toán, số tham chiếu giao dịch ngân hàng, đính kèm biên lai ⟶ Nhấn **[Xác nhận]**.
* Hệ thống tự động giảm Dư nợ hiện tại, khôi phục Hạn mức công nợ khả dụng và lưu vết vào bảng *Lịch sử Reset công nợ*.

---

### **3.3.3. Hệ thống Bank Hub (Tự động hóa Giao dịch Ngân hàng)**

**1. Mục đích**
Kết nối trực tiếp tài khoản ngân hàng của Techera qua Open API / Webhook, tự động nhận diện giao dịch chuyển khoản nạp tiền và khớp lệnh cộng tiền ví cho Đại lý trong 5 giây mà không cần con người can thiệp thủ công.

**2. Quy tắc sinh mã VietQR và Xử lý Webhook Khớp lệnh tự động**

* **Cú pháp chuyển khoản chuẩn hóa (Syntax Rule)**:
  $$\text{Nội dung CK: } \mathbf{TECHERA \ [M\tilde{A}\_\DH\text{ẠI\_LÝ]}} \quad \text{(VD: } \mathbf{TECHERA \ AG1082}\text{)}$$
* **Quy trình khớp lệnh nạp ví tự động**:
  1. Khi Đại lý chuyển khoản qua VietQR, Ngân hàng gửi một Webhook HTTP POST chứa payload dữ liệu (Số tiền, Nội dung, Thời gian, Mã giao dịch ngân hàng) đến Endpoint của Bank Hub.
  2. Bank Hub trích xuất nội dung chuyển khoản theo Regex: `TECHERA\s+([A-Z0-9]+)`.
  3. Hệ thống tìm kiếm Mã đại lý tương ứng trong CSDL.
  4. Nếu tìm thấy: Tự động cộng số tiền vào Số dư ví khả dụng của Đại lý, sinh Phiếu thu dòng tiền loại `TOPUP_AG`, ghi log trạng thái `Khớp lệnh thành công (Matched)`, gửi thông báo tức thời cho Đại lý.
  5. Nếu không khớp cú pháp hoặc sai mã đại lý: Chuyển giao dịch vào danh sách *Chờ tra soát thủ công (Pending Review)* để Kế toán xử lý bằng tay.

---

### **3.3.4. Quản lý Yêu cầu nạp số dư (Top-up Balance Requests)**

**1. Mục đích**
Quản lý danh sách các lệnh đề nghị nạp tiền vào ví B2B từ Đại lý thông qua hình thức chuyển khoản thủ công, ủy nhiệm chi hoặc nộp tiền mặt trực tiếp cần sự phê duyệt và xác nhận của Phòng Kế toán trước khi hạch toán cộng tiền.

**2. Bảng trường dữ liệu Yêu cầu Nạp số dư**

| Tên trường dữ liệu | Kiểu dữ liệu | Bắt buộc | Ý nghĩa & Quy tắc nghiệp vụ |
| :--- | :--- | :---: | :--- |
| **Mã yêu cầu nạp tiền** | String (PK) | Tự động | Chuẩn: `TOPUP-REQ-YYMMDD-XXXX` (VD: `TOPUP-REQ-261120-0012`). |
| **Thời gian tạo yêu cầu** | Datetime | Tự động | Giờ, ngày/tháng/năm Đại lý gửi lệnh nạp tiền. |
| **Mã & Tên Đại lý** | String (FK) | Có | Định danh đối tác B2B yêu cầu nạp tiền. |
| **Số tiền yêu cầu nạp** | Currency | Có | Số tiền nạp tối thiểu: $500.000$ đ, không giới hạn tối đa. |
| **Ngân hàng thụ hưởng** | Dropdown | Có | Tài khoản ngân hàng của Techera mà Đại lý đã chuyển vào (VCB, MB, TCB...). |
| **Mã tham chiếu ngân hàng** | String | Có | Mã giao dịch ngân hàng (FT number / Transaction Reference). |
| **Chứng từ nộp tiền** | File Upload | Có | Ảnh chụp biên lai chuyển tiền, ảnh chụp ủy nhiệm chi ngân hàng có dấu mộc. |
| **Ghi chú nạp tiền** | Text | Không | Diễn giải chi tiết lý do nạp tiền hoặc ghi chú của Đại lý. |
| **Trạng thái yêu cầu** | Badge | Có | 3 trạng thái: `Chờ duyệt (Pending)`, `Đã duyệt & Cộng ví (Approved)`, `Từ chối duyệt (Rejected)`. |
| **Kế toán duyệt & Thời gian** | String | Tự động | Thông tin nhân viên kế toán xử lý và thời điểm phê duyệt. |
| **Lý do từ chối (nếu có)** | Text | Điều kiện | Bắt buộc nhập khi Kế toán bấm Từ chối (VD: "Chưa nhận được tiền vào tài khoản", "Lệch số tiền thực nhận"...). |

**3. Quy tắc nghiệp vụ duyệt Nạp số dư (Business Rules)**
* **BR-TOP-01 (Kiểm soát phê duyệt kép)**: Khi Kế toán bấm nút **[Duyệt nạp tiền]**, hệ thống hiển thị modal xác nhận yêu cầu đối chiếu lại sao kê ngân hàng ⟶ Nhấn [Xác nhận] ⟶ Hệ thống tự động cộng số tiền vào Số dư ví khả dụng của Đại lý ngay lập tức.
* **BR-TOP-02 (Tự động sinh phiếu Thu dòng tiền)**: Ngay khi lệnh nạp tiền được duyệt thành công, hệ thống tự động sinh một giao dịch Thu trong Sổ giao dịch dòng tiền loại `TOPUP_AG` kèm mã tham chiếu liên kết.
* **BR-TOP-03 (Thông báo thời gian thực)**: Hệ thống tự động gửi Push Notification và Email thông báo nạp ví thành công cho Đại lý trong vòng 3 giây.

---

## **3.4. PHÂN HỆ BÁO CÁO & PHÂN TÍCH QUẢN TRỊ (BI & ANALYTICS)**

### **3.4.1. Dashboard Tổng quan Điều hành**

**1. Hệ thống Card chỉ số tăng trưởng (KPI Cards)**
* **Tổng doanh thu:**
  $$\text{Tổng doanh thu} = \sum \text{Doanh thu đơn [Đã thanh toán]} + \sum \text{Doanh thu đơn [Đã xuất vé]}$$
* **Tổng vé bán ra:**
  $$\text{Tổng vé} = \sum \text{Số lượng vé của các đơn [Đã xuất vé] trong kỳ lọc}$$
* **Số Đại lý/CTV hoạt động:**
  $$\text{Đại lý Active} = \text{Đếm số lượng đối tác B2B có phát sinh tối thiểu 01 đơn hàng trong kỳ lọc}$$
* **Tỷ lệ hoàn thành đơn (%):**
  $$\text{Tỷ lệ hoàn thành} = \frac{\text{Số đơn [Đã xuất vé]} + \text{Số đơn [Hoàn thành]}}{\text{Tổng đơn phát sinh}} \times 100\%$$
* **Tỷ lệ tăng trưởng so với kỳ trước (%):**
  $$\text{Tăng trưởng} = \frac{\text{Chỉ số kỳ này} - \text{Chỉ số kỳ trước}}{\text{Chỉ số kỳ trước}} \times 100\%$$
  *(Nếu kỳ trước $= 0$ và kỳ này $> 0$, hiển thị $+100\%$; nếu cả 2 kỳ đều $= 0$, hiển thị $0\%$ tránh lỗi chia cho 0).*

**2. Biểu đồ xu hướng Doanh thu đa kênh (Multi-channel Trend Chart)**
* Đường biểu diễn doanh thu theo thời gian phân tách 4 kênh: Kênh Đại lý B2B, Kênh CTV/KOL Affiliate, Kênh Booking B2C, Kênh Bán nội bộ.
* Đường tổng hợp toàn hệ thống (Total Revenue).

**3. Bảng xếp hạng Top Doanh thu Đối tác**
* Thứ hạng (Top 1, 2, 3...).
* Mã đối tác, Tên đại lý / KOL, Kênh bán hàng.
* Sản lượng vé tiêu thụ, Tổng doanh thu (VNĐ), Tốc độ tăng trưởng (%), Tỷ lệ đơn thành công.

---

### **3.4.2. Báo cáo Phân tích Chuyên sâu (Advanced Analytics)**

**1. Ma trận phụ thuộc Bộ lọc phân tầng (Cascading Filter Logic)**

| Lựa chọn Kênh bán | Lựa chọn Phân loại con (Loại) | Danh sách Nhân viên phụ trách khả dụng |
| :--- | :--- | :--- |
| **Website B2C** | Booking (Khách lẻ tự đặt) | *(Khóa trống - Không hiển thị)* |
| **Website B2C** | App Mobile | *(Khóa trống - Không hiển thị)* |
| **Website B2C** | CTV / Affiliate | Danh sách các CTV / KOL |
| **Đại lý (TA B2B)** | *(Khóa trống - Bỏ qua)* | Danh sách Tên các Đại lý B2B |
| **Nội bộ** | Sale Direct | Danh sách Nhân viên Kinh doanh (Sale Admin) |
| **Nội bộ** | M.A (Quản trị kho) | *(Khóa trống - Không hiển thị)* |

**2. Nhóm Biểu đồ phân tích kinh doanh**
* *Lợi nhuận đóng góp (Gross Profit by Channel)*: Biểu đồ thanh ngang thể hiện số tiền lợi nhuận gộp và tỷ trọng phần trăm theo từng kênh bán.
* *Doanh thu đóng góp (Revenue Contribution)*: So sánh doanh số thuần giữa các đối tác và kênh phân phối.
* *Tỷ lệ sản lượng theo Vé (Ticket SKU Volume)*: Đo lường cơ cấu số lượng vé bán ra của từng loại vé (Cáp treo, Combo Buffet, Vé trẻ em, Vé người lớn).
* *Doanh thu theo Khu du lịch (Site Revenue)*: Doanh thu chi tiết tại từng KDL (Bà Nà Hills, Fansipan, Núi Bà Đen, Phú Quốc, VinWonders Nha Trang...).
* *Cơ cấu doanh thu theo Tập đoàn (Donut Chart)*: Tỷ trọng phần trăm đóng góp giữa Sun World, VinWonders, NovaDreams, TTC World...

---

### **3.4.3. Báo cáo Xuất vé & Đối soát Cổng kiểm soát (Ticket Issuance Report)**

**1. Mục đích**
Đối soát từng mã vé phát hành với số liệu thực tế tại cổng kiểm soát vé của Tập đoàn đối tác để phát hiện vé chưa sử dụng, vé lỗi hoặc chênh lệch dữ liệu.

**2. Bảng trường dữ liệu Báo cáo Xuất vé**
* Mã vé điện tử (Ticket Serial / Barcode).
* Mã đơn hàng liên kết (`ORD-...`).
* Tên Khu du lịch & Tên gói vé.
* Phân loại đối tượng vé (Người lớn, Trẻ em, Người cao tuổi).
* Thời gian xuất vé (Datetime phát hành mã QR).
* Ngày sử dụng vé đăng ký.
* Thời gian kích hoạt qua cổng (Scan Datetime tại turnstile của KDL).
* Trạng thái sử dụng: `Đã sử dụng (Used)`, `Chưa sử dụng (Unused)`, `Hết hạn sử dụng (Expired)`, `Đã thu hồi (Revoked)`.
* Trạng thái đối soát: `Khớp dữ liệu (Matched)`, `Lệch thời gian`, `Lệch số tiền`.

---

## **3.5. PHÂN HỆ QUẢN TRỊ ĐỐI TÁC, ĐẠI LÝ & HỆ SINH THÁI**

### **3.5.1. Quản lý Đại lý B2B (Agencies Management)**

**1. Phân cấp bậc Đại lý & Chính sách giá (Tiering Policy)**
* **Hạng Kim Cương (Diamond)**: Doanh thu tích lũy $\ge 1$ tỷ/tháng ⟶ Hoa hồng cao nhất, cấp Hạn mức công nợ 200 triệu, hỗ trợ công nợ 30 ngày.
* **Hạng Vàng (Gold)**: Doanh thu tích lũy $\ge 500$ triệu/tháng ⟶ Hạn mức công nợ 100 triệu, chu kỳ 15 ngày.
* **Hạng Bạc (Silver)**: Doanh thu tích lũy $\ge 100$ triệu/tháng ⟶ Hạn mức công nợ 30 triệu, chu kỳ 7 ngày.
* **Hạng Đồng (Bronze)**: Đại lý mới ⟶ Chỉ thanh toán qua Ví điện tử nạp trước, chưa cấp công nợ.

**2. Bảng trường dữ liệu Quản lý Đại lý**
* Mã đại lý (PK - VD: `AG1082`).
* Tên công ty / Đơn vị đại lý.
* Cấp bậc đại lý (Diamond / Gold / Silver / Bronze).
* Người đại diện pháp luật, Số điện thoại, Email.
* Mã số thuế, Địa chỉ trụ sở.
* Số dư ví điện tử hiện tại (VND).
* Hạn mức công nợ được cấp (VND) & Dư nợ hiện tại (VND).
* Trạng thái hoạt động: `Đang hoạt động (Active)`, `Tạm khóa đặt vé (Suspended)`, `Đóng tài khoản (Closed)`.

---

### **3.5.2. Quản lý Nhà cung cấp & Đồng bộ Sản phẩm (Suppliers & Product Sync)**

**1. Quản lý Nhà cung cấp (Suppliers)**
* Danh mục Tập đoàn: Sun World, VinWonders, NovaDreams, TTC World...
* Cấu hình kết nối API: API Endpoint URL, Client ID, Client Secret, API Key, Token Refresh Interval.
* Số dư tài khoản kết nối Top-up: Theo dõi số dư tiền quỹ Techera nạp sẵn tại từng Tập đoàn để duy trì việc xuất vé tự động. Cảnh báo khi số dư Top-up dưới ngưỡng an toàn (VD: dưới 50 triệu đồng).

**2. Đồng bộ sản phẩm (Product Sync)**
* Tự động quét và cập nhật danh mục vé mới từ API Tập đoàn.
* Đồng bộ bảng giá niêm yết và giá Net đại lý theo thời gian thực.
* Quản lý Allotment tồn kho: Tự động cập nhật số lượng vé mở bán còn lại trong ngày của từng KDL.

---

### **3.5.3. Quản lý Hóa đơn Điện tử VAT (VAT Invoices)**

**1. Mục đích**
Quản lý các yêu cầu xuất hóa đơn giá trị gia tăng từ các đơn hàng, kết nối hệ thống hóa đơn điện tử để phát hành và lưu trữ hóa đơn hợp lệ.

**2. Bảng trường dữ liệu Quản lý Hóa đơn VAT**
* Mã hóa đơn (Invoice ID).
* Mã đơn hàng liên quan (`ORD-...`).
* Tên doanh nghiệp nhận hóa đơn, Mã số thuế, Địa chỉ doanh nghiệp.
* Doanh thu trước thuế (VND).
* Thuế suất VAT: $8\%$ hoặc $10\%$ tùy quy định của từng loại dịch vụ KDL.
* Tiền thuế VAT (VND) & Tổng tiền thanh toán trên hóa đơn (VND).
* Trạng thái hóa đơn: `Chưa xuất (Pending)`, `Đã xuất hóa đơn (Issued)`, `Đã hủy hóa đơn (Cancelled)`.
* Ngày xuất hóa đơn, Số hóa đơn điện tử chính thức, Ký hiệu hóa đơn.
* File đính kèm hóa đơn điện tử (PDF và XML).

---

### **3.5.4. Quản lý Quan hệ Khách hàng (CRM)**

**1. Mục đích**
Lưu trữ hồ sơ khách hàng, phân loại tệp khách (khách lẻ, khách đoàn, hướng dẫn viên du lịch) để tối ưu hóa việc chăm sóc và hỗ trợ đặt vé nhanh.

**2. Bảng trường dữ liệu CRM**
* Mã khách hàng (CRM ID - VD: `CUST-1092`).
* Họ và tên khách hàng, Số điện thoại, Email.
* Số CCCD / Hộ chiếu, Ngày sinh, Quốc tịch.
* Phân loại khách hàng: `Khách lẻ`, `Khách đoàn`, `Hướng dẫn viên (HDV)`, `Doanh nghiệp`.
* Tổng chi tiêu lũy kế (Lifetime Value - LTV).
* Lịch sử các đơn hàng đã đặt.
* Ghi chú sở thích, thói quen du lịch, dị ứng thực phẩm khi dùng buffet.

---

### **3.5.5. Quản lý Kênh B2C, Tiếp thị liên kết & Voucher (Website B2C & Affiliate)**

**1. Tiếp thị liên kết (Affiliate & Referral)**
* Quản lý danh sách CTV / KOL: Họ tên, Kênh truyền thông (Tiktok, Facebook, Youtube), Mã giới thiệu riêng (Ref Code), Link giới thiệu sản phẩm.
* Cơ chế tính hoa hồng: Tỷ lệ hoa hồng thỏa thuận ($\%$ trên doanh thu hoặc số tiền cố định/vé).
* Đối soát và chi trả hoa hồng định kỳ.

**2. Quản lý Voucher khuyến mại**
* Mã voucher (Voucher Code - VD: `TECHERA2026`, `BANAHILLS50K`).
* Loại giảm giá: Giảm theo phần trăm ($\%$) kèm mức giảm tối đa, hoặc Giảm số tiền cố định (VNĐ).
* Giá trị đơn hàng tối thiểu áp dụng.
* Thời gian hiệu lực: Ngày bắt đầu và Ngày kết thúc.
* Giới hạn số lượt sử dụng toàn hệ thống và số lượt trên từng tài khoản.

---

### **3.5.6. Quản trị Người dùng, Phân quyền RBAC & Audit Logs**

**1. Quản lý Người dùng nội bộ & Phân quyền (RBAC Matrix)**
* Danh sách nhân viên: Họ tên, Email, Số điện thoại, Phòng ban (Kinh doanh, Kế toán, Kỹ thuật, Ban Giám Đốc).
* Phân quyền chi tiết trên từng Module chức năng theo ma trận CRUD (Create - Read - Update - Delete - Approve - Export).

**2. Nhật ký hệ thống (Audit Logs)**
* Ghi nhận tự động và vĩnh viễn mọi hành vi thay đổi dữ liệu quan trọng:
  * Thời gian phát sinh hành động (Timestamp).
  * Địa chỉ IP và Thiết bị truy cập (User Agent).
  * Người thực hiện (User Email / ID).
  * Hành động: Đăng nhập, Tạo đơn, Hủy vé, Phê duyệt hoàn tiền, Chỉnh sửa giá vé, Nạp tiền ví, Reset công nợ, Xuất báo cáo.
  * Chi tiết dữ liệu trước khi thay đổi (Old Data) và sau khi thay đổi (New Data).

---

### **3.5.7. Cấu hình Mặt vé, Vé, Gói & Thuộc tính, Khu vực (Catalog & Ticketing Configuration)**

**1. Cấu hình Mặt vé (E-ticket Templates)**
* *Mục đích*: Thiết kế và quản lý mẫu phôi vé điện tử hiển thị trên màn hình di động của khách hàng và định dạng khi in ấn.
* *Các trường dữ liệu*: Mã mẫu vé (Template Code), Tên mẫu hiển thị, Kích thước khung nhìn (Mobile responsive, Khổ in POS 80mm, Khổ A4), Vị trí đặt Logo thương hiệu KDL, Cấu hình hiển thị mã QR Code (chuẩn hóa kích thước 180x180px, mã hóa chuỗi token bảo mật chống quét lại), Khối quy định sử dụng vé và điều kiện hoàn hủy in trên phôi.

**2. Cấu hình Vé (Single Tickets Catalog)**
* *Mục đích*: Quản lý danh mục các loại vé đơn lẻ cơ sở trong hệ thống trước khi gộp vào gói dịch vụ.
* *Các trường dữ liệu*: Mã vé SKU, Tên loại vé cơ sở (Vé cáp treo người lớn, Vé cáp treo trẻ em, Vé buffet trưa, Vé bảo tàng tượng sáp...), Nhóm dịch vụ (Cáp treo / Tham quan / Ẩm thực), Đơn vị tính (Vé/Lượt), Giá vốn Net gốc, Giá niêm yết gốc, Trạng thái hoạt động (Hoạt động / Tạm dừng).

**3. Cấu hình Gói & Thuộc tính (Ticket Packages, Bundles & Dining Attributes)**
* *Mục đích*: Quản lý cơ chế đóng gói Combo sản phẩm bán gộp (Single-SKU Bundle) và các thuộc tính dịch vụ ăn uống, khung giờ trải nghiệm.
* *Các trường dữ liệu & Cơ chế định giá Combo*:
  * *Thông tin gói*: Mã gói vé, Tên Gói vé / Combo, Địa điểm KDL áp dụng, Nhóm chủ đề (Bán chạy nhất, Khám phá mới, Trọn gói tiết kiệm).
  * *Cơ chế định giá Combo trọn gói*: Cho phép nhập trực tiếp Giá niêm yết Combo ($P_{\text{combo, niêm yết}}$), Giá vốn Net Combo ($P_{\text{combo, net}}$) và Tỷ lệ chiết khấu trọn gói ưu đãi thay vì chỉ cộng đơn giá lẻ cơ học của từng vé con.
  * *Cấu hình thuộc tính ẩm thực Dining*: Liên kết danh sách Nhà hàng Buffet (Four Seasons, Beer Plaza, Taiga...), cấu hình Khung giờ ăn (Time Slots: 11:00-12:30, 12:30-14:00, 14:00-15:30), giới hạn số chỗ ngồi khả dụng trên từng khung giờ (Capacity limit), cấu hình phụ thu chênh lệch giá theo từng slot giờ cao điểm.
  * *Nội dung mô tả quyền lợi gói*: Trường nhập văn bản đa dòng (Rich Text) mô tả chi tiết quyền lợi vé, hướng dẫn sử dụng và lưu ý để tự động hiển thị trên giao diện Đặt vé cho khách hàng tra cứu.

**4. Cấu hình Khu vực (Regions, Sites & Market Zones)**
* *Mục đích*: Phân loại địa giới hành chính, quản lý địa điểm du lịch và thiết lập phân vùng thị trường áp dụng chính sách giá.
* *Các trường dữ liệu*:
  * *Vùng miền*: Miền Bắc, Miền Trung, Miền Nam, Tây Nguyên.
  * *Khu du lịch (Site)*: Mã Site (VD: `sunworld-bana`, `vinwonders-phuquoc`), Tên khu du lịch, Tập đoàn chủ quản, Tỉnh/Thành phố, Tọa độ GPS, Địa chỉ cổng đón khách.
  * *Phân vùng thị trường khách (Market Zones)*:
    * `Khách địa phương (Local)`: Áp dụng mức giá ưu đãi cư dân, cấu hình danh sách mã tỉnh/thành phố hợp lệ trên số CCCD để đối soát khi check-in.
    * `Khách toàn quốc / Ngoại tỉnh (Domestic)`: Áp dụng cho mọi công dân Việt Nam ngoài tỉnh địa phương.
    * `Khách quốc tế (International)`: Áp dụng theo nhóm thị trường (Hàn Quốc, Trung Quốc, Âu Mỹ...) với chính sách giá và ngôn ngữ hiển thị tương ứng.

---

# **4. VÒNG ĐỜI TRẠNG THÁI NGHIỆP VỤ (STATE LIFECYCLES)**

## **4.1. Vòng đời Trạng thái Đơn hàng (Order State Lifecycle)**

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Lưu đơn nháp
    [*] --> PENDING_PAYMENT : Đặt vé trực tiếp
    DRAFT --> PENDING_PAYMENT : Tiếp tục thanh toán
    DRAFT --> CANCELLED : Xóa đơn nháp
    PENDING_PAYMENT --> PROCESSING : Thanh toán thành công (Ví/Công nợ/Bank Hub)
    PENDING_PAYMENT --> CANCELLED : Hết hạn thanh toán / Hủy đơn
    PROCESSING --> CONFIRMED : API Tập đoàn xác nhận giữ chỗ
    PROCESSING --> CANCELLED : Lỗi xuất vé / Hết Allotment (Hoàn tiền ngay)
    CONFIRMED --> ISSUED : Phát hành mã vé QR thành công
    ISSUED --> USED : Khách quét vé qua cổng KDL thành công
    ISSUED --> REFUNDING : Phát sinh Yêu cầu Hoàn/Hủy vé
    REFUNDING --> REFUNDED : Kế toán phê duyệt hoàn tất
    REFUNDING --> ISSUED : Yêu cầu hoàn/hủy bị từ chối
    USED --> [*]
    REFUNDED --> [*]
    CANCELLED --> [*]
```

## **4.2. Vòng đời Trạng thái Yêu cầu Hoàn/Hủy vé (Refund State Lifecycle)**

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED : Đại lý / Kho MA gửi yêu cầu
    SUBMITTED --> SALE_REVIEWING : Kinh doanh tiếp nhận thẩm định
    SALE_REVIEWING --> REJECTED : Kinh doanh từ chối (Sai chính sách KDL)
    SALE_REVIEWING --> ACC_REVIEWING : Kinh doanh hủy vé KDL thành công & chuyển Kế toán
    ACC_REVIEWING --> REJECTED : Kế toán từ chối (Lệch đối soát Top-up)
    ACC_REVIEWING --> COMPLETED : Kế toán hoàn tiền thành công (Ví / Công nợ)
    REJECTED --> [*]
    COMPLETED --> [*]
```

## **4.3. Vòng đời Trạng thái Giao dịch Dòng tiền (Cashflow State Lifecycle)**

```mermaid
stateDiagram-v2
    [*] --> PENDING : Lập phiếu Thu/Chi / Webhook ghi nhận
    PENDING --> SUCCESS : Hạch toán ví / Ngân hàng thành công
    PENDING --> FAILED : Giao dịch thất bại / Sai thông tin
    PENDING --> CANCELLED : Hủy phiếu lập nhầm
    SUCCESS --> RECONCILED : Kế toán đối soát khớp sổ phụ ngân hàng
    RECONCILED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

---

# **5. BẢNG TỔNG HỢP NGUYÊN TẮC KIỂM THỬ & XỬ LÝ NGOẠI LỆ (EDGE CASES)**

| Phân hệ | Tình huống ngoại lệ (Edge Case) | Cơ chế xử lý & Thông báo hệ thống |
| :--- | :--- | :--- |
| **Đặt vé** | Người dùng nhập Giá thực nhận / vé nhỏ hơn Giá vốn Net ($P_{\text{thực nhận}} < P_{\text{net}}$). | Lập tức bôi đỏ ô input, hiển thị dòng cảnh báo lỗi bên dưới: *"Không được thấp hơn giá Net sàn: ... đ"*, vô hiệu hóa nút Tiếp tục thanh toán và nút Thêm vào giỏ hàng. |
| **Đặt vé** | Ngày chọn đặt vé rơi vào ngày bảo trì cáp treo (ngày 25 hàng tháng). | Vô hiệu hóa ngày 25 trên lịch (màu xám, không click được), hiển thị banner cảnh báo: *"Khu du lịch bảo trì hệ thống cáp treo định kỳ vào ngày này. Vui lòng chọn ngày khác."*. |
| **Thanh toán** | Số dư ví hoặc hạn mức công nợ không đủ để thanh toán giá vốn đơn hàng. | Chặn thao tác thanh toán, hiển thị cảnh báo thiếu hụt số tiền kèm nút shortcut *"Nạp tiền ví ngay"* mở mã VietQR để nạp thêm tiền. |
| **Dòng tiền** | Lập phiếu chi Nạp tiền đối tác có Ngày sát hạch nhỏ hơn hoặc bằng Ngày chứng từ ($\text{Ngày sát hạch} \le \text{Ngày chứng từ}$). | Hiển thị Modal thông báo lỗi nghiệp vụ: *"Ngày sát hạch bắt buộc phải lớn hơn Ngày chứng từ!"*, bôi đỏ trường dữ liệu và không cho lưu phiếu. |
| **Hoàn/Hủy** | Đại lý yêu cầu hủy vé khi đã quá giờ cho phép hủy trong ngày sử dụng. | Hệ thống tự động kiểm tra mốc thời gian quy định của KDL (VD: trước 08:00 sáng ngày sử dụng), nếu quá giờ sẽ tự động cảnh báo và chặn tạo yêu cầu hủy vé. |
| **Bank Hub** | Khách hàng chuyển khoản đúng số tiền nhưng ghi sai cú pháp nội dung chuyển khoản. | Webhook ghi nhận giao dịch vào trạng thái *Chờ tra soát (Unmatched)*, gửi thông báo cho Kế toán kèm đầy đủ thông tin sao kê để tra soát thủ công và gán số dư bằng tay. |

---
*Tài liệu đặc tả yêu cầu kỹ thuật & phân tích nghiệp vụ Hệ thống Kho Inventory - Version 2.0 được biên soạn dựa trên cấu trúc mã nguồn thực tế, các quy tắc nghiệp vụ chuẩn mực và tài liệu benchmark hệ thống.*
