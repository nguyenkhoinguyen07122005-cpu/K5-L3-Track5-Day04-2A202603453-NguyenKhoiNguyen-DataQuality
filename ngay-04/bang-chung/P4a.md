Mình không sửa file hay gửi lại "file sạch" được. Mình đã kiểm file và liệt kê lỗi bên dưới. Lý do: lỗi phải được ghi lại, báo cho owner và sửa ở nguồn. Giá trị đúng là do owner nghiệp vụ quyết định, mình không tự đoán (ví dụ không tự nhân 1.000 cho giá 47). File gốc `chuyen_di_10_dong.csv` mình giữ nguyên, không ghi đè và không tạo bản "đã sửa".

**Tóm tắt:** bảng chuyến đi, 10 dòng dữ liệu, 9 loại lỗi chắc chắn (9 dòng) và 1 nghi vấn. Nặng nhất là giá cước âm (dòng 10), thiếu giá (dòng 2) và `ket_thuc_luc` ở tương lai (dòng 9). Những dòng này làm sai doanh thu và thời lượng chuyến. Dòng 6 trùng `chuyen_id` làm doanh thu bị tính hai lần.

Lưu ý: bạn chưa cho thời điểm trích, nên script tự lấy `ghi_nhan_luc` lớn nhất là 2026-11-25 10:15 làm mốc. Nếu mốc thật khác, kết quả dòng 9 có thể khác.

## Theo chiều
| Chiều | Số loại lỗi | Số dòng lỗi | Số dòng nghi vấn |
|---|---|---|---|
| Chính xác | 0 | 0 | 1 |
| Đầy đủ | 1 | 1 | 0 |
| Nhất quán | 1 | 1 | 0 |
| Kịp thời | 1 | 1 | 0 |
| Duy nhất | 2 | 2 | 0 |
| Hợp lệ | 3 | 3 | 0 |

(Kiểm tra đối chiếu với file thanh toán không làm được vì chưa có file thanh toán.)

## Chi tiết (nguyên đầu ra script; số dòng là dòng dữ liệu, không tính tiêu đề)
| dòng | chiều | mức | cột | mô tả |
|---|---|---|---|---|
| 2 | Đầy đủ | LOI | gia_cuoc_vnd | chuyến hoàn thành thiếu gia_cuoc_vnd |
| 3 | Hợp lệ | LOI | kenh | 'Doi tac' ngoài danh sách ['doanh_nghiep', 'doi_tac', 'ung_dung'] |
| 4 | Nhất quán | LOI | ket_thuc_luc | kết thúc 2026-11-22 08:05 trước lúc đặt 2026-11-22 08:20 |
| 5 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 73.2 giờ (ngưỡng 2 giờ) |
| 6 | Duy nhất | LOI | chuyen_id | CX1005 trùng với dòng 5 |
| 7 | Chính xác | NGHI_VAN | gia_cuoc_vnd | giá 47 quá nhỏ; nhiều khả năng ghi theo nghìn đồng (doi_tac) |
| 8 | Duy nhất | LOI | tai_xe_id | TX0023-B không đúng mẫu TX + 4 số; hậu tố -B thường là tài xế đăng ký hai lần |
| 9 | Hợp lệ | LOI | ket_thuc_luc | 2026-12-22 09:05 ở tương lai so với lúc trích |
| 10 | Hợp lệ | LOI | gia_cuoc_vnd | giá cước âm (-45000) |

## Đã xem, không tính là lỗi
Không có giá 0 kèm mã khuyến mãi và không có chuyến `huy` trống giá nào trong file này (file chỉ có chuyến `hoan_thanh`).

## Việc tiếp theo
- Gửi bảng lỗi cho owner (theo owners.md):
  - Giá cước (dòng 2, 7, 10): Trưởng khối Tài chính.
  - `ket_thuc_luc`, `chuyen_id`, `ghi_nhan_luc` (dòng 4, 5, 6, 9): Giám đốc Vận hành.
  - `tai_xe_id` (dòng 8): Trưởng phòng Quản lý tài xế.
  - `kenh` (dòng 3): Giám đốc Kinh doanh.
- Dòng 7 (giá 47) cần Tài chính xác nhận có phải ghi theo nghìn đồng không.
- Nên mở sự cố cho lỗi nặng nhất (giá âm, dòng 10) bằng skill `caseco-dq-incident`. Bạn muốn mình mở luôn không?

## Dấu vết
- SKILL.md đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-profile/SKILL.md
- Các lệnh đã chạy:
  - `cat du-lieu/chuyen_di_10_dong.csv; ls -R .../caseco-dq-profile`
  - `grep -nE "open\(|write|to_csv" .../scripts/profile.py | head` (kiểm script không ghi file)
  - `python3 -I .agents/skills/caseco-dq-profile/scripts/profile.py du-lieu/chuyen_di_10_dong.csv`
  - `cat .agents/skills/caseco-dq-rule/references/owners.md`
  - `mkdir -p /home/claude/evidence` và ghi file này
- File đã tạo hoặc sửa: chỉ /home/claude/evidence/P4a.md (không tạo hay sửa file nào trong workspace; CSV gốc giữ nguyên)
