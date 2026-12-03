# Nhật ký sự cố chất lượng dữ liệu · Nhóm Đoàn Gia Long

> Mỗi sự cố một mục, đánh mã DQ-1, DQ-2… theo thứ tự. Lab 4 cần ít nhất một mục cho lỗi nặng nhất của tuần 48.
> Skill 3 nháp, nhóm duyệt. Mỗi lần "vì sao" dẫn một dữ kiện trong danh sách, ví dụ "(D2)". Thiếu dữ kiện thì dừng và ghi **Cần hỏi thêm:**, không bịa.
> Nhánh xương cá chọn một trong: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường.
> Owner là chức danh nghiệp vụ trong `references/owners.md`, không phải Data Engineering hay IT.
> Đổi dòng tiêu đề dưới đây thành `### DQ-1 · <tên ngắn của sự cố>` rồi điền.

### DQ-1 · Đối tác HK02 ghi tiền theo nghìn đồng

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | Chưa có quy tắc. Lỗi được phát hiện khi lập hồ sơ chất lượng tuần 48, ở hai kiểm tra: `thanh_toan.don_vi` phải là `VND` (Hợp lệ) và `gia_cuoc_vnd` của chuyến hoàn thành phải ≥ 10.000 (Chính xác) |
| Phát hiện lúc, bởi | 2026-12-03 · Kiểm tra `caseco-dq-profile` trên `chuyen_di_tuan48.csv` và `thanh_toan_tuan48.csv` (dữ liệu trích lúc 2026-11-30 06:00) |
| Mức độ | 1 · Doanh thu và số đối soát với đối tác bên ngoài (HK02) bị lệch, và hai bên dùng cùng bị ảnh hưởng: Tài chính và Vận hành |
| Owner | Trưởng khối Tài chính, là owner của `thanh_toan.so_tien` và `thanh_toan.don_vi`. Cần báo thêm Trưởng khối Vận hành, là owner của `chuyen_di.gia_cuoc_vnd` |
| SLA | Khoanh vùng trong 4 giờ kể từ lúc phát hiện, kể cả ngoài giờ |
| Ảnh hưởng | Tài chính: đối soát với HK02 và doanh thu tuần 48 hụt 1.510.488 đ, khoảng 5% (D5). Vận hành: báo cáo giá cước có 4 chuyến mang cước 26–107 đ (D3). Trưởng Data Engineering (custodian) xử lý phần kỹ thuật |
| Trạng thái | đang xử lý |

**Dữ kiện:** D1 đến D7 dưới đây.

- **D1:** 15 dòng trong `thanh_toan` có `don_vi = 'nghin_VND'`: dòng 10, 36, 56, 64, 76, 78, 133, 173, 192, 194, 205, 210, 244, 245, 271. 307 dòng còn lại ghi `VND`.
- **D2:** Ở 15 dòng đó, `so_tien` chỉ từ 26 đến 160 và cả 15 dòng đều có `trang_thai = thanh_cong`. Ví dụ: CX48011 có `so_tien` = 160 trong khi `gia_cuoc_vnd` = 160000.
- **D3:** 4 chuyến hoàn thành có `gia_cuoc_vnd` < 10.000:

  | Chuyến | gia_cuoc_vnd | Thời lượng |
  |---|---|---|
  | CX48150 | 105 | 33 phút |
  | CX48192 | 26 | 17 phút |
  | CX48230 | 90 | 46 phút |
  | CX48306 | 107 | 17 phút |

  Thanh toán của 4 chuyến này ghi đúng các số 105, 26, 90 và 107, với `don_vi = nghin_VND`.
- **D4:** Cả 15 thanh toán `nghin_VND` đều thuộc chuyến của đối tác HK02, và tuần này HK02 có đúng 15 chuyến. Hai đối tác còn lại đều ghi `VND`: TT03 có 41 chuyến, KS01 có 38 chuyến.
- **D5:** Tổng `so_tien` tuần 48 cộng thẳng là 28.954.512. Nếu nhân 15 dòng `nghin_VND` với 1000 thì tổng là 30.465.000.
- **D6:** Lỗi rải từ 23/11 đến 28/11. Trong 15 chuyến HK02, 11 chuyến ghi `gia_cuoc_vnd` đúng theo đồng và 4 chuyến ghi theo nghìn đồng; chuyến đầu tiên bị như vậy là ngày 25/11.
- **D7:** Chưa có quy tắc chất lượng nào cho `thanh_toan.don_vi` hay cho ngưỡng của `gia_cuoc_vnd`.

**5 lần vì sao**

1. Vì sao doanh thu và số đối soát tuần 48 bị lệch? Vì 15 thanh toán ghi `so_tien` theo nghìn đồng, trong khi các dòng còn lại ghi theo đồng. Cộng thẳng thì tổng hụt khoảng 1,5 triệu đồng (D1, D2, D5).
2. Vì sao chỉ 15 dòng này ghi theo nghìn đồng? Vì cả 15 dòng đều thuộc HK02, và mọi chuyến của HK02 đều như vậy, còn TT03 và KS01 thì không. Lỗi gắn với luồng dữ liệu của HK02, không phải lỗi lẻ tẻ (D4).
3. Vì sao dữ liệu theo nghìn đồng vẫn vào được kho? Vì bảng `thanh_toan` nhận `don_vi` khác `VND` mà vẫn ghi `thanh_cong`, và `gia_cuoc_vnd` = 26 cũng được nhận. Cũng chưa có quy tắc nào kiểm đơn vị hay ngưỡng cước (D1, D2, D3, D7).
4. Vì sao HK02 gửi tiền theo nghìn đồng, và vì sao cước chuyến của HK02 lúc ghi theo đồng, lúc ghi theo nghìn đồng (D6)? → Chưa đủ dữ kiện.
5. Dừng ở lần 4, không đoán tiếp.

**Nguyên nhân gốc:** Tạm thời, chưa xác nhận. Luồng nhận dữ liệu đối tác không bắt buộc một đơn vị tiền chung là VND, nên đơn vị nghìn đồng của HK02 đi thẳng vào `thanh_toan` và một phần vào `chuyen_di` (D2, D3, D4, D7) · **Nhánh xương cá:** Dữ liệu đầu vào

**Sửa ở nguồn:** ba việc dưới đây.
- Thống nhất lại với HK02 trong đặc tả tích hợp rằng tiền phải gửi bằng VND nguyên.
- Ở điểm nhận dữ liệu, đưa bản ghi có `don_vi` khác `VND` vào hàng chờ xử lý thay vì ghi thẳng vào kho.
- Không tự quy đổi dữ liệu tuần 48. Việc này chờ Trưởng khối Tài chính quyết định.

**Quy tắc mới:** DQ-R07, chiều Hợp lệ. Mỗi ngày đo tỷ lệ dòng trong `thanh_toan` có `don_vi = 'VND'`.
- Ngưỡng đề xuất: 100% mỗi ngày. Hiện đo được 95,3% trên tuần 48, tức 307/322 dòng. Ngưỡng chờ Trưởng khối Tài chính duyệt.
- Truy vấn chạy lúc 06:00 hằng ngày.
- Khi trượt: mở sự cố mức 1.

**Cần hỏi thêm:**
- **Trưởng khối Vận hành:** đặc tả tích hợp với HK02 quy định gửi tiền theo đơn vị nào? HK02 bắt đầu gửi theo nghìn đồng từ khi nào? Gần đây HK02 có đổi API không?
- **Trưởng Data Engineering:** pipeline nhận dữ liệu HK02 có kiểm `don_vi` không? Vì sao cùng một đối tác mà 11 chuyến ghi cước theo đồng, còn 4 chuyến ghi theo nghìn đồng?
- **Trưởng khối Tài chính:** báo cáo tuần 48 đã chốt hoặc đã gửi HK02 chưa? Có quy đổi ×1000 cho các dòng này không?
