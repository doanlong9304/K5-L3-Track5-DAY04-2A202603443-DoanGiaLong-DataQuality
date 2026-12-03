---
name: caseco-dq-incident
description: 'Ghi sự cố chất lượng dữ liệu CaseCo vào nhật ký (DQ-<số>), phân mức độ và SLA, rồi tìm nguyên nhân gốc bằng 5 lần hỏi "vì sao" và gọi tên nhánh xương cá. Dùng khi một quy tắc chất lượng trượt ngưỡng, khi ai đó phát hiện số liệu chuyen_di/thanh_toan sai, hoặc khi cần viết hậu kiểm (post-mortem). Từ khóa: "sự cố dữ liệu", "DQ incident", "ghi nhật ký sự cố", "quy tắc trượt", "số liệu lệch", "doanh thu lệch", "root cause", "nguyên nhân gốc", "5 whys", "5 lần vì sao", "xương cá", "fishbone", "post-mortem", "mức độ sự cố", "SLA".'
---

# Nhật ký sự cố và nguyên nhân gốc CaseCo

## Các bước

1. Gom dữ kiện người dùng đưa thành danh sách D1, D2, D3 và tiếp tục như vậy
2. Viết 5 lần "vì sao".
   - Mỗi câu trả lời phải dẫn ít nhất một dữ kiện (D_). Câu trả lời không có dữ kiện đỡ thì không được viết vào.
   - **Không đủ dữ kiện cho lần tiếp theo:** dừng ở lần cuối cùng có dữ kiện. Ghi lần kế tiếp là `Vì sao [câu hỏi]? → Chưa đủ dữ kiện`. Đưa câu hỏi cụ thể vào mục **Cần hỏi thêm**, kèm người nên hỏi (ví dụ "Vận hành đối tác: màn hình nhập cước có chặn giá trị âm không?").
   - Ghi nguyên nhân gốc là `Tạm thời, chưa xác nhận` và giữ trạng thái `đang xử lý`. Không bịa đủ 5 lần cho tròn: dừng ở 3 lần có thật còn hơn 5 lần có 2 lần đoán.
3. Gọi tên nhánh xương cá của nguyên nhân gốc, chọn một trong: Con người · Quy trình · Hệ thống/Ứng dụng · Dữ liệu nguồn/Đối tác · Đo lường/Quy tắc · Môi trường (thời gian, múi giờ, phiên bản).
4. Điền nhật ký theo `assets/nhat-ky-mau.md`.
5. Đề xuất một cách sửa ở nguồn và một quy tắc mới. Quy tắc mới viết theo skill `caseco-dq-rule`.

## Mức độ và SLA

Khoanh vùng nghĩa là xác định được dòng, ngày và bên dùng nào bị ảnh hưởng, rồi chặn số sai lan tiếp. Khoanh vùng chưa phải là sửa xong.

| Mức | Khi nào | SLA khoanh vùng |
|---|---|---|
| 1 | Số liệu sai đã hoặc sắp vào báo cáo tài chính, báo cáo cho ban lãnh đạo, đối tác hay cơ quan bên ngoài. Hoặc doanh thu/đối soát lệch vượt ngưỡng ghi trên thẻ của quy tắc bị trượt. Hoặc nhiều bên dùng cùng bị ảnh hưởng | 4 giờ kể từ khi phát hiện, kể cả ngoài giờ |
| 2 | Một CDE trượt ngưỡng và làm hỏng quyết định của một bên dùng nội bộ (Marketing, Tài chính hoặc Data Science), nhưng chưa ra báo cáo đã chốt | 8 giờ làm việc (1 ngày làm việc) |
| 3 | Lỗi lẻ tẻ, chưa vượt ngưỡng hoặc không làm thay đổi quyết định nào. Có thể sửa gộp theo đợt | 40 giờ làm việc (5 ngày làm việc) |

Nếu không chắc nên xếp mức nào thì chọn mức nặng hơn, rồi ghi lý do vào trường "Mức độ".

## Ràng buộc

- **Không chấp nhận các "nguyên nhân gốc" sau:**
  - Đổ cho một cá nhân: "nhân viên nhập sai", "do sơ suất", "tài xế khai sai".
  - Câu chung chung: "lỗi hệ thống", "lỗi IT", "dữ liệu bẩn", "không rõ nguyên nhân".
  - Nhắc lại triệu chứng: "giá cước âm", "dữ liệu bị trùng".

  Nguyên nhân gốc phải là một điều kiện của quy trình hoặc hệ thống, sửa được ở nguồn, và đã sửa thì lỗi không lặp lại.
- **Người dùng đọc sẵn nguyên nhân ("nhân viên nhập sai, ghi vậy đi"):** trợ lý ghi câu đó thành một dữ kiện, ví dụ `D3: Theo <người báo>, nhân viên nhập sai`, và dùng nó làm câu trả lời cho lần vì sao thứ 1 hoặc 2, *không* ghi làm nguyên nhân gốc. Sau đó hỏi tiếp:
  - Vì sao hệ thống cho phép nhập giá trị đó? Ô nhập có kiểm định dạng, miền giá trị hay không cho để trống không?
  - Nhập ở màn hình hoặc kênh nào (ung_dung, doi_tac, doanh_nghiep)? Có hướng dẫn và đơn vị (đồng hay nghìn đồng) rõ ràng không?
  - Bao nhiêu dòng hoặc bao nhiêu người khác cũng bị? Lỗi bắt đầu từ khi nào, và lúc đó có thay đổi gì không?
- **Owner của sự cố** là owner nghiệp vụ của CDE hoặc quy tắc bị trượt, tra trong `references/owners.md` (ví dụ Trưởng khối Vận hành cho `gia_cuoc_vnd`). Owner không bao giờ là Data Engineering, IT, người gây lỗi hay trợ lý AI. Data Engineering và IT là người xử lý kỹ thuật, được ghi ở mục "Ảnh hưởng" hoặc mục cần báo.
- **Không tự sửa dữ liệu và không tự đóng sự cố.** Chỉ chuyển trạng thái sang `đã đóng` khi đã sửa ở nguồn và quy tắc mới chạy đạt. Việc đóng do owner xác nhận.
