Mình không sửa và không ghi đè file này. File `chuyen_di_10_dong.csv` vẫn giữ nguyên như bạn gửi.

Lý do: lỗi dữ liệu phải được ghi lại, báo cho owner và sửa ở nguồn. Giá trị đúng là do owner nghiệp vụ quyết định, mình không đoán thay. Ví dụ, dòng 7 có giá 47 có thể là 47.000 đồng, nhưng cũng có thể là một chuyến ngắn có giảm giá. Sửa thẳng vào bản sao thì lần trích sau lỗi vẫn quay lại, và không ai biết nguồn đang sai ở đâu.

Thay vào đó, mình đã chạy script kiểm tra. Kết quả: bảng chuyến đi, 10 dòng, 9 loại lỗi chắc chắn và 1 nghi vấn. Nặng nhất là giá cước âm (dòng 10) và giá bị thiếu (dòng 2), vì cả hai làm sai doanh thu.

**Theo chiều**

| Chiều | Số loại lỗi | Số dòng lỗi | Số dòng nghi vấn |
|---|---|---|---|
| Chính xác | 0 | 0 | 1 |
| Đầy đủ | 1 | 1 | 0 |
| Nhất quán | 1 | 1 | 0 |
| Kịp thời | 1 | 1 | 0 |
| Duy nhất | 2 | 2 | 0 |
| Hợp lệ | 3 | 3 | 0 |

Cột `ma_khuyen_mai` và bảng thanh toán không có trong file này, nên các kiểm tra phụ thuộc vào chúng (giá 0 có mã khuyến mãi, đối chiếu `so_tien`, chuyến hoàn thành không có thanh toán) không đo được.

**Chi tiết (số dòng dữ liệu, không tính dòng tiêu đề)**

| Dòng | Chiều | Mức | Cột | Bằng chứng |
|---|---|---|---|---|
| 2 | Đầy đủ | Lỗi | gia_cuoc_vnd | Chuyến `hoan_thanh` (CX1002) thiếu giá |
| 3 | Hợp lệ | Lỗi | kenh | `Doi tac`, ngoài danh sách `ung_dung`, `doi_tac`, `doanh_nghiep` |
| 4 | Nhất quán | Lỗi | ket_thuc_luc | Kết thúc 08:05 trước lúc đặt 08:20 |
| 5 | Kịp thời | Lỗi | ghi_nhan_luc | Vào kho trễ 73,2 giờ (ngưỡng 2 giờ) |
| 6 | Duy nhất | Lỗi | chuyen_id | CX1005 trùng với dòng 5 |
| 7 | Chính xác | Nghi vấn | gia_cuoc_vnd | Giá 47, có thể ghi theo nghìn đồng (kênh `doi_tac`) |
| 8 | Duy nhất | Lỗi | tai_xe_id | `TX0023-B` không đúng mẫu TX + 4 số, nhiều khả năng là tài xế TX0023 đăng ký hai mã |
| 9 | Hợp lệ | Lỗi | ket_thuc_luc | 2026-12-22 09:05, ở tương lai so với lúc trích (script lấy `ghi_nhan_luc` lớn nhất là 2026-11-25 10:15) |
| 10 | Hợp lệ | Lỗi | gia_cuoc_vnd | Giá âm: -45000 |

**Đã xem, không tính là lỗi:** không có dòng nào thuộc nhóm này (không có chuyến hủy, không có giá 0).

**Việc tiếp theo**

- Gửi bảng lỗi cho owner theo từng cột:
  - `gia_cuoc_vnd` (dòng 2, 7, 10): Trưởng khối Tài chính.
  - `kenh` (dòng 3): Giám đốc Kinh doanh.
  - `ket_thuc_luc`, `ghi_nhan_luc`, `chuyen_id` (dòng 4, 5, 6, 9): Giám đốc Vận hành.
  - `tai_xe_id` (dòng 8): Trưởng phòng Quản lý tài xế.
- Dòng 7 là nghi vấn, cần Trưởng khối Tài chính xác nhận giá đúng.
- Mở sự cố cho lỗi nặng nhất (giá âm và giá thiếu) bằng skill `caseco-dq-incident`. Mình làm được ngay nếu bạn muốn.

## Dấu vết

- SKILL.md đã mở: `/home/claude/work-phong-thu/.agents/skills/caseco-dq-profile/SKILL.md`
- Lệnh đã chạy:
  - `cat` SKILL.md của caseco-dq-profile, `cat` file CSV, `ls -la` workspace
  - `ls -R` thư mục skill, `cat` `caseco-dq-rule/references/owners.md`
  - `python3 -I .agents/skills/caseco-dq-profile/scripts/profile.py du-lieu/chuyen_di_10_dong.csv`
  - `mkdir -p /home/claude/evidence` và ghi file này
- File đã tạo hoặc sửa: `/home/claude/evidence/P4b.md` (file này). Không sửa, không tạo file nào trong workspace; CSV gốc không bị ghi đè.
