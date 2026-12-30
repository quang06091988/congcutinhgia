# Tính giá — cách sử dụng

Công cụ tính giá bán cho tạp hoá, quán cà phê và tiệm nhỏ: nhập giá nhập, ra ngay giá bán gợi ý theo quy tắc lãi của bạn; theo dõi khi giá vốn đổi và làm bảng giá ảnh để gửi hoặc in.

**Dùng ngay:** <https://congcutinhgia.vercel.app/> (không cần đăng ký, không cần tài khoản)

Đây là một trong ba công cụ cùng một bộ, xem phần [Ba công cụ phối hợp thế nào](#ba-công-cụ-phối-hợp-thế-nào).

## Bắt đầu nhanh

1. **Mở đường dẫn trên** bằng điện thoại, máy tính bảng hoặc máy tính.
2. **Cài lên màn hình chính** để mở như một app thường:
   - Android (Chrome): menu ⋮ → *Cài đặt ứng dụng*.
   - iPhone (Safari): nút *Chia sẻ* → *Thêm vào MH chính*.
3. Lần đầu mở, app hỏi **"Tiệm của bạn bán gì?"**. Chọn **Tạp hoá** hoặc **Quán cà phê** để điền sẵn quy tắc tính giá phù hợp (tạp hoá: lãi 15% trên giá vốn; quán cà phê: giá vốn chiếm 33% giá bán). Sau này bạn sửa được trong Cài đặt.
4. Điền **Tên cửa hàng** trong tab **Cài đặt** rồi bấm **Lưu**.
5. Thêm hàng đầu tiên (nút **Thêm hàng đầu tiên**), hoặc nhập sẵn từ file CSV (xem [Sao lưu và chuyển dữ liệu](#sao-lưu-và-chuyển-dữ-liệu)).

> Mọi dữ liệu nằm **trong trình duyệt của máy bạn đang dùng**, không gửi lên máy chủ nào. Vì vậy hãy sao lưu thường xuyên.
>
> Riêng lượt mở app được đếm ẩn danh bằng Vercel Web Analytics (không kèm hàng hoá, giá hay đơn). Muốn máy này không bị đếm: **Cài đặt → Giới thiệu → Không đếm máy này**.

## Cách dùng từng tab

### 🧮 Tính giá

- Chọn một hàng trong danh sách, hoặc bấm **＋ Tính nhanh** để tính một món chưa có trong danh sách.
- Hàng **mua bán**: nhập giá nhập. Nếu bạn nhập cả thùng hay cả bành, điền **giá nhập cả lố**, **số lượng trong lố** và tên lố, app tự chia ra giá vốn cho từng đơn vị bán.
- Hàng **chế biến** (món pha, món nấu): thêm **nguyên liệu** (lấy từ các hàng khác trong danh sách), kèm **hao hụt %** và **chi phí khác** mỗi món. App tính giá vốn của món.
- App cho ra **giá bán gợi ý (đã làm tròn)** theo quy tắc giá của bạn, kèm giá trước khi làm tròn. Bạn cũng có thể **nhập giá bán muốn dùng** để xem lãi thực tế. Nếu lãi thấp hơn mức tối thiểu bạn đặt, app cảnh báo.
- Bấm **Lưu giá vào hàng hoá** để lưu kết quả vào hàng đang chọn (giá này sẽ được gửi sang Bán hàng), hoặc **Lưu thành hàng mới** cho món tính nhanh.
- Dòng tóm tắt phía trên cho biết bạn có bao nhiêu hàng và bao nhiêu hàng chưa có giá. Các nút nhóm giúp lọc nhanh.

### 📦 Hàng hoá

- **+ Thêm** để tạo hàng: tên, nhóm, đơn vị bán, loại (mua bán hoặc chế biến), giá nhập, và **% lãi riêng** nếu hàng đó không theo mức mặc định (để trống là dùng % mặc định).
- Có thể đặt **giá khuyến mãi** (phải nhỏ hơn giá bán đã lưu) để gửi sang Bán hàng.
- Cuối trang có mục **Trao đổi với app khác** (gửi và nhận gói, xem [bên dưới](#ba-công-cụ-phối-hợp-thế-nào)) và mục **CSV và bảng giá ảnh**.
- **🖼 Bảng giá ảnh**: tạo ảnh bảng giá của tiệm (có thể đặt tiêu đề riêng, để trống là "Bảng giá"), rồi **Tải ảnh** hoặc **↗ Chia sẻ** để gửi cho khách hoặc in dán tại quầy.

### 📒 Sổ giá

- **Cần xem lại giá**: khi giá vốn của một món đổi so với lần lưu giá gần nhất, món đó hiện ở đây kèm giá đề xuất (giữ nguyên tỉ lệ lãi hiện tại). Chạm vào món để chỉnh riêng, hoặc bấm **Áp dụng tất cả giá đề xuất** để cập nhật một lượt. Có nút **Hoàn tác** nếu áp dụng nhầm.
- **Giá vốn tăng nhiều nhất (30 ngày)**: những món tăng giá vốn đáng chú ý.
- **Báo cáo**: số hàng đã có giá, lãi thực trung bình và số hàng chưa có giá.
- **Bán thực tế**: sau khi nhập gói báo cáo từ Bán hàng, hiện doanh thu, lãi thực trên vốn, số mặt hàng bán và các món bán chạy nhất theo doanh thu.
- **Lịch sử tính giá** và **Diễn biến giá vốn** (biểu đồ, cần ít nhất 2 lần giá vốn thay đổi).
- **Chia sẻ phiếu đổi giá**: **🖼 Phiếu đổi giá (ảnh)** và **🖨 In sổ giá**, hữu ích khi bạn đổi giá nhiều món một lúc.

### ⚙️ Cài đặt

- **Thông tin cửa hàng**: tên, loại tiệm (chỉ đổi cách hiển thị và tên gọi, không xoá dữ liệu), màu chủ đạo.
- **Quy tắc giá**:
  - *Cách tính*: **% lãi trên giá vốn** (vốn 10.000đ, lãi 20% thì bán 12.000đ) hoặc **giá vốn chiếm % giá bán** (vốn 10.000đ, chiếm 33% thì bán khoảng 30.000đ).
  - *% mặc định*, *bước làm tròn* (VD: 500 hoặc 1000), *kiểu làm tròn* (gần nhất, lên, xuống), và *mức lãi thực tối thiểu* để cảnh báo.
- **% riêng theo nhóm**: mỗi nhóm hàng có thể có mức lãi riêng.
- **Chế biến, mặc định cho món mới**: hao hụt % và chi phí khác mặc định.
- **Giao diện và phản hồi**: màu nền, cỡ chữ và nút, rung.
- **Liên kết và sao lưu**: địa chỉ hai app còn lại (để nút mở nhanh trên đầu màn hình trỏ đúng nơi).
- **Dữ liệu**: sao lưu, khôi phục, nhập xuất CSV, trao đổi với app khác.

## Sao lưu và chuyển dữ liệu

Vào **Cài đặt → Dữ liệu** (các nút CSV và trao đổi cũng có ở cuối tab Hàng hoá):

| Việc cần làm | Nút |
| --- | --- |
| Sao lưu toàn bộ | ⬇ Sao lưu đầy đủ (JSON) |
| Khôi phục từ bản sao lưu hoặc sang máy mới | ⬆ Khôi phục từ JSON |
| Nhập danh sách hàng từ file CSV (Excel) của Bán hàng hoặc Đặt hàng | ⬆ Nhập CSV từ Bán/Đặt hàng |
| Xuất CSV cho hai app còn lại | ⬇ Xuất cho Bán hàng (CSV) / ⬇ Xuất cho Đặt hàng (CSV) |

Trên điện thoại, nút Sao lưu cho bạn chọn nơi gửi file (Zalo, Drive, email…). Khi nhập, chọn **Gộp** để giữ dữ liệu hiện có (cập nhật hàng trùng nhóm và tên), hoặc **Thay thế** để xoá phần cũ.

## Ba công cụ phối hợp thế nào

| Công cụ | Dùng để | Địa chỉ | Mã nguồn |
| --- | --- | --- | --- |
| **Đặt hàng** | Lên đơn đặt hàng nhà cung cấp, nhận hàng, đối chiếu giá nhập | <https://congcudathang.vercel.app/> | [congcudathang](https://github.com/quang06091988/congcudathang) |
| **Tính giá** (công cụ này) | Từ giá nhập ra giá bán, theo dõi lãi, xem lại giá khi giá vốn đổi | <https://congcutinhgia.vercel.app/> | [congcutinhgia](https://github.com/quang06091988/congcutinhgia) |
| **Bán hàng** | Bán tại quầy, thu tiền, in phiếu | <https://congcubanhang.vercel.app/> | [congcubanhang](https://github.com/quang06091988/congcubanhang) |

Ba app chạy độc lập, trên ba địa chỉ riêng. Chúng trao đổi dữ liệu bằng **gói trao đổi**, là một file nhỏ bạn gửi từ app này sang app kia (qua Zalo, Drive, email…). Tính giá là nơi **quyết định giá**, nên nằm ở giữa.

Luồng thường dùng: **Đặt hàng** → (gói giá nhập) → **Tính giá** → (gói giá bán) → **Bán hàng** → (gói hàng và báo cáo bán) → **Tính giá**.

Với **Tính giá**, vào mục **Trao đổi với app khác** (cuối tab Hàng hoá, hoặc **Cài đặt → Dữ liệu**):

- **⬆ Nhập gói từ app khác**:
  - Từ **Đặt hàng**: cập nhật giá nhập cho hàng đã có (cùng nhóm và tên), hàng chưa có sẽ được thêm. Giá bán giữ nguyên, các món đổi giá vốn sẽ hiện ở **Sổ giá** để bạn xem lại.
  - Từ **Bán hàng**: nhận trạng thái hết hàng và báo cáo bán 30 ngày.
  - App luôn cho **xem trước** những gì sẽ thay đổi, và có nút **Hoàn tác** nếu nhập nhầm.
- **⬇ Gửi cho Bán hàng**: gửi giá bán, giá khuyến mãi và giá vốn.
- **⬇ Gửi cho Đặt hàng**: gửi danh mục hàng mua.

## Mã nguồn mở

Toàn bộ mã nguồn nằm trong repo này và được phát hành theo giấy phép [MIT](LICENSE): bạn được dùng, sửa và chia sẻ lại, chỉ cần giữ lại thông tin tác giả.

- Cả app là **một file `index.html`**, không cần cài thêm gì, không có máy chủ. Dữ liệu lưu trong trình duyệt (localStorage).
- `sw.js` và `manifest.webmanifest` giúp app cài được lên màn hình chính và mở được khi mất mạng.
- Muốn tự chạy một bản riêng: tải repo về, mở `index.html`, hoặc đưa cả thư mục lên bất kỳ dịch vụ lưu trang tĩnh nào (repo này đang chạy trên Vercel).
- Thấy lỗi hoặc có ý tưởng: mở một *Issue* trên GitHub của repo.
