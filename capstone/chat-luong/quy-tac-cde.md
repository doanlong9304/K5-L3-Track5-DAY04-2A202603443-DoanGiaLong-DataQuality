# Quy tắc chất lượng cho CDE · Nhóm Đoàn Gia Long

> **Cuối buổi (phần capstone 2:25–2:45):** dùng skill `caseco-dq-rule` nháp ít nhất hai quy tắc cho mỗi CDE
> `chuyen_di.gia_cuoc_vnd`, `chuyen_di.trang_thai`, `chuyen_di.tai_xe_id`. Nhóm quyết ngưỡng và owner.
> Dòng **Nguồn:** ghi `Nhóm` nếu nhóm tự viết. Nếu dùng AI, ghi tên công cụ thực tế và phần nhóm chỉnh, ví dụ `Codex, nhóm sửa cách đo`. Đây là thói quen minh bạch về đóng góp của AI, dùng lại ở Ngày 13.
>
> **Trước buổi Ngày 5:** thêm thẻ tới ít nhất 12 quy tắc (DQ-R07 trở đi), phủ đủ sáu chiều, có `chuyen_di.kenh`
> và `thanh_toan.so_tien`/`thanh_toan.don_vi`, ít nhất một quy tắc đối chiếu hai bảng. Mỗi thẻ có
> **Hành động khi trượt:** `chặn`, `cảnh báo` hoặc `cách ly`, và một câu SQL cùng mã trong `dq_rules.sql`.
>
> Owner phải trùng `capstone/skills/caseco-dq-rule/references/owners.md`. Ngưỡng là con số.
> "Khi trượt" ghi "Mở sự cố mức 1/2/3, báo <ai>". Cách viết theo `capstone/skills/caseco-dq-rule/assets/the-quy-tac.md`.

### DQ-R01 · Chuyến hoàn thành phải có giá cước

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · mọi chuyến hoàn thành (`replace(lower(trim(trang_thai)),' ','_') = 'hoan_thanh'`), theo ngày `date(dat_luc)` |
| Ngưỡng | Đề xuất ≥ 97,5% chuyến hoàn thành có giá cước, mỗi ngày (tuần 48 đo được trung bình 98,2%, thấp nhất 96,0%) — chờ Trưởng khối Vận hành duyệt |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R01 · chạy lúc 06:00 hằng ngày cho ngày hôm trước |
| Owner | Trưởng khối Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Steward dữ liệu chuyến đi và Steward dữ liệu doanh thu. Nâng lên mức 1 nếu số sai đã vào báo cáo doanh thu đã chốt |
| Phục vụ quyết định | Tài chính: đối soát doanh thu chuyến hoàn thành với `thanh_toan` hằng ngày. Chuyến thiếu giá làm doanh thu bị đếm thiếu |

**Nguồn:** bảng `chuyen_di`, nạp từ `du-lieu/chuyen_di_tuan48.csv` (363 dòng, 23–29/11/2026) · **Hành động khi trượt:** khoanh vùng ngày và kênh có chuyến thiếu giá, giữ lại số đối soát của ngày đó cho đến khi có giá. Trưởng Data Engineering (custodian) kiểm tra bước ghi giá cước ở pipeline. Không tự điền giá thay nguồn.

### DQ-R02 · Giá cước là số nguyên VND trong khoảng hợp lệ

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · chuyến hoàn thành, đã có giá (ô trống do DQ-R01 bắt), không có mã khuyến mãi (chuyến miễn phí có giá 0 là đúng nghiệp vụ), theo ngày `date(dat_luc)`. Luật: giá là số nguyên trong khoảng [10.000; 2.000.000] VND |
| Ngưỡng | Đề xuất ≥ 97,5% mỗi ngày (tuần 48 đo được trung bình 98,2%, thấp nhất 95,7%). Khoảng [10.000; 2.000.000] cũng là đề xuất — chờ Trưởng khối Vận hành duyệt cả ngưỡng và khoảng |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R02 · chạy lúc 06:00 hằng ngày cho ngày hôm trước |
| Owner | Trưởng khối Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Steward dữ liệu chuyến đi và Steward dữ liệu doanh thu. Nâng lên mức 1 nếu lỗi đơn vị đã lan sang báo cáo thanh toán hoặc báo cáo cho đối tác |
| Phục vụ quyết định | Marketing: giá cước bình quân theo kênh, dùng để đặt mức khuyến mãi. Giá âm hoặc giá ghi theo nghìn đồng làm lệch mạnh giá bình quân của kênh |

**Nguồn:** bảng `chuyen_di`, nạp từ `du-lieu/chuyen_di_tuan48.csv`, đối chiếu `thanh_toan.don_vi` trong `du-lieu/thanh_toan_tuan48.csv` · **Hành động khi trượt:** tách vi phạm theo loại lỗi (giá âm, giá ghi theo nghìn đồng, giá ngoài khoảng) và theo kênh. Loại các dòng sai khỏi số liệu giá bình quân gửi Marketing. Báo Vận hành đối tác kiểm tra đơn vị nhập cước, Trưởng Data Engineering kiểm tra bước chuyển đơn vị và dấu ở pipeline.

### DQ-R03 · trang_thai nằm trong danh mục

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.trang_thai` · mọi dòng của `chuyen_di`; giá trị `trang_thai` ngoài danh mục trạng thái hợp lệ là vi phạm, ví dụ sai ký tự phân cách như "hoan thanh" |
| Ngưỡng | ≥ 97,5% dòng đạt mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R03 · chạy lúc 06:00 hằng ngày |
| Owner | Trưởng khối Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng khối Vận hành (owner), Steward dữ liệu chuyến đi và Trưởng Data Engineering (custodian). Nâng mức 1 nếu số sai đã vào báo cáo tài chính hoặc bảng kê chi trả tài xế đã chốt; vi phạm còn dưới ngưỡng là mức 3 |
| Phục vụ quyết định | Tài chính: đối soát doanh thu chuyến hoàn thành |

**Nguồn:** Claude Code (Opus 5.5), skill `caseco-dq-rule` nháp; nhóm đổi ngưỡng từ 100% sang ≥ 97,5%, chốt mức sự cố và bên dùng · **Hành động khi trượt:** cảnh báo

### DQ-R04 · trang_thai khớp giờ kết thúc

| Trường | Giá trị |
|---|---|
| Chiều | Nhất quán |
| CDE và phạm vi | `chuyen_di.trang_thai` · các dòng `chuyen_di` có `trang_thai` hoàn thành hoặc huỷ; vi phạm là chuyến hoàn thành thiếu `ket_thuc_luc`, hoặc chuyến huỷ lại có `ket_thuc_luc` |
| Ngưỡng | 100% dòng đạt mỗi ngày (0 dòng vi phạm), vì đây là luật logic tuyệt đối |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R04 · chạy lúc 06:00 hằng ngày |
| Owner | Trưởng khối Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng khối Vận hành (owner), Steward dữ liệu chuyến đi và Trưởng Data Engineering (custodian). Nâng mức 1 nếu số sai đã vào báo cáo tài chính hoặc bảng kê chi trả tài xế đã chốt; vi phạm còn dưới ngưỡng là mức 3 |
| Phục vụ quyết định | Data Science: mô hình dự báo tỷ lệ huỷ và thời gian chuyến |

**Nguồn:** Claude Code (Opus 5.5), skill `caseco-dq-rule` nháp; nhóm giữ ngưỡng 100%, chốt mức sự cố và bên dùng · **Hành động khi trượt:** cảnh báo

### DQ-R05 · chuyến hoàn thành có tai_xe_id

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · các dòng `chuyen_di` có `trang_thai` hoàn thành; vi phạm là `tai_xe_id` trống |
| Ngưỡng | ≥ 97,5% dòng đạt mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R05 · chạy lúc 06:00 hằng ngày |
| Owner | Trưởng khối Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng khối Vận hành (owner), Steward dữ liệu chuyến đi và Trưởng Data Engineering (custodian). Nâng mức 1 nếu số sai đã vào báo cáo tài chính hoặc bảng kê chi trả tài xế đã chốt; vi phạm còn dưới ngưỡng là mức 3 |
| Phục vụ quyết định | Tài chính: lập bảng kê chi trả thu nhập tài xế |

**Nguồn:** Claude Code (Opus 5.5), skill `caseco-dq-rule` nháp; nhóm đổi ngưỡng từ 100% sang ≥ 97,5%, chốt mức sự cố và bên dùng · **Hành động khi trượt:** cảnh báo

### DQ-R06 · tai_xe_id đúng định dạng

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · các dòng `chuyen_di` có `tai_xe_id` không trống; vi phạm là mã không đúng dạng TX + 4 chữ số (`^TX\d{4}$`), ví dụ có hậu tố chữ |
| Ngưỡng | ≥ 97,5% dòng đạt mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R06 · chạy lúc 06:00 hằng ngày |
| Owner | Trưởng khối Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng khối Vận hành (owner), Steward dữ liệu chuyến đi và Trưởng Data Engineering (custodian). Nâng mức 1 nếu số sai đã vào báo cáo tài chính hoặc bảng kê chi trả tài xế đã chốt; vi phạm còn dưới ngưỡng là mức 3 |
| Phục vụ quyết định | Tài chính: lập bảng kê chi trả thu nhập tài xế |

**Nguồn:** Claude Code (Opus 5.5), skill `caseco-dq-rule` nháp; nhóm đổi ngưỡng từ 100% sang ≥ 97,5%, chốt mức sự cố và bên dùng · **Hành động khi trượt:** cảnh báo
