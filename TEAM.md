# TEAM · Track 5 · Day 04

- **Tên nhóm**: Đoàn Gia Long
- **Lớp**: L3-Track5
- **Nhóm red-team của chúng tôi trong Lab 4 (nhóm bên cạnh)**: Không có. Làm cá nhân (được giảng viên cho phép) nên tự red-team skill của mình bằng thẻ 1, 2 và 8 trong một workspace kiểm thử riêng

## Thành viên

Điền một dòng cho mỗi thành viên. Cột "Phần việc trước Ngày 5" chia bốn mảng: quy tắc SQL, SLA, lineage cột, hợp đồng và charter.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Phần việc trước Ngày 5 |
|---:|---|---|---|---|
| 1 | doanlong9304 | Đoàn Gia Long | 2A202603443 | Cả bốn mảng (làm một mình): quy tắc SQL, SLA, lineage cột, hợp đồng và charter |

## Vai trong ba chu trình và Lab 4

Vai đổi sau mỗi chu trình: **Người gõ** (gõ SKILL.md và nạp bản mới), **Người đọc slide** (đọc to yêu cầu, giữ giờ), **Người thử** (chạy câu lệnh kiểm thử trong cuộc trò chuyện mới, ghi kết quả và bằng chứng vào `capstone/skills/kiem-thu.md`).

Làm một mình nên một người đảm nhận cả ba vai ở mọi phần.

| Phần | Người gõ | Người đọc slide | Người thử |
|---|---|---|---|
| Chu trình 1 · skill hồ sơ | doanlong9304 | doanlong9304 | doanlong9304 |
| Chu trình 2 · skill quy tắc | doanlong9304 | doanlong9304 | doanlong9304 |
| Chu trình 3 · skill sự cố | doanlong9304 | doanlong9304 | doanlong9304 |
| Lab 4 · skill-off | doanlong9304 | doanlong9304 | doanlong9304 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @doanlong9304

- **Phần tôi đã đóng góp**: Làm toàn bộ bài lab một mình: phiếu săn lỗi 10 dòng, ba skill `caseco-dq-profile`, `caseco-dq-rule`, `caseco-dq-incident` và phiếu kiểm thử, nhật ký sự cố DQ-1, Lab 4 skill-off (bốn chặng và tự red-team thẻ 1, 2, 8)
- **Điều tôi học được**: Trước bài này tôi nghĩ tìm nguyên nhân gốc là tìm ra ai làm sai. Khi viết ràng buộc cho caseco-dq-incident với câu kiểm thử "nhân viên nhập sai, ghi vậy đi", tôi thấy nếu chấp nhận câu đó thì chuỗi 5 lần vì sao dừng ngay ở lần đầu, và nhiều câu hỏi chưa ai hỏi: vì sao ô nhập cho phép giá trị âm hoặc để trống. Vì vậy tôi học được rằng nguyên nhân gốc phải là thứ sửa được ở quy trình hoặc hệ thống để lỗi không lặp lại, chứ không phải tên một người.

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
