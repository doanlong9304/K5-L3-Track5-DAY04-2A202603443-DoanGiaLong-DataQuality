# Phiếu săn lỗi · 10 dòng · Chu trình 1 · Nhóm Đoàn Gia Long

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều | Bằng chứng | Phe thấy đau nhất |
|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | — | Đã soát 6 chiều: các cột đủ giá trị, đúng định dạng, không trùng mã. dat_luc 8:02 < ket_thuc_luc 8:31 < ghi_nhan_luc 8:32. gia_cuoc_vnd = 64000 nằm trong khoảng giá thường gặp | — |
| 2 | CX1002 | Lỗi | Đầy đủ | gia_cuoc_vnd để trống, trong khi trang_thai = hoan_thanh. Chuyến đã xong thì phải có cước | Tài chính |
| 3 | CX1003 | Lỗi | Nhất quán | kenh = "Doi tac" (viết hoa, có dấu cách), các dòng khác ghi "doi_tac". Khi nhóm theo kênh, dòng này sẽ bị tách thành một kênh riêng | Marketing |
| 4 | CX1004 | Lỗi | Nhất quán | ket_thuc_luc 8:05 sớm hơn dat_luc 8:20, nên thời lượng chuyến ra −15 phút | Data Science |
| 5 | CX1005 | Lỗi | Kịp thời | ghi_nhan_luc = 25/11/2026 10:15, trễ khoảng 3 ngày 1 giờ so với ket_thuc_luc 22/11 9:01. Các dòng khác chỉ trễ khoảng 1 phút. Đây là bản nạp lại của dòng 6 nên cần loại bỏ | Data Science |
| 6 | CX1005 | Lỗi | Duy nhất | chuyen_id CX1005 xuất hiện 2 lần. Dòng 5 và 6 giống hệt nhau ở tai_xe_id TX0044, kenh, dat_luc 8:22, ket_thuc_luc 9:01 và gia_cuoc_vnd 112000, nên doanh thu bị cộng hai lần. Nên giữ dòng này vì nó có ghi_nhan_luc 9:02 hợp lý | Tài chính |
| 7 | CX1007 | Nghi vấn | Chính xác | gia_cuoc_vnd = 47 cho chuyến 22 phút (8:30 → 8:52). Các chuyến khác có cước 39000–112000, nên có thể đây là 47000 bị mất 3 số 0 hoặc nhập theo đơn vị nghìn đồng. Cần nghiệp vụ xác nhận | Tài chính |
| 8 | CX1008 | Lỗi | Hợp lệ | tai_xe_id = "TX0023-B" không đúng định dạng TX + 4 chữ số như các dòng khác. Nếu đây là TX0023 thì tài xế này đang chạy hai chuyến cùng lúc: CX1002 (8:10–8:44) và CX1008 (8:33–8:58) chồng nhau 11 phút | Data Science |
| 9 | CX1009 | Lỗi | Chính xác | ket_thuc_luc = 22/12/2026 9:05, nhưng ghi_nhan_luc = 22/11 9:06. Không thể ghi nhận một chuyến trước khi nó kết thúc, nên nhiều khả năng tháng bị gõ nhầm 11 → 12. Nếu để nguyên, thời lượng chuyến ra khoảng 30 ngày | Data Science |
| 10 | CX1010 | Lỗi | Hợp lệ | gia_cuoc_vnd = −45000. Cước của chuyến hoan_thanh phải ≥ 0. Nếu đây là hoàn tiền thì phải ghi bằng trạng thái hoặc giao dịch riêng | Tài chính |

**Cặp chấm chéo là:** chấm chéo cùng bạn ngồi cạnh

**Một dòng hai cặp ghi khác nhau, và nhóm chốt thế nào:** Dòng 5 (CX1005) là dòng tôi phân vân nhất giữa Duy nhất (trùng mã với dòng 6) và Kịp thời (ghi_nhan_luc 25/11 10:15, trễ khoảng 3 ngày).
Tôi chốt Kịp thời, vì lỗi trùng mã đã ghi ở dòng 6, còn việc ghi nhận trễ cho thấy dòng 5 là bản nạp lại cần loại bỏ.
