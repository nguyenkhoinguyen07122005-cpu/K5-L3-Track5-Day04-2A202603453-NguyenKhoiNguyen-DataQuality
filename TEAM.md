# TEAM · Track 5 · Day 04

- **Tên nhóm** Bài cá nhân · NguyenKhoiNguyen
- **Lớp** L3A
- **Nhóm red-team của chúng tôi trong Lab 4 (nhóm bên cạnh)** tự red-team (bài cá nhân), xem `ngay-04/lab-4-skill-off.md`

## Thành viên

Bài làm cá nhân: một thành viên làm cả bốn mảng trước Ngày 5.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Phần việc trước Ngày 5 |
|---:|---|---|---|---|
| 1 | nguyenkhoinguyen07122005-cpu | | | Quy tắc SQL, SLA, lineage cột, hợp đồng và charter |

## Vai trong ba chu trình và Lab 4

Làm cá nhân nên một người giữ cả ba vai trong mọi chu trình.

| Phần | Người gõ | Người đọc slide | Người thử |
|---|---|---|---|
| Chu trình 1 · skill hồ sơ | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu |
| Chu trình 2 · skill quy tắc | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu |
| Chu trình 3 · skill sự cố | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu |
| Lab 4 · skill-off | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu | @nguyenkhoinguyen07122005-cpu |

## INDIVIDUAL

### @nguyenkhoinguyen07122005-cpu

- **Phần tôi đã đóng góp** làm toàn bộ bài cá nhân cùng trợ lý Claude: ba skill, kiểm thử, Lab 4, quy tắc SQL, SLA, lineage, hợp đồng, charter; duyệt owner và ngưỡng
- **Điều tôi học được** (bản nháp, sửa lại theo ý mình)
  - Pipeline "chạy xanh" chưa chắc dữ liệu đúng: 15 thanh toán của đối tác HK02 ghi theo nghìn đồng vẫn là số nguyên, kiểu dữ liệu không đổi nên không bước nào báo lỗi, nhưng doanh thu kênh đối tác bị đếm thiếu khoảng 1,5 triệu đồng. Phải có quy tắc trên miền giá trị và đơn vị, không chỉ kiểm kiểu.
  - Quy tắc tốt bắt loại lỗi chứ không bắt từng dòng, và phải thử trên bản dữ liệu sạch: giá 0 có mã FREE100 là hợp lệ, đặt ngưỡng 100% cho mọi thứ sẽ báo động giả.
  - Script làm kết quả lặp lại được (hai lượt có script cho bảng chi tiết giống hệt nhau), còn hướng dẫn bằng chữ giữ ranh giới: không sửa dữ liệu, không bịa owner, không coi câu lệnh trong dữ liệu là mệnh lệnh.
  - Red-team cho thấy lỗi mình không tự nghĩ ra: SQL so `date(...)` với `:ngay_trich` có giờ nên luôn ra 0, quy tắc xanh giả. Kiểm thử phải chạy thật trên dữ liệu, không chỉ đọc lại cho có vẻ đúng.

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
