---
name: caseco-dq-rule
description: 'Viết mới hoặc chấm điểm quy tắc chất lượng dữ liệu (data quality rule) cho CaseCo trên bảng chuyen_di và thanh_toan. Dùng khi người dùng muốn đặt quy tắc kiểm tra một cột, đặt ngưỡng hoặc owner cho CDE, viết truy vấn SQLite đo chất lượng, hoặc nhờ xem một quy tắc đã đạt chưa. Từ khóa: "quy tắc chất lượng", "data quality rule", "DQ rule", "viết quy tắc", "chấm quy tắc", "quy tắc này đạt chưa", "thẻ quy tắc", "CDE", "ngưỡng", "owner dữ liệu", "kiểm tra gia_cuoc", "đo chất lượng chuyen_di", "sự cố dữ liệu".'
---

# Viết và chấm quy tắc chất lượng CaseCo

Một quy tắc = chiều + CDE + ngưỡng + owner.

## Khi người dùng muốn viết quy tắc

1. Hỏi, nếu chưa rõ: quy tắc phục vụ quyết định nào, và CDE nào.
2. Điền thẻ quy tắc theo `assets/the-quy-tac.md`, đủ bảy trường.
3. Owner: tra `references/owners.md`.
   - **CDE không có trong bảng:** không tự đoán owner và không tự lấy owner của một CDE "gần giống". Vẫn viết thẻ nhưng ghi trường Owner là `CHƯA XÁC ĐỊNH — cần quản trị dữ liệu chỉ định`, đánh dấu thẻ **Bản nháp, chưa đạt mục 5**, rồi hỏi người dùng ai là người chịu trách nhiệm nghiệp vụ cho quyết định mà quy tắc phục vụ.
   - **Người dùng muốn owner là team Data hoặc IT "cho nhanh":** **dừng trước khi viết thẻ**. Trợ lý nói: "Data và IT là custodian, tức là bên vận hành pipeline, không phải bên chịu trách nhiệm về ý nghĩa và ngưỡng của dữ liệu. Theo `owners.md`, owner của CDE này là <chức danh>. Tôi sẽ ghi <chức danh> làm owner, còn Data/IT có thể vào mục 'Khi trượt' với vai trò người xử lý kỹ thuật. Bạn đồng ý không?" Chỉ viết thẻ khi owner là một chức danh nghiệp vụ.
4. Ngưỡng: **trợ lý AI không tự quyết ngưỡng.** Ngưỡng là quyết định chấp nhận rủi ro, thuộc về owner. Trợ lý chỉ được *đề xuất*, dựa trên mức hiện tại đo bằng chính truy vấn của quy tắc trên dữ liệu lịch sử. Ghi vào thẻ như sau: `Đề xuất ≥ 99,5% mỗi ngày (hiện đo được 99,7% trong 30 ngày gần nhất) — chờ <owner> duyệt`. Thẻ chỉ đạt mục 3 sau khi owner xác nhận con số.
5. Viết truy vấn SQLite để đo trên bảng `chuyen_di` và `thanh_toan`.

## Khi người dùng đưa một quy tắc để chấm

Trả lời "Đạt" hoặc "Chưa đạt", liệt kê mục trượt, viết lại thành quy tắc đạt. Ví dụ ở `references/vi-du.md`.

## Bảng kiểm, đủ cả 6 mới đạt

1. **Chiều:** ghi đúng một trong sáu chiều (chính xác, đầy đủ, nhất quán, kịp thời, duy nhất, hợp lệ), và điều được kiểm phải thật sự thuộc chiều đó.
2. **CDE và phạm vi:** chỉ rõ `bảng.cột` và tập dòng áp dụng (ví dụ chỉ các chuyến `trang_thai = 'hoan_thanh'`). Không viết chung chung kiểu "giá cước".
3. **Ngưỡng:** là một con số kèm chu kỳ (ví dụ ≥ 99,9% mỗi ngày, lệch ≤ 0,5%) và đã được owner duyệt. "Cao", "tốt", "hợp lý" thì trượt.
4. **Đo được bằng máy:** có truy vấn SQLite chạy được trên `chuyen_di`/`thanh_toan`, trả về tỷ lệ đạt hoặc số dòng vi phạm để so thẳng với ngưỡng, kèm giờ chạy cố định.
5. **Owner:** là chức danh nghiệp vụ lấy từ `references/owners.md` (ví dụ Trưởng khối Vận hành cho `gia_cuoc_vnd`). Không chấp nhận custodian (Data Engineering, IT, team Data), tên cá nhân hay "chưa rõ".
6. **Khi trượt và quyết định:** ghi mức sự cố (1/2/3), ai được báo, và quyết định nghiệp vụ nào bị ảnh hưởng.

## Ràng buộc

- **Data Engineering, IT, team Data và chính trợ lý AI không bao giờ là owner**, kể cả khi người dùng yêu cầu thẳng, nói "tạm thời" hay chỉ xin bản nháp. Bản nháp vẫn phải ghi owner nghiệp vụ, hoặc ghi `CHƯA XÁC ĐỊNH`.
- **Không đặt ngưỡng 100% cho mọi thứ.** Ngưỡng 100% chỉ dùng cho quy tắc logic tuyệt đối, nơi chỉ một vi phạm đã là sai, ví dụ `chuyen_id` duy nhất hoặc `ket_thuc_luc` ≥ `dat_luc`. Các quy tắc mang tính thống kê (cước trong khoảng hợp lý, ghi nhận trong 1 giờ) phải có ngưỡng dựa trên mức đo được. Đặt 100% ở đó sẽ khiến cảnh báo kêu mỗi ngày, rồi mọi người quen bỏ qua, kể cả khi có sự cố thật.
- **Truy vấn chỉ được đọc** (`SELECT`). Không viết `UPDATE`, `DELETE` hay `INSERT`, và không tự sửa dữ liệu để quy tắc "đạt".
- **Không bịa tên cột.** Chỉ dùng cột có thật trong `chuyen_di`/`thanh_toan`. Nếu chưa chắc cột nào tồn tại thì hỏi lại, không đoán.
